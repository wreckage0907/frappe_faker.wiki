The app is at **`/faker`** on your site. It has three panels, **Generate**, **History** and **Settings**, which you open from the sidebar.

If no AI provider is configured, the Generate and Settings panels show a yellow *No AI provider configured* warning. Set one up first in [[Configuration]].

## Generate records

![The Generate panel with the Sales Order dependency tree expanded](images/generate.png)

### 1. Choose a DocType

Type part of a name in **Search DocType...** and pick a DocType from the list. Only DocTypes that can hold their own records are listed. Child tables, Single DocTypes and virtual DocTypes are left out.

### 2. Review the dependency tree

Click **Preview dependencies** to see every DocType involved in the run. The button appears only while **Resolve dependencies** is on (see step 4). The target is at the top, and each level of dependencies is indented below it. Each row can carry one or more badges:

| Badge | Meaning |
|---|---|
| **Target** | The DocType you selected. |
| **Has data** | This DocType already has records, so they are reused and nothing is generated for it. These rows are ticked automatically when the tree loads, so they show **Skip** instead. |
| **Cyclic** | This DocType is part of a link cycle, for example two DocTypes that link to each other. Generation still runs; cyclic DocTypes are placed at the end of the order. |
| **Skip** | You've ticked this DocType, so it won't be generated and existing records are used instead. |

Tick any dependency you don't want generated. Dependencies that already have records are **never** generated, even if you untick them. To add more records to one of those, run Frappe Faker on that DocType directly.

Two warnings can also appear above the tree:

- **Tree truncated at depth 5.** Dependencies are followed five levels deep. Anything further down isn't shown or generated, so it must already exist.
- **Circular dependencies detected.** See **Cyclic** above.

If the target has no Link fields, you'll see *"&lt;DocType&gt; has no dependencies — it generates standalone."*

System DocTypes such as Company, Currency, User and Fiscal Year never appear here. They are never generated as dependencies, and the records already on your site are used. For the full list, see [How It Works](How-It-Works#system-doctypes-that-are-never-generated).

### 3. Set the number of records

Set **Number of records** to any value up to **500** per run. The field is pre-filled with **Default Count** from Faker Settings.

The count applies to the **target** DocType only. Each dependency that gets generated receives `min(count, 5)` records, which is enough to link to without filling the site.

### 4. Choose options

| Option | Default | What it does |
|---|---|---|
| **Resolve dependencies** | On | Generates linked DocTypes first, in the right order. Turn it off to generate only the target. Link fields then use existing records, and optional links that don't point to a real record are cleared. |
| **Fast insert** | On | Writes rows directly with `db_insert()`, skipping `validate`, `before_insert`, `on_update` and other controller hooks. It is much faster and isn't blocked by custom validation, but side effects such as ledger entries and computed defaults don't happen. Turn it off to use `doc.insert()`. See [How It Works](How-It-Works#fast-insert-vs-standard-insert). |

### 5. Add custom instructions (optional)

Click **Show advanced options** to add free-text instructions for the model. They are sent exactly as you type them and apply to every DocType in the run. For example:

- `Make all companies based in India, use INR currency`
- `Procurement contacts at mid-size manufacturers`
- `Employees are software engineers in Bangalore, joining dates in 2025`
- `Use realistic German addresses and phone numbers`

### 6. Generate

Click **Generate**, or press **⌘ Enter** (Ctrl Enter on Windows and Linux).

The run is queued on the `long` background worker, and the page checks its progress every two seconds. Two notices can appear while you wait:

- **Taking longer than expected.** The job is still queued, which usually means no worker is running for the `long` queue. See [[Troubleshooting]].
- **Large batch in progress.** The job is running. You can close the page and records keep being created on the server, but, as with **Esc**, the run then won't be saved to History.

Pressing **Esc** while a job runs stops the page from watching it. **It does not stop the job.** The worker finishes and the records are still created, but the run **won't appear in History**, because History is saved only when the page receives the result. To undo it, find its batch in `/app/faker-batch` and roll it back with `bench faker cleanup`. See [Finding a batch ID](Batches-and-Rollback#finding-a-batch-id).

## Results

![Results summary showing five Customer records created](images/results.png)

When the job finishes, you see:

- the total number of records **created** and **failed**,
- one row per DocType with its own created and failed counts,
- for failures, the record number and the error message (a shortened copy of the failed record is in the [API result](API-Reference#generation-result)),
- a **Rollback** button that deletes everything this run created, after a confirmation step. Once the run is rolled back, a **Rolled back** badge replaces the button.
- **Copy summary**, which copies the per-DocType counts as plain text,
- **Generate Again**, which takes you back to the form.

If every record fails, an **All records failed** banner appears. The error details below it usually explain why. Common causes are listed in [[Troubleshooting]].

Each record is inserted inside its own savepoint, so one bad record doesn't stop the others.

## History

![History panel listing the last twenty generation runs](images/history.png)

**History** lists **your last 20 runs**, newest first. Each run shows its target DocType, its created and failed counts and when it ran. Click a run to open its full results, including **Rollback** if the run hasn't been rolled back yet. The rollback state is read from the batch each time, so it stays correct after a page refresh or a rollback from the CLI.

History is stored per user. Other System Managers' runs don't appear in your list. **Clear history** deletes your history entries only. It does **not** delete the generated records or the batches behind them, so you can still find the batch in Desk (`/app/faker-batch`) and roll it back with the CLI or the API. See [[Batches and Rollback|Batches-and-Rollback]].

## Settings

The **Settings** panel shows the active **AI Provider**, **Model** and **Default count** as read-only values. **Open Faker Settings** takes you to the Desk form where you change them.

It also lists the keyboard shortcuts:

| Shortcut | Action |
|---|---|
| **⌘ Enter** / **Ctrl Enter** | Start generation |
| **Esc** | Stop watching an in-progress job (the job keeps running) |
