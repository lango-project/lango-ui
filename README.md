# Lango UI

Control builders and request-scoped commands for Lango Server, written in Lango.
This package prepares UI definitions and commands; it does not render HTML or
run a browser. Lango Client is responsible for rendering and applying responses.

## Documentation

- [Guide](docs/guide.md): build an application step by step, including a default
  page template, forms, validation and editable tables.
- [API reference](docs/reference.md): constructors, properties, methods, commands,
  middleware configuration and lifecycle contracts.
- [Control catalog](docs/controls.md), [Tables](docs/tables.md), and
  [Localization](docs/localization.md): detailed topic documentation.

This package replaces the previous Lango UI protocol and requires the matching
Lango Client runtime; it is not a compatible upgrade for the old client.

## Using the middleware

Register the package with Lango Server before building the server:

```lango
builder.addMiddleware("ui", {
    module: "@lango-project/lango-ui"
    handler: "processHandlers"
})
builder.endpoint({
    path: "/orders/save"
    module: "@shop/orders"
    handler: "save"
    auth: "anonymous"
    middleware: "ui"
})
```

The equivalent root `routes.xml` definitions are:

```xml
<routes>
    <middleware name="ui" module="@lango-project/lango-ui" handler="processHandlers"/>
    <ui path="/orders/save" module="@shop/orders" handler="save" auth="anonymous"/>
</routes>
```

The middleware receives the resolved handler, request path and raw input from
Lango Server. Authentication and server lifecycle contexts remain server-owned.
Each call installs a fresh `context commands`, invokes the handler, resolves its
result, and returns `{ cmds: [...] }` with an optional `view` field. A handler
returning null omits `view`. Exceptions propagate through the server's normal
error pipeline; no successful UI response is produced.

## Session startup

Use `configure(builder, options = null)` to register the ordinary `ui` middleware,
the `ui-start` middleware and its anonymous POST `/` endpoint:

```lango
import js "@lango-project/lango-ui" as ui

ui/configure(builder, {
    start: {
        module: "@shop/lifecycle"
        handler: "opened"
    }
})
```

Omit `options` or `start` for a session without an application Start handler.
Structural option errors (including missing handler/module pairs, invalid
channel paths and duplicate channel paths) are checked before changing the
builder. Module resolution and collisions with existing Builder routes still
follow Lango Server's normal configuration rules.

The helper returns the builder. It reserves POST `/`; an existing endpoint at
that path is a configuration error. Do not register `ui` a second time when using
this helper. Static file serving remains a separate server configuration:

```lango
builder.configure({
    static: {
        directory: "./public"
    }
})
```

GET/HEAD `/` serve unchanged HTML and do not start a session. The client then
sends POST `/` with an object body, normally `{}`, and `Content-Type:
application/json`. The registered startup middleware declares `bootstrap: true`.
With managed HTTPS client identity, Server uses its HttpOnly cookie to create
clean claims for the same clientId and forces Validate. The existing application
guard can restore current login grants from the database; old JWT claims are not
copied and password freshness is not advanced. A missing cookie creates a new
anonymous identity and invokes Register. JWT-only deployments verify the cached
opaque startup hint instead. UI then sets a new `sessionId` claim and invokes the
optional Start handler in the worker; each successful start gets a new session.
Start may return a Promise, and its return value is ignored. It does not create
the first view or install a commands context.

The response body contains `pingUrl`, `clientErrorUrl`, `templates` and
`defaultTemplate`. Lifecycle paths are discovered from the
configured routes selecting `ui-ping` and `ui-error`. An absent channel is null.
The signed token is returned in `x-lango-token`; the response is not cached.
Handler failures return the server's normal error without a token or bootstrap
data. Explicit Authorization headers remain strictly verified. A cached startup
hint is not an authorization credential in managed-cookie deployments.

For XML configuration, the equivalent startup declaration is:

```xml
<routes>
    <middleware name="ui-start" module="@lango-project/lango-ui"
                handler="processStart" validate="validateStartRoutes" bootstrap="true"/>
    <ui-start path="/" module="@shop/lifecycle" handler="opened" auth="anonymous"/>
</routes>
```

For no application hook, use `module="@lango-project/lango-ui" handler="start"`
on the endpoint. Ordinary UI routes still need their own `ui` registration when
configuring XML directly. The startup validator runs before listening and
requires exactly one anonymous `ui-start` route at `/` and at most one exact
route per lifecycle channel. This feature requires the updated Lango Server
with bootstrap middleware support, startup validators and `context server.routes()`.

