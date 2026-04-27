# 🚀 Get Started

Follow these steps to install, configure, and run the Kozen Template Module locally or in your delivery environment.

## 🚀 Get Started: Step by Step

### 📥 1. Install

Install Kozen Template in your project.

```shell
npm install @kozen/template
```

Check Kozen CLI documentation.

```shell
npx kozen --action=help
```

Check Template Tool documentation within Kozen.

```shell
npx kozen --action=template:help --moduleLoad=@kozen/template
```

You can avoid explicitly specifying the module to load in Kozen by exporting this information as an environment variable or by defining a local environment variables file, such as a `.env` file.

```shell
export KOZEN_MODULE_LOAD=@kozen/template

npx kozen --action=template:help
```

For more details, refer to the [CLI Management section](https://github.com/kozen-labs/engine/wiki/App-CLI) of the Kozen framework documentation.


### 🧾 2. Configure storage backends

Create a configuration file that points to filesystem templates plus an optional MongoDB backend. Secrets such as `MDB_URI` are resolved automatically through `@kozen/secret`.

FILE: `./cfg/template.config.json`

```json
{
  "type": "file",
  "file": {
    "path": "./cfg/templates"
  },
  "mdb": {
    "enabled": true,
    "database": "kozen",
    "collection": "templates",
    "uri": "MDB_URI"
  }
}
```

Export defaults to simplify CLI usage.

```shell
export KOZEN_TM_STORAGE=file
export KOZEN_TM_NAME=demo
export KOZEN_TM_FILE=./cfg/templates/demo.json
```

### 🧱 3. Create your first template

Create a template that wires two demo components and leverages protected and reference variables.

FILE: `./cfg/templates/demo.json`

```json
{
  "name": "demo",
  "description": "Hello world pipeline for Kozen Template Module",
  "version": "1.0.0",
  "engine": "1.0.0",
  "stack": {
    "orchestrator": "Node",
    "input": [
      { "type": "environment", "name": "projectName", "value": "PROJECT_NAME", "default": "demo" }
    ],
    "components": [
      {
        "name": "HelloWorld",
        "input": [
          { "type": "value", "name": "message", "value": "Welcome to Kozen Template! 🚀" }
        ],
        "output": [
          { "type": "reference", "name": "greeting", "value": "HelloWorld.message" }
        ]
      },
      {
        "name": "LogMessage",
        "input": [
          { "type": "reference", "name": "message", "value": "greeting" }
        ]
      }
    ]
  }
}
```

### 🧑‍💻 4. Manage templates via CLI

Save, list, and retrieve templates without touching storage-specific code.

```shell
# Save (upsert) a template
npx kozen --action=template:set --name=demo --file=./cfg/templates/demo.json

# List templates from the active backend
npx kozen --action=template:list --format=table

# Fetch a specific template
npx kozen --action=template:get --name=demo --format=json

# Inspect backend metadata
npx kozen --action=template:metadata
```

### 🤖 5. Let AI discover templates

If you expose Kozen through Model Context Protocol (MCP), the module registers two tools automatically:

- `kozen_template_list` – returns available template names.
- `kozen_template_select` – returns a JSON representation of the selected template.

This enables LLM-powered agents to recommend or apply templates in response to natural language problem descriptions.

---

← Previous: [Core-Concepts](https://github.com/kozen-labs/template/wiki/Core-Concepts) | Next: [Template-Operations](https://github.com/kozen-labs/template/wiki/Template-Operations) →

