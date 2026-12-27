# Deploy to Flowstack

Push to git and your app is live on Flowstack. This action builds your app on
your own GitHub Actions minutes, turns your `api/` folder into API routes, and
deploys it. No deploy secret is needed: GitHub's OIDC token proves which repo
the deploy comes from.

- Pushes to `master` or `main` go live at `https://<repo>.flowstack.build`. If your repository has
  both, its default branch goes live first, and [stays the live one until you change
  that](https://flowstack.build/docs/previews#which-branch-is-live). A default branch with another name gets a preview: rename it to
  `main`, or push to `main`, to go live.
- Other branches get a preview at `https://<repo>--<branch>.flowstack.build`. Long branch
  names are shortened, so take the address from the deploy.
- Deleting a branch removes its preview, once this workflow file is on your
  default branch.

## Setup

Add `.github/workflows/flowstack.yml` to your repository:

```yaml
name: Deploy to Flowstack

on:
  push:
    branches: ['**']
  # Removes a branch's preview when the branch is deleted.
  delete:

permissions:
  contents: read
  id-token: write

# One run per branch at a time, so the newest push is the one that stays live.
concurrency:
  group: flowstack-${{ github.event_name == 'delete' && format('refs/heads/{0}', github.event.ref) || github.ref }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        if: github.event_name != 'delete'
      - uses: actions/setup-node@v7
        if: github.event_name != 'delete'
        with:
          node-version: '24'
          package-manager-cache: false
      - uses: flowstack-build/deploy-action@v1
        id: deploy
```

The deployed URL appears in the job summary and as the step output `url`, which is
empty when a run removes a preview.

A deploy ends once visitors get the new version, or after waiting a minute for that. An update of the live app
takes about half a minute longer than one of a preview, so that no visitor gets a page without its scripts.
[After a deploy](https://flowstack.build/docs/previews#after-a-deploy) says how long earlier files stay public.

## Bringing an existing app

Add the workflow file and push a branch first. It gets its own preview, and your old host keeps
running. Flowstack serves your built static files, runs the routes in `api/`, and runs the
[server of SvelteKit, Astro, Nuxt, React Router, TanStack Start or Next.js](#apps-with-a-server), or
[your own](#apps-with-their-own-server).

- Vite, Create React App, static Astro, SvelteKit, Nuxt and plain HTML normally work as they are.
- A Vite page with its own Express server, as Replit and other AI builders make it, [works](#apps-with-their-own-server) if
  `npm start` runs the server and its data is in a database.
- A page and its server in two folders, such as `frontend/` and `backend/`, work if the page asks its own address, such as
  `/api/prices`, and the two [name each other](#which-server-runs).
- Next.js works as it is. A version older than 15.5.31 or 16.5.2 has known security holes, so the deploy builds it with one of
  these, and warns until the app has the newer version itself. A static app with a line `output: 'export'` keeps its version. From 14 to 15 is a new major version: look at each page. If the
  build then fails, `npx @next/codemod upgrade` changes the code that needs it.
- Astro pages that need a server need `astro add cloudflare`.
- React Router and TanStack Start normally work as they are. An app with its own server, such as
  Express, must drop it.
- SvelteKit with Yarn needs `yarn add --dev @sveltejs/adapter-cloudflare wrangler`.
- A monorepo works as it is if one folder has a page and the root has neither an app nor a build script. If the deploy
  finds no page, it fails, and names the folder that has one and the lines to add to the workflow file, such as `working-directory`.
- A page built for a folder on GitHub Pages, such as `/prices/`, is at `/prices/` here too, and the home address leads there.
  Remove `base`, `basePath` or `homepage` to have it at the home address.
- Routes from Vercel, and Express apps in `api/`, [work as they are](#routes-from-vercel-and-express).
- Cron jobs in `vercel.json` [run here too](#scheduled-jobs).
- Set variables again: `FLOWSTACK_ENV_NAME` for routes and the app's server, and the plain name,
  such as `VITE_API_URL`, for the build. The deploy names those that the code reads and nothing sets. If the build
  fails because it needs a server's variable, [set a placeholder under the plain name](https://flowstack.build/docs/variables#values-for-the-build),
  for a database an address in the usual form.
- The deploy warns if the page asks for data that nothing here answers: addresses that only the development server passes on,
  requests to `/api/...` in an app without code for a server, and addresses on `localhost`. It also names a server for your own Cloudflare
  account (`main` in the Wrangler settings, or `_worker.js`), which does not run here. If a server of the repository
  [answers there](#which-server-runs), the warning says why it does not run here, and which line to change.
- `rewrites`, `redirects` and `headers` in `vercel.json` [work here too](#rules-in-verceljson). Its older
  `routes` have no effect, and `vercel.ts` is not read.
- Functions, redirects, headers and build settings for Netlify [work too](#apps-from-netlify).
- A `middleware.ts` next to `package.json` does not run, except in Next.js. The log warns, because
  pages that it protects are public here. Check the visitor in the routes in `api/` instead. One that asks
  for a password fails the deploy.
- Safari and iPhones do not play videos that are files of the app. They ask for parts of a file, and always get
  all of it. Load a short video first, as in `video.src = URL.createObjectURL(await (await fetch('/a.mp4')).blob())`,
  and put a long one on a video host. The log warns about videos.

## Apps with a server

If your framework builds a server, the deploy finds it and runs it in Tokyo, next to the exchanges.
Files are served near the visitor.
You need no Cloudflare account and no Wrangler settings. The log then says "Deploying static assets
and the app's server."

- A file in `api/` answers first at its own address. The framework answers everything else that is
  not a file, also unknown addresses.
- The server reads [`FLOWSTACK_ENV_` variables](#keys-and-settings-for-api-routes) as
  `process.env.NAME`, or in the framework's own way for Cloudflare. The build cannot see them.
- The Cache API is empty, and `fetch()` asks the source, unless the code passes a
  [time in `cf`](#fetch-packages-and-caches).
- Browsers never get a lifetime that is meant for a shared cache: `s-maxage` without `max-age` becomes
  `public, max-age=0, must-revalidate`, as on Vercel.
- For up to two minutes after a deploy, some requests can still get the previous version.
- Some exchanges limit calls from the server, and Binance and Bitget refuse all of them. The deploy names the
  files that ask one of these two. See [which exchanges answer](https://flowstack.build/docs/api-routes#which-exchanges-answer-a-server-here).
- A request can compute for 2 seconds. Waiting for `fetch()` or a database does not count. After that the visitor gets an
  error, and [the log](#the-apps-log) says why.
- [Databases](#databases) over the network work.
- Compiled packages such as `better-sqlite3` and `sharp` do not work, and code cannot read files of
  the repository while it runs. Import them instead. The log warns about most cases.
- Variables outside of functions are no storage: all visitors of one server share them, and they can
  vanish at any time.
- The visitor's IP address is in `x-forwarded-for` and `x-real-ip`, as on Vercel. A visitor cannot fake it. All
  scheduled jobs and other Cloudflare Workers share one address.
- When the server crashes with an empty answer, a preview shows the reason as JSON. If your framework has an error
  page of its own, that stays, and the preview's header `x-flowstack-error` has the reason. The live app shows neither.
- Files are public. They are served without asking your server or its middleware, so do not put
  private files in the build.
- KV, R2, D1, Durable Objects, queues and image resizing are not available. The log names those that
  your app's settings ask for. [Scheduled jobs](#scheduled-jobs) go in `vercel.json`.
- Astro sessions do not work. Images in Astro server pages need
  `cloudflare({ imageService: 'passthrough' })`. The log names the files that use either.
- Set `output-dir` to deploy only that folder, without the server.

React Router and TanStack Start:

- React Router apps get a small server from the deploy, like `react-router-serve` elsewhere. If yours
  has its own, remove the `input` of the server build from `vite.config.ts`, and move what it did,
  such as a login check, to a middleware in `app/root.tsx`.
- TanStack Start needs Vite, not Rsbuild, and no preset in `nitro()`.
- TanStack Start sends the text of an error in a loader to the browser, on every host. Keep private
  values out of it.

Next.js:

- A page with a `revalidate` time, and `fetch()` with a cache time, run again for each request. If
  the source limits requests, load the data in the browser.
- Pages with Cache Components, which new apps have, also run again for each request, unless nothing on
  them has a lifetime or parameters.
- `next/image` sends the original image.
- The `edge` runtime does not work. A route that asks for it fails the deploy, which names the file.

## Apps with their own server

Many apps, such as those from Replit, are a Vite page and one server that `npm start` runs: `server/index.ts` with
Express, `registerRoutes(app)` and `app.listen(port)`. The action finds this server and runs it as an
[app with a server](#apps-with-a-server), with the same variables and crash reasons.
The log then says "The start script runs a server of the app's own", with the name of the file.

- **How it is found:** the file that the `start` script runs, also through another script. If that is a file from the build, such as
  `node dist/index.js`, the action takes its source from the `esbuild` command or the `entryPoints` of the build script, and bundles it again.
- **What stays as it was:** an app with a page that already deploys and routes in `api/`, and a server that only sends the page. If the
  server of an app whose page already deployed cannot run, the page still deploys, with a warning. Any other app fails with the reason.
- **Routes that anyone could trade with** get a warning, and the server still runs. The log names those that it finds without a check of who asks.
  It can miss some, so [look through all routes yourself](https://flowstack.build/docs/own-server#protect-your-routes).
- **A server in a folder with its own `package.json`,** such as `server/`, gets the packages of that file installed if they are missing.
- `output-dir` turns the server off, unless the input `server` names it. For a server that no `start` script next to the page runs, see [which server runs](#which-server-runs).
- **The page comes from Cloudflare's CDN** without running the server. So `express.static()` and `res.sendFile()` only answer what is left, such as
  `index.html` for a link into the app. **Files are public:** a login in the server does not protect them, which the log says if it finds one, and headers from `helmet` or `cors` do not reach them.
- The code that the server loads is never public, also if the build puts it next to the page, and neither is what `tsc` made from other files of the server.
  The log names other scripts there. Build the server into a folder of its own, and there are none. If `index.html` is in the app's own directory,
  other files there are public, such as a `data.json`, and the log warns. Move the page into `public/`.
- Vite's development server is left out, and `NODE_ENV` is `production`.

### Which server runs

The one that the `start` script next to the page runs. If there is none, the action looks at every file of the repository that calls `listen()`, and
**runs a server only if the page and the server name each other**, and only one does:

| What ties them | Example |
| --- | --- |
| The development server passes requests to its port | `server.proxy` in the Vite config sends `/api` to `http://localhost:3001`, or `"proxy"` in `package.json`, and `backend/server.js` listens on 3001 |
| It sends this page, and answers what the page asks for | `express.static(path.join(__dirname, '../client/dist'))` |
| The page's code names its port, but only for development | `const API = import.meta.env.PROD ? '' : 'http://localhost:3001'` |

The log then says which server runs and why. `server: none` stops that. The server gets its own `npm install`, with its own lockfile, `tsconfig.json` and folder to start in.
The names of variables that nothing sets are in the log, as for any server.

**The page and the server share one address, as with the development server:**

- Addresses that the proxy names go to the server, with the same `rewrite` or `pathRewrite` if that is one `replace()`.
- Whoever opens another address in the browser gets the page, also if the server has a route of that name, such as `/portfolio`. Code that asks for `/portfolio` gets the route.
- Without a proxy, the server answers all that is not a file. If it has no answer to an address that someone opens, the page shows.

**These servers do not run by themselves,** and the log says why, with the line to add: `server: backend/server.js` under `with:` in the workflow file.
Someone wrote them for their own computer, and here everyone can reach them:

| Not run | Why |
| --- | --- |
| Two servers that could both be it, such as a copy in `deploy/` | The action never guesses |
| One that lets anyone trade, control a bot, change settings or read an account with the keys that it has, or that has routes for `admin`, `debug` or `keys`, without a check of who asks | Anyone who finds the address could use your exchange account |
| One that listens only on `127.0.0.1` or `localhost` | It says itself that it is for one computer |
| One with `mock`, `fake`, `demo`, `test` or similar in its name or script | It makes up prices and orders |

The check for a login reads the code: middleware such as `requireAuth`, or an answer with 401 or 403. It cannot see whether that check is right, and a route with
a name that says nothing passes it. So look at the routes of your server before others get the address.

**An address on `localhost` in the page is never rewritten.** The action does not change what a page does: such a page can send keys to a server that was
meant to stay on your computer. The log names the file, the line and what to write there, for example
`(import.meta.env.PROD ? '' : 'http://localhost:3001')`, which works on your computer too. The next deploy then finds the server.

What holds for the server of `npm start` holds here too: a [password before the page](#what-works) refuses the deploy if the server sends the page, a database in a file does not run,
and the code of the server is never public. A folder with a `package.json` of its own that lies among the files of the page stays private as a whole.
If such a server cannot be installed or bundled, the page still deploys, with a warning. With `server` in the workflow file, the deploy fails instead.

Not looked for: servers next to a framework that brings its own, such as Next.js, or next to routes in `api/`; servers in other languages; `src/setupProxy.js` of Create React App.

### What works

**The server starts with the first request** to each copy, and later requests to that copy use the same one. In a test app this took about 0.1 seconds.

| Works | Notes |
| --- | --- |
| Express 4 and 5, Koa, `node:http` | `listen()` with any port. An app that is only exported works too |
| Asynchronous work before `listen()`, also `await` outside of functions | Up to 25 seconds. If it fails, each route answers with the reason, and after 5 seconds the next request tries again. Pages still open, without their data |
| [Databases](#databases) over the network | **Keep the one pool or client that the app has** |
| `express-session` with `connect-pg-simple`, `connect-redis` or `connect-mongo`, `passport`, `bcryptjs`, `jsonwebtoken`, `cors`, `helmet`, `compression`, tRPC | |
| `EventSource` streams, and work after the answer | The work can go on for 20 seconds |


**[Data in memory gets lost](https://flowstack.build/docs/own-server#do-not-keep-data-in-memory), without any error. This is the most dangerous difference for a trading app.**
Keep orders, positions, balances and users in a database. The log names variables that look like such data, but it cannot find all.

| Does not work | What happens | Instead |
| --- | --- | --- |
| Data in memory | Warning | A database |
| Logins in memory: `express-session` without a `store`, or `memorystore` | Warning. Visitors are logged out at random | `connect-pg-simple` |
| `setInterval`, `node-cron`, and bots that run all the time | Warning. They stop about 20 seconds after a request, so a price or an alert stands still | [Scheduled jobs](#scheduled-jobs), or load prices when a visitor asks |
| WebSocket servers: `ws`, `socket.io` | Warning. The rest works, and a page that connects gets HTTP 501 | Connect the page to the exchange's own WebSocket, or ask a route every few seconds |
| One connection for all requests that is no [database](#databases), such as a stream from an exchange, `bullmq` or `kafkajs` | Warning. A later request waits for it without an answer, and gets HTTP 500 after 100 seconds | A connection inside the request |
| Messages from a database: `subscribe` of Redis, `LISTEN` of Postgres | Warning. They stop soon after the request that asked for them | A page that asks a route every few seconds |
| Files on disk: `fs.writeFile`, uploads with `multer({ dest })`, files of the repository | Warning | A database, a storage service, or `import` for a file of the app |
| Compiled packages: `bcrypt`, `sharp` | Warning. Only what uses them fails | `bcryptjs` |
| `better-sqlite3`, `sqlite3`, `lowdb` | **Refused**, because all data would be lost | Postgres |
| `app.use(requireLogin, express.static(…))`, or another check before files of the page | Warning. Anyone can open these files | A route that checks the visitor and sends the data |
| A password before the page: `express-basic-auth`, `http-auth`, `hono/basic-auth` and similar | **Refused** if `npm start` runs the server or the server sends the page, because the page would be public. This also holds if `output-dir` is set. A server in another folder that only answers requests for data runs, and keeps its password | Protect the routes only |
| Fastify, `@hono/node-server` | **Refused**, because they do not work on Cloudflare in this form | Express, or Hono in `api/` |

- **A route that throws without `next(error)`** in Express 4 answers HTTP 500 here. In Node it would never answer, or end the whole process.
- `process.exit()` ends only the request that calls it.
- Rate limits in memory, such as those of `express-rate-limit`, count in each copy alone, so they let more through.

## Databases

Flowstack has no database of its own yet. An app uses one over the network, with its address in
[`FLOWSTACK_ENV_DATABASE_URL`](#keys-and-settings-for-api-routes). This holds for routes in `api/`, functions for Netlify, an app's own server and
the server of a framework alike.

**Write the code as for Node: one client or pool for the whole app, outside of the routes.** On Cloudflare a connection belongs to the request
that opened it, and any other request that uses it never gets an answer. So the deploy changes the packages below, and only them: each request gets
connections of its own behind the one object of the app, at most five, or three for each server of MongoDB. They close by themselves soon after they were used,
but never in a transaction.

| Package | Works | Notes |
| --- | --- | --- |
| `pg`, `postgres`, `drizzle-orm`, `kysely`, `typeorm` | Yes | Also transactions, and `new pg.Client()` for the whole app |
| `mysql2`, also `mysql2/promise` | Yes | The deploy sets `disableEval: true`, which it needs here |
| `@neondatabase/serverless`, `@vercel/postgres` | Yes | Over HTTP and WebSocket. A `webSocketConstructor` that the app sets has no effect, because Workers have their own |
| `@prisma/client` 6 and 7 | **With a driver adapter** | Such as `@prisma/adapter-pg`. Without one, every query fails, and the log names the file |
| `knex`, `sequelize` | Yes | Sequelize needs `dialectModule: pg` |
| `mongodb`, `mongoose` | Yes | Also with three servers, and transactions |
| `ioredis`, `redis` | Yes | Not `subscribe` for longer than the request. Queues such as `bullmq` need a process that always runs |
| `@upstash/redis`, `@supabase/supabase-js` | Yes | They use HTTP, so nothing changes |
| `better-sqlite3`, `sqlite3`, `lowdb` | No | They keep data in a file, and there is no disk |

- **Every request connects anew,** which takes a few round trips to the database. Routes run in Tokyo, so a database there answers fastest.
- **Use the address of a connection pooler,** because [many visitors at once](https://flowstack.build/docs/databases#many-visitors-at-once) can use up all connections: a limit
  such as `max: 10` counts for each request alone. With Supabase, take the "Transaction pooler". The package `postgres` then needs `prepare: false`. The deploy warns if no address looks like that of a pooler.
- **What belongs to one connection ends with it:** a lock of `pg_advisory_lock` or `GET_LOCK`, a temporary table, or what `SET` changed. Do such work in a
  transaction, with `pg_advisory_xact_lock` for a lock, or take a client with `pool.connect()`, which stays open until `release()`. Use one of these in place of `pool.query('BEGIN')` too.
- **What an app sets for its one client while it loads counts for all requests,** such as `SET`, `USE` or `select(1)`, but not through a pool. What a request sets
  counts only for that request. If the database refuses a `USE`, `select()`, role, `search_path` or schema, what the request asks of this client fails with the reason. An option of the client is
  better, such as `options: '-c search_path=paper'` for `pg`, `database` for `mysql2` and `redis`, and `db` for `ioredis`.
- **Tried on December 24, 2026:** against distant public databases with `pg` 8.23, `postgres` 3.4, `drizzle-orm` 0.45, `knex` 3.3, `@prisma/client` 7.10 and
  `mysql2` 3.27. Only against local servers, made slow, with `kysely` 0.29, `typeorm` 1.1, `sequelize` 6.37, `mongodb` 7.10, `mongoose` 9.13,
  `ioredis` 5.11, `redis` 5.12 and `@prisma/client` 6.19. Only against stand-ins for their HTTP and WebSocket interfaces with
  `@neondatabase/serverless` 1.2, `@vercel/postgres` 0.10, `@upstash/redis` 1.41 and `@supabase/supabase-js` 2.121.
- **Certificates are checked as in Node.** Cloudflare itself only connects to a database whose certificate comes from a public authority, such as
  Neon and MongoDB Atlas. Supabase, Amazon RDS, Heroku and others sign their own. For them the deploy adds TLS that runs in the app, with the
  cryptography of Workers. It starts by itself if the app gives an authority or switches the check off:

  | Setting | Here and in Node |
  | --- | --- |
  | `ssl: { ca }` | **The safe way.** Connects if this authority signed the certificate, the name fits and it has not expired. Supabase and Amazon offer the file. With `pg`, remove `sslmode` from the address, because it overrides the option `ssl` |
  | `ssl: true`, `ssl: {}`, `sslmode=require` or `verify-full` of `pg`, and so of Prisma and Drizzle with it | Only a public authority counts, so Supabase, Amazon RDS and Heroku fail |
  | `ssl: { rejectUnauthorized: false }`, `sslmode=no-verify` of `pg`, `ssl: 'require'` or `sslmode=require` of `postgres` | Encrypts, but does not check who answers. Somebody in between can read and change everything, also the password. Only for a database whose provider gives no file for `ca` |
  | No `ssl` | Nothing is encrypted, and some databases refuse that |

  The same holds for `mysql2` with `ssl`, and for `ioredis` and `redis` with TLS. `ca` takes the text of the file, so put that in a variable.
  - **A setting that would keep a server out, and cannot be followed, stops the connection** with the error `ERR_TLS_OPTION`, which says what to do:
    `crl`, and `checkServerIdentity` or another `servername` without `ca`. For a public certificate, `ca` is the root of its authority.
  - **These are overlooked:** `minVersion: 'TLSv1.3'` without `ca`, where Cloudflare also accepts TLS 1.2, and `tls.DEFAULT_MIN_VERSION`, `ciphers`, `maxVersion`,
    `sigalgs` and `ecdhCurve`. With TLS of its own, the app only offers TLS 1.3 and 1.2 with AES-GCM and a new key for each connection.
  - **Write the option into a plain object.** `knex`, `sequelize`, `typeorm`, `mongoose` and `@prisma/adapter-mariadb` overlook most settings that an object only
    has from its class or prototype, in Node too. Without `ssl`, the password goes out in plain text. The drivers
    themselves see here what they see in Node, and also an `ssl` or `tls` that checks the server where they would overlook it.
  - **Settings outside of the options count when a request first uses the client,** such as `PGSSLMODE` or `pg.defaults.ssl`, and not when the app makes it. Do not remove them.
  - **Changes to a client's connection settings before the first request count here,** such as `redis.options.tls = { ca }`, also where Node would have connected without them.
  - By IP address, `postgres` 3.4 and `mysql2` with `verifyIdentity` compare the certificate with that address, where Node takes `localhost`.
  - It cannot show the database a certificate of the app (`ssl: { cert, key }`), and takes no authority from `NODE_EXTRA_CA_CERTS` or `sslrootcert`.
    It refuses an authority that may only sign for certain names, and a `TRUSTED CERTIFICATE` of OpenSSL.
    `sslnegotiation=direct` of `pg` and `postgres` does not work.
  - The build of `postgres` for Node.js, which some frameworks bundle, needs `ca` also for a public certificate.
  - Such a connection takes about 1 ms of CPU time more to open, and 2 to 3 ms for each MB that it reads.
- If a new version of a package is built in another way, the log says that Flowstack does not know it.

## Routes from Vercel and Express

These forms of a file in `api/` work, in `.ts` and `.js`:

- `export default function handler(req, res)` or `module.exports = (req, res) => ...`, with Vercel's
  `req.query`, `req.cookies`, `req.body`, `res.status`, `res.json`, `res.send` and `res.redirect`.
- `export default allowCors(handler)`, if the function that the wrapper returns uses `res`.
- `export default app`, with `const app = express()`. In an `index` file, the app also gets every
  address below its folder that no other file and no rewrite answers.
- `export function GET(request)`, `POST` and so on.
- `export default { fetch }`, and any function that returns a `Response`. Use this for new routes.

What to know:

- Set the variables again, as [below](#keys-and-settings-for-api-routes). Read them from `process.env`.
- If the code does not show whether a route needs `res`, such as `export default withAuth(handler)`, the
  route gets `(req, res)` in an app made for Vercel: with `@vercel/node` in `package.json`, settings such as
  `functions` in `vercel.json`, or another route that clearly uses `res`. In any other app the log warns.
  Export the `(req, res)` function itself to be sure.
- A route that ends without an answer gives HTTP 500 after 30 seconds.
- Helper files in `api/` need a name that starts with `_`, or no default export.
- To send several addresses to one route or Express app, use a [rewrite](#rules-in-verceljson) in `vercel.json`.
- Not available: reading files of the repository while a route runs, `express.static`, packages that
  write code while they run, such as `ejs`, a headless browser, `api/[...path].ts`, and routes in `.mjs` or `.tsx` files.

## Apps from Netlify

An app with a `netlify.toml` or a folder `netlify/functions` deploys with the same workflow file as any other:

| On Netlify | Here |
| --- | --- |
| Functions with `exports.handler` or `export const handler`, and those with `export default` and a `Request` | Work at `/.netlify/functions/<name>`, or only at the `path` in `config`, in JavaScript and TypeScript. There they come before a file, unless `preferStatic` is set |
| `command`, `publish`, `base` and `functions` in `netlify.toml`, and `[build.environment]` | Used. The log shows only the names of variables. The inputs of the workflow file win |
| `[[redirects]]` and `_redirects` | Work in the same order, also to a function or another host, with `force`, 404 and `/* /index.html 200`. That last one never replaces files that exist, also with `force` |
| `[[headers]]` and `_headers` | Work for files. As on Netlify, functions set their own |
| Scheduled functions, in all three ways to write a schedule | Run in the live app, as [scheduled jobs](#scheduled-jobs), and never for a visitor. Of more than 5, the first 5 run, and the log names the others |
| Background functions | Answer with 202 at once, but stop after about 30 seconds instead of 15 minutes |

- **The files for Vercel win.** An app with a `vercel.json` or routes in `api/` deploys as if it had no files for Netlify, and the log says so.
- **A server behind `npm start` does not run next to functions,** as on Netlify. In an app without functions [it runs](#apps-with-their-own-server),
  and the redirects apply before it.
- **Netlify's own storage is missing.** Functions that use Netlify Blobs or Netlify DB deploy, but fail when they reach for it, and the log
  names them. Use a [database over the network](#databases), with its address in [`FLOWSTACK_ENV_`](#keys-and-settings-for-api-routes).
- **Variables set in Netlify's dashboard are not copied.** The log names those that a function reads and the workflow does not set.
- **Not available, with a warning:** edge functions, Identity, Netlify Forms, build plugins, redirects with conditions
  such as a country or a role, settings for one `context`, `included_files`, and functions in Go or Python.
  An edge function or a role that protected a page no longer does. `rateLimit` in a function's `config` does nothing either.
- **`Basic-Auth` in `netlify.toml` or `_headers` is refused,** because the pages that it protects would be public.
  So is a redirect with `Role=` and `force = true` in front of files that exist.
- Functions cannot read files of the repository while they run. Import them instead.

## Limits

[All limits](https://flowstack.build/docs/limits): the size of an app, live apps, previews and deploys of an account, computing time and variables.
The deploy names what is too large before it sends anything.

## What it detects

- Package manager from your lockfile (Yarn, pnpm, npm or Bun), then runs your
  `build` script if there is one. If the lockfile does not fit `package.json`, such as after a change by an AI tool, it
  installs what `package.json` says, with a warning. An installation or a build that fails because pnpm or Bun is missing, or `PORT` and `BASE_PATH` for
  Replit's template, gets one more try. That runs all steps of the build again, also one that changes a database, and a notice says how to avoid it.
- The server that your framework built, if there is one.
- Output folder of a static app: Vite, Astro and Vue CLI `dist`, Next.js `out`, SvelteKit and
  Create React App `build`, React Router `build/client`, TanStack Start `dist/client`, Nuxt `.output/public`, a `public` folder,
  or an `index.html` at the repo root.
  If your build also writes a page to `dist`, `build` or `out`, the deploy asks you to
  choose with `output-dir`. A root `index.html` cannot load files from `src/`; put the
  page and its files in `public/`.
- API routes: `api/hello.ts` serves `/api/hello`, and `api/users/[id].ts` serves
  `/api/users/:id` with the value on `request.params.id`. Each file exports a
  default handler `(request, env, ctx) => Response`. Everything else is served
  from your static files.
- Unknown addresses in a static app: your `404.html` if you have one and `_redirects` does not say otherwise, otherwise your home page, so that
  client-side routers work. An unknown address under `/api/` answers 404 with JSON.
- A route that crashes answers 500 with JSON. A preview includes the error message and the
  stack, which anyone with its address can read. The live app never shows them.
- A route reads the visitor's IP address with `request.headers.get('x-forwarded-for')`. A visitor cannot fake it.
  Other headers that hosts set for this, such as `forwarded`, `x-client-ip` and `true-client-ip`, never reach the app.
- `s-maxage` never reaches the browser, because there is no shared cache. Use `max-age` if a browser should keep an answer.
- Only `.ts` and `.js` files become routes. Code outside the handler also runs once
  during the deploy, so do not call `fetch`, set timers or create random values there.

## `fetch()`, packages and caches

- Work goes on after the answer, but not for as long as in Node: 20 more seconds, and at most about 30 after the visitor left.
  Longer work can stop in the middle, so store that you send an order before you send it, not only its result.
- `fetch()` sends `User-Agent: node`, as Node does, unless your code sets one. Some APIs answer 403 without it.
- `fetch()` follows redirects as Node does: 20 at most, and `Authorization` and `Cookie` do not go to another origin. A redirect that asks again for
  a body that was a stream fails, and so does an address with a user name or password.
- `axios`, `cross-fetch`, `form-data`, `iconv-lite`, `node-fetch` and `stripe` work in routes as they do in Node,
  including `stripe.webhooks.constructEvent()` and answers as a `Buffer`. `undici` does not run: use `fetch()`.
- Node's modules come before packages of the same name, as in Node: `buffer` is Node's own, also if the npm package
  is installed, as with `@solana/web3.js`. `buffer/` is the package.
- `http-proxy-middleware` works in a route, as `export default createProxyMiddleware({ ... })` or called by a function. A
  [rewrite](#rules-in-verceljson) to another host needs no code.
- `fetch()` always asks the source, unless your code passes `cacheTtl`, `cacheTtlByStatus` or `cacheEverything`
  in `cf`, such as `fetch(url, { cf: { cacheTtl: 60 } })`. Then a `GET` answer is kept for that long, for requests
  with the same headers.
- `caches.default` and `caches.open()` work in routes. In a server they hold nothing.
- The caches of an app start empty after each deploy.
- **One request can send only a limited number of requests to other servers:** 10,000 (December 2026). All later ones fail with
  `Too many subrequests`. Redirects, connections to databases and `caches` count too. This is
  [Cloudflare's limit](https://developers.cloudflare.com/workers/platform/limits/#subrequests), and it does not exist on your computer. The app's log says when a
  request reached it, also if the app catches the errors. Ask for several items at once, such as all prices in one request.
- **Outside of functions, the clock shows 1970,** because
  [Cloudflare's clock](https://developers.cloudflare.com/workers/reference/security-model/#step-1-disallow-timers-and-multi-threading) stands still until there is a request. Read the time
  inside the function that answers. The deploy warns with file and line if a file in `api/`, or one of the app's own that it imports, does not.

## Redirects and headers

Write them in `vercel.json`, or in files called `_redirects` and `_headers` where your build copies them to the root of the
static output: usually `public/`, or `static/` in SvelteKit. [Redirects and headers](https://flowstack.build/docs/redirects) has an example of each, and
what to know about caching.

- An invalid rule in `_redirects` or `_headers` fails the deploy, and your live version stays. The log names the line. Typical
  causes are `301!`, conditions such as `Country=us`, status 404, and a 200 rule to another host.
- A redirect also applies where a file exists.
- `/* /index.html 200` works: files are still served, and every other address gets your home page.
- Both files apply to static files only. A route in `api/` sets its own headers, and a 200 rule
  cannot call one: use a [rewrite in `vercel.json`](#rules-in-verceljson) for that.

### Rules in vercel.json

`rewrites`, `redirects` and `headers` in `vercel.json`, next to `package.json`, work as
[on Vercel](https://vercel.com/docs/project-configuration/vercel-json). [The docs](https://flowstack.build/docs/redirects) have the order of the rules, and
what a rewrite to a route or to another host does.

- The host of a rewrite must be fixed, and not one on `flowstack.build`. Its answer is streamed, and nothing is cached.
- Headers also apply to pages of your app's server. Among rules the last one wins.
- With a page `stock.html`, a rewrite for `/stock` never applies, because pages are served without `.html`.
- A redirect whose destination has a query drops the visitor's own query.
- An error never gets the long cache time of a rule.
- A rule that cannot work is left out, and the log says why and what to do instead: `has`, `missing`, rewrites to
  a service, and patterns such as `/:year(\\d{4})` in a redirect or a rewrite to a file.
- With a rewrite to a route or another host, an address without a file is answered from Tokyo, which takes longer
  for a visitor far away.

## Keys and settings for API routes

Give your `api/` routes a key or a setting by listing it in the `env:` of the deploy
step, with the prefix `FLOWSTACK_ENV_`:

```yaml
      - uses: flowstack-build/deploy-action@v1
        id: deploy
        env:
          FLOWSTACK_ENV_DATA_API_KEY: ${{ secrets.DATA_API_KEY }}
```

Store the value first, with `gh secret set DATA_API_KEY`. The route reads it as
`env.DATA_API_KEY`.

- Only `api/` routes and the app's server can read these. Never put a key in page code, which is public.
- Never store a trader's exchange keys here.
- Anyone can call a route that uses a paid key. Set a spending limit at the provider.
- The deploy warns about a variable that your code needs and the workflow does not set. A default, such as
  `env.LIMIT ?? 10`, or a check, such as `if (env.DEBUG)`, gives no warning. A default on `localhost` does, unless it is the address of the app itself.
- Dependabot's branches cannot read your secrets, so their deploys fail.

[Variables and keys](https://flowstack.build/docs/variables#good-to-know) has the rest: names, sizes, and how to change or remove a value.

## Secrets in the page

Before anything goes online, the deploy searches the files that everyone could open for your app's secrets. If it finds
one, it fails, and names the variable and the file, never the value. [If a secret is in the
page](https://flowstack.build/docs/variables#if-a-secret-is-in-the-page) says what to do.

- It knows the values of your variables and `.env` files, and finds the keys of wallets and of many services in the code too.
- Addresses, anon and publishable keys, and most keys under a name such as `VITE_` pass.
- If everyone may have a value that it stops, name its variable in `public-variables`. That never allows a private key or a seed phrase.
- It does not find every secret. Never put one into page code.

## The app's log

What routes, an app's [server](#apps-with-a-server) and scheduled jobs write with `console` is kept for seven days, and so is the reason of every crash. This needs no setup.
The Flowstack CLI reads it, with `flowstack logs` in the app's folder. Install it with `npm install -g @flowstack-build/cli`.

- **Only people who can write to the repository can read it.** For that, the CLI creates a branch called `flowstack-logs-…` about twice a day, and deletes it seconds later. Its run deploys nothing.
  Other workflows and hosts that react to every branch see it too.
- [It has limits](https://flowstack.build/docs/app-errors#read-the-log), so lines can be missing, also from an app that logs little. Each kind of error is shown once, with its count. An answer with HTTP 5xx is noted even if the app logged nothing.
- Of a request, the log has the method, path and status, and nothing else that the visitor sent, unless the app logs it. Do not log personal data.
- **Values of variables are hidden** if they have 8 characters or more, and so are the headers `authorization`, `cookie` and `set-cookie`, and what follows `Bearer` or `Basic`. This recognizes only the whole value: never log a key on purpose.
- **Stack traces name the app's own files and lines,** such as `api/prices.ts:12`, and of a package only the file. For this, the app's Worker holds a table with names of files and line numbers,
  but no code. Nobody can load it from the app's address, and a visitor of the live app sees no stack at all. Of a server that a framework built, the files are those of the build.
- Every run of a [scheduled job](#scheduled-jobs) is counted, also one that logged nothing.
- Lines appear a few seconds after the answer. Those of a WebSocket, or of a stream that is filled while the visitor reads it, wait for the next request and can get lost.
- When a request uses up its CPU time or memory, the log says that it stopped, but not what it logged before.
- The visitor never waits for the log. If it cannot be reached, the lines are lost and the app goes on.

## Scheduled jobs

The live app can call its own routes on a schedule, for example for a price alert. List the jobs in
`vercel.json`, next to `package.json`. Times are in UTC:

```json
{ "crons": [{ "path": "/api/alerts", "schedule": "*/5 * * * *" }] }
```

```ts
// api/alerts.ts
export default async function handler(request: Request, env: Record<string, string>) {
  if (!env.CRON_SECRET || request.headers.get('authorization') !== `Bearer ${env.CRON_SECRET}`) {
    return new Response('Unauthorized', { status: 401 });
  }
  // Check the prices and send the alert here.
  return new Response('ok');
}
```

- Flowstack sets `CRON_SECRET` and sends it with each run. Keep the check: without it, anyone can
  start the job.
- An app can have 5 jobs, each at most once a minute. Previews never run them.
- A schedule has five fields with numbers, `*`, `,`, `-` and `/`, without names such as `MON`. Set only
  one of day of the month and day of the week.
- A run is one `GET` request. It must answer within 30 seconds, and a failed run is not repeated.
- A run can be late or missing. Do not use a job for something that must happen on time.
- [The app's log](#the-apps-log) counts every run of each job: how often it answered with which HTTP status, and when first
  and last. A job does not have to log that it ran. The log of a live deploy also shows the last five runs.
- Remove a job from `vercel.json` to stop it with the next deploy.

## Inputs

All optional.

| Input | Default | Use it when |
|---|---|---|
| `build-command` | your `build` script | your build command is something else |
| `output-dir` | detected | detection picks the wrong folder |
| `working-directory` | detected | several folders have an app, or the deploy asks for it |
| `server` | detected | the deploy leaves out the page's own Node.js server: name the file that starts it, relative to the repository, such as `backend/server.js`. `none` runs no server. See [which server runs](#which-server-runs) |
| `public-variables` | none | the deploy stops for a value that everyone may have: names of variables, separated by commas. See [secrets in the page](#secrets-in-the-page) |
| `github-token` | the workflow's token | you want another token to read which branch is the default |
| `api-url` | `https://api.flowstack.build` | you are testing against another deploy API |

Source: built from `packages/deploy-action` in the Flowstack monorepo.
