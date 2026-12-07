# Lango UI guide

Build a server-driven browser application one step at a time. This guide uses
Lango UI for control definitions and commands, Lango Server for HTTP and handler
execution, and Lango Client for the browser. Application handlers stay on the
server; the client renders their results and collects form values.

For signatures and property lists, use the [API reference](reference.md).
The examples describe the current source API, including table data support.
Use matching UI, Client, Server and compiler packages when working with a local
checkout; an older published package may not contain the latest source features.

## 1. Create and run an application

Install Node.js 24 or newer, then run:

```sh
npm exec --package=@lango-project/lango-ui -- create-lango-ui ui-demo --name ui-demo
cd ui-demo
npm install
npm run dev
```

The destination must be empty or contain only `.git`. The generator does not
initialize Git or run npm install for you. Open `http://127.0.0.1:3000/`.
The generated application already has a name field and a Greet button.

The files you will use are:

| File or directory | Purpose |
| --- | --- |
| `src/handlers.lango` | Exported page and action handlers |
| `src/test/handlers.lango` | Tests for the generated example |
| `routes.xml` | Routes, handler names and middleware |
| `deploy.xml` | HTTP, JWT and static browser file settings |
| `package.json` | Application package name, public export and build scripts |
| `dist/` | Compiled server handlers |
| `.lango/public/` | Copied browser runtime and assets |
| `.lango/keys.json` | Local signing key created on the first build |

`npm run build` compiles handlers, prepares the local key if absent, and updates
the copied client assets. `npm start` runs the built application. `npm run dev`
builds and then starts; it does not watch files. After editing, stop the running
server and run `npm run dev` again. A routes-only change needs a server restart.

## 2. Build a page and handle a button

Replace `src/handlers.lango` with this complete example:

```lango
import js "@lango-project/lango-ui" as ui

export home(input)
export greet(input)

home(input)
    name = new ui/Input("name")
    name.label = "Name"
    name.required = true
    name.value = ""

    submit = new ui/Button("Greet", "/greet")
    submit.name = "submit"
    submit.theme = "Primary"

    message = new ui/Text("message")
    message.text = "Enter your name to begin."

    form = new ui/Form()
    form.add(name).add(submit).add(message)
    return form

greet(input)
    if !is_string(input.name) or input.name.trim() == ""
        ui/invalid("name", "Name is required")
        return null
    name = input.name.trim()
    ui/setValue("name", name)
    ui/changeCaption("message", "Hello, ${name}!")
    return null
```

`Button(caption, url)` starts an action. Clicking Greet submits the values of its
owning Form to `/greet`, including `input.name`. A named button contributes null,
not its caption. `required` is presentation/field metadata; the handler still
validates the input explicitly.

Returning a Control supplies a new view for the requesting form. Returning null
keeps the current view and applies commands only. Here, `invalid` marks the field;
a successful reply normalizes the input and changes the displayed message.
Validation messages are cleared before the next ordinary form send.

Names identify logical controls. `name`, `submit` and `message` are not DOM ids.
An unnamed control can display or act, but cannot be targeted later by name.

## 3. Check the routes and startup flow

For an application named `ui-demo`, the initial `routes.xml` can be:

```xml
<routes>
    <middleware name="ui" module="@lango-project/lango-ui" handler="processHandlers"/>
    <middleware name="ui-start" module="@lango-project/lango-ui" handler="processStart" validate="validateStartRoutes" bootstrap="true"/>
    <ui-start path="/" module="@lango-project/lango-ui" handler="start" auth="anonymous"/>
    <group path="/" module="ui-demo" auth="anonymous">
        <ui path="/index" handler="home"/>
        <ui path="/greet" handler="greet"/>
    </group>
</routes>
```

`module="ui-demo"` matches `package.json.name`. The generated public export points
to `dist/handlers.mjs`; every route handler must be exported from that entry.
Changing a function's name without updating its export and route does not change
which handler the server calls.

Opening `/` follows this sequence:

1. GET `/` serves the static browser HTML.
2. The client sends POST `/` to start a session and receive bootstrap metadata.
3. The client requests a template, if configured.
4. The client sends POST `/index` to build the first page.

GET `/` and POST `/` therefore have different jobs. Keep the `ui-start` endpoint
at `/`; do not replace it with a home page or template route. Start handlers do
not return the initial screen and do not receive `context commands`.

