# Architecture

The canonical architecture description is maintained in:

- [architecture.md](https://github.com/CarlosGude/integrationEngine/blob/main/docs/architecture.md)
- [Architecture client reference](https://github.com/CarlosGude/integrationEngine/blob/main/docs/advanced/architecture/clients.md)
- [ADR index](https://github.com/CarlosGude/integrationEngine/blob/main/docs/adr/README.md)

## Mental model

```text
application facade
    ↓
IntegrationRegistry
    ↓
IntegrationEngine
    ├─ configuration
    ├─ optional runtime connection resolution
    ├─ authentication + token cache
    ├─ client/request middleware
    ├─ built-in or custom client
    └─ mapper → typed response
```

Core defines contracts and orchestration, Infrastructure implements adapters, Bundle wires Symfony, and compatibility code remains outside Core. Dependency direction is enforced by Deptrac.

Use the repository documents above for current contracts and design rationale.
