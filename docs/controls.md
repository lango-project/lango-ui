# Control catalog

These classes construct renderer-independent UI definitions for Lango Client.
Rendering, DOM ids, event wiring, value collection and visual behavior belong to
the client. Bootstrap is the initial renderer target.

All 51 classes are exported from `@lango-project/lango-ui` and its `/controls`
subpath. Maintained implementations live in `src/controls.lango`.

## Property-based API

Wire `type` identifiers use lowerCamelCase: `Button` emits `button`,
`TableHeader` emits `tableHeader`, and `FormSpinner` emits `formSpinner`.
Public class names remain the constructors shown below. Match wire identifiers
exactly when registering client control types.

Each class declares its own public properties and explicitly adds them to its
map definition. Use ordinary property assignment:

```lango
import js "@lango-project/lango-ui" as ui

save = new ui/Button("Save", "/orders/save")
save.name = "save"
save.icon = "save"
save.variant = "outline"
save.border = "pill"
save.theme = "Primary"
save.disabled = false
```

Most constructors accept an optional logical name. Button accepts `caption` and
`url`; assign `button.name` when command targeting is needed. Form accepts
`inheritedNames` as its second argument. Public properties are inherited;
Button extends Control, not Field. It starts an action and has no field value,
required flag or readonly state. Named value carriers use Value or another Field.

`configure(map)` and `setOption(name, value)` are convenience setters for declared
public properties and return the receiver. Unknown fields are errors, including
properties meaningful only on a different control class. There is no generic
options store. `name` and `inheritedNames` use their constructors or direct
properties; collections use `add(control)`. `type` is a wire discriminator and
cannot be assigned as an option. Underscore-prefixed and prototype-related option
names are reserved. Client-side visual validation and field coercion remain
outside this package.

## Conversion and cloning

`toMap()` returns an independent plain definition map. Nested controls in slots,
arrays and maps are recursively converted. Optional null/unset properties are
omitted; false, zero and empty strings are preserved. Null entries inside data
maps and arrays are preserved. Child collections are always arrays, including
when empty. Names are checked when converting or cloning.

`toJSON()` returns a JSON **string** by encoding `toMap()`. For JavaScript callers,
`JSON.stringify(control.toMap())` is equivalent. Do not pass a Control directly
to `JSON.stringify`: JavaScript calls its `toJSON` hook automatically and then
encodes that returned string a second time. UI middleware and command snapshots
convert controls to plain maps before the server serializes the response.
Handlers still return Control instances normally.

`clone(name = null)` preserves the concrete class, copies public property values
and recursively clones controls in slots, maps, arrays and collection children.
Null preserves the original name; names in the copied subtree remain unchanged.
Data is copied independently. Other custom objects can supply `toMap()` (preferred)
or `toJSON()` to describe their data representation. Ordinary public fields are
copied when neither conversion exists. Arbitrary injected fields are not part of
a control's explicit wire definition.

Cycles fail with `UI definition contains a cycle` in conversion or cloning.
Shared objects in separate acyclic branches are allowed and copied independently.
Traversal guards are cleared on failure, allowing corrected definitions to be
reused. Supported payloads are serializable data; functions and other unsupported
primitive values are rejected. Nonfinite JavaScript numbers become null.

## Declared properties by class

Each row lists fields introduced by that class; also include its ancestors' fields.

