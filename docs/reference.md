# Lango UI API reference

This reference describes the current public source API. Start with the
[guide](guide.md) for a runnable application, including a default page template.
The [control catalog](controls.md) describes richer presentation options;
[Tables](tables.md) and [Localization](localization.md) expand their contracts.

## Imports and package surface

```lango
import js "@lango-project/lango-ui" as ui
```

Construct classes with `new ui/Form()` and call package functions with
`ui/setValue("name", value)`. Properties and instance methods use ordinary dot
syntax. Classes in the control table below are also exported from
`@lango-project/lango-ui/controls`. Commands, Screen, Localization and middleware
helpers are exported from the package root.

The `create-lango-ui <directory> [--name package-name]` executable generates an
application. It accepts an empty directory or one containing only `.git`.
It writes source/configuration files without installing dependencies, starting a
server or initializing Git. Generated applications require Node.js 24 or newer.

## Control constructors and properties

Properties listed here are **introduced by each class**. Add its base class's
properties recursively. Most constructors take `name = null`; Button requires
`caption` and `url`, and Form optionally accepts inherited names. Declared
properties are writable; `type` is a derived wire discriminator, not an option.

Control and Field supply base definition behavior. Use a concrete supported
control for browser rendering. Container is a standalone layout control;
Table, Form and the other collection classes do not derive from it.

| Constructor | Base | Own properties |
| --- | --- | --- |
| `Control(name = null)` | — | `name`, `theme`, `style`, `aria`, `width`, `height` |
| `Container(name = null)` | Control | `fluid` |
| `Form(name = null, inheritedNames = null)` | Control | `formState`, `inheritedNames`, `spinner` |
| `Text(name = null)` | Control | `text`, `typography`, `font`, `lists` |
| `Field(name = null)` | Control | `value`, `label`, `description`, `disabled`, `readonly`, `size`, `disableAutoComplete`, `required` |
| `Button(caption, url)` | Control | `variant`, `icon`, `caption`, `url`, `border`, `tag`, `dismiss`, `disabled`, `size` |
| `Value(name = null)` | Field | — |
| `Input(name = null)` | Field | `variant`, `maxLength`, `lines`, `placeholder`, `url`, `icon`, `min`, `max`, `multiMonth`, `firstWeekDay`, `button`, `inline`, `format`, `length`, `characters`, `maxBytes`, `accept` |
| `Row(name = null)` | Control | `gap` |
| `Col(name = null)` | Control | `grow` |
| `Table(name = null)` | Control | `valueMode`, `rowTemplate`, `value`, `stripedRows`, `stripedColumns`, `hoverableRows`, `small`, `caption`, `border` |
| `TableHeader(name = null)` | Control | — |
| `TableRow(name = null)` | Control | `data`, `url` |
| `TableRowTemplate(name = null)` | TableRow | — |
| `TableCol(name = null)` | Control | `caption`, `colSpan`, `resize` |
| `TableCell(name = null)` | Control | `rowSpan`, `colSpan`, `verticalAlignment`, `horizontalAlignment`, `url` |
| `TableDivider(name = null)` | Control | — |
| `Image(name = null)` | Control | `content`, `url`, `mimeType`, `fluid`, `caption` |
| `Markdown(name = null)` | Control | `text` |
| `FormSpinner(name = null)` | Control | `status`, `variant` |
| `Checkbox(name = null)` | Field | `indeterminate` |
| `Radio(name = null)` | Field | `options`, `selectedIndex` |
| `RadioOption(name = null)` | Control | `value`, `label`, `enabled` |
| `Switch(name = null)` | Field | — |
| `Range(name = null)` | Field | `min`, `max`, `steps`, `bubble`, `ticks` |
| `InputGroup(name = null)` | Control | — |
| `Select(name = null)` | Field | `options` |
| `Chip(name = null)` | Field | `icon`, `button`, `active` |
| `ComboBox(name = null)` | Field | `options`, `multi` |
| `Accordion(name = null)` | Control | `small`, `gap`, `multi`, `url` |
| `AccordionItem(name = null)` | Control | `opened`, `summary`, `body`, `value` |
| `Alert(name = null)` | Control | `message`, `closeButton` |
| `Avatar(name = null)` | Control | `size`, `content`, `status` |
| `Badge(name = null)` | Control | `text` |
| `Breadcrumb(name = null)` | Control | `divider` |
| `BreadcrumbItem(name = null)` | Control | `url`, `text` |
| `Toolbar(name = null)` | Control | — |
| `Card(name = null)` | Control | `image`, `translucent`, `imageLocation`, `horizontal`, `header`, `footer`, `body`, `title`, `subTitle`, `text`, `buttons` |
| `CardGroup(name = null)` | Control | — |
| `Dialog(name = null)` | Control | `closeUrl`, `title`, `body`, `footer`, `dark`, `scrollable`, `size`, `blur` |
| `ListGroup(name = null)` | Control | `activeIndex`, `flush`, `numbered`, `horizontal` |
| `ListGroupItem(name = null)` | Control | `content`, `url` |
| `Menu(name = null)` | Control | `label`, `dark`, `translucent` |
| `MenuItem(name = null)` | Control | `variant`, `url`, `label`, `icon`, `description` |
| `Nav(name = null)` | Control | `alignment`, `overflow` |
| `NavItem(name = null)` | Control | `url`, `active`, `content`, `keepVisible` |
| `NavBar(name = null)` | Control | `home`, `url`, `icon`, `sticky`, `search`, `searchName`, `background`, `dark`, `translucent` |
| `NavBarItem(name = null)` | Control | `icon`, `text`, `url`, `active` |
| `Progress(name = null)` | Control | `min`, `max`, `value`, `striped`, `animatedStripe` |
| `Tab(name = null)` | Control | `active`, `variant`, `vertical` |
| `TabItem(name = null)` | Control | `label`, `content` |
| `Toast(name = null)` | Control | `header`, `body`, `translucent`, `instant`, `position` |
| `ToastStack(name = null)` | Control | — |

