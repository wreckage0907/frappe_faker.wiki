Each generation run, whether it starts in the browser, the CLI or the API, goes through the same six stages in `frappe_faker.utils.inserter.generate_and_insert`.

```
 ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
 │ 1. Meta      │──▶│ 2. Resolve   │──▶│ 3. Build     │
 │    analysis  │   │ dependencies │   │    prompts   │
 └──────────────┘   └──────────────┘   └──────┬───────┘
                                               │  serial, DB reads
                                               ▼
 ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
 │ 6. Track in  │◀──│ 5. Insert in │◀──│ 4. Call LLM  │
 │    batch     │   │  dep. order  │   │  in parallel │
 └──────────────┘   └──────────────┘   └──────────────┘
   after each        serial, one          up to 8
   DocType           savepoint/record     at a time
```

## 1. Meta analysis

`meta_analyzer.analyze_doctype()` reads the DocType's meta into a schema the model can use:

- every data field, with its **field type**, **required** and **unique** flags, **default**, **maximum length**, and **Select options**, plus the **link target** for Link fields and the **data format** for Data fields with an option such as `Email` or `Phone`,
- every **child table**, with its own fields,
- the **naming rule** (`autoname`) and whether the DocType is **submittable**.

Layout fields (Section Break, Column Break, Tab Break, HTML, Heading, Button, Fold) are left out.

Every Link field in the DocType, required or optional, counts as a dependency, and so does every Link field inside its child tables, unless the target is on the system blocklist below.

## 2. Dependency resolution

`dependency_graph.resolve_dependencies()` follows the Link fields recursively to build a graph:

- It goes at most **5 levels** deep. Anything below that is reported as *truncated* and isn't generated, so it must already exist.
- It sorts the graph with **Kahn's algorithm**, so every DocType comes after the DocTypes it links to.
- It detects **cycles** and reports them instead of failing. DocTypes in a cycle go at the end of the order.
- It skips **self-links**, such as a `parent_customer_group` field on Customer Group.
- It checks whether each DocType **already has records**. The ones that do are reused, not generated.

The DocType you chose is always generated. It is exempt from the system blocklist, so you can generate Users or Companies if you pick them directly.

### System DocTypes that are never generated

When these appear as a dependency, they're never generated. The names of records already on the site are still given to the model, so it can link to them.

| Group | DocTypes |
|---|---|
| Core framework | User, Role, Role Profile, DocType, Module Def, Custom Field, Property Setter, Print Format, Report, Page, Web Page, Website Settings, System Settings |
| Permissions and workflow | Workflow, Workflow State, Workflow Action, User Permission, Has Role |
| Communication | Communication, Email Account, Email Domain, Notification |
| Files | File |
| System records | Error Log, Activity Log, Comment, Version, Scheduled Job Type, Server Script, Client Script |
| Setup | Company, Country, Currency, Fiscal Year |

That's 34 in total, defined in `frappe_faker/utils/constants.py`.

### Why the dependency index is stored in Redis

Building the tree the simple way would mean calling `get_meta()` for every DocType at every level. Instead, an `after_migrate` hook scans every non-child DocType once and stores the full list of links in a single Redis key, `frappe_faker_dep_adjacency`. The key has no expiry, because only another migrate can change it:

```
Building frappe_faker dependency index... 651 doctypes indexed
```

Building a tree then means reading one key and walking it in memory. A DocType that isn't in the index, such as one created after the last migrate, falls back to a live `get_meta()` call. If you change the Link fields of an existing DocType, run `bench migrate` to refresh the index.

## 3. Prompt building

Contexts are built **one after another** for each DocType that will be generated. Building them only involves fast database reads. Each context contains:

- the schema from stage 1,
- the names of the **20 most recently created** records for each DocType it links to, of which **up to 15** go into the prompt. These are collected once per run and shared between DocTypes,
- your custom instructions, exactly as typed.

