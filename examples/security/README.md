# Secure notes: a complete browser example

This application joins Lango Server's live SQLite security model, Lango UI's
needLogin handler and the actual Lango Client browser runtime. All application,
setup and proxy code is Lango. It uses the security source shipped with Lango
Server; it does not maintain a second password/grant implementation.

The example includes anonymous quota-limited previews, guarded note creation,
remembered login, password confirmation, logout and an admin ban screen. A note
records its server-issued clientId and authenticated userId. There is one password
verification time, with central policy limits and a stricter operation-specific
limit. No password or client-supplied userId is accepted as an authenticated actor.

## Build from this workspace

Build the three packages first, using the local compiler with the current context
and login features. From the workspace root, build `lango-server`, `lango-ui` and
`lango-client` with `npm run build` in each project. Then:

```sh
cd lango-ui/examples/security
npm install
npm run build
```

The private example manifest uses local workspace dependencies. `tools/prepare.lango`
copies the installed Server package's security reference sources into ignored
`.lango/security`; the compiler bundles them into the application. Browser assets
are copied into `.lango/public`. Rebuild after updating a package. For a standalone
application, replace the file dependencies with published versions containing the
same features.

## Create accounts

The database is initially empty. Passwords must contain at least 15 characters.
Read each password without putting it into shell history:

```sh
read -rsp 'Alice password: ' SECURITY_SETUP_PASSWORD
export SECURITY_SETUP_PASSWORD
npm run setup -- data/application.sqlite alice
unset SECURITY_SETUP_PASSWORD

read -rsp 'Administrator password: ' SECURITY_SETUP_PASSWORD
export SECURITY_SETUP_PASSWORD
npm run setup -- data/application.sqlite administrator admin
unset SECURITY_SETUP_PASSWORD
```

The setup command prints only the generated user ID. Keep Alice's ID if you want
to exercise the administrator's ban screen. Existing accounts are not overwritten.
This example targets a fresh database and does not migrate earlier schemas.

## Run through HTTPS

Managed client identity requires a required HTTPS Origin and a Secure HttpOnly
cookie. The backend listens only on loopback HTTP. In production, put it behind
your normal TLS reverse proxy and configure the public Origin exactly.

For a local trial, create a one-day development certificate in the ignored directory:

```sh
openssl req -x509 -newkey rsa:2048 -nodes -days 1 \
  -subj '/CN=127.0.0.1' -addext 'subjectAltName=IP:127.0.0.1' \
  -keyout .lango/key.pem -out .lango/cert.pem
```

In one terminal, generate distinct development secrets and start the backend:

```sh
export LANGO_ORIGIN=https://127.0.0.1:3443
export LANGO_JWT_KEY="$(openssl rand -hex 32)"
export SECURITY_AUDIT_KEY="$(openssl rand -hex 32)"
npm start
```

Keep real deployment secrets stable and supply them through your secret manager.
In a second terminal in this directory:

```sh
SECURITY_TLS_KEY=.lango/key.pem SECURITY_TLS_CERT=.lango/cert.pem npm run https
```

Open `https://127.0.0.1:3443/`. Trust the development certificate only for your
local trial. The bundled HTTPS forwarder is a loopback development tool; production
TLS, proxy limits and certificate renewal belong to the deployment.

## Try the flow

1. Enter a note and choose **Anonymous preview**. Anonymous work has a small quota.
2. Choose **Save note**. No note is written before credentials are verified. The
   needLogin event builds a separate form. A wrong password keeps it open.
3. Sign in as Alice. Choose **Remember me** if you want reloads to restore the login.
   The original note submission resumes once with its original values. The note is
   bound to Alice and this client, not to identity fields from form input.
4. **Save with recent password** requires verification within the last minute.
   When stale, the same login flow asks only for the current account's password.
5. Choose **Sign out**. The current grant is revoked and permissions are cleared;
   the browser clientId and anonymous quota remain. A later protected operation
   requires login again.
6. In a separate browser profile, open `/admin` and sign in as the administrator.
   Enter Alice's account ID and choose **Ban user**. All Alice grants are revoked;
   requests from her existing clients are rejected before a new note can be written.

Authentication changes update forms sharing the same token. Distinct form scopes
and other same-origin tabs keep visible values and ask for an explicit reload.
A page reload replaces those values; copy anything needed before choosing it.
No unmarked failure, network error or already dispatched operation is replayed.

## Transaction boundary

`src/middleware.lango` creates a request-scoped Commands object and delegates to
the shared security guard. Its representation callback converts Controls with
`toMap()` and snapshots commands **inside** the transaction. The guard serializes
that plain response before commit. A handler or representation failure rolls back
business writes and publishes no changed token or UI packet.

The policy gate is still built into Server. This application middleware only
implements live DB account/grant checks, rate limits, audit and the business
transaction. Start restores the remembered grant through the same guarded model.
The route validator refuses unguarded endpoints. The needLogin URL is announced
by POST `/`; static HTML has no embedded application startup data.

## Automated verification

The browser test needs Node 24+, OpenSSL and an installed Chromium browser
(`npm run browser:install` in lango-client). From `lango-client`, run:

```sh
npm run test:security
```

The test builds and packs the local packages, installs them offline into a fresh
application, creates actual scrypt-backed users and SQLite tables, and removes the
compiler before starting the application. It uses real workers, a temporary HTTPS
certificate and Chromium with a Secure cookie. It checks wrong-password behavior,
one-time note replay, remembered restoration, shared password confirmation,
logout, two independent Alice clients, admin access and ban across both grants.
A test-only handler also proves that UI representation failure rolls back its
DB write and publishes no commands.
DB assertions verify note counts and client/user attribution. Only this test
accepts its generated self-signed certificate; it does not disable Origin checks.

This is a reference application, not a complete account-management product. See
Lango Server's security guide for MFA, enrollment, password recovery, audit
retention and multi-pod database requirements.
