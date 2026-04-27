# 🧠 Core Concepts

Kozen Template Module treats templates as the source of truth for orchestrating complex pipelines. This page explains the moving pieces so you can reason about the runtime behavior, storage model, and extensibility points.

## 🏗️ Architecture Overview

- `TemplateModule` extends `KzModule`, publishing metadata from `package.json` and automatically declaring a dependency on `@kozen/secret`.
- During registration the module merges IoC presets for CLI or MCP controllers with the shared service graph defined in `configs/ioc.json`. The helper method `fix` from `KzModule` finalizes dependency metadata before the container spins up.
- The IoC profile always injects a singleton `TemplateManager` plus concrete backends (`TemplateManagerFile`, `TemplateManagerMDB`). Controller factories request the same manager, so every entry point (CLI, MCP, SDK) shares one abstraction surface.

```45:64:src/index.ts
        switch (config?.type) {
            case 'mcp':
                dep = { ...ioc, ...mcp };
                break;
            case 'cli':
                dep = { ...ioc, ...cli };
                break;
            default:
                dep = ioc;
                break;
        }
```

## 🧬 Template Schema Essentials

- Templates are JSON documents containing metadata (`name`, `version`, `engine`, `release`) and a `stack` definition.
- The `stack` specifies the orchestrator (`Node`, `Pulumi`, custom), environment-wide `input` values, optional `setup` instructions, and the ordered `components`.
- Each component declares local `input`, `setup`, and `output` sections. Values may be static (`value`), environment-driven (`environment`), secret-backed (`secret`), protected for sensitive configuration, or `reference` bindings that chain outputs from previous steps.

```21:64:src/models/Template.ts
export interface ITemplate {
    name: string;
    description?: string;
    version?: string;
    engine?: string;
    release?: string;
    deploymentMode?: IDeploymentMode;
    stack?: any;
}
```

## 🔄 Execution Lifecycle

1. **Discovery** – Templates are fetched through `TemplateManager.load`, which resolves the correct backend based on configuration or overrides.
2. **Preparation** – Pipeline engines hydrate variables, interpolating references and secrets before components run.
3. **Orchestration** – Components execute sequentially or in parallel, depending on the `stack` layout and composition strategies defined by the template.
4. **Analytics** – Outputs are persisted, enabling downstream monitoring, auditing, or AI-driven recommendations.

```73:92:src/services/TemplateManager.ts
        const controller = await this.getDelegate<ITemplateManager>(options.type || 'file');
        this.logger?.info({
            flow: options.flow,
            category: VCategory.core.template,
            src: 'Service:TemplateManager:load',
            message: 'Loading template',
            data: { controllerName, templateName }
        });
        const data = await controller.load<T>(templateName, options);
```

## 🗄️ Storage Backends

- **Filesystem (`TemplateManagerFile`)** – Reads and writes JSON under `cfg/templates`. It guarantees atomic saves by writing to `*.tmp` files before renaming, enriches documents with `name`, `version`, and `lastModified`, and exposes `list` for discovery.
- **MongoDB (`TemplateManagerMDB`)** – Uses `MongoClient` plus `@kozen/secret` to resolve connection URIs. CRUD operations run as upserts with audit-friendly metadata (`createdAt`, `lastModified`, `version`). Collections are sortable by `name` for deterministic list output.
- Both backends inherit from `TemplateManager`, so swapping providers is a configuration change rather than a code change.

```71:118:src/services/TemplateManagerFile.ts
            const tempPath = `${templatePath}.tmp`;
            await fs.promises.writeFile(tempPath, jsonContent, 'utf-8');
            await fs.promises.rename(tempPath, templatePath);
```

```125:205:src/services/TemplateManagerMDB.ts
            const result = await templateCollection.updateOne(
                { name: templateName },
                {
                    $set: {
                        ...content,
                        name: templateName,
                        lastModified: new Date(),
                        version: (content as any)?.version || '1.0.0'
                    },
                    $setOnInsert: {
                        createdAt: new Date()
                    }
                },
                { upsert: true }
            );
```

## 🧩 Components & Variables

- Variable resolution order favours explicit configuration first: static `value`, then environment, secret, protected, and finally reference bindings. This keeps pipelines deterministic while supporting secure overrides.
- Components can emit outputs that downstream steps reference via `${variable}` interpolation, enabling complex fan-in/fan-out patterns without custom code.
- Protected variables act as guardrails for sensitive infrastructure knobs (for example, AWS credentials), while secrets are fetched lazily through the shared secret manager.

---

← Previous: [Home](https://github.com/kozen-labs/template/wiki/Home) | Next: [Get-Started](https://github.com/kozen-labs/template/wiki/Get-Started) →

