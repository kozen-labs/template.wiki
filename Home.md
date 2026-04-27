# 🏠 Kozen Template Manager Module

Kozen Template Module turns templates into the control plane for task orchestrators such as Pulumi, Terraform-style engines, or bespoke Node runners. A template becomes a descriptive language for end-to-end pipelines, letting you swap delivery strategies, stacks, and component behaviors by updating a single artifact.

## ✨ What You Get

- Dynamic pipeline orchestration driven entirely by declarative templates
- Multi-backend storage with a shared API (local files, MongoDB) via `TemplateManager`
- CLI and MCP controllers for human and AI-assisted template discovery, CRUD, and intelligence
- Seamless integration with the broader Kozen ecosystem, including the `@kozen/secret` module

## 🚀 Quick Start Snapshot

1. Install `@kozen/template` alongside `@kozen/engine`.
2. Configure storage (filesystem or MongoDB) through IoC or environment overrides.
3. Use the CLI to `set`, `list`, or `get` templates, or let MCP tools surface candidates automatically.
4. Point your pipeline orchestrator at the selected template to execute the defined flow.

## 🧠 Where Templates Fit

- Define orchestrators (`Node`, `Pulumi`, etc.), required inputs, and component-specific logic in one file.
- Capture compliance and security policies through variable types (environment, secret, protected).
- Empower teams and AI agents to pivot delivery strategies with template swaps instead of code rewrites.

## 🧩 Content Map
- [🧠 Core Concepts](https://github.com/kozen-labs/template/wiki/Core-Concepts)
- [🚀 Get Started](https://github.com/kozen-labs/template/wiki/Get-Started)
- [🛠️ Template Operations](https://github.com/kozen-labs/template/wiki/Template-Operations)
- [🤖 MCP Integration](https://github.com/kozen-labs/template/wiki/MCP-Integration)

## 📚 Documentation
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/engine/wiki/POLICY)
- [How to Contribute to Kozen Ecosystem](https://github.com/kozen-labs/engine/wiki/Contribute)
- [Official Wiki Documentation](https://github.com/kozen-labs/engine/wiki)
- [Report Issues](https://github.com/kozen-labs/template/issues)

---

← Previous: [MCP-Integration](https://github.com/kozen-labs/template/wiki/MCP-Integration) | Next: [Core-Concepts](https://github.com/kozen-labs/template/wiki/Core-Concepts) →