## Ping and client error channels

Enable either channel with an application-chosen exact path:

```lango
ui/configure(builder, {
    ping: {
        path: "/events/a83f/keepalive"
    }
    error: {
        path: "/events/b92e/report"
        module: "@shop/lifecycle"
        handler: "browserIssue"
    }
})
```

Each channel is optional. Omit `module` and `handler` together for the default
behavior, or supply both for an application hook. The server loads and validates
the hooks before listening. Their return values are ignored; neither channel
installs a commands context or produces a view. Promise hooks are supported.

Ping accepts only `{}` and requires a valid Bearer token even though its endpoint
uses `auth="anonymous"`. Standard JWT and Validate checks run first. After the
hook, serialization and SQL cleanup succeed, the token's expiry is renewed using
the server's configured `ttlSeconds`. Identity, session, permissions and custom
claims are preserved. The reply is HTTP 200 `{}` with `x-lango-token`. Missing,
invalid or expired credentials produce 401. Unexpected payload fields produce
400. Hook failures, unfinished transactions and expiration during the request
prevent renewal. Ordinary UI replies also extend expiry when the server performs successful
validation; the existing one-second validation freshness window remains in place.

Ping accepts only `{}`. Lango Client has one authentication token per page and
renews it once for all forms. Per-form business metadata is protected separately;
it is never included in Ping and has no keepalive timer.

The client error channel accepts this JSON report:

```json
{
    "source": "ui",
    "code": "MissingControl",
    "name": "address/street",
    "count": 2
}
```

`source` is `ui`, `window` or `promise`. `code` starts with an ASCII letter and
contains at most 64 letters, digits or underscores. `name` is optional, nonempty
when supplied, and at most 256 characters. `count` defaults to 1 and must be an
integer from 1 to 100. Other fields are rejected: reports do not carry form
values, raw messages, stacks or credentials. The JSON representation is limited
to 2 KiB. Malformed reports produce 400; oversized reports produce 413.

Accepted reports are logged through `context log` before the optional application
hook. The normalized report passed to the hook is frozen. Success returns HTTP
202 `{}` and does not automatically renew the token. A tokenless report is allowed
so a client can report startup failures; the server's normal Register flow still
applies. Supplying an invalid or expired token produces 401.

Accepted report quotas are 10 per remote IP per minute and 1000 per worker per
minute. Exceeding a quota returns JWT-free 429 with `Retry-After: 60`. Counters
are local to each worker and reset each minute or when the worker restarts;
these are not distributed deployment quotas. The IP comes from the connection,
not a client-supplied forwarding header. Rejected reports do not invoke the hook.
A hook failure produces the normal server error and is not retried by this
package. Client-side aggregation, validation-error exclusion and avoiding
recursive error reports belong to the client.

For direct XML configuration, add these declarations alongside the startup
declaration and choose application hook names freely:

```xml
<middleware name="ui-ping" module="@lango-project/lango-ui"
            handler="processPing" validate="validateStartRoutes"/>
<middleware name="ui-error" module="@lango-project/lango-ui"
            handler="processClientError" validate="validateStartRoutes"/>
<ui-ping path="/events/a83f/keepalive" module="@lango-project/lango-ui"
         handler="ping" auth="anonymous"/>
<ui-error path="/events/b92e/report" module="@shop/lifecycle"
          handler="browserIssue" auth="anonymous"/>
```

Use `handler="clientError"` with the UI package for the default error hook.
Each channel must be an anonymous exact endpoint and occur at most once.
Their paths are advertised automatically by POST `/`.

## Building a view

```lango
import js "@lango-project/lango-ui" as ui

export save(input)

save(input)
    form = new ui/Form("result")
    text = new ui/Text("greeting")
    text.text = "Hello, ${input.name}"
    form.add(text)
    ui/disable("save")
    ui/setValue("name", input.name)
    return form
```

The [control catalog](docs/controls.md) covers the 51 definition builders,
including layout, tables, fields, cards, navigation, dialogs and notifications.
Wire type identifiers use lowerCamelCase (`button`, `tableHeader`, `formSpinner`),
while constructor names retain their public class spelling. All are exported
from both the package root and
`@lango-project/lango-ui/controls`.

- Most constructors accept an optional name. Button uses `Button(caption, url)`
  and an optional `name` property. Form also accepts `inheritedNames` as
  its second argument, an array of names whose values the client collects from
  the parent form.