### Common Control members

| Member | Contract |
| --- | --- |
| `name` | Optional local logical name; names must be unique in the client scope. Use slash-separated paths when targeting nested scopes. |
| `theme` | Semantic theme such as `Default`, `Primary`, `Success`, `Danger`, `Warning`, `Info`, `Secondary`; presentation depends on the client. |
| `style` | Map of CSS property names to values, applied by the renderer. |
| `aria` | Map of accessibility attributes without the `aria-` prefix, such as `label`. |
| `width`, `height` | Optional preferred font-relative dimensions: width in `ch`, height in `lh`; omitted/null/-1 selects automatic sizing. |
| `setOption(name, value)` | Assign a declared public property; return the receiver. Reserved/unknown properties fail. |
| `configure(options)` | Apply a map of declared properties; return the receiver. It is not an atomic transaction. |
| `clone(name = null)` | Deep-copy public data, child collections and control-valued slots, preserving concrete classes. Null keeps the original name. |
| `toMap()` | Independent plain definition map; recursively convert nested controls. |
| `toJSON()` | JSON **string** encoding of `toMap()`. |

Use constructors or direct assignment for `name` and `inheritedNames`; they are
reserved in `setOption` and `configure`. Populate collections with `add`, rather
than replacing a `controls`/`items` option. Type discriminators, underscore-prefixed
and prototype-related option names are reserved. Unknown injected properties are
not serialized as extra control options.

Conversion omits unset/null optional properties, preserves false/zero/empty text,
and preserves null inside data maps and arrays. Empty child collections remain
arrays. Cycles and unsupported primitive values fail. Other data objects can
supply `toMap()` or `toJSON()`; nonfinite numbers serialize as null.

Handlers normally return controls directly. Do not call `toJSON()` before
returning a view. For JavaScript serialization, use `JSON.stringify(control.toMap())`;
`JSON.stringify(control)` would encode the string returned by `toJSON()` again.

### Collection methods

Every class listed below supplies `add(control)` and its own child collection.
`add` returns the **owner**, allowing `form.add(first).add(second)`.

