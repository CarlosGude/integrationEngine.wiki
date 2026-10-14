# Observability

The maintained observability documentation lives in:

- [observability.md](https://github.com/CarlosGude/integrationEngine/blob/main/docs/observability.md)
- [Lifecycle events](https://github.com/CarlosGude/integrationEngine/blob/main/docs/lifecycle.md)
- [Profiler/debugging](https://github.com/CarlosGude/integrationEngine/blob/main/docs/advanced/debugging.md)

## Recommended Symfony integration

For bundle-managed engines, prefer ordinary Symfony event listeners (`#[AsEventListener]`) for `ResponseMapped`, `RequestFailed` and the other lifecycle events.

`ObservabilitySetup` works with `LifecycleEventDispatcher`, but it only observes events dispatched through that same dispatcher instance. It is therefore a helper for deliberate/manual shared-dispatcher wiring, not automatic proof that observers are active in the default bundle setup.

Application logging, metrics storage and exporters remain application responsibilities.
