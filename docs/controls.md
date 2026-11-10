# Control catalog

These classes construct renderer-independent UI definitions for Lango Client.
Rendering, DOM ids, event wiring, value collection and visual behavior belong to
the client. Bootstrap is the initial renderer target.

All 51 classes are exported from `@lango-project/lango-ui` and its `/controls`
subpath. Maintained implementations live in `src/controls.lango`.

## Property-based API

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

| Class | Base | Own public properties |
| --- | --- | --- |
| Control | — | `name`, `theme`, `style`, `aria` |
| Container | Control | — |
| Form | Container | `inheritedNames`, `spinner` |
| Text | Control | `text`, `typography`, `font`, `lists` |
| Field | Control | `value`, `label`, `description`, `disabled`, `readonly`, `size`, `disableAutoComplete`, `required` |
| Button | Control | `variant`, `icon`, `caption`, `url`, `border`, `tag`, `dismiss`, `disabled`, `size` |
| Value | Field | — |
| Input | Field | `variant`, `width`, `maxLength`, `lines`, `placeholder`, `url`, `icon`, `min`, `max`, `multiMonth`, `firstWeekDay`, `button`, `inline`, `format`, `length`, `characters` |
| Row | Container | — |
| Col | Container | `width` |
| Table | Container | `stripedRows`, `stripedColumns`, `hoverableRows`, `small`, `caption`, `border` |
| TableHeader | Container | — |
| TableRow | Container | `rowSpan`, `url` |
| TableCol | Control | `width`, `colSpan`, `resize` |
| TableCell | Container | `colSpan`, `verticalAlignment`, `horizontalAlignment`, `url` |
| TableDivider | Control | — |
| Image | Control | `content`, `url`, `mimeType`, `fluid`, `caption` |
| Markdown | Control | `text` |
| FormSpinner | Control | `status`, `variant` |
| Checkbox | Field | `indeterminate` |
| Radio | Field | `options`, `selectedIndex` |
| RadioOption | Control | `value`, `label`, `enabled` |
| Switch | Field | `width` |
| Range | Field | `min`, `max`, `steps`, `bubble`, `ticks` |
| InputGroup | Container | — |
| Select | Field | `options` |
| Chip | Field | `icon`, `button`, `active` |
| ComboBox | Field | `options`, `multi` |
| Accordion | Container | `small`, `gap`, `multi`, `url` |
| AccordionItem | Control | `opened`, `summary`, `body`, `value` |
| Alert | Control | `message`, `closeButton` |
| Avatar | Control | `size`, `content`, `status` |
| Badge | Control | `text` |
| Breadcrumb | Container | `divider` |
| BreadcrumbItem | Control | `url`, `text` |
| Toolbar | Container | — |
| Card | Control | `image`, `translucent`, `imageLocation`, `horizontal`, `header`, `footer`, `body`, `title`, `subTitle`, `text`, `buttons` |
| CardGroup | Container | — |
| Dialog | Control | `closeUrl`, `title`, `body`, `footer`, `dark`, `scrollable`, `size`, `blur` |
| ListGroup | Container | `activeIndex`, `flush`, `numbered`, `horizontal` |
| Menu | Container | `label`, `dark`, `translucent` |
| MenuItem | Container | `variant`, `url`, `label`, `icon`, `description` |
| Nav | Container | `alignment`, `overflow` |
| NavItem | Control | `active`, `content`, `keepVisible` |
| NavBar | Container | `brand` |
| NavBarItem | NavItem | `dark`, `translucent`, `placement` |
| Progress | Control | `min`, `max`, `value`, `width`, `striped`, `animatedStripe` |
| Tab | Container | `active`, `variant`, `vertical` |
| TabItem | Control | `label`, `content` |
| Toast | Control | `header`, `body`, `translucent`, `instant`, `position` |
| ToastStack | Container | — |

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
