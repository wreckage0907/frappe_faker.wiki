If your problem isn't listed here, [open an issue](https://github.com/wreckage0907/frappe_faker/issues) and include the error text and the output of `bench version`.

## Setup and access

### `/faker` is a blank page

The frontend assets are missing or out of date, usually after a manual `git pull`. Rebuild them:

```bash
bench build --app frappe_faker
```

Then hard-refresh the browser.

### "Not permitted", or the app doesn't appear on the apps screen

Frappe Faker is meant to be used by **System Managers**. Give the user that role. Granting Faker Settings permissions to another role isn't enough on its own; see [Permissions](Configuration#permissions).

### `bench faker`: "No such command"

The app isn't installed in this bench's Python environment, or the bench hasn't loaded its commands yet. Run `bench --site mysite list-apps` to check that `frappe_faker` is installed, then try again from the bench root.

## Configuration errors

| Error | Fix |
|---|---|
| *Please configure AI Provider in Faker Settings* | Set **AI Provider** in Faker Settings. |
| *API Key is required for Anthropic provider* (or *Gemini provider*) | Paste your key into **API Key**. |
| *API Endpoint is required for Custom provider* | Set **API Endpoint** to the full URL, including `/chat/completions`. |
| *LLM API returned 401* / *Anthropic API returned 401* | The key is wrong, revoked, or for a different provider. |
| *… returned 404* | The model name or endpoint is wrong. Check **Model Name** against the provider's model list. For Gemini, check the API version in a custom endpoint. |
| *… returned 429* | You've hit the provider's rate limit or run out of quota. Wait, generate fewer records per run, or raise your limit with the provider. A run with many dependencies makes up to 8 calls at once, and each failed call is retried twice. |
| *Connection refused* to `localhost:11434` | Ollama isn't reachable from the **worker**. `localhost` means the machine running the worker, not your browser. In Docker, use the host's address, for example `http://host.docker.internal:11434/v1/chat/completions`. |

## Jobs that don't start or finish

### "Taking longer than expected": the job stays queued

No worker is processing the **`long`** queue.

- In development, make sure `bench start` is running.
- In production, check `bench doctor` and make sure your supervisor or systemd configuration starts a worker for `long`.
- To test without a worker, use the CLI, which runs in your terminal.

### The job finished but the page didn't update

If you pressed **Esc**, reloaded or closed the page, it stopped watching the job, but the job kept running. A run is saved to History only when the page receives its result, so **this run won't be in History**. Its records were still created, and its **Faker Batch** is in `/app/faker-batch`. Open the batch to see what was created, and roll it back with `bench --site mysite faker cleanup --batch <id>`.

### "Large batch in progress"

This is a notice, not an error. The job is running and you can close the page, but the run then won't be saved to History. Use `/app/faker-batch` to find it later.

## Generation failures

### "Failed to generate valid records after 3 attempts"

Each LLM call is tried three times. This message means all three attempts failed, either because the model didn't return a valid JSON array or because the provider returned an error. **The text after the colon tells you which.** If it shows an HTTP status such as 401, 404 or 429, see [Configuration errors](#configuration-errors). For invalid JSON, try these, in order:

1. **Lower the count.** Large responses are the most common cause, because the reply is cut off partway through.
2. **Use a stronger model.** Small local models often struggle with wide schemas.
3. **Simplify your custom instructions** if they ask for prose, explanations or formatting.

### The response is cut off for large counts

All of a DocType's records come from **one** response. Anthropic responses are capped at 8,192 output tokens, and other providers have their own limits. For DocTypes with many fields or child rows, keep each run to a few dozen records and run it several times. A shell loop with the CLI works well:

```bash
for i in 1 2 3 4 5; do
  bench --site mysite faker generate -d "Item" -n 20
done
```

Each run creates its own batch, so you roll each one back separately.

### "Duplicate entry … for key 'PRIMARY'"

The model generated a name that already exists. This is common for DocTypes named after a field, such as Customer Group or Item Group. Those records fail and the rest are inserted. Add an instruction such as `use unusual, specific names` or `prefix every name with TEST-`, or skip that DocType so existing records are reused.

### Some Link fields are empty in the generated records

This is intended. Optional Link values that don't match a real record are **cleared** before insert, so a bad value costs one field rather than the whole record. This happens most often when the linked DocType had **no records before the run started**, because the model then has no real names to choose from. See [Limitations](How-It-Works#limitations).

**Fix:** generate the linked DocType in its own run first, then generate the target. The second run can then link to the records from the first.

### Records fail with validation errors (standard insert only)

When **Fast insert** is off, the DocType's own `validate` and other hooks run. They may reject values the model chose, or need records the model couldn't know about. Either:

- add custom instructions describing the rule (`end date must be after start date`, `status must be Open`), or
- turn **Fast insert** back on if you don't need the hooks to run.

### "Mandatory" errors (standard insert only)

A required field was left empty. This usually happens with a required Link field whose DocType has no records and is on the [system blocklist](How-It-Works#system-doctypes-that-are-never-generated), such as **Company**, **Currency** or **Fiscal Year**. Create at least one record of that DocType by hand, or complete the ERPNext setup wizard, then try again.

### The dependency tree is missing a link I just added

The dependency index is rebuilt on every `bench migrate`. After changing Link fields with a Custom Field or a DocType edit, run:

```bash
bench --site mysite migrate
```

### "Tree truncated at depth 5"

Dependencies more than five levels deep aren't followed. The DocTypes below that level must already have records. Create them, or run Frappe Faker on them separately first.

## Rollback

### Rollback shows "Partially Rolled Back"

Some records couldn't be deleted. The errors list says which records failed and why, usually a database constraint or an `on_trash` hook that refused. Running rollback again returns early. Fix the cause, then delete the remaining records by hand: open the batch in `/app/faker-batch` and look for rows with **Rolled Back** unticked. See [Batches and Rollback](Batches-and-Rollback#retrying-a-partial-rollback).

### I cleared History and lost the rollback button

Clearing History doesn't delete batches. Find the batch in `/app/faker-batch` and run `bench --site mysite faker cleanup --batch <id>`. See [Finding a batch ID](Batches-and-Rollback#finding-a-batch-id).
