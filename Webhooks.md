# Webhooks

The current webhook API is documented in:

- [webhook.md](https://github.com/CarlosGude/integrationEngine/blob/main/docs/webhook.md)
- [Webhook compatibility notes](https://github.com/CarlosGude/integrationEngine/blob/main/docs/webhook-compatibility-notes.md)
- [ADR 0016](https://github.com/CarlosGude/integrationEngine/blob/main/docs/adr/0016-generic-webhooks-and-application-idempotency.md)

## Current v8 boundary

IntegrationEngine verifies the raw request, decodes JSON, resolves type/id fields and maps a declared event to a typed `MappedRemoteEvent`.

Webhook definitions live in the integration YAML. The bundle provides generic signature schemes and mapping contracts; provider-specific business handling belongs to the consuming application.

Durable idempotency, replay and exactly-once behavior are **not** owned by the bundle.

Symfony's standard webhook controller path uses Messenger. Applications using their own controller/transport may choose a different delivery mechanism.

Use the canonical webhook guide for configuration and implementation examples.
