The repository includes a [Claude Code](https://claude.com/claude-code) skill, **`faker-data`**, at [`.claude/skills/faker-data/SKILL.md`](https://github.com/wreckage0907/frappe_faker/blob/develop/.claude/skills/faker-data/SKILL.md). With it, a coding agent working in your bench can create the test data it needs and clean up afterwards, without you writing fixtures.

## When the agent uses it

The skill activates when a test, demo or local reproduction needs data that the site doesn't have. For example:

- *"I need some Sales Orders to test this report"*
- *"Seed data so I can test this API"*
- *"Create test Employees in Chennai"*
- *"Populate the database to test this endpoint"*

## What the agent does

The agent follows the skill's four steps, each a `bench faker` command from the [[CLI Reference|CLI-Reference]]:

1. **Plan:** `bench --site <site> faker plan --doctype "<DocType>"` shows what the run would create and which existing data it would reuse.
2. **Generate:** `bench --site <site> faker generate --doctype ... --count ... --instructions "..."` creates the records, with instructions that fit the task, and the agent notes the **batch ID**.
3. **Use:** the agent runs the tests, API calls or reproduction steps against the new records.
4. **Clean up:** `bench --site <site> faker cleanup --batch <id>` removes everything the run created.

The CLI runs synchronously, so the agent doesn't need a background worker.

## Setup

**Inside the app directory**, Claude Code finds the skill automatically, so there's nothing to do.

**From the bench root**, which is where most Frappe work happens, link the skill into the bench's own `.claude` folder:

```bash
cd ~/frappe-bench
mkdir -p .claude/skills
ln -s ../../apps/frappe_faker/.claude/skills/faker-data .claude/skills/faker-data
```

**For every project on your machine**, link it into your user-level skills folder instead:

```bash
mkdir -p ~/.claude/skills
ln -s ~/frappe-bench/apps/frappe_faker/.claude/skills/faker-data ~/.claude/skills/faker-data
```

### Requirements

- Frappe Faker installed on the site the agent will use
- An AI provider set up in Faker Settings (see [[Configuration]])
- Permission for the agent to run `bench` commands in your Claude Code settings

## Tips

- Name the site in your request, for example *"…on demo.localhost"*, so the agent doesn't have to guess.
- Ask for a plan before generating on a site with real data, and read the [[Privacy and Data|Privacy-and-Data]] notes about what is sent to the provider.
- If a test session ends before cleanup, the batch is still there. Ask the agent to *"roll back the last Faker batch"*, or find it in `/app/faker-batch`.
