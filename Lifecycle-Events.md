# Lifecycle Events

Current lifecycle events and their scalar metadata are documented in:

- [lifecycle.md](https://github.com/CarlosGude/integrationEngine/blob/main/docs/lifecycle.md)
- [Observability guide](https://github.com/CarlosGude/integrationEngine/blob/main/docs/observability.md)

## Current event set

- `RequestSent`
- `ResponseMapped`
- `RequestFailed`
- `TokenRefreshed`
- `WebhookReceived`
- `WebhookRejected`

These events deliberately carry bounded metadata rather than request, response, token or exception objects. Bundle-managed engines dispatch through Symfony's `event_dispatcher`.

For timing semantics, batch `requestKey` behavior and recommended listeners, use the canonical lifecycle guide.