- Controls expose their own declared public properties. For example, set
  `button.caption`, `button.url` and `button.disabled` directly. Button extends
  Control rather than Field and has no input value.
- `configure(options)` and `setOption(name, value)` write declared properties and
  return the control. Unknown fields are rejected; there is no generic option bag.
  Names and inherited names use constructors or direct properties.
- Each concrete collection control owns its `add(control)` method, which appends
  a child and returns that control. Container is an independent layout control,
  rather than a base for other controls. Collections
  use `controls`, `items`, `cards`, `subItems` or `toasts` as documented
  in the catalog. Populate collections through `add`.
- `clone(name = null)` preserves concrete classes and independently copies public
  property values and children, including controls in nested slots. Null keeps
  the original name. Custom data objects can supply `toMap()` or `toJSON()`.
- `toMap()` returns an independent plain map with nested controls converted.
  Optional null/unset fields are omitted; false, zero and empty strings remain.
- `toJSON()` encodes that map as a JSON string. Use `control.toJSON()` or
  `JSON.stringify(control.toMap())`, not `JSON.stringify(control)`, which would
  encode the returned string again. UI middleware converts handler results and
  control-bearing commands to plain maps before server serialization.

Names are logical UI addresses, independent of DOM ids. A slash addresses nested
form scopes, for example `address/street`. An unnamed control is display-only.
The client resolves names and reports missing or duplicate names. This package
does not interpret field values or implement browser validation or rendering.

## Localization

Use an application-owned `Localization` service in the worker middleware module.
It chooses the locale from explicit user preferences, then Accept-Language, then
an application default, and installs `context i18n` for the handler and response
conversion. Token claims `locale`, `timeZone` and `currency` supply preferences;
applications can also pass their own preference map to `select`.

Catalogs and supported locales are application-owned. Time zone and currency are
independent of language. Translators are reused without changing runtime-global
configuration. Ordinary middleware calls retain the existing active i18n context.

See [request localization](docs/localization.md) and the
[worker middleware example](examples/localized.lango), including callback capture,
lifecycle hooks, longpoll audience separation and compiler prerequisites. No
client text catalogs or new client-side translation behavior are introduced.

## Commands

Use command functions inside a UI handler. Asynchronous callbacks that emit
commands must declare `capture commands` after the handler declares
`context commands`.

`setValue(name, value)` accumulates writes by name, with the latest write winning.
`Commands.getCmds()` returns an independent JSON snapshot: ordinary commands in
insertion order, followed by one `{ type: "values", values: {...} }` command when
there are accumulated values. Reading commands does not clear them.
`Commands.clear()` clears both commands and values. `Commands.add(cmd)` accepts
custom commands; an explicit `values` command merges into the same accumulator.
All names in an explicit `values` command are checked before merging; a malformed
command leaves existing accumulated values unchanged.

Built-in functions are:

- `redirect(url)`, `setUrl(url)`
- `set(name, control)`, `invalid(name, message)`
- `showAlert(options)`, `dismissAlert(name)`
- `showDialog(dialog, keepPrev = false)`, `swapDialog()`
- `startLongPoll(url, key, cursor = null)`, `stopLongPoll(url, key)`
- `setTimer(url, interval)`, `clearTimer(url)`
- `setInterval(url, interval)`, `clearInterval(url)`
- `setProgress(name, min, max, value = null)`
- `updateProgress(name, value, label = null)`
- `activateTabItem(name)`, `showToast(toast, stack = null)`
- `disable(name)`, `enable(name)`, `changeCaption(name, caption)`

Ordinary commands use the function name as `type` and named arguments as fields.
Timer intervals are positive finite numbers in milliseconds. Subscription and
clear commands require a nonempty URL; longpoll keys are nonempty strings of at
most 1024 UTF-8 bytes. `keepPrev` and `closeButton` are booleans. An explicitly
selected toast stack must have a nonempty logical name. These checks cover
command metadata; field values and progress payloads retain their JSON values.

`setUrl(url)` emits `{ type: "setUrl", url }` to update the displayed URL
without fetching or replacing the current view. `redirect(url)` emits
`{ type: "redirect", url }` to navigate to a target screen through the client.
Both validate a nonempty string URL and retain it unchanged. They are ordinary
commands: the server returns its normal JSON response rather than issuing an HTTP
3xx redirect, fetching the target itself, or adding a Location header. Command
ordering and the final values command retain their existing behavior.
The client navigation contract will define URL resolution, request/form scope
and push/replace history policy; these commands add no history-invalidation API.

