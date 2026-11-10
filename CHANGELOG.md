# Changelog

## 0.3.0 — Unreleased

- Add POST / session startup with optional application hooks, per-start session
  ids, route-derived lifecycle URLs and pre-listen configuration validation.
- Execute the installed consumer test through a separate runner and require a
  completion marker; test startup through Builder and XML with real workers.
- Start the replacement UI package with control builders and JSON cloning.
- Add request-scoped Commands, command helpers and a final values command.
- Add Lango Server middleware for synchronous and Promise handlers.
- Publish longpoll command snapshots through the server context and clear them
  even when publication fails.
- Add isolated-context, package-consumer and worker middleware tests.
