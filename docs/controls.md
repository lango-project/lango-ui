# Control catalog

These builders construct JSON view definitions for Lango Client. Rendering,
event wiring, value collection and visual behavior belong to the client.
Bootstrap is the initial renderer target. The definitions keep control names
and options independent of DOM ids and CSS implementation details.

All classes are exported from `@lango-project/lango-ui` and its `/controls`
subpath. Maintained implementations live together in `src/controls.lango`.

## Common builder API

Construct a control with an optional logical name. `Form` additionally accepts
an `inheritedNames` array as its second argument.

```lango
import js "@lango-project/lango-ui" as ui

save = new ui/Button("save")
save.configure({
    caption: "Save"
    variant: "outline"
    theme: "Primary"
    url: "/orders/save"
})
```

`configure(options)` and `setOption(name, value)` return the control. Options
are retained in the JSON definition, including nested maps, arrays and control
objects. Input values retain their JSON representation; the UI server does not
coerce field values or apply browser validation.

`type` is the control discriminator, for example `Button` or `Input`. Use
`variant` for options called "type" in informal control descriptions:

| Control | `variant` examples |
| --- | --- |
| Button | `styled`, `solid`, `outline`, `subtle`, `text` |
| FormSpinner | `border`, `rotate` |
| Input | `String`, `Number`, `Decimal`, `Money`, `Date`, `File`, `Password`, `OTP` |
| MenuItem | `header`, `divider` |
| Tab | `default`, `pills`, `listGroup` |

For an OTP input, `characters` describes `numeric`, `alpha` or `alphanumeric`
input, while `variant` remains `OTP`. These are definition fields; the renderer
interprets the options it supports. The builder forwards additional options.

`name`, `type`, `controls` and `inheritedNames` are structural fields. Set names
through the constructor or public `name` property and inherited names through
the Form constructor/property. Populate a collection through `add(control)`.
Its own list field is also reserved against replacement through `setOption` or
`configure`. Each item passed to `add` must be a Control instance. It returns
the container, allowing repeated `add` calls.

`toJSON()` returns a definition snapshot. Native `JSON.stringify(control)`
invokes it automatically. `clone(name = null)` keeps the concrete class and
copies options, children and controls in nested option slots independently.
Null preserves the original name. Names inside a cloned subtree are retained.
Other custom objects follow their JSON representation when cloned.

Cycles through containers or control-valued slots fail with
`UI definition contains a cycle` during serialization or cloning. Cyclic option
maps also fail cloning. A shared child in separate acyclic branches is allowed;
cloning copies each branch independently. Traversal guards are cleared on failure
so correcting a definition allows it to be reused.

## Layout and tables

| Classes | Child field | Options and content |
| --- | --- | --- |
| Control | — | Base definition; common appearance and metadata options |
| Container, Row, Col | `controls` | Layout children; Col may specify `width` in the twelve-column grid |
| Form | `controls` | Value submission boundary, `inheritedNames`, `spinner` |
| Table | `controls` | TableCol metadata, headers, rows and dividers; `stripedRows`, `stripedColumns`, `hoverableRows`, `small`, `caption`, border options |
| TableHeader | `controls` | Header rows |
| TableRow | `controls` | Cells; row click `url` and `rowSpan` metadata |
| TableCell | `controls` | Rich cell content; `colSpan`, alignment and click `url` |
| TableCol | — | Column `width`, `colSpan`, `resize` |
| TableDivider | — | Row divider metadata |

Table parts remain explicit controls in the `controls` tree. Collection entries
are Control instances; the renderer validates the relevant table structure.
Border settings can be represented as a map with `color` and `width`, along
with the desired border flags.

```lango
headerText = new ui/Text()
headerText.configure({
    text: "Name"
    typography: "strong"
})
headerCell = new ui/TableCell()
headerCell.add(headerText)
headerRow = new ui/TableRow()
headerRow.add(headerCell)
header = new ui/TableHeader()
header.add(headerRow)
table = new ui/Table("people")
table.add(header)
```

## Fields

`Field` extends Control. `Input`, `Value`, `Button`, `Checkbox`, `Radio`,
`Switch`, `Range`, `Select`, `Chip` and `ComboBox` extend Field. Shared option
names include `value`, `label`, `theme`, `description`, `disabled`, `readonly`,
`size`, `disableAutoComplete` and `required`. Accessibility metadata can use an
`aria` map with `label` and `description`; floating-label presentation remains
a renderer option.