`showAlert` accepts `name`, `message`, `theme`, `place` and `closeButton` (default
true). A response's view is applied before commands. The final values command
therefore targets the resulting control tree and does not trigger change events.

`sendLongPoll(url, key)` publishes `{ cmds: [...] }` through `context server` and
returns the publication Promise. It takes a snapshot and clears the current
commands before publication, including invalid arguments, serialization errors
and rejected publication. Background code
must create its own `context commands = new Commands()` and provide the server
context. Names are resolved within the subscribing form on the client.

## Development and current scope

The [profile example](examples/README.md) demonstrates nested forms, inherited
values, application validation and commands. Its handlers are tested directly
and through the installed server consumer without a browser.

Node.js 24 or later is required. Run `npm install`, then `npm test`.
`npm run build` preserves existing output so an incremental Lango compiler can
reuse unchanged modules. It reads `lango.build.json` and builds the library and
generator in one compiler process. `npm run clean` removes generated `dist/` and `cli/`
files; `npm run build:clean` cleans and rebuilds them. `npm pack` and `npm publish`
automatically use the clean build to exclude obsolete generated modules.
For an unreleased compiler, `LANGO_TEST_COMPILER` can point to its `src/cli.mjs`
so the packed-consumer test uses the same compiler as the main build.
Maintained source, tooling and tests are Lango; build output goes in `dist/`.
The published runtime has no npm dependencies.

To also test real worker middleware with the adjacent, built Lango Server:

```sh
LANGO_UI_TEST_SERVER=../lango-server npm test
```

The consumer test packs and installs the packages in a temporary application.
It checks synchronous and Promise handlers, serialization, failure recovery and
compiler-free execution.

The catalog constructs JSON definitions consumed by the separate Lango Client
browser runtime. The application generator below combines that runtime with
server-side Lango UI handlers. Deferred controls and client-specific behavior
are listed in the catalog.

The packed consumer test uses a separate executable runner and checks its
completion marker. When testing unreleased compiler changes, install a local
compiler archive first. XML literals containing hyphenated tag names require
the XML/kebab normalization fix currently in the local compiler.

## Page templates

Configure reserved template endpoints with the application handlers:

```lango
ui/configure(builder, {
    templates: [{
        path: "/admin"
        module: "@shop/screens"
        handler: "adminLayout"
        auth: "admin"
    }, {
        path: "/layout"
        module: "@shop/screens"
        handler: "layout"
        default: true
    }]
})
```

Template handlers return a Form containing a child Form named `__content__`.
They use normal UI response/command handling. Auth defaults to `anonymous`;
module and handler are required. Paths must be exact absolute URLs other than
`/`, with no trailing slash, parameters, query or wildcard. Template paths must
not collide with configured lifecycle channels.

Startup advertises `templates: ["/admin"]` and `defaultTemplate: "/layout"`.
The client fetches `/admin` before a page under `/admin/...`, but not for
`/administrator/...`. The longest matching scope wins. The default template
applies to unmatched pages and has its own reserved endpoint, because POST `/`
is reserved for startup. At most one default is allowed; either metadata field
may be empty (`[]` or `null`). Template URLs are not page URLs.

For XML, register middleware `ui-template` or `ui-template-default` with
`module="@lango-project/lango-ui" handler="processHandlers"
validate="validateStartRoutes"`, then use that middleware name as the route
element. Builder routes can equivalently set `middleware` explicitly. Startup
validation discovers template routes through `context server.routes()`, including
composed group/include prefixes. HTML remains unchanged static content.

## Longpoll snapshot cursors

`startLongPoll(url, key, cursor = null)` optionally includes an opaque `cursor`
field in its command. Existing two-argument calls keep their original wire
shape. A supplied cursor must be a nonempty string; the UI does not parse it.

Use the application's snapshot cursor when restarting after a longpoll 409
fallback. The fallback handler returns fresh UI state and emits the start
command explicitly. The client does not infer a cursor from a view or invent
a replacement position. The application still owns snapshot/cursor consistency.


## Generate a runnable application

After publishing UI 0.4.1, Client 0.4.1 and Server 0.2.2:

```sh
npm exec --package=@lango-project/lango-ui@0.4.1 -- create-lango-ui my-app
cd my-app
npm install
npm test
npm run dev
```

