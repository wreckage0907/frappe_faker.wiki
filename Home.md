![Frappe Faker: realistic, correctly-linked test data for any Frappe/ERPNext DocType](images/banner.png)

**Frappe Faker** generates realistic test records for any Frappe or ERPNext DocType using an LLM. You choose a DocType. The app reads its schema, works out every DocType it links to, and creates records that pass validation. It inserts them in the order the links require.

> A Sales Order needs a Customer, and a Customer needs a Customer Group. Generic faker libraries fill in the fields but ignore these links, so their rows fail on insert. Frappe Faker creates the linked records first.

Every run is recorded as a **batch**, so you can delete everything a run created with one click or one command.

## Start here

| If you want to… | Read |
|---|---|
| Install the app on a bench | [[Installation]] |
| Connect OpenAI, Anthropic, Gemini, Ollama or your own endpoint | [[Configuration]] |
| Generate records from the browser | [[Using the App|Using-the-App]] |
| Generate records from the terminal or a script | [[CLI Reference|CLI-Reference]] |
| Undo a run | [[Batches and Rollback|Batches-and-Rollback]] |
| Call it from your own code | [[API Reference|API-Reference]] |
| Let a Claude Code agent seed test data for you | [[Claude Code Skill|Claude-Code-Skill]] |
| Understand dependency resolution and insertion | [[How It Works|How-It-Works]] |
| Know exactly what is sent to the LLM | [[Privacy and Data|Privacy-and-Data]] |
| Fix something that isn't working | [[Troubleshooting]] |

## Features

- **Dependencies are created first.** Link fields are turned into a graph and sorted so that a record is never inserted before the records it points to. Linked DocTypes that already have records are reused instead of generated. A fixed list of 34 system DocTypes (User, Company, Currency, Fiscal Year and others) is never generated as a dependency.
- **The prompt is built from the schema.** Each prompt includes field types, Select options, required and unique flags, maximum lengths, child tables and the naming rule. It also includes up to 15 real record names for each linked DocType, so the model uses values that already exist.
- **Use any supported model.** OpenAI, Anthropic and Gemini are called through their own APIs. Ollama and any OpenAI-compatible endpoint use the chat-completions format. Each provider has a default model and endpoint, so an API key is usually the only setting you need.
- **Every run can be undone.** Each inserted record is logged to a Faker Batch as soon as it is committed, so you can roll back even a run that crashed halfway.
- **Two ways to insert.** Fast insert (the default) writes rows directly and skips controller hooks. The standard path runs `doc.insert()`, so validation and side effects happen as usual.
- **Built for large dependency trees.** The site's whole link graph is cached in Redis on every `bench migrate`. LLM requests for independent DocTypes run in parallel, up to eight at a time.

![The Generate panel with the Sales Order dependency tree expanded](images/generate.png)

## Requirements

- Frappe **v16** (the app declares `>=16.0.0-dev,<17.0.0-dev`)
- Python **3.14**, which Frappe v16 itself requires
- An API key for OpenAI, Anthropic or Gemini, or a running Ollama server
- The **System Manager** role (see [Permissions](Configuration#permissions))

## Roadmap

**Faker Profiles** are planned: saved, shareable presets that run several DocTypes, counts and instructions together. They are not part of v1.0. Until then, put repeated setups in a shell script that calls `bench faker generate`. See the [[CLI Reference|CLI-Reference]].

## Links

- Source code: [wreckage0907/frappe_faker](https://github.com/wreckage0907/frappe_faker)
- Report a bug or ask a question: [GitHub Issues](https://github.com/wreckage0907/frappe_faker/issues)
- Website: [wreckage0907.github.io/frappe_faker](https://wreckage0907.github.io/frappe_faker/)
- [Changelog](https://github.com/wreckage0907/frappe_faker/blob/develop/CHANGELOG.md) · [License (MIT)](https://github.com/wreckage0907/frappe_faker/blob/develop/license.txt)