## 4. Apply one template to every page

A template is a persistent outer view with a Form named `__content__`. Page views
are loaded into that child Form. This lets a header remain while pages change.

Add `export layout(input)` alongside the existing exports at the top of
`src/handlers.lango`, and add this function below the other functions:

```lango
layout(input)
    title = new ui/Text()
    title.text = "UI demo"

    container = new ui/Container()
    container.add(title)
    container.add(new ui/Form("__content__"))

    form = new ui/Form()
    form.add(container)
    return form
```

Replace `routes.xml` with:

```xml
<routes>
    <middleware name="ui" module="@lango-project/lango-ui" handler="processHandlers"/>
    <middleware name="ui-start" module="@lango-project/lango-ui" handler="processStart" validate="validateStartRoutes" bootstrap="true"/>
    <middleware name="ui-template-default" module="@lango-project/lango-ui" handler="processHandlers" validate="validateStartRoutes"/>
    <ui-start path="/" module="@lango-project/lango-ui" handler="start" auth="anonymous"/>
    <ui-template-default path="/layout" module="ui-demo" handler="layout" auth="anonymous"/>
    <group path="/" module="ui-demo" auth="anonymous">
        <ui path="/index" handler="home"/>
        <ui path="/profile" handler="home"/>
        <ui path="/greet" handler="greet"/>
    </group>
</routes>
```

Rebuild and restart. Visit `/` or `/profile`. Both show the same header and their
page inside `__content__`. Do not visit `/layout`: it is a reserved template
endpoint, not a page URL. A default template's own path must not be `/`.

Later, a scoped template can serve `/admin/...`: register middleware named
`ui-template` with the same module, handler and validator as
`ui-template-default`, then declare a `ui-template` endpoint at `/admin`.
The longest matching path scope wins; the default applies elsewhere.
`/admin` does not match `/administrator`. The client keeps the current template
while navigating within its scope and replaces it when the selected template
changes. Page commands address the page form locally, so `"name"` remains the
correct target; do not prefix it with `"__content__/"` in `greet`.

## 5. Display and edit table rows

Add `export people(input)` and `export addPerson(input)` to the exports, then add
these handlers:

```lango
people(input)
    table = new ui/Table("people")
    table.valueMode = "rows"
    table.addCol({
        name: "givenName"
        caption: "Given name"
        width: 20
    })
    table.addCol({
        name: "familyName"
        caption: "Family name"
        width: 24
    })

    template = new ui/TableRowTemplate()
    template.addCell().add(new ui/Input("editor"))
    template.addCell().add(new ui/Input("editor"))
    table.rowTemplate = template

    form = new ui/Form()
    form.add(table)
    form.add(new ui/Button("Add a person", "/people/add"))
    ui/setValue("people", [{
        givenName: "Ada"
        familyName: "Lovelace"
    }])
    return form

addPerson(input)
    context log
    log.info("Received ${input.people.length} rows")
    ui/addRow("people", {
        givenName: "Grace"
        familyName: "Hopper"
    })
    return null
```

Add these endpoints inside the existing route group:

```xml
<ui path="/people" handler="people"/>
<ui path="/people/add" handler="addPerson"/>
```

Rebuild, restart, and open `/people`. Edit a cell and click Add a person. The
handler receives the current edited rows as `input.people`, then appends a row.

Column names bind row-map fields to template cells by position. Each cell has
its own control scope; the two `editor` names do not collide. Rows themselves do
not create Forms or tokens. `valueMode = "rows"` makes the table contribute an
array of row maps. Its default mode, `none`, contributes null.

For display-only records, omit `rowTemplate` and leave `valueMode` as `none`.
The client creates safe text cells. Text is not interpreted as HTML.
`setValue("people", rows)` replaces every body row but preserves columns,
headers and the template. Use `addRow`, `insertRow`, `deleteRow`, `setRowValue`
and `setCellValue` for incremental updates. `setRowData` changes separate
metadata that is not automatically submitted. See [Tables](tables.md) for all
modes, named cells and metadata rules.

## 6. Give a nested form its own action scope

A Form is a value/request boundary; a Container, Row or Col is layout only.
Here is a separate account page example. Add the two exports at the top and the
functions below; add `/account` and `/address/save` routes for them.

