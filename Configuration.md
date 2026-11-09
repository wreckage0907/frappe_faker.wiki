All configuration is stored in **Faker Settings**, a single DocType. To open it:

- in the app, go to **Settings › Open Faker Settings**, or
- in Desk, go to `/app/faker-settings`.

## Faker Settings fields

| Field | Required | Description |
|---|---|---|
| **AI Provider** | Yes | `OpenAI`, `Anthropic`, `Gemini`, `Ollama` or `Custom`. Generation fails with *Please configure AI Provider in Faker Settings* until this is set. |
| **API Key** | For OpenAI, Anthropic and Gemini | Stored in Frappe's encrypted password store, and sent only to the endpoint you configure. Optional for Ollama and Custom: if set, it is sent as a `Bearer` token. |
| **API Endpoint** | For Custom only | Leave this blank to use the provider's default endpoint (see the table below). |
| **Model Name** | No | Leave this blank to use the provider's default model. |
| **Default Count** | Yes (pre-filled with `10`) | The number of records used when you don't specify one. It pre-fills the Generate form and is the default for `bench faker generate`. The default is `10`. |

## Providers

| Provider | Default model | Default endpoint | API format |
|---|---|---|---|
| **OpenAI** | `gpt-4o-mini` | `https://api.openai.com/v1/chat/completions` | Chat Completions |
| **Anthropic** | `claude-sonnet-4-20250514` | `https://api.anthropic.com/v1/messages` | Messages API |
| **Gemini** | `gemini-2.5-flash` | `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent` | `generateContent`, JSON response mode |
| **Ollama** | none, so set **Model Name** | `http://localhost:11434/v1/chat/completions` | OpenAI-compatible |
| **Custom** | `gpt-4o-mini` if left blank | none, so set **API Endpoint** | OpenAI-compatible |

### OpenAI

Set **AI Provider** to `OpenAI` and paste your key. That is all you need. To use a different model, set **Model Name** (for example `gpt-4o`). To go through a proxy or Azure-style gateway that accepts the same request format, set **API Endpoint** to its full chat-completions URL.

### Anthropic

Set **AI Provider** to `Anthropic` and paste your key. Responses are capped at 8,192 output tokens per request. If you ask for many records with many fields, a response can be cut off; see [[Troubleshooting]]. To use a newer model, put its ID in **Model Name**.

### Gemini

Set **AI Provider** to `Gemini` and paste your key. The model is inserted into the default URL. If you set **API Endpoint**, it is used as is, and you can include the `{model}` placeholder to keep it tied to **Model Name**:

```
https://generativelanguage.googleapis.com/v1/models/{model}:generateContent
```

### Ollama

Set **AI Provider** to `Ollama` and set **Model Name** to a model you have pulled, such as `llama3.1` or `qwen2.5`. Prompts go only to the Ollama server, so nothing leaves your infrastructure.

`localhost` means the machine running the Frappe **background worker** (or the CLI), not your laptop. If Ollama runs somewhere else, for example in another Docker container, set **API Endpoint** to `http://<host>:11434/v1/chat/completions`.

> Without a model name, the request is sent with `gpt-4o-mini`, which Ollama will reject. Always set a model for Ollama.

Small local models often return JSON that doesn't match the schema. Faker retries twice with the parse error added to the prompt, but a model of 7B parameters or more usually gives much better results.

### Custom (OpenAI-compatible)

Use this for vLLM, LM Studio, LiteLLM, OpenRouter, Together, Groq or any other server that accepts OpenAI's `POST /chat/completions` format. Set **API Endpoint** to the full URL, including `/chat/completions`, and set **Model Name**. If you set **API Key**, it is sent as `Authorization: Bearer <key>`.

## Request settings

These values are fixed in code and can't be changed in settings:

| Setting | Value |
|---|---|
| Temperature | `0.7` (OpenAI-compatible and Gemini) |
| Request timeout | 300 seconds per LLM call |
| Retries on invalid JSON | 2, so 3 attempts in total |
| Parallel LLM calls | Up to 8 per run |

## Permissions

**Use Frappe Faker as a System Manager** (or as Administrator). Everything works out of the box for that role.

The app checks these permissions:

| What | Permission checked |
|---|---|
| See the app on the apps screen and open `/faker` | **read** on Faker Settings (Administrator always passes) |
| Call any API method | **write** on Faker Settings |
| Save a run to History | **create** on Faker Run |
| Roll back a batch | **write** on Faker Batch, plus **delete** on every DocType the batch created records in |
| Search DocTypes in the picker | **read** on DocType |

Only System Manager has the Faker Settings, Faker Batch and Faker Run permissions by default, and reading DocType is normally limited to System Manager too. Giving another role access to Faker Settings alone isn't enough. That role can start a generation, but History won't be saved and rollback will fail with a permission error. If you really need another role, grant it every permission in the table above in **Role Permissions Manager**.

Generated records are inserted with permission checks turned off. Anyone who can generate can create records in any DocType, which is why access is limited to System Managers by default.

Next: [[Using the App|Using-the-App]].