| Classes | Wire collection | Expected structural children |
| --- | --- | --- |
| Container, Row, Col, Form | `controls` | Content controls; Row arranges Col children |
| Table | `controls` | TableCol, TableHeader, TableRow, TableDivider |
| TableHeader | `controls` | TableRow |
| TableRow, TableRowTemplate | `controls` | TableCell |
| TableCell, InputGroup | `controls` | Cell/group content controls |
| Accordion | `items` | AccordionItem |
| Breadcrumb | `items` | BreadcrumbItem |
| Toolbar, ListGroup | `items` | Content controls |
| Menu | `items` | MenuItem |
| MenuItem | `subItems` | Nested MenuItem |
| Nav | `items` | NavItem |
| NavBar, NavBarItem | `items` | NavBarItem (one menu level) |
| Tab | `items` | TabItem |
| CardGroup | `cards` | Card |
| ToastStack | `toasts` | Toast |

The client checks structural compatibility. These are definition-building
methods, not live browser mutations. A control appended to a server-side builder
after its response has been sent does not change a browser view.

Table helper methods differ from `add` by returning the **new child**:

| Method | Result |
| --- | --- |
| `Table.addCol(options = {})` | Create/attach/return TableCol. Options include name, caption, width (default -1), colSpan and resize. |
| `Table.addRow(name = null)` | Create/attach/return TableRow. |
| `TableHeader.addRow(name = null)` | Create/attach/return TableRow. |
| `TableRow.addCell(name = null)` | Create/attach/return TableCell; also inherited by TableRowTemplate. |

`table.addRow()` builds an initial definition; `ui/addRow("table", value)` emits a
command for a table already in the client's form.

### Forms, names and field values

A Form owns a value map, request scope and optional protected state. All Forms share the page authentication token. An action inside a nested Form
submits that Form, with names in `inheritedNames` read from its parent scope.
A parent collects a named child Form as a nested map. Commands are relative to
the requesting Form; `address/street` traverses a child scope. A root Form returned
as a page view supplies content for the requesting form; it is not an extra named
child wrapper. Ordinary layout controls do not add name prefixes or new tokens.

Give controls local names without `/`; use `/` only in target paths. Unnamed
controls have no named value entry or direct command address. Named action/display
controls ordinarily contribute null. Value is a hidden value carrier. The table
rules below define additional scopes and composite values.

| Control/variant | Collected value |
| --- | --- |
| Input String/Password/OTP | Text; OTP retains leading zeroes. |
| Input Number | Numeric value or null. |
| Input Decimal/Money | Precision-preserving decimal text; blank is empty text. |
| Input Date | `{ start: "YYYY-MM-DD" or null, end: "YYYY-MM-DD" or null }`; calendar dates without timezone conversion. |
| Input File | Null or `{ name, mimeType, size, content }`, content base64 and size in bytes. |
| Value | Its JSON value. |
| Checkbox/Switch | Boolean; an indeterminate Checkbox can be null. |
| Range | Numeric selection. |
| Select/Radio | Selected option value, preserving JSON type. |
| ComboBox | Selected option value, or an array when multi=true. |
| Chip | Its fixed value while active, otherwise null. |
| Accordion | Open item's value or null; array of open item values when multi=true. |
| Table | Determined by valueMode. |

Select/Radio options use value/label maps; Radio also accepts RadioOption instances.
ComboBox uses value/control maps with an optional explicit action `url`; null-valued
options are non-selectable headings. A string option value is not implicitly a URL.
Programmatic value assignment does not trigger change actions. Input `url` enables
client change actions with debounce. The application validates submitted values.

File `maxBytes` defaults to 1048576; `accept` is a chooser hint. Only null can be
assigned programmatically to a File field. File preparation completes before a
form request collects values. Numeric `format` is a map of locale, currency and
Intl.NumberFormat options; formatting does not round the submitted decimal text.
Date display formatting does not change its ISO calendar values.

### Layout and rich content

Container.fluid defaults to false (bounded/centered); true fills available width.
Row.gap is `small`, `normal` or `large` (normal by default). Col.grow is boolean;
it defaults to false with an explicit width and true without one. Below 48rem,
direct Col children stack; at 48rem and above, they wrap/share space.