| Class | Wire type | Base | Own public properties |
| --- | --- | --- | --- |
| Control | `control` | — | `name`, `theme`, `style`, `aria`, `width`, `height` |
| Container | `container` | Control | `fluid` |
| Form | `form` | Control | `formState`, `inheritedNames`, `spinner` |
| Text | `text` | Control | `text`, `typography`, `font`, `lists` |
| Field | `field` | Control | `value`, `label`, `description`, `disabled`, `readonly`, `size`, `disableAutoComplete`, `required` |
| Button | `button` | Control | `variant`, `icon`, `caption`, `url`, `border`, `tag`, `dismiss`, `disabled`, `size` |
| Value | `value` | Field | — |
| Input | `input` | Field | `variant`, `width`, `maxLength`, `lines`, `placeholder`, `url`, `icon`, `min`, `max`, `multiMonth`, `firstWeekDay`, `button`, `inline`, `format`, `length`, `characters`, `maxBytes`, `accept` |
| Row | `row` | Control | `gap` |
| Col | `col` | Control | `grow` |
| Table | `table` | Control | `valueMode`, `rowTemplate`, `value`, `stripedRows`, `stripedColumns`, `hoverableRows`, `small`, `caption`, `border` |
| TableHeader | `tableHeader` | Control | — |
| TableRow | `tableRow` | Control | `url`, `data` |
| TableRowTemplate | `tableRowTemplate` | TableRow | `url`, `data` |
| TableCol | `tableCol` | Control | `caption`, `width`, `colSpan`, `resize` |
| TableCell | `tableCell` | Control | `rowSpan`, `colSpan`, `verticalAlignment`, `horizontalAlignment`, `url` |
| TableDivider | `tableDivider` | Control | — |
| Image | `image` | Control | `content`, `url`, `mimeType`, `fluid`, `caption` |
| Markdown | `markdown` | Control | `text` |
| FormSpinner | `formSpinner` | Control | `status`, `variant` |
| Checkbox | `checkbox` | Field | `indeterminate` |
| Radio | `radio` | Field | `options`, `selectedIndex` |
| RadioOption | `radioOption` | Control | `value`, `label`, `enabled` |
| Switch | `switch` | Field | `width` |
| Range | `range` | Field | `min`, `max`, `steps`, `bubble`, `ticks` |
| InputGroup | `inputGroup` | Control | — |
| Select | `select` | Field | `options`, `url` |
| Chip | `chip` | Field | `icon`, `button`, `active` |
| ComboBox | `comboBox` | Field | `options`, `multi` |
| Accordion | `accordion` | Control | `small`, `gap`, `multi`, `url` |
| AccordionItem | `accordionItem` | Control | `opened`, `summary`, `body`, `value` |
| Alert | `alert` | Control | `message`, `closeButton` |
| Avatar | `avatar` | Control | `size`, `content`, `status` |
| Badge | `badge` | Control | `text` |
| Breadcrumb | `breadcrumb` | Control | `divider` |
| BreadcrumbItem | `breadcrumbItem` | Control | `url`, `text` |
| Toolbar | `toolbar` | Control | — |
| Card | `card` | Control | `image`, `translucent`, `imageLocation`, `horizontal`, `header`, `footer`, `body`, `title`, `subTitle`, `text`, `buttons` |
| CardGroup | `cardGroup` | Control | — |
| Dialog | `dialog` | Control | `closeUrl`, `title`, `body`, `footer`, `dark`, `scrollable`, `size`, `blur` |
| ListGroup | `listGroup` | Control | `activeIndex`, `flush`, `numbered`, `horizontal` |
| ListGroupItem | `listGroupItem` | Control | `content`, `url` |
| Menu | `menu` | Control | `label`, `dark`, `translucent` |
| MenuItem | `menuItem` | Control | `variant`, `url`, `label`, `icon`, `description` |
| Nav | `nav` | Control | `alignment`, `overflow` |
| NavItem | `navItem` | Control | `url`, `active`, `content`, `keepVisible` |
| NavBar | `navBar` | Control | `home`, `url`, `icon`, `sticky`, `search`, `searchName`, `background`, `dark`, `translucent` |
| NavBarItem | `navBarItem` | Control | `icon`, `text`, `url`, `active` |
| Progress | `progress` | Control | `min`, `max`, `value`, `width`, `striped`, `animatedStripe` |
| Tab | `tab` | Control | `active`, `variant`, `vertical` |
| TabItem | `tabItem` | Control | `label`, `content` |
| Toast | `toast` | Control | `header`, `body`, `translucent`, `instant`, `position` |
| ToastStack | `toastStack` | Control | — |

`style` is presentation data; `aria` can contain `label` and `description`.
They are ordinary maps. Themes are `Default`, `Primary`, `Success`, `Danger`,
`Warning`, `Info` and `Secondary`. Values retain their JSON representation.

## Collections and rich content

`add(control)` accepts a Control and returns the owning control. The client validates
the detailed structure, for example which table parts belong under which node.

| Classes | Wire collection |
| --- | --- |
| Container, Row, Col, Form, Table, TableHeader, TableRow, TableCell, InputGroup | `controls` |
| Accordion, Breadcrumb, Toolbar, ListGroup, Menu, Nav, NavBar, NavBarItem, Tab | `items` |
| CardGroup | `cards` |
| MenuItem | `subItems` |
| ToastStack | `toasts` |

