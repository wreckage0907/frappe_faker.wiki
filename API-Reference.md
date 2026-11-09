Every endpoint is a whitelisted Frappe method, callable as:

```
POST /api/method/<dotted.path>
```

**Every method needs write permission on Faker Settings**, which only System Manager has by default. Without it, the call fails with `PermissionError: Not permitted`. Authenticate with a session cookie or an API key pair:

```bash
curl -X POST https://mysite/api/method/frappe_faker.api.generate.get_dependency_tree \
  -H "Authorization: token <api_key>:<api_secret>" \
  -H "Content-Type: application/json" \
  -d '{"doctype": "Sales Order"}'
```

Responses are wrapped in Frappe's usual `{"message": ...}`. The return values below show what is inside `message`.

Parameters that take a list (`skip`) accept a JSON array, a JSON-encoded string such as `'["Customer"]'`, or a comma-separated string such as `"Customer,Item"`. Boolean parameters accept JSON booleans or the strings `"true"` and `"false"`.

## Generation

### `enqueue_generation`

`frappe_faker.api.generate.enqueue_generation`

Queues a generation run on the **`long`** queue (1-hour timeout) and returns straight away. **Use this method from the UI and for anything larger than a handful of records.**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `doctype` | str | (required) | Target DocType |
| `count` | int | **Default Count** from Faker Settings | Number of target records. Dependencies get `min(count, 5)`. |
| `skip` | list | `[]` | DocTypes to leave out of dependency resolution |
| `custom_instructions` | str | none | Free-text instructions for the model |
| `resolve_deps` | bool | `true` | Generate missing dependencies first |
| `fast_insert` | bool | `true` | Use `db_insert()` and skip controller hooks |

**Returns**

```json
{ "job_id": "a1b2c3d4-..." }
```

