## Before you start

You need:

1. A **Frappe Bench** with a site on Frappe **v16**. The app declares compatibility with `>=16.0.0-dev,<17.0.0-dev` and does not install on v15 or v17.
2. **Python 3.14**. This is not an extra requirement: Frappe v16 itself requires Python `>=3.14,<3.15`, so any working v16 bench already has it.
3. Access to an LLM: an API key for **OpenAI**, **Anthropic** or **Gemini**, a running **Ollama** server, or any **OpenAI-compatible** endpoint.
4. The **System Manager** role on the site, or another role you have given write access to Faker Settings. See [Permissions](Configuration#permissions).

## Install on a self-hosted bench

**1. Fetch the app into your bench**

```bash
bench get-app https://github.com/wreckage0907/frappe_faker --branch develop
```

This command also builds the `/faker` frontend.

**2. Install it on a site**

```bash
bench --site mysite install-app frappe_faker
```

Then run a migrate to build the dependency index, which speeds up dependency resolution:

```bash
bench --site mysite migrate
```

You should see a line like this:

```
Building frappe_faker dependency index... 651 doctypes indexed
```

The count depends on which apps are installed on the site. The app also works before this index exists; it reads DocType metadata directly instead, which is slower for large trees. The index is rebuilt on every later `bench migrate`.

**3. Make sure a worker is running**

Generation started from the browser runs as a background job on the **`long`** queue. In development, `bench start` runs the workers for you. In production, check that your supervisor or systemd configuration includes a worker for the `long` queue.

The CLI runs generation in your terminal and doesn't need a worker.

**4. Open the app**

Go to `http://mysite/faker`. **Frappe Faker** also appears on the Frappe apps screen.

Next, choose an AI provider in [[Configuration]].

## Install on Frappe Cloud

When the app is available on the Frappe Cloud Marketplace, add it to your bench group from the dashboard and install it on a site. Frappe Cloud runs the build and the migrate for you. If you plan to use Ollama, it must be reachable from Frappe Cloud's servers; `localhost` will not work there. See [[Configuration]].

## Update

```bash
cd ~/frappe-bench
bench update --apps frappe_faker
```

If you pull updates manually instead, rebuild the frontend and migrate:

```bash
cd apps/frappe_faker && git pull && cd ../..
bench build --app frappe_faker
bench --site mysite migrate
```

If `/faker` shows a blank page after an update, the frontend wasn't rebuilt. Run `bench build --app frappe_faker`.

## Uninstall

```bash
bench --site mysite uninstall-app frappe_faker
bench remove-app frappe_faker
```

Uninstalling removes Faker Settings, Faker Batch and Faker Run. **Records the app generated are not deleted**, because they are ordinary records in your own DocTypes. If you want them gone, roll back the batches first. See [[Batches and Rollback|Batches-and-Rollback]].

## Verify the installation

```bash
bench --site mysite faker plan --doctype "ToDo"
```

If this prints a dependency plan, the app is installed and the CLI is registered. Generating records also requires an AI provider, which you set up in [[Configuration]].
