# Getting Started

This Wiki page is intentionally short. The maintained getting-started material lives in the repository and is checked by CI.

## Recommended path

1. [Actions](https://github.com/CarlosGude/integrationEngine/blob/main/docs/getting-started/actions.md)
2. [Context and path resolution](https://github.com/CarlosGude/integrationEngine/blob/main/docs/getting-started/context-and-path.md)
3. [Authorization](https://github.com/CarlosGude/integrationEngine/blob/main/docs/getting-started/authorization.md)
4. [Mappers and responses](https://github.com/CarlosGude/integrationEngine/blob/main/docs/getting-started/mappers-and-responses.md)
5. [Batch requests](https://github.com/CarlosGude/integrationEngine/blob/main/docs/getting-started/batch-requests.md)

Or browse the complete [Getting Started index](https://github.com/CarlosGude/integrationEngine/blob/main/docs/getting-started/README.md).

## Installation

```bash
composer require carlosgude/integration-engine
```

Generate an integration shell and first action with:

```bash
php bin/console make:integration MyApi GetEmployee
```

For the current configuration model, client types and runtime flow, use the [canonical documentation index](https://github.com/CarlosGude/integrationEngine/blob/main/docs/documentation.md).