These collections cannot be replaced through `configure` or `setOption`.
Control-valued fields include Card header/body/footer/buttons, Dialog body/footer,
TabItem content, AccordionItem summary/body and Button caption. Values may also
be maps or text where supported by the renderer. No HTML or CSS class is generated
by the server-side builders.

```lango
heading = new ui/Text()
heading.text = "Order"
card = new ui/Card("order")
card.header = heading
card.buttons = [save]
copy = card.clone("copy")
wire = copy.toMap()
```

Names are logical UI addresses, independent of DOM ids. Slashes address nested
form scopes. Client-generated ids link buttons, tabs and other related elements.

## Variants and field content

Use `variant` for descriptions that informally call an option "type":

| Class | Variant examples |
| --- | --- |
| Button | `styled`, `solid`, `outline`, `subtle`, `text` |
| FormSpinner | `border`, `rotate` |
| Input | `String`, `Number`, `Decimal`, `Money`, `Date`, `File`, `Password`, `OTP` |
| MenuItem | `header`, `divider` |
| Tab | `default`, `pills`, `listGroup` |

For OTP, `characters` specifies `numeric`, `alpha` or `alphanumeric`. Date inputs
use min/max, range value, multiMonth, firstWeekDay, button, inline and format.
Change debouncing, date picking, file handling and password strength are client
work. Checkbox values may be true, false or null; indeterminate presentation is
also available. InputGroup holds adjacent controls such as an input and button.

Select accepts an optional `url`. Changing the selection sends the owning form to
that URL immediately. Programmatic `setValue` calls remain silent; disabled or
readonly selects do not send changes. Without `url`, selection only changes the
field value.

Radio options accept RadioOption instances or value/label maps. Select uses
value/label maps. ComboBox uses value/control maps; a null option value represents
a non-selectable group. With `multi = true`, its selected value is an array.
Selections with action URLs and navigation behavior are interpreted by the client.

Table uses TableCol metadata, TableHeader/TableRow/TableCell and TableDivider.
Border settings can be a map with color and width, together with border flags.
Responsive layout uses wrapping Rows and font-relative Col widths. Image uses URL or
base64 content and mimeType. Text carries typography/font/list metadata; Markdown
carries Markdown text. These properties define content without rendering it.

## Commands and deferred controls

`showDialog`, `showToast`, `set` and other control-bearing commands use the same
map conversion as normal views. `showAlert` accepts an options map containing
message, theme, placement and close-button settings. Progress, tab selection,
timers and longpoll commands retain their existing APIs.

Carousel, Drawer, Pagination, Placeholder, Popover, ScrollSpy, Stepper and Tooltip
remain outside this catalog. Editable-Chip behavior is also deferred.

`rowSpan` belongs to TableCell, alongside `colSpan`; it is not a TableRow
property. NavItem and NavBarItem accept `url`. Browser renderers
can use that address to create a native link and determine active navigation
from the current URL.


ComboBox option maps may include an explicit `url` alongside `value` and
`control`. Only this URL requests an action after user selection; string values
remain data. Null-valued options are nonselectable groups. Programmatic value
updates do not trigger option actions.

Chip `value` is its fixed payload. `active` defines its initial selection state;
the client returns the payload while active and null otherwise. `button` is a
separate Button definition. Avatar `content` accepts text or passive controls;
use Image for an image avatar.

Form `spinner` can name a FormSpinner in the same Form or contain a FormSpinner
definition. `status` is the loading text and `variant` is `border` or `rotate`.
An omitted setting leaves the renderer's default waiting indicator in use.


Advanced Input wire values:

- Date uses `{ start, end }` with ISO calendar strings (`YYYY-MM-DD`) or null
  endpoints. The client does not convert them through a time zone. Its `format`
  controls display only; an options map can also select a locale/calendar labels.
- OTP preserves text and leading zeroes; `length` and `characters` constrain its
  code alphabet and length. Application validation handles incomplete codes.
- File returns null or `{ name, mimeType, size, content }`, where content is
  base64 and size is the original byte count. `maxBytes` defaults to 1048576;
  `accept` is a browser chooser hint. Programmatic values can only clear it.
  The server body limit must include base64 expansion and the rest of the Form.
- Number/Decimal/Money accept a `format` options map with locale and
  Intl.NumberFormat options. Display rounding does not change the returned raw
  number/decimal text. Currency is explicitly supplied, never inferred.


### Table creation helpers