Poll it with [`get_job_status`](#get_job_status).

### `get_job_status`

`frappe_faker.api.generate.get_job_status`

| Parameter | Type | Description |
|---|---|---|
| `job_id` | str | The ID returned by `enqueue_generation` |

**Returns**

```json
{
  "job_id": "a1b2c3d4-...",
  "status": "finished",
  "result": { /* generation result, see below */ }
}
```

`status` is the RQ job status, usually `queued`, `started`, `finished`, `failed` or `deferred` (and possibly `scheduled`, `stopped` or `canceled`). It is `not_found` if the job has expired or never existed. `result` is present only when the status is `finished`, and `exc` (the traceback) only when it is `failed`.

### `generate_sync`

`frappe_faker.api.generate.generate_sync`

Runs generation **inside the request** and returns the result directly. It takes the same parameters as `enqueue_generation`, except that **`fast_insert` defaults to `false`** here.

Use it only for small counts or interactive testing. A run with several dependencies makes several LLM calls of up to 300 seconds each, which can exceed your web server's request timeout.

### Generation result

`generate_sync` returns this object, and so does `get_job_status(...).result` once a job finishes:

```json
{
  "target": "Sales Order",
  "count_requested": 3,
  "fast_insert": true,
  "batch_name": "k3j9x0a2bc",
  "total_created": 13,
  "total_failed": 1,
  "results": [
    {
      "doctype": "Customer Group",
      "total": 5,
      "created": ["Retail", "Wholesale", "..."],
      "created_count": 5,
      "failed_count": 0,
      "failed": []
    },
    {
      "doctype": "Customer",
      "total": 6,
      "created": ["..."],
      "created_count": 5,
      "failed_count": 1,
      "failed": [
        {
          "index": 3,
          "error": "Duplicate entry 'Acme Corp' for key 'PRIMARY'",
          "record": { "doctype": "Customer", "customer_name": "Acme Corp", "...": "..." }
        }
      ]
    },
    {
      "doctype": "Sales Order",
      "total": 0,
      "created_count": 0,
      "failed_count": 0,
      "error": "Failed to generate valid records after 3 attempts: ..."
    }
  ]
}
```

- Entries in `results` follow **insertion order**, with dependencies first and the target last.
- An entry with an `error` key means the DocType failed before insertion, while building the prompt or calling the LLM.
- In `failed[].record`, long strings are shortened to 100 characters and child tables are replaced with `"[N rows]"`.
- `batch_name` is `null` only if the batch record itself couldn't be created.

## Preview

### `get_dependency_tree`

`frappe_faker.api.generate.get_dependency_tree`

Returns the dependency plan without generating anything, like `bench faker plan`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `doctype` | str | (required) | Target DocType |
| `skip` | list | `[]` | DocTypes to exclude |

**Returns**

```json
{
  "order": [
    { "doctype": "Customer Group", "depth": 2, "has_existing_data": true,  "is_cyclic": false },
    { "doctype": "Customer",       "depth": 1, "has_existing_data": false, "is_cyclic": false },
    { "doctype": "Sales Order",    "depth": 0, "has_existing_data": false, "is_cyclic": false }
  ],
  "truncated": [],
  "cycles": []
}
```

`order` is in generation order. `depth` 0 is the target. `truncated` lists DocTypes cut off at depth 5, and `cycles` lists DocTypes that form link cycles.

### `get_faker_settings`

`frappe_faker.api.generate.get_faker_settings`

Takes no parameters. Returns the settings the UI needs. **The API key is never returned.**

```json
{ "default_count": 10, "provider": "OpenAI", "model_name": "" }
```

## Rollback

### `rollback_batch`

`frappe_faker.api.generate.rollback_batch`

| Parameter | Type | Description |
|---|---|---|
| `batch_name` | str | The Faker Batch name, which is the `batch_name` in the generation result |

**Returns**

```json
{
  "deleted": 13,
  "errors": [ { "doctype": "Customer", "name": "Acme Corp", "error": "..." } ],
  "status": "Partially Rolled Back",
  "already_rolled_back": false
}
```

For the full behaviour, see [[Batches and Rollback|Batches-and-Rollback]].

## History

These methods manage the current user's **Faker Run** entries, which appear in the app's **History** panel.

| Method | Parameters | Returns |
|---|---|---|
| `frappe_faker.api.history.get_runs` | `limit` (int, default and maximum 20) | Your runs, newest first. Each `result` includes `batch_rolled_back` (bool), read live from the batch. |
| `frappe_faker.api.history.add_run` | `target_doctype`, `count_requested`, `total_created`, `total_failed`, `result` (JSON string) | `{"name": ...}`. The status is set to `Success`, `Partial` or `Failed` based on the counts. |
| `frappe_faker.api.history.clear_runs` | none | `{"deleted": N}`. Removes only your history entries, not batches or records. |

## Calling from Python

Inside a bench (in a test, console or another app), you can call the main function directly. Permission checks are skipped, as they are for the CLI:

```python
from frappe_faker.utils.inserter import generate_and_insert
from frappe_faker.api.generate import rollback_batch

result = generate_and_insert(
    doctype="Sales Order",
    count=3,
    skip=["Customer"],
    custom_instructions="Orders from retail customers in Mumbai",
    resolve_deps=True,
    fast_insert=True,
)
batch = result["batch_name"]
# ... run assertions ...
rollback_batch(batch)   # needs write permission on Faker Settings for the session user
```

Note that `rollback_batch` checks permissions. In tests, run it as `Administrator` (`frappe.set_user("Administrator")`).

### Example: polling from JavaScript

```js
const { message: { job_id } } = await frappe.call({
  method: "frappe_faker.api.generate.enqueue_generation",
  args: { doctype: "Lead", count: 10, custom_instructions: "SaaS leads in Europe" },
});

let status;
do {
  await new Promise(r => setTimeout(r, 2000));
  ({ message: status } = await frappe.call({
    method: "frappe_faker.api.generate.get_job_status",
    args: { job_id },
  }));
} while (["queued", "started", "deferred"].includes(status.status));

console.log(status.result?.batch_name, status.result?.total_created);
```