```lango
profile(input)
    customer = new ui/Value("customerId")
    customer.value = 42
    street = new ui/Input("street")
    street.label = "Street"
    street.value = ""

    address = new ui/Form("address", ["customerId"])
    address.add(street)
    address.add(new ui/Button("Save address", "/address/save"))

    form = new ui/Form()
    form.add(customer).add(address)
    return form

saveAddress(input)
    if !is_string(input.street) or input.street.trim() == ""
        ui/invalid("street", "Street is required")
        return null
    ui/setValue("street", input.street.trim())
    return null
```

Export `profile(input)` and `saveAddress(input)`. The Save address action sends
`street` and the explicitly inherited `customerId`. It does not send unrelated
parent fields. An action in the parent form would collect the child under
`input.address`. From the parent, `"address/street"` targets the child field;
inside `saveAddress`, use `"street"`.

The hidden Value is ordinary client data. Application authorization must use the
server's verified identity/permissions, rather than trusting a submitted id.
The fuller [profile example](../examples/profile.lango) includes both parent and
child saves.

## 7. Arrange a responsive layout

`Container` is bounded and centered by default. Set `fluid = true` for the full
available width. Its name does not introduce a scope for descendants.

A layout fragment inside a page handler can be:

```lango
    row = new ui/Row()
    row.gap = "normal"
    left = new ui/Col()
    left.width = 30
    left.grow = true
    right = new ui/Col()
    right.width = 24
    row.add(left).add(right)
```

Add controls to the columns, then add `row` to the page Form or Container.
Widths use `ch`, heights use `lh`; they are font-relative, not a 12-column grid.
Omitted, null and -1 select automatic sizing. Below 48rem, direct Col children
stack; at 48rem and above they share space and wrap as needed.

Handlers can inspect the viewport class reported with their request:

```lango
    context screen
    if screen.narrow?
        title.text = "Compact account"
```

This fragment assumes a `title` Text already exists. `screen.wide?` is the
opposite. Resizing changes CSS layout immediately; the server sees the new class
on the next request. A resize does not itself call a handler.

## 8. Show feedback and navigate

These are handler-body fragments, using names already present in the current
requesting form:

```lango
    ui/showAlert({
        name: "saveNotice"
        message: "Changes saved"
        theme: "Success"
        place: {
            name: "name"
            position: "after"
        }
    })
    ui/disable("submit")
```

`dismissAlert("saveNotice")` removes the named alert. `enable("submit")` enables
the button again. A toast can be built with `new ui/Toast()`, its `body` set to
text, `instant = true`, then passed to `ui/showToast(toast)` for a timed notice.

`ui/redirect("/people")` navigates to a page through the client.
`ui/setUrl("/people")` changes the displayed URL without loading a page.
Neither sends an HTTP redirect from the handler. Normal requests are not
repeated automatically after failure.

## 9. Add translations

Text is translated on the server. The browser receives final strings. To select
locale from user preferences or Accept-Language, create a worker-local
`ui/Localization` and route screens through its middleware wrapper. The complete
registration is in [Request localization](localization.md).

After installing that middleware, a handler can write:

```lango
    message.text = _("Hello ${name}")
```

The fragment assumes `message` and `name` exist. The catalog key is
`Hello {0}`, so a Turkish entry can be `{0}, merhaba`. Parameters may change
position in a translation. `formatNumber` and `formatDate` use the same
`context i18n`. Currency and time zone are explicit preferences; a language does
not determine either one. These functions come from Lango itself, not the
`ui` namespace.

## 10. Keep command context through asynchronous work

A handler can return a Promise. When a callback emits UI commands, retain the
request's command context. This small example uses an immediately resolved
Promise; replace the initial expression with real asynchronous work as needed:

```lango
import js "@lango-project/lango-ui" as ui
import js global Promise

export saveLater(input)

saveLater(input)
    context commands
    return chain Promise/resolve(input.name)
      then(name)
        capture commands
        capture ui
        ui/setValue("name", name)
        return null
```

For real work, validate input before starting it. Capture other context bindings,
such as `i18n` or `log`, on their own lines when required. Return the chain so the
middleware waits before producing the response. Background tasks need an explicit
commands context of their own; they do not retain a completed request's response.

Ordinary commands run in order, then all accumulated `setValue` writes run last.
A new view is applied before commands. If a handler both replaces a form and
updates fields, those names must exist in the replacement view.

## 11. Diagnose problems