Rich content slots include Button.caption, Card header/body/footer/buttons,
Dialog body/footer, TabItem.content, AccordionItem summary/body and Alert.message.
Supported slots may contain text, control definitions or arrays. Text is rendered
literally; it is not HTML. Image supports a URL or base64 content plus mimeType.
Markdown.text is handled by the client's sanitized Markdown renderer.

Common variant values include Button `solid|outline|subtle|text|styled`,
Input `String|Number|Decimal|Money|Date|File|Password|OTP`,
FormSpinner `border|rotate`, MenuItem `header|divider`, and Tab
`default|pills|listGroup`. See [Controls](controls.md) for richer field/slot rules.
A builder property describes a definition; client support determines its visual
behavior. The class table is not a promise that every presentation refinement
has a distinct browser implementation.

### Table data contract

| Setting | Meaning |
| --- | --- |
| `valueMode = "none"` (default) | Display only; collected table value is null. |
| `valueMode = "cells"` | Map of exposed named cells/controls. |
| `valueMode = "rows"` | Array of row maps. |
| `valueMode = "mixed"` | `{ cells: {...}, rows: [...] }`. |
| `value` | Optional initial array of row maps. |
| `rowTemplate` | TableRowTemplate defining independent controls per data row. |
| `TableRow.data` | Separate JSON metadata; not rendered or automatically submitted. |

Column name binds a row field; cells match column definitions in order. Without
a template, the client creates text cells. Missing fields/null become empty;
map/array values become JSON text. Plain text cells return null when collected.
One control inside a cell receives/returns a direct value; multiple named controls
receive/return a map. Null clears their values.

A named table exposes cells through `table/cell`, then `table/cell/control`.
Static unnamed cells expose their named controls in the table scope. Generated
unnamed cells keep their control names local, allowing repeated template fields.
An unnamed table exposes static cell/control names in the containing scope.
Duplicate exposed names fail; fixed template cell names cannot repeat across rows.
Rows do not create Forms, tokens or independent requests; explicit nested Forms
keep their normal behavior.

`setValue` on a table replaces **all** body rows, including static rows/dividers,
but preserves columns, header, options and template. Null/[] clears it; each row
must be a map or null. Failed replacement data preserves existing rows and names.
Removed rows release their controls, listeners and nested Forms. Spans are the
application's responsibility; a default span of 1 is omitted from the DOM.
See [Tables](tables.md) for complete examples and row metadata behavior.

## Command functions

All functions below are package-root exports. They use the active
`context commands` installed by ordinary UI middleware. Apart from
`sendLongPoll`, they enqueue work and return null; they do not mutate browser
controls synchronously. A new view is applied before commands; accumulated
values are applied last, with the last write to a target winning.

| Function | Effect |
| --- | --- |
| `setValue(name, value)` | Accumulate value assignment; emit one final `values` command. |
| `set(name, control)` | Replace the named client Form's content; target must be a Form. |
| `invalid(name, message)` | Display validation feedback for a field/control. |
| `disable(name)`, `enable(name)` | Disable/enable a supported target. |
| `changeCaption(name, caption)` | Change target text/caption through the client control's caption behavior. |
| `redirect(url)` | Navigate/load a page through the client. |
| `setUrl(url)` | Update displayed URL/history without loading a page. |
| `showAlert(options)` | Show/replace an alert; options below. |
| `dismissAlert(name)` | Remove a named alert. |
| `showToast(toast, stack = null)` | Show a Toast, optionally in a named ToastStack. |
| `showDialog(dialog, keepPrev = false)` | Show a Dialog; null closes it. |
| `swapDialog()` | Exchange current and retained previous Dialog. |
| `activateTabItem(name)` | Activate the named TabItem. |
| `setProgress(name, min, max, value = null)` | Set a Progress range; null value is indeterminate. |
| `updateProgress(name, value, label = null)` | Update Progress value and optional label. |
| `setTimer(url, interval)` | One-shot form request after interval milliseconds. |
| `clearTimer(url)` | Cancel the timer for that URL. |
| `setInterval(url, interval)` | Repeated form requests; the client avoids overlap. |
| `clearInterval(url)` | Cancel the repeating timer for that URL. |
| `startLongPoll(url, key, cursor = null)` | Start a form-owned longpoll subscription. |
| `stopLongPoll(url, key)` | Stop the corresponding subscription. |
| `sendLongPoll(url, key)` | Publish the current command snapshot via context server; return publication Promise. |

