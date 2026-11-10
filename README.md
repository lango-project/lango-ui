# Lango UI

Control builders and request-scoped commands for Lango Server, written in Lango.
This package prepares UI definitions and commands; it does not render HTML or
run a browser. Lango Client is responsible for rendering and applying responses.

This is the replacement for the previous Lango UI protocol. Version 0.3.0 is
being developed locally and is not a compatible upgrade for the old client.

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
application/json`. Lango Server verifies a supplied token or creates an anonymous
token and invokes Register when no token was supplied. UI then sets a new
`sessionId` claim and invokes the optional Start handler in the worker. A valid
supplied token retains its `clientId`; each successful start gets a new session.
Start may return a Promise, and its return value is ignored. It does not create
the first view or install a commands context.

The response body contains `pingUrl` and `clientErrorUrl`, discovered from the
configured routes selecting `ui-ping` and `ui-error`. An absent channel is null.
The signed token is returned in `x-lango-token`; the response is not cached.
Handler failures return the server's normal error without a token or bootstrap
data. Invalid or expired supplied tokens are rejected rather than replaced.

For XML configuration, the equivalent startup declaration is:

```xml
<routes>
    <middleware name="ui-start" module="@lango-project/lango-ui"
                handler="processStart" validate="validateStartRoutes"/>
    <ui-start path="/" module="@shop/lifecycle" handler="opened" auth="anonymous"/>
</routes>
```

For no application hook, use `module="@lango-project/lango-ui" handler="start"`
on the endpoint. Ordinary UI routes still need their own `ui` registration when
configuring XML directly. The startup validator runs before listening and
requires exactly one anonymous `ui-start` route at `/` and at most one exact
route per lifecycle channel. This feature requires the updated Lango Server
with middleware startup validators and `context server.routes()` support.

## Building a view

```lango
import js "@lango-project/lango-ui" as ui

export save(input)

save(input)
    form = new ui/Form("result")
    text = new ui/Text("greeting")
    text.setOption("text", "Hello, ${input.name}")
    form.add(text)
    ui/disable("save")
    ui/setValue("name", input.name)
    return form
```

Available controls in this first increment are `Control`, `Container`, `Form`,
`Text`, `Button`, `Value` and `Input`. All controls are exported from both the
package root and `@lango-project/lango-ui/controls`.

- Constructors accept an optional name. Form also accepts `inheritedNames` as
  its second argument, an array of names whose values the client collects from
  the parent form.
- `setOption(name, value)` adds renderer-independent definition fields and
  returns the control. Structural fields (`type`, `name`, `controls`,
  `inheritedNames`) use the dedicated constructor, property or method instead.
- `Container.add(control)` appends a child and returns the container.
- `clone(name = null)` preserves the concrete class and deeply copies its JSON
  options and children. Null preserves the original name. Custom option values
  follow their JSON representation, including any `toJSON()` conversion.
- `toJSON()` returns the wire definition. Containers have a `controls` array;
  forms also have `inheritedNames`. Use native `JSON.stringify()` for the wire
  representation, as Lango Server does.

Names are logical UI addresses, independent of DOM ids. A slash addresses nested
form scopes, for example `address/street`. An unnamed control is display-only.
The client resolves names and reports missing or duplicate names. This package
does not interpret field values or implement browser validation or rendering.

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

Built-in functions are:

- `set(name, control)`, `invalid(name, message)`
- `showAlert(options)`, `dismissAlert(name)`
- `showDialog(dialog, keepPrev = false)`, `swapDialog()`
- `startLongPoll(url, key)`, `stopLongPoll(url, key)`
- `setTimer(url, interval)`, `clearTimer(url)`
- `setInterval(url, interval)`, `clearInterval(url)`
- `setProgress(name, min, max, value = null)`
- `updateProgress(name, value, label = null)`
- `activateTabItem(name)`, `showToast(toast, stack = null)`
- `disable(name)`, `enable(name)`, `changeCaption(name, caption)`

Ordinary commands use the function name as `type` and named arguments as fields.
`showAlert` accepts `name`, `message`, `theme`, `place` and `closeButton` (default
true). A response's view is applied before commands. The final values command
therefore targets the resulting control tree and does not trigger change events.

`sendLongPoll(url, key)` publishes `{ cmds: [...] }` through `context server` and
returns the publication Promise. It takes a snapshot and clears the current
commands before publication, including when publication fails. Background code
must create its own `context commands = new Commands()` and provide the server
context. Names are resolved within the subscribing form on the client.

## Development and current scope

Node.js 24 or later is required. Run `npm install`, then `npm test`.
Maintained source, tooling and tests are Lango; build output goes in `dist/`.
The published runtime has no npm dependencies.

To also test real worker middleware with the adjacent, built Lango Server:

```sh
LANGO_UI_TEST_SERVER=../lango-server npm test
```

The consumer test packs and installs the packages in a temporary application.
It checks synchronous and Promise handlers, serialization, failure recovery and
compiler-free execution.

Ping, client error reporting, token renewal, and the remaining
control catalog are not implemented yet. This increment does not change the
existing Lango Client or provide a complete runnable browser application.

The packed consumer test uses a separate executable runner and checks its
completion marker. When testing unreleased compiler changes, install a local
compiler archive first. XML literals containing hyphenated tag names require
the XML/kebab normalization fix currently in the local compiler.