Start with verbose logging:

```sh
npm run build
npm start -- --verbose
```

In a handler, use `context log`, then `log.info(...)`, `log.warn(...)` or
`log.err(...)`. `log.debug(...)` is enabled by verbose mode; `log.verbose?` lets
you skip expensive debug preparation. Route resolution and handler completion
are traced without dumping form values or tokens.

| Symptom | Check |
| --- | --- |
| No initial page | Keep `ui-start` at `/`; export and route `home`; opening `/` requests `/index` after bootstrap. |
| Template does not appear | Register `ui-template-default` middleware and endpoint; return a Form containing `Form("__content__")`; use a template path other than `/`. |
| Unknown handler | Match `routes.xml` module to `package.json.name`; export the handler; rebuild. |
| Unknown control | Give it a name and resolve it relative to the requesting Form. Check whether a replacement view removed it. |
| Table renders but submits null | Select `valueMode`; editable rows also need value-bearing controls in a row template. |
| Browser still behaves like an old version | Rebuild to update `.lango/public`, restart the server, and reload the browser. |
| Startup rejects a stored token with 401 | The client clears that token and stops; reload explicitly to start a new session. |

`npm test` in the generated project tests its original example. If you replace
that example, update its assertions to match your own handlers. The package's
[API reference](reference.md), [control catalog](controls.md), [table contract](tables.md)
and [localization documentation](localization.md) provide the next level of detail.


See [Login and password confirmation](login.md) for the optional `needLogin` event and `loginSatisfied()` / `cancelLogin()` commands.


## Add application navigation

Place a NavBar before your page content, usually in the shared page template.
The application name and logo link to `/` unless you set `url`.

```lango
bar = new ui/NavBar("navigation")
bar.configure({
    home: "Example"
    icon: "/logo.svg"
    sticky: true
    background: "primary"
    dark: true
    search: "/search"
})
home = new ui/NavBarItem()
home.configure({
    text: "Home"
    url: "/"
})
bar.add(home)
account = new ui/NavBarItem()
account.text = "Account"
profile = new ui/NavBarItem()
profile.configure({
    text: "Profile"
    url: "/profile"
})
account.add(profile)
bar.add(account)
```

The Account item opens a single-level menu. An item may have a URL or children,
not both. Below 48rem, the navbar collapses behind a navigation button.
The search field belongs to the containing form; submitting it sends that form
to `/search`, with the typed text in `input.search`. Use `searchName` to choose
another field name. Typing alone does not issue requests.

## Keep private metadata with a form

The page has one authentication token. Store form-specific metadata separately,
so refreshing authentication does not overwrite another form's record ID.
The browser keeps a sealed packet and sends it with that form's requests.

```lango
editRecord(input)
    context formState
    formState.set("recordId", input.recordId)
    form = new ui/Form()
    form.add(new ui/Input("description"))
    form.add(new ui/Button("Save", "/record/save"))
    return form

saveRecord(input)
    context formState
    recordId = formState.get("recordId")
    # Check current authorization and record version before updating the database.
    updateRecord(recordId, input.description)
    return null
```

For a new nested form, set its initial metadata explicitly:

```lango
details = new ui/Form("details")
details.formState = {
    recordId: 42
}
details.add(new ui/Input("description"))
page.add(details)
```

`Form.formState` is a map on the server; middleware encrypts it before sending
it to the browser. A child without this property starts with empty state.
The metadata is not part of `input`, does not grant permission, and needs no
Ping or renewal. `get()` returns a copy; use `set()` to publish changes, or
`clear()` to remove all fields. The full encrypted envelope is limited to
4096 UTF-8 bytes before encryption. Store large data in the database instead.

State is bound to the client, session, user and login grant. A changed identity
clears earlier state; application login/logout handlers should replace old-user
views. Old packets can still be replayed within their original binding, so use
normal database version checks and idempotency for mutations. Broadcast longpoll
messages cannot initialize protected form metadata; obtain those form definitions
through a direct UI request. Deploy matching Server/UI/Client releases together.

Custom middleware that prepares its own response should call `ui/represent(output)`
with its current `context commands`. This performs the same snapshot and metadata
protection as `processHandlers`. Run it inside the transaction before committing,
as the security example does. `Control.toMap()` alone builds a definition and
can still contain a plaintext initial formState map; do not send it directly as
a browser response.
