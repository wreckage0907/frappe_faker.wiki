Frappe Faker runs entirely inside your own Frappe site. The authors don't run a server for it, and the app sends **nothing** to them: no telemetry, analytics or crash reports.

The only data that leaves your site is the **prompt sent to the LLM provider you choose** in Faker Settings. This page explains exactly what that prompt contains. The full legal text is in the [Privacy Policy](https://wreckage0907.github.io/frappe_faker/privacy.html).

## When anything is sent

Nothing is sent until someone with access to Faker Settings starts a generation, from `/faker`, the API or `bench faker`. Previewing a dependency tree (`faker plan` or **Preview dependencies**) doesn't call the LLM.

Each run sends **one prompt for each DocType it generates**: the target, plus every dependency that has to be filled. If the provider returns an error or a response that can't be parsed, the prompt is sent again, up to two more times. Each retried prompt includes the error text, which can contain up to 500 characters of the provider's own error response.

## What a prompt contains

| Data | Details |
|---|---|
| **DocType schema** | The DocType name, its naming rule and whether it's submittable. For each field, including child-table fields: fieldname, field type, required and unique flags, link target, Select options, data format, default value and maximum length. |
| **Existing record names** | For each DocType the target links to, the **names** of up to 15 of its most recently created records, so the generated data can point to real records. |
| **Your instructions** | The record count, and any custom instructions exactly as typed. |
| **Credentials** | The API key from Faker Settings, sent only to the endpoint you configured, to authenticate the request. |

**Nothing else is read from your database and sent.** In particular, no other field values from existing records, no files and no passwords.

> **Record names can be personal data.** User records are named by email address, and Customer, Supplier and Contact records are often named after real people or companies. On a site with real data, check the target's Link fields with **Preview dependencies** before generating. Or use a local model.

## Where it goes

| Provider | Destination |
|---|---|
| OpenAI | `api.openai.com`, unless you set a different endpoint |
| Anthropic | `api.anthropic.com`, unless you set a different endpoint |
| Google Gemini | `generativelanguage.googleapis.com`, unless you set a different endpoint |
| **Ollama** | `localhost:11434` by default, so **the prompt never leaves the machine** |
| Custom | The endpoint you enter |

Once a prompt reaches a hosted provider, that provider's privacy policy and data-retention terms apply, under your account with them.

## What is stored on your site

| Where | What |
|---|---|
| **Faker Settings** | Provider, model, endpoint and default count. The API key is stored in Frappe's encrypted password store. |
| Your DocTypes | The generated records, like any other records |
| **Faker Batch** | Target DocType, who started the run, timestamps and the name of every record created |
| **Faker Run** | Your UI history: counts and the full result of each run |

All of this stays in your site's database, and you can delete it like any other Frappe data.

## Recommendations

- **Use generated data on development and staging sites.** Generated records are ordinary records, and fast insert skips the validation your production data normally goes through.
- **To keep everything on your own machines, use Ollama** or another self-hosted model through the Custom provider.
- **Roll back when you're done**, so test data doesn't get mixed into real reports. See [[Batches and Rollback|Batches-and-Rollback]].
