# Login and password confirmation

Lango Server owns the route policy gate. Lango UI supplies the application-defined
login screen, and Lango Client suspends the challenged form request until login
succeeds or the user cancels. No security middleware registration is needed for
the built-in policy check. Application credential verification, live account bans,
revocation and rate limits remain application responsibilities.

## Configure the event

Call `configure(builder, options)` with an optional `needLogin` module/handler map:

```lango
ui/configure(builder, {
    needLogin: {
        path: "/events/3d91/sign-in"
        module: "@app/handlers"
        handler: "needLogin"
    }
})
```

`POST /` advertises `needLoginUrl`. The event endpoint is anonymous and uses normal
UI handler semantics: return a Control/Form, emit commands, or both. Its input
contains `reason` (`LoginRequired` or `ReauthenticationRequired`), `path`, `policy`,
`reauthSeconds` and the prior `userId` when available. These fields arrive through
the browser and are presentation hints, never authority to log in a user.
The handler must be supplied by the application; no default login UI or account
store is installed. XML applications can register `ui-need-login` with
`handler="processHandlers" validate="validateStartRoutes"` and define one exact
anonymous `<ui-need-login .../>` endpoint.

The client renders the returned view in an isolated, cancellable modal form. It
preserves the original form and the exact submitted values. Login form buttons
send normal requests without waiting behind the suspended original form.

## Complete or cancel

After verifying credentials against the application account store, trusted server
code grants the appropriate policies, sets the account identity and records the
single shared password-verification time:

```lango
import js global Date

completeLogin(user)
    context token
    token.addPolicy("login")
    token.set("userId", user.id)
    token.set("authenticatedAt", Date/now())
    if user.admin
        token.addPolicy("admin")
    ui/loginSatisfied()
```

This helper must only be called after real credential verification; it is not a
credential verifier. Clear obsolete permissions/identity claims when changing
accounts. Applications using managed client identity should also rotate the client
credential at their existing verified authentication transition.

`loginSatisfied()` emits a command containing the server token's userId. It does
not grant access or verify a password. The response token is installed before
commands execute. After the response is applied, the modal closes and the client
replays the original URL/payload once with the login response token. The Server
checks policy and freshness again before the business handler. A second challenge
is an error, not another automatic login loop. A reauthentication flow cannot
silently replay an old user's operation as another user.

`cancelLogin()` abandons the suspended request. Closing the login modal has the
same effect. Disposing the initiating form or application also cancels the flow.
Only one login flow is open per App. Concurrent challenged sends with the same
original token share it; a different form token is invalidated with an explicit reload notice instead of
copying another form's session/custom claims into that form. Each shared request
retains its own payload and independently checks its original identity.
New ordinary sends, ping and longpoll work wait while login is open; login form
sends remain enabled. Active business requests are not retroactively canceled.
On successful login, forms sharing the exact original token adopt the new token.
Forms with distinct tokens keep their own claims and visible values, stop their
timers/polls, and display an explicit reload notice. Their requests are blocked
until the user reloads. Other same-origin tabs receive a token-free localStorage
notification and do the same. A page reload is a user action; unsaved values remain
visible for inspection/copying until then. The notification listener is removed
when the App is disposed.

Server marks successful authentication transitions with `x-lango-auth-change`:
changes to policies, userId, grantId or authenticatedAt, and managed client cookie
rotation. Ordinary JWT renewal and rejected requests do not announce transitions.
The client also announces a completed loginSatisfied flow for compatibility.
Notifications contain only an opaque change identifier, never passwords, tokens
or form values. Cross-tab notification requires available same-origin storage;
local form invalidation still works if storage is unavailable.

Queued requests from before the change are canceled, and late responses cannot
publish obsolete views/tokens. Only the already challenged request(s) explicitly
resumed by loginSatisfied may replay. A request already dispatched to the server
may have completed there; discarding its response does not undo its side effects.
The client never automatically replays those requests.

The last token is stored under the current authentication generation as well as
the existing `lango.token` key. Startup prefers the generation-specific entry so
an older tab's racing storage write cannot choose an obsolete token on reload.
Opaque JWT storage and the existing invalid-token clear-and-reload rule remain.

## Failure boundaries

Only Server's marked pre-handler login challenge starts this flow. Ordinary
401/403 responses, invalid JWTs, bans, missing admin permission for a logged-in
user, transport errors and handler failures do not trigger login or automatic
replay. A failed credential submission stays in the login form and can be tried
again explicitly by the user. A shared timestamp means a recent normal login can
also satisfy an admin policy's time requirement; there is no independent admin
verification clock or mandatory second password prompt.

Login URLs must remain accessible when authentication is stale. Give the login
screen and credential-submission routes `policy="anonymous"`; the application
still verifies credentials, current identity for reauthentication, CSRF/Origin
requirements, rate limits, and live account state.


## Runnable reference

[Secure notes](../examples/security/README.md) demonstrates actual credential
verification and DB-backed notes with this flow. Its representation callback
serializes controls and commands inside the live security transaction.
Run `npm run test:security` in lango-client for the complete HTTPS/browser test.
