# Request localization

Application text is translated on the server through Lango's `_()` and locale
formatters. Lango Client receives ordinary strings; this package installs no
client-owned text catalog and changes no browser protocol.

## Configure a worker-local service

Create a `Localization` in the application module that exports the middleware.
That module is loaded independently in each Lango Server worker. A service
created only in the bootstrap/main thread is not automatically available there.

```lango
import js "@lango-project/lango-ui" as ui

global localization = createLocalization()

export processUI(handler, path, input)

processUI(handler, path, input)
    global localization
    return localization.processHandlers(handler, path, input)

createLocalization()
    return new ui/Localization({
        locale: "en"
        fallbackLocale: "en"
        locales: ["en", "tr"]
        timeZone: "UTC"
        catalogs: {
            tr: {
                "Hello {0}": "{0}, merhaba"
            }
        }
    })
```

Register that application export as a named middleware:

```lango
builder.addMiddleware("localized-ui", {
    module: "@shop/screens"
    handler: "processUI"
})
builder.endpoint({
    path: "/welcome"
    module: "@shop/screens"
    handler: "welcome"
    middleware: "localized-ui"
    auth: "anonymous"
})
```

The same module/handler references work in XML middleware declarations. The
ordinary `ui` middleware registered by `configure(builder)` is unchanged; add a
different middleware name for localized screens. The supplied
[localized example](../examples/localized.lango) is tested in a packed application
through a real worker, including token preference precedence.

## Selection and preferences

`Localization.select(headers = null, preferences = null)` returns an immutable
Lango translator. It chooses a supported locale in this order:

1. Explicit `preferences.locale`, using regional lookup.
2. The case-insensitive `Accept-Language` header, honoring quality weights.
3. The configured default locale.

Equal weights retain header order. Regional lookup tries an exact locale, then
supported extensions of that range, progressively shortening the requested tag.
Malformed entries and invalid quality weights are ignored. Wildcards consider
the default first, followed by configured order. Specific zero-quality exclusions
are respected during matching; a more specific positive range can override a
less specific exclusion. If nothing matches, the application default is used,
even when the header excludes every locale; the package does not generate 406.

`locales` is the supported-locale allowlist. Without it, catalog language keys
plus the default locale are used. Tags are canonicalized; duplicates and a
default absent from the allowlist are errors. This list is independent of the
catalog fallback language, which may provide missing messages without becoming
an independently selectable UI locale.

The service's middleware methods read `request.headers` and the signed token's
`locale`, `timeZone` and `currency` claims. Absent request/token contexts are
supported for direct library calls. No preferences are inferred from form input.
Authentication and token verification remain Lango Server's responsibility.
Changing a token preference in a handler affects selection on subsequent requests.

Applications using another preference store can select explicitly:

```lango
context request
context i18n = localization.select(request.headers, {
    locale: profile.locale
    timeZone: profile.timeZone
    currency: profile.currency
})
return ui/processHandlers(handler, path, input)
```

Without a Localization argument, ordinary middleware retains the active i18n
context, including the runtime default. An unsupported or malformed locale
preference falls through to the header/default; invalid explicit time-zone or
currency preferences fail instead of being silently inferred.

## Settings and lifecycle

Construction options are `locale`, `fallbackLocale`, `locales`, `catalogs`,
`timeZone` and `currency`. Defaults match Lango: en/en, UTC and no currency.
Application catalogs are copied and validated at construction. No filesystem or
network loading occurs per request. Translators are prebuilt for supported
locales and reused; at most 64 locale/time-zone/currency combinations are retained
per service, with FIFO eviction. The runtime's global configure function is never
called during request selection.

Language does not imply a time zone or currency. `preferences.timeZone` and
`preferences.currency` override the service defaults independently. Number and
date format options follow Lango's locale helpers, including exact Decimal
formatting and explicitly chosen currencies.

Methods `processHandlers`, `processStart`, `processPing` and `processClientError`
all take `(handler, path, input)`. Applications may export wrappers around each
when registering their lifecycle middleware directly. Startup validators and
reserved lifecycle middleware names retain their normal server contracts.
`configure(builder)` does not serialize a Localization object into worker settings.

The selected `context i18n` covers handler execution and response/command
conversion. Handler callbacks that translate later must use normal context
capture rules:

```lango
context i18n
context commands
return chain loadProfile()
  then(profile)
    capture i18n
    capture commands
    ui/changeCaption("greeting", _("Hello ${profile.name}"))
    return null
```

Contexts are restored on success and failure. Startup, Ping and client-error
hooks still do not create a commands context. Application/renderer data values
remain unchanged by translation or display formatting.

## Background publication

A background task must explicitly select or capture its translator. Longpoll
publishes the same prepared payload to every subscriber of a channel key.
Applications serving different languages must use separate language channels or
publish separately per audience. UI does not rewrite channel keys or translate
an already published packet per subscriber.

## Compiler requirement

Build this feature with a lango-js release containing `createI18n`, `formatNumber`
and `formatDate`. Until that compiler change is published, install an archive
packed from the adjacent updated compiler, without changing the dependency lock:

```sh
# In lango-js:
npm pack --ignore-scripts --pack-destination /tmp
# In lango-ui, using the actual archive filename:
npm install --no-save --package-lock=false --ignore-scripts /tmp/lango-project-lango-js-VERSION.tgz
npm test
```

The repository lock still identifies the prior published compiler. After the new
compiler release, update the dev dependency and lock to that published version.
Consumers of the compiled UI package need no compiler or extra translation npm
package; the generated runtime includes its pinned localization backend.
