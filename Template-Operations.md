# 🛠️ Template Operations

This page dives into the operational surface exposed by Kozen Template Module: CLI ergonomics, service behaviors, and configuration overrides that keep template workflows repeatable.

## 🧭 Controller Entry Points

- **CLI (`TemplateCLIController`)** – Provides human-friendly commands (`set`, `get`, `delete`, `list`, `metadata`, `help`). It relies on Kozen’s `CLIController` base class for argument parsing and logging enrichment.
- **MCP (`TemplateMCPController`)** – Registers MCP tools so LLM agents can list or retrieve templates without shell access. Both controllers resolve the same singleton `template:manager` service.

```195:223:src/controllers/TemplateCLIController.ts
    public async list(options?: { format?: string }): Promise<string[] | null> {
        try {
            const { format = 'table' } = options || {};
            const templateManager = await this.assistant?.resolve<ITemplateManager>('template:manager');
            const templates = await templateManager.list();
            return templates;
        } catch (error) {
            this.logger?.error({
                flow: this.getId(options as IConfig),
                src: 'Controller:Template:list',
                message: `❌ Failed to list templates: ${(error as Error).message}`
            });
            return null;
        }
    }
```

## 📋 CRUD Actions

| Action | Description | Required options | Backend effect |
| --- | --- | --- | --- |
| `template:set` | Serialize and persist a template | `--name` plus `--content` or `--file` | Upsert via file write or MongoDB `$set` / `$setOnInsert` |
| `template:get` | Retrieve a template artifact | `--name` | Returns JSON object for downstream automation |
| `template:delete` | Remove a template | `--name` | Deletes file or MongoDB document |
| `template:list` | Enumerate templates | _optional_ `--format` | Returns names sorted alphabetically |
| `template:metadata` | Inspect manager configuration | none | Shows active backend configuration |

All actions log structured events with a `flow` identifier for traceability.

```126:183:src/controllers/TemplateCLIController.ts
    public async delete(options: { name: string }): Promise<boolean> {
        try {
            const templateManager = await this.assistant?.resolve<ITemplateManager>('template:manager');
            const result = await templateManager.delete(name);
            return result;
        } catch (error) {
            this.logger?.error({
                flow: this.getId(options as unknown as IConfig),
                src: 'Controller:Template:delete',
                message: `❌ Failed to delete template '${options.name}': ${(error as Error).message}`
            });
            return false;
        }
    }
```

## ⚙️ Configuration Overrides

- `TemplateManager` merges runtime overrides with IoC defaults, so passing `--storage=mdb` or `--storage=file` pivots the backend on demand.
- Environment variables (e.g., `KOZEN_TM_NAME`, `KOZEN_TM_CONTENT`, `KOZEN_TM_FILE`, `KOZEN_TM_FORMAT`, `KOZEN_TM_STORAGE`) are processed in `TemplateCLIController.fill`, enabling non-interactive automation.
- Backends honour extra fields: filesystem paths (`file.path`) or MongoDB coordinates (`mdb.database`, `mdb.collection`, `mdb.uri`). Mongo URIs are fetched via `@kozen/secret`, keeping secrets out of static config.

```285:293:src/controllers/TemplateCLIController.ts
        process.env.KOZEN_TM_NAME && (parsed.name = parsed.name || process.env.KOZEN_TM_NAME);
        process.env.KOZEN_TM_CONTENT && (parsed.content = parsed.content || process.env.KOZEN_TM_CONTENT);
        process.env.KOZEN_TM_FILE && (parsed.file = parsed.file || process.env.KOZEN_TM_FILE);
        process.env.KOZEN_TM_FORMAT && (parsed.format = parsed.format || process.env.KOZEN_TM_FORMAT || 'json');
        process.env.KOZEN_TM_STORAGE && (parsed.storage = parsed.storage || process.env.KOZEN_TM_STORAGE);
```

## 🧩 Template Discovery

- `TemplateManager.list` returns template identifiers without coupling to the underlying storage. File-based lists filter `.json` files, while MongoDB queries project only the `name` field.
- CLI and MCP controllers surface the same discovery endpoint; choose the interface that matches your workflow (terminal, automation, or LLM agent).
- Use `template:metadata` to confirm which backend is active and what directories or collections are being scanned.

```281:330:src/services/TemplateManagerMDB.ts
            const templates = await templateCollection
                .find({}, { projection: { name: 1, _id: 0 } })
                .sort({ name: 1 })
                .toArray();
            const templateNames = templates
                .map(template => template.name)
                .filter(name => name);
```

## 🛡️ Reliability & Logging

- Every manager operation logs success and failure states, including payload sizes for `save` and row counts for `list`. This makes it easy to plug into observability stacks.
- Filesystem saves are atomic (`write -> rename`), preventing partial templates when processes exit unexpectedly.
- MongoDB saves use upserts plus `createdAt`/`lastModified` metadata for auditable history. Remember to close long-lived connections in custom scripts by calling `TemplateManagerMDB.closeConnection()` when appropriate.

---

← Previous: [Get-Started](https://github.com/kozen-labs/template/wiki/Get-Started) | Next: [MCP-Integration](https://github.com/kozen-labs/template/wiki/MCP-Integration) →

