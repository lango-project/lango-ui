# Lango UI application

This application runs Lango UI handlers on Lango Server and serves the prebuilt
Lango Client browser runtime. Application code lives in `src/handlers.lango`;
the client interprets the server's control definitions and commands.

```sh
npm install
npm test
npm run dev
```

Open http://127.0.0.1:3000/ or http://127.0.0.1:3000/profile. The latter also
works on a refresh or in a new browser tab. GET serves unchanged HTML; POST
starts a UI session and executes the application handlers in server workers.

`npm run build` compiles the handler exports, creates a local signing key if
needed and copies the complete browser runtime to `.lango/public`. Build output
and the local key are ignored by Git. Rebuilding preserves the key; changing it
invalidates existing browser tokens. `npm start` runs an existing build.
`npm run dev` rebuilds and starts; restart it after changing Lango source.

`routes.xml` selects handlers from this npm package's public exports. `deploy.xml`
configures the host, port, signing-key file and static root. The static server
explicitly permits the public compiler runtime and an HTML fallback for page
navigation. Missing assets and private files remain errors. The server defaults
to a 2 MiB JSON body limit.

The generated local key and anonymous example routes are for development.
Choose deployment signing keys and application authorization before exposing
business data. Keep secrets outside `.lango/public` and use the application's
normal dependency lockfile. The project's default `UNLICENSED` declaration is
private; choose a license before publishing your application package.


For request and worker diagnostics, run `npm start -- --verbose`. Use
`context log` and `log.verbose?` to guard expensive diagnostic work. After
updating packages, rerun `npm run build` to refresh handlers and browser assets.
