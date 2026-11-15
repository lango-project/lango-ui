# Tables

A Table can arrange controls, display records, or edit records. Rows are local
control scopes, not Forms: creating a data row does not create a token, register a
new session, or send a request. Explicit nested Forms retain their usual behavior.

## Display records

```lango
import js "@lango-project/lango-ui" as ui

export people(input)

people(input)
    table = new ui/Table("people")
    table.addCol({
        name: "givenName"
        caption: "Given name"
        width: 20
    })
    table.addCol({
        name: "familyName"
        caption: "Family name"
        width: -1
    })
    ui/setValue("people", [{
        givenName: "Savas"
        familyName: "Alparslan"
    }])
    return table
```

Column names select fields in each row map. Column order selects cells; there is
no separate binding option. Unnamed columns are useful for layout. Without a
row template, each column gets a plain text cell. Missing fields and null render
as empty text. Strings, numbers and booleans render as text; maps and arrays render
as JSON text. Values are never interpreted as HTML.

`Table.value` optionally supplies an initial array of row maps. Later
`setValue(name, rows)` preserves columns, caption, header, styles and rowTemplate,
but replaces **all** body rows, including manually created rows and dividers.
An empty array or null clears the body. A null row creates an empty row; other
row values must be maps. Invalid replacement data leaves existing rows intact.

Column captions generate a header unless an explicit TableHeader is supplied.
Positive widths use `ch`; -1 leaves width automatic. Spans are left to the
application to arrange; a span of 1 does not create a DOM attribute.

## Editable records

```lango
    table.valueMode = "rows"
    template = new ui/TableRowTemplate()
    cell = template.addCell()
    cell.add(new ui/Input("editor"))
    template.addCell().add(new ui/Input("editor"))
    table.rowTemplate = template
```

Each template row receives independent controls and metadata. Template cells
match column definitions by position. A column's name selects the source value;
a cell's name is an optional command target, independent of that binding.

A cell with one control passes its value directly to that control and returns
that control's value. With multiple controls, a value map is distributed by their
local names and their values are returned as a map. A null value clears controls.
Controls inside different cells or generated rows may reuse local names.
A plain text cell returns null, rather than submitting display text as input.
File inputs participate in the normal asynchronous value preparation before send.

## Value modes and names

`valueMode` controls collection only; every mode accepts record arrays for display.

| Mode | Collected table value |
| --- | --- |
| `none` (default) | null |
| `cells` | Map of exposed named cells/controls |
| `rows` | Array of row maps, keyed by column name (or cell name where no column exists) |
| `mixed` | `{ cells: {...}, rows: [...] }` |

Rows include null for bound plain text cells. Unnamed columns have no row-map
key. Display text is never converted back into input data.

For a named table, `tableName/cellName` targets an explicitly named cell, and
`tableName/cellName/controlName` targets a control inside it. An unnamed static
cell exposes its named controls in the table namespace. Generated rows keep such
control names local; they are collected through row values instead.

A table without a name exposes its static named cells and static unnamed-cell
controls directly in the containing scope. It cannot contribute a separate row
array under a table name. Give data tables a name when collecting row values.
Column names are binding metadata, not form fields or control targets.

Names exposed in a scope must be unique. Giving a template cell a fixed name and
creating multiple rows will fail with a duplicate-name error. Name selection is
the application's responsibility. A failed replacement does not leave partial
registrations behind. Removing rows disposes their nested controls, Forms and
listeners and removes their named targets.

## Incremental commands

These functions use the request's `context commands`, like other UI commands:

```lango
    ui/addRow("people", {
        givenName: "Ada"
        familyName: "Lovelace"
    })
    ui/insertRow("people", 0, {
        givenName: "Grace"
        familyName: "Hopper"
    })
    ui/setCellValue("people", 0, "givenName", "Edited")
    ui/setRowValue("people", 1, {
        givenName: "New"
        familyName: "Values"
    })
    ui/setRowData("people", 0, {
        recordId: 42
    })
    ui/deleteRow("people", 1)
```

`addRow(name, value = null)` appends. `insertRow(name, beforeIndex, value = null)`
accepts indices from 0 through the row count, including append at the end.
`deleteRow`, `setRowValue`, `setRowData` and `setCellValue` require an existing row.
Indices are zero based. `setCellValue` accepts a column name or its definition
index; spans do not change definition indices. Invalid names or indices fail.

`TableRow.data` supplies initial JSON metadata, including in a template.
`setRowData` changes only that metadata, without recreating controls or rendering
it into the DOM. Metadata never enters collected form values automatically.
This is client-side data, not a place to send server secrets.

Full `values` assignments still run after other commands. Combining incremental
commands and a full assignment in one response means the full assignment wins.
The application is responsible for avoiding unintended overwrites.

See [table builder examples](../examples/tables.lango) for layout, display,
editable and hybrid tables.
