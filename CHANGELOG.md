# Changelog

## Unreleased

- Use lowerCamelCase wire type identifiers for all 51 control classes, including
  nested definitions, command payloads and clones.
- Add redirect(url) for client navigation and setUrl(url) for address-only changes.
  Preserve ordinary command ordering and reject invalid URLs before queuing.
- Verify navigation commands and lowerCamelCase definitions through the packed
  worker/HTTP consumer. History policy remains a client design decision.

## 0.3.0 — Unreleased

- Add worker-local Localization services with application preference,
  Accept-Language and default-locale selection, plus bounded translator reuse.
- Preserve request i18n contexts through ordinary/lifecycle handlers and response
  conversion; retain existing contexts for unconfigured library calls.
- Test weighted language negotiation, concurrent requests, token precedence and
  localized payloads in an installed worker consumer. Document background channel
  language separation and the localization-enabled compiler requirement.

- Replace generic control option bags with class-specific public properties and
  explicit map conversion. Convenience setters reject unknown fields.
- Separate action Buttons from value Fields; preserve button icon, border, tag
  and dismiss settings in definitions and clones.
- Add toMap() for independent data definitions; toJSON() now returns JSON text.
  Normalize nested controls in middleware and commands before server encoding.

- Reject cyclic control definitions explicitly and recover traversal state after
  serialization or clone failures.
- Validate command routing/timing metadata and merge explicit values commands
  only after all target names are valid.
- Preflight lifecycle option structures before registering Builder middleware.
- Add a nested profile/address example with direct and installed HTTP tests.

- Expand the definition catalog to 51 control classes with field inheritance,
  dedicated collection fields and map-based configuration.
- Preserve independent nested control definitions when cloning composite views.
- Document the catalog, variant convention and collection wire shapes; verify
  rich views and command payloads through an installed worker consumer.

- Add optional Ping and client error endpoints with application-defined paths
  and hooks, successful-request token renewal and bounded error reporting.
- Validate the channel payloads, discard hook return values and return explicit
  JWT-free HTTP failures for invalid reports and exceeded quotas.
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
