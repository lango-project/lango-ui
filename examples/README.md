# Profile forms

[profile.lango](profile.lango) demonstrates the server-side UI API with an outer
profile form and an independent address form. It builds definitions and handles
raw form input; it does not require a browser to exercise the handlers.

The example exports three functions:

| Handler | Suggested endpoint | Input |
| --- | --- | --- |
| `showProfile` | `/profile` | Initial `customerId`, `name` and `street` values |
| `saveProfile` | `/profile/save` | The outer form's `name` and `customerId` |
| `saveAddress` | `/address/save` | `street` and inherited `customerId` |

Compile the module, export it from the application package (for example
`@shop/profile`), then register its handlers with the UI middleware:

```lango
import js "@lango-project/lango-ui" as ui

ui/configure(builder)
builder.endpoint({
    path: "/profile"
    module: "@shop/profile"
    handler: "showProfile"
    middleware: "ui"
    auth: "anonymous"
})
builder.endpoint({
    path: "/profile/save"
    module: "@shop/profile"
    handler: "saveProfile"
    middleware: "ui"
    auth: "anonymous"
})
builder.endpoint({
    path: "/address/save"
    module: "@shop/profile"
    handler: "saveAddress"
    middleware: "ui"
    auth: "anonymous"
})
```

`showProfile` creates an outer Form named `profile`. Its nested `address` Form
inherits `customerId` from the parent. Address requests submit their local
`street` value and inherited identity value. Replies address `street` within
the submitting address form, rather than using a parent-relative target.

Save handlers validate and trim strings explicitly. Invalid input emits an
`invalid` command and returns no replacement view. Accepted values produce
ordinary commands and a final `values` command. The example accepts values and
produces responses; application storage and ownership checks remain application
responsibilities.

Run `npm test` in the UI repository for direct handler tests. Run
`LANGO_UI_TEST_SERVER=../lango-server npm test` to also compile the example into
an installed consumer and exercise its handlers over real worker-backed HTTP.


## Localized middleware

`localized.lango` exports `processUI(handler, path, input)` and `welcome(input)`.
Compile it as an application module, register its processUI export as middleware,
and route a welcome handler through that middleware. Its catalogs are created
once per worker. Accept-Language selects English/Turkish; a signed token locale
preference takes precedence. Text and caption commands are prepared on the server.
See [request localization](../docs/localization.md) for complete registration and
compiler prerequisites. The packed worker consumer exercises this example.


## Complete security application

[Secure notes](security/README.md) combines the shared Server security model, a
needLogin UI, actual SQL writes, remembered login, password confirmation, logout
and an admin ban screen. Its Chromium test uses real HTTPS, workers and SQLite.
