# 🤖 MCP Integration

Model Context Protocol (MCP) support lets Kozen Template Module collaborate with AI agents. Templates can be discovered and retrieved through natural language conversations, enabling autonomous tooling to recommend or apply the right pipeline blueprint for a given task.

## 🧠 Why MCP Matters

- Bridges Kozen with LLM orchestration platforms that speak MCP (for example, Anthropic Claude Desktop, connectors built on the MCP SDK, or custom assistants).
- Keeps template discovery centralized: AI agents rely on the same `TemplateManager` abstraction as the CLI, ensuring consistent results regardless of interface.
- Unlocks AI-driven recommendations—when an operator describes a deployment problem, the agent can list templates, inspect candidates, and select the best match.

## 🔌 Tool Registration Flow

`TemplateMCPController` registers MCP tools during module bootstrapping. The IoC profile for `config.type === 'mcp'` injects this controller automatically.

```6:29:src/controllers/TemplateMCPController.ts
    public async register(server: McpServer): Promise<void> {
        server.registerTool("kozen_template_select",
            {
                description: "Get template content",
                inputSchema: {
                    name: z.string().describe("Template name"),
                    format: z.string().optional().describe("Output format, e.g., json, yaml").default("json")
                },
            },
            this.select.bind(this)
        );
        server.registerTool("kozen_template_list",
            {
                description: "Get template list",
                inputSchema: {
                    format: z.string().optional().describe("Output format, e.g., json, yaml").default("json")
                }
            },
            this.list.bind(this)
        );
    }
```

## 🧾 Tool Contracts

- **`kozen_template_list`** – Returns an array of template names serialized as JSON. Ideal for quick discovery and filtering inside an agent’s reasoning loop.
- **`kozen_template_select`** – Returns a JSON-encoded payload of the template requested by `name`. Use this to inject template definitions directly into prompts or downstream automations.
- Both tools wrap errors in textual responses rather than raising exceptions, keeping the agent runtime resilient.

```32:78:src/controllers/TemplateMCPController.ts
            return {
                content: [
                    {
                        type: "text" as const,
                        text: JSON.stringify(template, null, 2)
                    }
                ]
            };
```

## 🛡️ Security & Governance

- MongoDB URIs and other secrets remain protected—`TemplateManagerMDB` resolves credentials through `@kozen/secret`, so MCP clients never see raw connection strings.
- Apply Kozen’s standard authorization layers (for example, template namespaces in MongoDB) to limit what AI agents can access.
- Audit trails are preserved because controllers log every request, complete with `flow` identifiers produced by `BaseController.getId()`.

## 🚀 Usage Patterns

- **Proactive discovery** – Agents call `kozen_template_list` to shortlist candidates before suggesting a pipeline change.
- **Inline execution** – Combine `kozen_template_select` with downstream Kozen actions to deploy or validate a template without operator intervention.
- **Feedback loops** – Store agent-selected templates back through the CLI or custom endpoints, then use MCP to cross-check success analytics.

---

← Previous: [Template-Operations](https://github.com/kozen-labs/template/wiki/Template-Operations) | Next: [Home](https://github.com/kozen-labs/template/wiki/Home) →