These names are read **when the run starts**, before anything is inserted. See [Limitations](#limitations).

A fixed system prompt tells the model to:

- return only a JSON array, with field names exactly as given,
- use only the listed values for Link fields and the listed options for Select fields,
- format dates as `YYYY-MM-DD` and datetimes as `YYYY-MM-DD HH:MM:SS` with no time zone, within the last two years,
- use `0`/`1` for Check fields and realistic business values for numbers,
- leave out `name`, `owner`, `creation`, `modified` and `docstatus`,
- keep each record consistent with itself, for example end date after start date and totals that match line items.

## 4. Generation

There is **one LLM call per DocType**. Each call asks for all of that DocType's records at once. The calls run **in parallel** on a thread pool of up to 8 workers. They are pure network calls with no database access, so running them in parallel is safe.

The response is parsed as follows:

1. Markdown code fences (` ```json `) are removed.
2. If the JSON doesn't parse but contains a valid array followed by extra text, the array is used without a retry.
3. Otherwise the call is retried **up to twice**, with the parse error added to the prompt. Error responses from the provider (any non-200 status) are retried twice in the same way.
4. The `doctype` key is added to each record and each child-table row.

## 5. Insertion

Records are inserted **one at a time, in dependency order**, so the order of links is respected. Before inserting, the app:

- checks Link values in **one query per linked DocType**, not one query per field,
- **clears optional Link fields** that point to records that don't exist, so a bad value costs one field rather than the whole record,
- clears optional **Dynamic Link** values whose target doesn't exist,
- **cleans dates**, removing time zone suffixes (`Z`, `+05:30`) from Datetime fields, which MariaDB rejects, and trimming Date fields to `YYYY-MM-DD`.

Each record is inserted inside its **own savepoint**. If a record fails, only that record is rolled back, and the failure is reported with its position, the error and a shortened copy of the record. The rest of the batch carries on. Successful inserts are committed once for each DocType.

### Fast insert vs. standard insert

| | Fast insert (default) | Standard |
|---|---|---|
| Call | `doc.db_insert()`, plus `db_insert()` for each child row | `doc.insert()` |
| Naming (`autoname`, naming series) | Yes, through `set_new_name()` | Yes |
| `validate`, `before_insert`, `after_insert`, `on_update` | **Skipped** | Run |
| Controller side effects (ledger entries, notifications, computed totals) | None | As usual |
| Mandatory field check | Skipped | Enforced |
| Fails on custom validation rules | No | Yes |
| Speed | Raw SQL after name resolution | The full document lifecycle |
| Permission checks | Off | Off |

Use **fast insert** to fill lists, reports and UI with realistic rows quickly. Use **standard insert** when your test depends on what the controller does, for example to check that a hook ran or that computed fields are filled in.

## 6. Batch tracking

A **Faker Batch** is created with status `Running` before anything is inserted. After each DocType's records are committed, their names are added to the batch and saved immediately, so a job that crashes later can still be rolled back up to that point. When the run ends, the batch is marked `Completed`. If an unexpected error occurs, it's marked `Failed`.

See [[Batches and Rollback|Batches-and-Rollback]].

## Data model

| DocType | Type | Role |
|---|---|---|
| **Faker Settings** | Single | Provider, API key (encrypted), endpoint, model, default count |
| **Faker Batch** | Regular | One per run: target DocType, status, start and end times, who started it, and a child table of created records |
| **Faker Batch Item** | Child table | One row per inserted record: DocType, record name and a rolled-back flag |
| **Faker Run** | Regular | A history entry for the user who started the run, with counts and the full result as JSON. Created by the browser UI only. |

## Limitations

- **Links to records generated in the same run.** Link values are collected when the run starts. If a dependency had no records before the run, the target's prompt has no real names to choose from, so the model has to guess. Optional links that don't match a real record are cleared. **Required** links aren't cleared and aren't checked on either insert path, so a record can be saved pointing at a record that doesn't exist, unless the DocType's own controller rejects it (standard insert only). For important required links, generate the dependency in **its own run first**, then generate the target.
- **Depth.** Dependencies more than 5 levels deep aren't generated.
- **Output size.** All of a DocType's records come from one response. Very large counts, or DocTypes with many fields and child rows, can go over the model's output limit. Anthropic responses are capped at 8,192 tokens.
- **Dependency counts.** Dependencies always get `min(count, 5)` records, and you can't set this separately.
- **Submittable DocTypes.** Records are always inserted as drafts (`docstatus = 0`).