`Table.addCol(options = {})` takes a map with optional `name`, `caption`, and
`width` fields, creates and attaches a `TableCol`, and returns it. Other TableCol
options such as `colSpan` and `resize` can be included in the same map. Width
defaults to `-1`, leaving sizing to the browser; other
positive widths are character units (`ch`), including fractional values. Column captions generate a header when no explicit
`TableHeader` is supplied. An explicit header takes precedence.
`Table.addRow(name = null)` and `TableHeader.addRow(name = null)` create and attach
a `TableRow` and return it. `TableRow.addCell(name = null)` creates and attaches
a `TableCell` and returns it. Names are optional. Configure the returned control
directly or with `configure()`. Existing `add(control)` remains available when
adding controls constructed separately; it returns the parent container.

```lango
table = new ui/Table("orders")
col = table.addCol({
    name: "amount"
    caption: "Amount"
    width: 4
})
row = table.addRow("first")
cell = row.addCell("total")
cell.colSpan = 2
cell.add(new ui/Text("amount"))
```


## Dimensions and responsive layout

Every Control accepts optional `width` and `height`. Positive widths use CSS
`ch` (the current font's zero-glyph advance); positive heights use CSS `lh`
(the current line height). Fractional values are accepted. Omitted, null, or `-1`
means automatic sizing. `width` is a preferred size bounded by available space;
height remains content-driven unless explicitly supplied. Existing Input `lines`
still sets textarea rows. Font units do not imply an exact number of visible
characters in a proportional font. Table column widths use the same `ch` rule.

Row `gap` is `small`, `normal` (default), or `large`. On wide viewports, Col
children share a flex row and wrap when their preferred widths do not fit.
A Col with an explicit width defaults to `grow: false`; without a width it
defaults to `grow: true` and shares remaining space. Explicit `grow` is boolean.
Below 48rem, direct Col children stack and fill their Row. At 48rem and above,
the wide layout applies, regardless of device type or orientation. Rows can nest.

UI middleware establishes a readonly request-scoped `context screen` for normal,
Start, Ping, and client-error handlers. `screen.narrow?` and `screen.wide?` reflect
the client's `X-Lango-Screen: narrow|wide` header at request time. Missing or
unrecognized values default to wide for older/non-browser clients. This hint
must not be used for authorization. Capture `screen` in asynchronous callbacks
when needed. It is neither a JWT claim nor persistent session state.

```lango
home(input)
    context screen
    row = new ui/Row()
    row.gap = "normal"
    col = new ui/Col()
    col.width = 30
    col.grow = true
    row.add(col)
    if screen.narrow?
        col.add(new ui/Text("compact"))
    return row
```


Container is an independent layout control inheriting directly from Control.
No Table, Form, Row, Col or other control inherits from Container. Its `add`,
`clone` and `toMap` methods manage its own child collection.

`fluid` is boolean and defaults to false. False uses Bootstrap `.container`
(centered, with responsive maximum widths); true uses `.container-fluid`
(full available parent width). It does not create a Form, token or name scope.
Children remain owned by the enclosing Form. Its logical name is an ordinary
command target, not a prefix for descendant names.

The browser shell's `#app` mount has no fixed container class. Applications
choose their own Container placement; generated UI applications put their
initial controls in a bounded Container. The 48rem narrow/wide classification
and Row/Col wrapping rules remain independent of Bootstrap container widths.

```lango
layout = new ui/Container()
layout.fluid = true
row = new ui/Row()
layout.add(row)
```

Data binding, row templates, value modes, scopes and incremental row commands are
described in [Tables](tables.md).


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


`ListGroupItem` is an optional explicit item wrapper for ListGroup. Its `content`
accepts text or controls; its optional `url` creates a same-origin navigation
link. Omit `url` for passive headings and use `style` for their appearance.
Linked content must not contain nested interactive controls. Existing ListGroup
items containing ordinary controls remain supported.

### Collapse

`Collapse(name)` has independent `header` and `body` content slots, `opened`,
`url`, `expandLabel`, and `collapseLabel`. The header may contain interactive
controls: a separate native toggle owns the expanded state. `getValue()` on the
client returns that state. Opening calls the optional same-origin URL with the
owning form; closing and programmatic state changes do not send requests.
Several panels may be open independently. Labels name the toggle for assistive
technology; its controlled region follows `aria-expanded` and `aria-controls`.

`togglePosition` accepts `start` or `end` (default). `start` places the toggle
before the header in DOM order, preserving the visual keyboard navigation order.