| Classes | Options and content |
| --- | --- |
| Value | Invisible value carrier |
| Input | `variant`, `width`, `maxLength`, `lines`, `placeholder`, change `url`, `icon` |
| Checkbox | Boolean/null `value` and `indeterminate` |
| Radio | `options`, `selectedIndex`, `value` |
| RadioOption | `value`, `label`, `theme`, `enabled` |
| Switch | Boolean `value`, `width` |
| Range | `value`, `min`, `max`, `steps`, `bubble`, value/label `ticks` |
| Select | Value/label `options` |
| Button | `url`, `caption` (text or a control), `variant`, `border`, logical target `tag`, `dismiss` |
| Chip | `icon`, `button`, `active` |
| ComboBox | Value/control `options`, `value`, `multi` |
| FormSpinner | `status`, `variant` |

`InputGroup` is a Container with a `controls` array for adjacent inputs and
buttons. Date input options can include `min`, `max`, range `value`, `multiMonth`,
`firstWeekDay`, `button`, `inline` and `format`. OTP options include `length`
and `characters`. Client-side change debouncing, date picking, file transfer
and password strength handling are renderer/client work.

Radio options may be RadioOption instances or ordinary value/label maps.
Select options use value/label maps. ComboBox options use value/control maps;
a null value describes a non-selectable group, and `multi` allows an array
value. Application navigation/action metadata can include a `url`.

```lango
label = new ui/Text()
label.configure({
    text: "Product group"
})
product = new ui/Card()
product.configure({
    title: "Example product"
})
options = []
options.add({
    value: null
    control: label
})
options.add({
    value: 42
    control: product
})
picker = new ui/ComboBox("product")
picker.configure({
    options: options
    multi: true
    value: [42]
})
```

## Content and collections

| Classes | Child field | Options and content |
| --- | --- | --- |
| Text | — | `text`, typography, font and list metadata |
| Markdown | — | Markdown `text` |
| Image | — | URL or base64 content, `mimeType`, `fluid`, `caption` |
| Accordion | `items` | AccordionItem entries; `small`, `gap`, `multi`, toggle `url` |
| AccordionItem | — | `opened`, `summary`, `body`, `theme`, `value` |
| Alert | — | `theme`, `message`, `closeButton` |
| Avatar | — | `size`, `content`, `status` |
| Badge | — | `theme`, `text` |
| Breadcrumb | `items` | BreadcrumbItem entries, `divider` |
| BreadcrumbItem | — | `url`, `text` |
| Toolbar | `items` | Buttons or other controls |
| Card | — | `image`, `theme`, `translucent`, `imageLocation`, `horizontal`, `header`, `footer`, `body`, `title`, `subTitle`, `text`, `buttons` |
| CardGroup | `cards` | Card entries |
| Dialog | — | `closeUrl`, `title`, `body`, `footer`, `dark`, `scrollable`, `size`, `blur` |
| ListGroup | `items` | Content controls; `activeIndex`, `flush`, `numbered`, `horizontal` |
| Menu | `items` | MenuItem entries; `label`, `theme`, `dark`, `translucent` |
| MenuItem | `subItems` | Nested MenuItem entries; `variant`, `url`, `label`, `theme`, `icon`, `description` |
| Nav | `items` | NavItem entries; `alignment`, `overflow` |
| NavItem | — | `active`, `content`, `keepVisible` |
| NavBar | `items` | NavBarItem entries; `brand` |
| NavBarItem | — | NavItem options plus theme and placement metadata |
| Progress | — | `min`, `max`, `value`, `width`, `theme`, `striped`, `animatedStripe` |
| Tab | `items` | TabItem entries; `active`, `variant`, `vertical` |
| TabItem | — | `label`, logical `name`, `content` |
| Toast | — | `theme`, `header`, `body`, `translucent`, `instant`, `position` |
| ToastStack | `toasts` | Toast entries |

Named controls and item names remain logical addresses. DOM references for
buttons, tabs and related controls are assigned by the client. Theme names from
the design are `Default`, `Primary`, `Success`, `Danger`, `Warning`, `Info` and
`Secondary`; they are passed as ordinary option values.

Control-valued slots such as Card `body`, TabItem `content`, AccordionItem
`summary` and Dialog `footer` accept control objects. `showDialog`, `showToast`
and the other command functions serialize those definitions through the same
snapshot mechanism as normal views. Dynamic `showAlert` uses its options map
with `message`, `theme`, placement and close-button settings.

Carousel, Drawer, Pagination, Placeholder, Popover, ScrollSpy, Stepper and
Tooltip remain outside this catalog. The unresolved editable-Chip behavior is
also separate work.