`showAlert(options)` accepts name (optional), message, theme, place, and
closeButton (default true). Place is `{ name, position }`; position is `before`,
`after` or `inside`. Without place, the client places it inside the form.

With keepPrev=true, a Dialog retains the previous dialog and its state.
User dismissal invokes closeUrl, when supplied, using the dialog form.
`Toast.instant = true` selects timed dismissal; false leaves it until dismissed.
Form.spinner names a FormSpinner in the same Form or contains its definition.

Timer intervals must be positive finite milliseconds. URLs must be nonempty.
Longpoll keys contain 1–1024 UTF-8 bytes; cursor is null or a nonempty opaque
string. The client handles polling, cursor delivery and cancellation; the
server's Redis-backed longpoll infrastructure is configured separately.
Form content changes clear form-owned subscriptions/timers. Re-subscribe
explicitly if a replacement view still needs them.

`sendLongPoll` snapshots and **clears** commands before publication, even if
arguments, serialization or publication fail. Background code needs its own
`context commands = new ui/Commands()` and a suitable server context.
Names in the published commands are relative to each subscriber's Form.

### Row commands

| Function | Effect |
| --- | --- |
| `addRow(name, value = null)` | Append a data row. |
| `insertRow(name, beforeIndex, value = null)` | Insert before a row; beforeIndex may equal the row count to append. |
| `deleteRow(name, index)` | Remove an existing row. |
| `setRowValue(name, index, value)` | Assign cell values while keeping row metadata. |
| `setRowData(name, index, value)` | Replace metadata without replacing the controls. |
| `setCellValue(name, index, column, value)` | Set a cell by column name or definition index. |

Indices are zero based and must be valid nonnegative integers. Column indices
follow definitions, not visual span positions. A row value is a map or null.
Mixing a full `setValue` and row commands in one response means the final full
value assignment can overwrite the earlier row operations.

### Commands class

`new ui/Commands()` creates an empty accumulator. Its public methods are:

| Method | Result |
| --- | --- |
| `add(cmd)` | Append a command map with a nonempty type; merge explicit values commands. Return receiver. |
| `setValue(name, value)` | Accumulate by target name; return receiver. |
| `getCmds()` | Independent JSON-compatible snapshot, ordinary commands first and merged values last. Does not clear. |
| `clear()` | Clear ordinary commands and accumulated values; return receiver. |

Custom command types still require a corresponding client implementation.
Callbacks that emit commands must `capture commands` after the enclosing handler
binds `context commands`. Return asynchronous chains so middleware waits for them.

## Server integration

### configure(builder, options = null)

Register ordinary UI middleware, startup, and optional channels/templates; return
the supplied builder. Do not separately register the same middleware names or
POST `/` endpoint when using this helper.

| Option | Shape/default |
| --- | --- |
| `start` | `{ module, handler }`; defaults to the UI package's no-op start. |
| `ping` | Optional `{ path, module?, handler? }`; omit module/handler together for the default hook. |
| `error` | Optional `{ path, module?, handler? }`; omit module/handler together for the default hook. |
| `templates` | Array of `{ path, module, handler, auth?, default? }`. auth defaults to anonymous; at most one default=true. |

Module and handler are string references, resolved by Lango Server. Template and
channel paths must be exact absolute paths other than `/`. Template paths must
also have no trailing slash or parameters. Channels/templates must not collide.
Other option keys fail. Static serving is configured separately on the server.

### Middleware and hook exports

