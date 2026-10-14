# IntegrationEngine Wiki

IntegrationEngine is a Symfony bundle for predictable external API integrations.

The **canonical documentation lives in the repository** and is validated together with the code. This Wiki is a navigation layer and short introduction; when there is any difference, the repository documentation wins.

## Start here

- [Documentation index](https://github.com/CarlosGude/integrationEngine/blob/main/docs/documentation.md)
- [Getting started](https://github.com/CarlosGude/integrationEngine/blob/main/docs/getting-started/README.md)
- [Architecture](https://github.com/CarlosGude/integrationEngine/blob/main/docs/architecture.md)
- [Current roadmap](https://github.com/CarlosGude/integrationEngine/blob/main/docs/roadmap.md)
- [Changelog](https://github.com/CarlosGude/integrationEngine/blob/main/CHANGELOG.md)
- [Demo application](https://github.com/CarlosGude/integrationEngine-demo)

## Current release

Latest tagged release: [v9.3.0](https://github.com/CarlosGude/integrationEngine/releases/tag/v9.3.0). See [README.md](https://github.com/CarlosGude/integrationEngine/blob/main/README.md) for the release marker kept in sync with each tag.

Requirements: PHP 8.2+ and Symfony 6.4 / 7.x / 8.x.

## What IntegrationEngine standardizes

An integration is built from stateless actions, runtime body/context values, mappers, typed response DTOs and a small application-facing facade. The engine handles configuration lookup, authentication, token caching, runtime connections, middleware, HTTP transport, batching, response mapping, lifecycle events and optional webhook parsing.

For current behavior and examples, use the [repository documentation index](https://github.com/CarlosGude/integrationEngine/blob/main/docs/documentation.md).
