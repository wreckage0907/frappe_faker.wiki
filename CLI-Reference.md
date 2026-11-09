Frappe Faker adds a `bench faker` command group with three subcommands:

| Command | What it does |
|---|---|
| [`faker plan`](#faker-plan) | Shows the dependency tree for a DocType without generating anything |
| [`faker generate`](#faker-generate) | Generates and inserts records |
| [`faker cleanup`](#faker-cleanup) | Rolls back every record a batch created |

All three run **as Administrator**, **synchronously** in your terminal. They don't need a background worker, which makes them a good fit for CI, scripts and agents.

```bash
bench --site <site> faker --help
```

---

## faker plan

Shows which DocTypes a generation would involve, in generation order, without calling the LLM.

```bash
bench --site <site> faker plan --doctype "<DocType>"
```

| Option | Short | Required | Description |
|---|---|---|---|
| `--doctype` | `-d` | Yes | The target DocType |

**Example**

```bash
bench --site mysite faker plan --doctype "Contact"
```

```
Dependency plan for: Contact

  Gender  [Has data — will skip]
  Google Contacts  [Has data — will skip]
  Salutation  [Has data — will skip]
    Tax Category  [Has data — will skip]
  Address  [Has data — will skip]
Contact  [Target] [Has data — will skip]
```

Indentation shows how far each DocType is from the target. The badges mean:

| Badge | Meaning |
|---|---|
| `[Target]` | The DocType you asked for. It is always generated, even when it shows `Has data`. |
| `[Has data — will skip]` | Existing records will be reused, and nothing is generated for this DocType. |
| `[Cyclic]` | Part of a link cycle. Generation still runs. |

The plan also prints a warning if the tree was cut off at depth 5, and lists any DocTypes that form cycles.

---

## faker generate

Generates records for a DocType and its missing dependencies, inserts them, and prints the batch ID.

```bash
bench --site <site> faker generate --doctype "<DocType>" [options]
```

| Option | Short | Default | Description |
|---|---|---|---|
| `--doctype` | `-d` | (required) | The target DocType |
| `--count` | `-n` | **Default Count** from Faker Settings | The number of target records. Each generated dependency gets `min(count, 5)`. |
| `--skip` | | none | A comma-separated list of DocTypes to leave out of dependency resolution. Their existing records are used instead. |
| `--instructions` | | none | Free-text instructions for the model, used for every DocType in the run |
| `--fast-insert` / `--no-fast-insert` | | `--fast-insert` | Fast insert writes rows with `db_insert()` and skips controller hooks. `--no-fast-insert` uses `doc.insert()`, so validation and side effects run. |

The CLI has no 500-record limit, unlike the browser form. One prompt asks for all target records at once, though, so very large counts can go over the model's output limit. For large volumes, run several smaller batches. See [[Troubleshooting]].

**Example**

```bash
bench --site mysite faker generate --doctype "Contact" --count 3 \
  --instructions "Procurement contacts at mid-size manufacturers"
```

```
Generating 3 record(s) for Contact...

Batch: epl2rl4v5o | Created: 3 | Failed: 0
  Contact: 3 created
```

When dependencies are generated as well, each DocType gets its own line:

```
Batch: k3j9x0a2bc | Created: 13 | Failed: 1
  Customer Group: 5 created
  Customer: 5 created, 1 failed
  Sales Order: 3 created
```

If the LLM call for a DocType fails, its line shows the error after a dash (`—`). **Save the batch ID**, because you need it for `faker cleanup`.

**More examples**

```bash
# Use existing Customers instead of generating new ones
bench --site mysite faker generate -d "Sales Order" -n 10 --skip "Customer"

# Run controller hooks (validate, on_update, …) on every insert
bench --site mysite faker generate -d "Task" -n 20 --no-fast-insert

# Use the count from Faker Settings
bench --site mysite faker generate -d "Lead"
```

---

## faker cleanup

Deletes every record a batch created, in reverse insertion order, and marks the batch as rolled back.

```bash
bench --site <site> faker cleanup --batch <batch-id>
```

| Option | Short | Required | Description |
|---|---|---|---|
| `--batch` | `-b` | Yes | The batch ID printed by `faker generate`, or the name of a Faker Batch record |

**Example**

```bash
bench --site mysite faker cleanup --batch epl2rl4v5o
```

```
Rolling back batch epl2rl4v5o...
Deleted 3 record(s). Status: Rolled Back
```

If some records can't be deleted, the status is `Partially Rolled Back` and each failure is printed to stderr with its DocType, name and error. Running cleanup on a batch that has already been rolled back does nothing and reports `Deleted 0 record(s)`.

If you've lost the batch ID, see [Finding a batch ID](Batches-and-Rollback#finding-a-batch-id).

---

## Scripting repeated setups

Faker Profiles aren't available yet, so put repeated setups in a shell script. This example seeds data, runs tests and always cleans up afterwards:

```bash
#!/usr/bin/env bash
set -euo pipefail
SITE=mysite

batch=$(bench --site "$SITE" faker generate -d "Sales Order" -n 5 \
          --instructions "Orders from retail customers in Mumbai" \
        | sed -n 's/^Batch: \([^ ]*\).*/\1/p')
echo "Seeded batch $batch"

trap 'bench --site "$SITE" faker cleanup --batch "$batch"' EXIT

bench --site "$SITE" run-tests --app myapp --module myapp.tests.test_orders
```