| Export | Purpose |
| --- | --- |
| `represent(output)` | Build a response with current Commands and optional view; protect form metadata. Use inside custom middleware before transaction commit. |
| `processHandlers(handler, path, input, localization = null)` | Ordinary UI handler wrapper; fresh Commands plus screen/i18n contexts. Resolve handler result and return response map. |
| `processStart(handler, path, input, localization = null)` | Bootstrap wrapper; set sessionId and advertise channels/templates. Hook return ignored. |
| `processPing(handler, path, input, localization = null)` | Keepalive wrapper; validate payload and use server token renewal. Hook return ignored. |
| `processClientError(handler, path, input, localization = null)` | Normalize/log a client technical report and call the hook. Hook return ignored. |
| `validateStartRoutes(routes)` | Startup validator for reserved UI lifecycle/template routes. |
| `start(input)`, `ping(input)`, `clientError(input)` | Default no-op hooks used by wrapper endpoints. |

The wrapper's handler is a callable supplied by Lango Server after module/handler
resolution. Application route configuration selects the named exported function.
Ordinary handlers receive raw input as their single argument. Authentication,
request/response/token/db contexts and worker execution remain server-owned.
Start, Ping and client-error hooks do **not** install a Commands context.

For direct XML registration:

| Middleware name | UI package handler | Validator |
| --- | --- | --- |
| `ui` | processHandlers | — |
| `ui-start` | processStart | validateStartRoutes |
| `ui-ping` | processPing | validateStartRoutes |
| `ui-error` | processClientError | validateStartRoutes |
| `ui-template` | processHandlers | validateStartRoutes |
| `ui-template-default` | processHandlers | validateStartRoutes |

Declare middleware with `module="@lango-project/lango-ui"`, then use its name as
the endpoint element. Each endpoint's module/handler selects the application hook
or page. Startup requires exactly one anonymous `ui-start` endpoint at `/`,
registered through a middleware with `bootstrap: true`. Managed HTTPS identity
is recovered from the live cookie; application guards restore current grants
without advancing password freshness. Update Server, UI and Client together.

### Templates and response protocol

GET/HEAD `/` serves static HTML. POST `/` starts a session and returns
`{ pingUrl, clientErrorUrl, templates, defaultTemplate }` with a signed
`x-lango-token` header. Missing optional channels/default template are null;
scoped templates form an array. A successful start always gets a new sessionId;
a valid supplied token retains clientId. Invalid supplied tokens are rejected.

A template handler returns a Form containing a child Form named `__content__`.
A default template applies to pages without a scoped match; a scoped template
matches descendant path segments, longest match first. `/admin` matches
`/admin/users`, not `/administrator`. Template endpoints themselves are reserved,
not navigable pages; `/layout` is a common default endpoint. `/` remains startup.

Ordinary UI responses contain `{ cmds: [...] }` and add `view` when the resolved
handler result is non-null. Exceptions produce the server error response, not
a partial successful UI reply. The client applies view, ordered commands, then
the accumulated values. An empty view and an absent view are different.
The server serializes the map; Lango UI does not render HTML.

Ping accepts an empty map with the page Bearer token. Successful processing
renews that token using the server TTL. Form state is not sent or renewed.
An omitted Ping channel disables client keepalive through this API.

