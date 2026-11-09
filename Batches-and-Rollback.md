Every generation run creates a **Faker Batch** that records the name of every record it inserted. Rolling back a batch deletes those records.

## Batch statuses

| Status | Meaning |
|---|---|
| `Running` | The run is in progress. Records are added to the batch as each DocType commits. |
| `Completed` | The run finished. Some records may still have failed to insert; see the run's results. |
| `Failed` | An unexpected error stopped the run. Records committed before the error are in the batch and can be rolled back. |
| `Rolled Back` | Every record in the batch was deleted. |
| `Partially Rolled Back` | A rollback ran, but some records couldn't be deleted. |

## Three ways to roll back

**From the app.** On the results screen, or on any run opened from **History**, click **Rollback** and confirm. A **Rolled back** badge replaces the button.

![Results with the Rollback button](images/results.png)

**From the CLI.**

```bash
bench --site mysite faker cleanup --batch epl2rl4v5o
```

**From code or HTTP.** Call `frappe_faker.api.generate.rollback_batch`. See [API Reference](API-Reference#rollback_batch).

All three use the same function, so they behave the same way.

## What rollback does

1. Goes through the batch's records **in reverse insertion order**, so records that link to others are deleted before the records they link to.
2. Deletes each one with `frappe.delete_doc(..., force=True, ignore_missing=True)`:
   - `force=True` skips the "this record is linked to…" check, which allows deleting records that other records still point to,
   - `ignore_missing=True` treats records you've already deleted by hand as done.
3. Marks each deleted row as rolled back, so running rollback again never tries to delete it twice.
4. **Doesn't stop at the first failure.** Errors are collected and returned with their DocType, name and message, and the batch is marked `Partially Rolled Back`.
5. Is **idempotent**. Rolling back a batch that is already `Rolled Back` or `Partially Rolled Back` returns immediately with `deleted: 0` and `already_rolled_back: true`.

> **Rollback deletes only what the batch created.** If you or a test added records that link to generated data, for example a Payment Entry against a generated Sales Invoice, those records are **not** deleted. Because deletion uses `force=True`, they're left pointing at records that no longer exist. Delete your own records first if this matters.

> Records created through **standard insert** may have caused side effects, such as ledger entries, notifications or linked documents created by hooks. Rollback deletes only the records in the batch, not those side effects. Deleting a document does run its own `on_trash` hooks.

### Retrying a partial rollback

The second run of a rollback on a `Partially Rolled Back` batch returns early, as described above. To retry the records that failed, fix the cause, then delete the remaining records by hand. In Desk, open the batch: rows that still need deleting have **Rolled Back** unticked.

## Finding a batch ID

- **CLI:** `faker generate` prints `Batch: <id>` after every run.
- **App:** use **History**. You can roll back directly from a run's detail view, so you don't need the ID.
- **Desk:** open `/app/faker-batch`. You can filter by **Target DocType**, **Status** or **Created By** and sort by **Started At**. The **Items** table in each batch lists every record it created.
- **Code:**

  ```python
  frappe.get_all("Faker Batch",
      filters={"target_doctype": "Sales Order", "status": "Completed"},
      fields=["name", "started_at", "created_by"],
      order_by="creation desc")
  ```

Batch IDs are random 10-character names, for example `epl2rl4v5o`.

## History vs. batches

| | Faker Run (History) | Faker Batch |
|---|---|---|
| Created by | The browser app only | Every run: UI, CLI and API |
| Visible to | The user who started the run | System Managers, in Desk |
| Contains | Counts and the full result JSON | The list of created records |
| Removed by **Clear history** | Yes | **No** |
| Needed for rollback | No | Yes |

Clearing history never stops you from rolling back. As long as the batch exists, you can still roll it back from Desk, the CLI or the API.
