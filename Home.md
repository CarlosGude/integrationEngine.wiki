# IntegrationEngine Wiki

Welcome to the **IntegrationEngine** documentation hub. This wiki contains comprehensive guides for understanding, using, and contributing to the bundle.

## 📚 Documentation Index

### Core Topics
- **[[01-Getting-Started|Getting Started]]** — Quick start guide, installation, and basic usage
- **[[02-Architecture|Architecture]]** — Core abstractions, data flow, and design patterns
- **[[03-Contributing|Contributing]]** — How to contribute to the project

### Guides & Features
- **[[04-Testing|Testing]]** — Test structure, strategies, and running tests
- **[[05-Lifecycle-Events|Lifecycle Events]]** — Observability hooks for integrations (ActionStarted, ActionCompleted, etc.)
- **[[06-Observability|Observability]]** — Logging, metrics, error tracking integration
- **[[07-Webhooks|Webhooks]]** — Receiving webhooks from external platforms, signature verification, idempotency

### Upgrade Guides
- **[[13-Upgrade-7.0|Upgrade to v7.0]]** — Breaking changes: client registration, middleware pipeline, request middleware, connection resolver
- **[[09-Upgrade-6.0|Upgrade to v6.0]]** — Migration guide from v5.x
- **[[10-Upgrade-5.1|Upgrade to v5.1]]** — What's new in v5.1
- **[[11-Upgrade-5.0|Upgrade to v5.0]]** — Breaking changes from v4.x
- **[[12-Upgrade-4.0|Upgrade to v4.0]]** — Early major version migration

### Vision & Roadmap
- **[[08-Roadmap|Roadmap]]** — Future plans, features in progress, and strategic direction

---

## 🚀 Quick Links

- **GitHub Repository** — [CarlosGude/integrationEngine](https://github.com/CarlosGude/integrationEngine)
- **Packagist** — [carlosgude/integration-engine](https://packagist.org/packages/carlosgude/integration-engine)
- **Issue Tracker** — [GitHub Issues](https://github.com/CarlosGude/integrationEngine/issues)
- **Latest Release** — [v7.0.1](https://github.com/CarlosGude/integrationEngine/releases/tag/v7.0.1)

---

## 💡 What is IntegrationEngine?

A Symfony bundle that enforces a predictable, standardized structure for external API integrations. Every integration endpoint is split into exactly two responsibilities:

- **Request** — What goes in (body, path params, headers)
- **Response** — What comes out (typed DTO)
- **Mapper** — Bridges raw HTTP response to typed DTO

Built on **hexagonal architecture principles** to keep integrations maintainable, testable, and composable.

---

## 🔗 External Resources

- **[Dev.to Articles](https://dev.to/carlosgude)** — In-depth technical deep-dives
- **LinkedIn** — [Carlos Gude](https://linkedin.com/in/carlosgude)
- **Demo App** — [integrationEngine-demo](https://github.com/CarlosGude/integrationEngine-demo)