Client reports accept source (`ui|window|promise`), code (ASCII letter followed by
letters/digits/underscores, maximum 64 characters), optional name (up to 256
characters), and count (default 1, range 1–100). Extra fields fail. The JSON size
limit is 2 KiB. Accepted reports return 202; quotas are 10/IP/minute and
1000/worker/minute. They contain bounded technical metadata, not form data or raw
stacks. See the [README](../README.md#ping-and-client-error-channels) for channel
payloads and error statuses.

## Context and localization classes

### Screen(mode = "wide")

A frozen viewport classification with readonly `narrow?` and `wide?` properties.
Ordinary UI and lifecycle wrappers provide `context screen`. Narrow applies
below 48rem; wide at or above it. The client reports the class on each request
through X-Lango-Screen. Missing/unrecognized hints default to wide. It is neither
a token claim nor an authorization input. Capture screen in callbacks if needed.

### Localization(options = null)

A worker-local translator selector and middleware adapter. Constructor options:

| Property | Meaning |
| --- | --- |
| `locale` | Default language; must be supported. |
| `fallbackLocale` | Translation fallback language. |
| `locales` | Nonempty array of distinct supported language tags; inferred from catalog keys plus default when omitted. |
| `catalogs` | Application-owned catalogs keyed by language. |
| `timeZone` | Explicit formatting time zone. |
| `currency` | Optional explicit formatting currency. |

Other options fail. Omitted locale/timezone follow Lango's translator defaults
(English and UTC). Catalog data is copied; immutable translators are reused.
Create the service in the module loaded by each worker, not only in bootstrap.

| Method | Contract |
| --- | --- |
| `select(headers = null, preferences = null)` | Return translator. Prefer explicit supported locale, then weighted Accept-Language, then default. timeZone/currency use explicit preferences or service defaults. |
| `processHandlers(handler, path, input)` | Ordinary UI wrapper using this service. |
| `processStart(handler, path, input)` | Localized startup wrapper. |
| `processPing(handler, path, input)` | Localized Ping wrapper. |
| `processClientError(handler, path, input)` | Localized report wrapper. |

Wrappers select preferences from token locale/timeZone/currency claims and request
headers and retain `context i18n` during handler and response conversion.
Without a service, the ordinary wrapper preserves the active i18n context.
Lango's `_()`, `createI18n`, `formatNumber` and `formatDate` are language-standard
functions, not UI package exports. Capture i18n in asynchronous callbacks.
See [Localization](localization.md) for registration and catalog examples.


See [Login and password confirmation](login.md) for the optional `needLogin` event and `loginSatisfied()` / `cancelLogin()` commands.


## Application navbar

NavBar is a top navigation bar. `home` is the application name, `icon` an optional
image URL, and `url` the brand link (default `/`). The brand is a link rather than
a document heading. `sticky=true` keeps the bar at the top while scrolling.
Place the bar before page content, typically in a shared template.

Use `add(new NavBarItem(...))` to attach items. Each item has `text`, an optional
image `icon`, and either a link `url` or child items added with `add()`. Menus
support one level only; combining a URL and child items is an error. NavBarItem
inherits directly from Control; the old `brand`, item `content`, and item-level
`placement`, `dark` and `translucent` settings are replaced by this API.

Below 48rem, links and search collapse behind the navigation toggle. At 48rem
and above they are visible. This rule does not depend on `sticky`. Long desktop
menus wrap. URL matching selects the most specific matching path, highlights
its parent menu, and closes open navigation after a location change. External
links are not selected as local pages. Menus support Escape and outside-click
closure; the navigation toggle exposes its expanded state to assistive tools.

Setting `search` to a handler URL adds a search field and button. Enter or the
button sends the containing form once, including the field named `search`
(or `searchName` when supplied). Typing does not send requests. The navbar does
not create a separate form; search names must be unique in their containing form.

The default background is `body-tertiary`. `background` accepts a Bootstrap
background name such as `primary`, or a CSS color such as `#e3f2fd`. `dark=true`
selects dark color mode independently of the background. Icons are decorative
1.5rem square images; their adjacent text provides the accessible label.


## Protected form state

`context formState` exposes `get(name)`, `set(name, value)`, `clear()` and
`snapshot()` for request-local JSON metadata. `Form.formState` accepts an initial
map for a new explicit form. UI middleware converts this into a sealed string in
views/commands. Missing initial state means an empty independent child scope.
Metadata travels outside `input` and remains unchanged across JWT renewals.
Authorization always uses current token/DB information. State binds to the
client/session/user/grant; changed identities clear older state. Replaying an old
state packet is possible, so use business-level version and idempotency checks.
Broadcast longpoll commands cannot initialize protected Form.formState maps.


### Suspended-page recovery

Startup includes `recoveryUrl` when `ui-ping` middleware is marked `recovery: true`.
`configure()` adds this flag to its Ping middleware. A custom Ping handler must
rebuild current identity/policies from existing database records without creating
accounts or refreshing password age. The default no-op handler cannot restore
application-specific claims. Recovery preserves the signed page sessionId;
normal Start continues to create a new one. See Server's session-recovery protocol.