The destination must be empty or contain only `.git`. `--name @scope/app` can
set an npm package name independently of the directory name. Generation never
runs npm install, initializes Git or overwrites existing application files.

The project contains English Lango handler examples/tests, an npm public export,
`routes.xml`, `deploy.xml` and a Lango preparation tool. `npm run build` compiles
handlers, generates a persistent local signing key if absent, and invokes
`lango-client .lango/public --update` to copy the complete ready browser runtime.
Both the build output and local signing key are outside Git. Existing keys are
preserved across builds. The compiled application can run without the compiler
when development dependencies are removed.

GET `/profile` serves the unchanged browser shell using the explicit server
fallback. Its bootstrap POST `/` creates the session, then POST `/profile`
builds the form. The Greet action validates and normalizes input and returns UI
commands. Start a new tab or refresh the deep link to repeat the startup flow.
The static root contains only browser assets; business handlers stay on the
server. This first generator targets same-origin Web/Bootstrap and restarts
rather than hot-reloading source.

See the generated README for local commands and deployment settings. The
packed generator/application/Chromium test is `npm run test:starter` in the
Lango Client checkout; normal `npm test` here also checks generator safety.


## Responsive UI

Control `width` uses character units (`ch`) and `height` uses line-height units
(`lh`); omitted/null/`-1` is automatic. Rows wrap Col children on wide viewports
and stack them below 48rem. Col `grow` controls unused-space sharing; Row `gap`
accepts small/normal/large. See [the control catalog](docs/controls.md#dimensions-and-responsive-layout).

UI handlers can declare `context screen` and read `screen.narrow?` or
`screen.wide?`. The client reports the current viewport class on every request;
window resizing changes layout immediately and the server sees the new class
on the next request. The screen context is also available to Start, Ping and
client-error hooks, and is not persisted in JWT claims.


## Diagnosing an empty view

`processHandlers` calls the endpoint's exported handler. A null result carries
commands only; it does not create a view. Make sure the export name in routes.xml
matches the function containing your view code. Functions renamed to `home2` or
`home3` are not called by an endpoint whose handler is `home`.

Start the server with `npm start -- --verbose` to trace route/module resolution,
handler invocation and UI output. `context log` exposes readonly `log.verbose?`;
`debug()` writes only when verbose mode is enabled. UI trace messages distinguish
an absent view from an empty command list. Request inputs and tokens are not dumped.

After updating npm packages, run `npm run build` again to compile application
handlers and copy the matching client assets into `.lango/public`, then restart.
New Table helpers require UI 0.4.1 or newer; installing an older 0.4.0 package
cannot provide `addCol` even if the workspace source already contains it.


`Container` owns layout children and accepts `fluid` (default false): bounded,
centered Bootstrap `.container` or full-width `.container-fluid`. It does not
create a form scope. Generated applications explicitly use this layout control;
the HTML mount itself no longer constrains page width.

Table data, row templates and row commands are documented in [Tables](docs/tables.md).


See [Login and password confirmation](docs/login.md) for the optional `needLogin` event and `loginSatisfied()` / `cancelLogin()` commands.


## Protected form metadata

`context token` is page-wide authentication/session data. Use `context formState`
with `get(name)`, `set(name, value)`, `clear()` and `snapshot()` for the requesting
form's private metadata. Set `Form.formState` to an initial map when creating a
new nested form. Middleware encrypts it before returning views or commands.
Values remain ordinary input; metadata is carried separately and never grants
permission. State is bound to the current client, session, user and grant. It
survives JWT renewal without a refresh operation. Broadcast longpoll definitions
cannot carry protected form metadata; retrieve those through a normal request.
Matching Server and Client releases are required. See `docs/guide.md` for usage.

Custom middleware can use `represent(output)` with its existing Commands context
to prepare a view/commands response and protect form metadata before committing
a transaction. A bare `Control.toMap()` remains a definition builder and must not
be used as the final browser response when it contains initial formState maps.


Managed-client deployments can recover a suspended page through their Ping
endpoint. `configure()` marks Ping middleware with `recovery: true`; for manual
XML declarations add `recovery="true"`. Startup advertises `recoveryUrl`. Use an
application Ping handler that rebuilds live identity/policies from existing DB
records and rejects missing/revoked clients. Recovery preserves the page sessionId
and formState; it never invokes Start or Register. The security example shows
restoration without renewing password age. Normal APIs still reject expired JWTs.
