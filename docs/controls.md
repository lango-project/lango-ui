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

save = new ui/Button("save")
save.caption = "Save"
save.icon = "save"
save.variant = "outline"
save.border = "pill"
save.theme = "Primary"
save.url = "/orders/save"
save.disabled = false
```

Constructors accept an optional logical name. Form additionally accepts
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
maps and arrays are preserved. Container collections are always arrays, including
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
| Control | `control` | — | `name`, `theme`, `style`, `aria` |
| Container | `container` | Control | — |
| Form | `form` | Container | `inheritedNames`, `spinner` |
| Text | `text` | Control | `text`, `typography`, `font`, `lists` |
| Field | `field` | Control | `value`, `label`, `description`, `disabled`, `readonly`, `size`, `disableAutoComplete`, `required` |
| Button | `button` | Control | `variant`, `icon`, `caption`, `url`, `border`, `tag`, `dismiss`, `disabled`, `size` |
| Value | `value` | Field | — |
| Input | `input` | Field | `variant`, `width`, `maxLength`, `lines`, `placeholder`, `url`, `icon`, `min`, `max`, `multiMonth`, `firstWeekDay`, `button`, `inline`, `format`, `length`, `characters`, `maxBytes`, `accept` |
| Row | `row` | Container | — |
| Col | `col` | Container | `width` |
| Table | `table` | Container | `stripedRows`, `stripedColumns`, `hoverableRows`, `small`, `caption`, `border` |
| TableHeader | `tableHeader` | Container | — |
| TableRow | `tableRow` | Container | `url` |
| TableCol | `tableCol` | Control | `caption`, `width`, `colSpan`, `resize` |
| TableCell | `tableCell` | Container | `rowSpan`, `colSpan`, `verticalAlignment`, `horizontalAlignment`, `url` |
| TableDivider | `tableDivider` | Control | — |
| Image | `image` | Control | `content`, `url`, `mimeType`, `fluid`, `caption` |
| Markdown | `markdown` | Control | `text` |
| FormSpinner | `formSpinner` | Control | `status`, `variant` |
| Checkbox | `checkbox` | Field | `indeterminate` |
| Radio | `radio` | Field | `options`, `selectedIndex` |
| RadioOption | `radioOption` | Control | `value`, `label`, `enabled` |
| Switch | `switch` | Field | `width` |
| Range | `range` | Field | `min`, `max`, `steps`, `bubble`, `ticks` |
| InputGroup | `inputGroup` | Container | — |
| Select | `select` | Field | `options` |
| Chip | `chip` | Field | `icon`, `button`, `active` |
| ComboBox | `comboBox` | Field | `options`, `multi` |
| Accordion | `accordion` | Container | `small`, `gap`, `multi`, `url` |
| AccordionItem | `accordionItem` | Control | `opened`, `summary`, `body`, `value` |
| Alert | `alert` | Control | `message`, `closeButton` |
| Avatar | `avatar` | Control | `size`, `content`, `status` |
| Badge | `badge` | Control | `text` |
| Breadcrumb | `breadcrumb` | Container | `divider` |
| BreadcrumbItem | `breadcrumbItem` | Control | `url`, `text` |
| Toolbar | `toolbar` | Container | — |
| Card | `card` | Control | `image`, `translucent`, `imageLocation`, `horizontal`, `header`, `footer`, `body`, `title`, `subTitle`, `text`, `buttons` |
| CardGroup | `cardGroup` | Container | — |
| Dialog | `dialog` | Control | `closeUrl`, `title`, `body`, `footer`, `dark`, `scrollable`, `size`, `blur` |
| ListGroup | `listGroup` | Container | `activeIndex`, `flush`, `numbered`, `horizontal` |
| Menu | `menu` | Container | `label`, `dark`, `translucent` |
| MenuItem | `menuItem` | Container | `variant`, `url`, `label`, `icon`, `description` |
| Nav | `nav` | Container | `alignment`, `overflow` |
| NavItem | `navItem` | Control | `url`, `active`, `content`, `keepVisible` |
| NavBar | `navBar` | Container | `brand` |
| NavBarItem | `navBarItem` | NavItem | `dark`, `translucent`, `placement` |
| Progress | `progress` | Control | `min`, `max`, `value`, `width`, `striped`, `animatedStripe` |
| Tab | `tab` | Container | `active`, `variant`, `vertical` |
| TabItem | `tabItem` | Control | `label`, `content` |
| Toast | `toast` | Control | `header`, `body`, `translucent`, `instant`, `position` |
| ToastStack | `toastStack` | Container | — |

`style` is presentation data; `aria` can contain `label` and `description`.
They are ordinary maps. Themes are `Default`, `Primary`, `Success`, `Danger`,
`Warning`, `Info` and `Secondary`. Values retain their JSON representation.

## Collections and rich content

`add(control)` accepts a Control and returns the container. The client validates
the detailed structure, for example which table parts belong under which node.

| Classes | Wire collection |
| --- | --- |
| Container, Row, Col, Form, Table, TableHeader, TableRow, TableCell, InputGroup | `controls` |
| Accordion, Breadcrumb, Toolbar, ListGroup, Menu, Nav, NavBar, Tab | `items` |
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

Radio options accept RadioOption instances or value/label maps. Select uses
value/label maps. ComboBox uses value/control maps; a null option value represents
a non-selectable group. With `multi = true`, its selected value is an array.
Selections with action URLs and navigation behavior are interpreted by the client.

Table uses TableCol metadata, TableHeader/TableRow/TableCell and TableDivider.
Border settings can be a map with color and width, together with border flags.
Responsive layout uses Col width in the twelve-column grid. Image uses URL or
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
property. NavItem and its NavBarItem subclass accept `url`. Browser renderers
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
numeric widths are pixels. Column captions generate a header when no explicit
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
    width: 160
})
row = table.addRow("first")
cell = row.addCell("total")
cell.colSpan = 2
cell.add(new ui/Text("amount"))
```
