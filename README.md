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

## Documentation

What works, and what to do if something does not, is at [flowstack.build/docs](https://flowstack.build/docs). Coding agents
can read the same pages as Markdown, listed in [llms.txt](https://flowstack.build/llms.txt).

| Topic | Page |
|---|---|
| Move an existing app here, also from Vercel, Netlify or an AI builder | [Start with an existing app](https://flowstack.build/docs/existing-app) |
| Which frameworks work | [Which apps work](https://flowstack.build/docs/frameworks) |
| A page with its own Node.js server, such as Express | [Apps with their own server](https://flowstack.build/docs/own-server) |
| Routes in `api/`, and which exchanges answer a server here | [API routes](https://flowstack.build/docs/api-routes) |
| Keys and settings | [Variables and keys](https://flowstack.build/docs/variables) |
| Postgres, MySQL, MongoDB and Redis | [Databases](https://flowstack.build/docs/databases) |
| Redirects, rewrites, headers and caching | [Redirects and headers](https://flowstack.build/docs/redirects) |
| Previews, the live branch, and going back | [Previews and branches](https://flowstack.build/docs/previews) |
| A deploy that fails | [Fix a failed deploy](https://flowstack.build/docs/failed-deploy) |
| An app that fails | [Find out why an app fails](https://flowstack.build/docs/app-errors) |
| Sizes and numbers | [Limits](https://flowstack.build/docs/limits) |

## Variables for API routes

Give a key to the server under the name `FLOWSTACK_ENV_NAME`, as an `env` of the action's step. The code reads it as `NAME`, and the page
never gets it. See [variables and keys](https://flowstack.build/docs/variables).

## Scheduled jobs

The live app can call its own routes on a schedule, set in `vercel.json`. See [scheduled jobs](https://flowstack.build/docs/scheduled-jobs).

## The app's log

What routes, an app's [server](https://flowstack.build/docs/own-server) and scheduled jobs write with `console` is kept for seven days, and so is the reason of every crash. This needs no setup.
The Flowstack CLI reads it, with `flowstack logs` in the app's folder. Install it with `npm install -g @flowstack-build/cli`.

- **Only people who can write to the repository can read it.** For that, the CLI creates a branch called `flowstack-logs-…` about twice a day, and deletes it seconds later. Its run deploys nothing.
  Other workflows and hosts that react to every branch see it too.
- [It has limits](https://flowstack.build/docs/app-errors#read-the-log), so lines can be missing, also from an app that logs little. Each kind of error is shown once, with its count. An answer with HTTP 5xx is noted even if the app logged nothing.
- Of a request, the log has the method, path and status, and nothing else that the visitor sent, unless the app logs it. Do not log personal data.
- **Values of variables are hidden** if they have 8 characters or more, and so are the headers `authorization`, `cookie` and `set-cookie`, and what follows `Bearer` or `Basic`. This recognizes only the whole value: never log a key on purpose.
- **Stack traces name the app's own files and lines,** such as `api/prices.ts:12`, and of a package only the file. For this, the app's Worker holds a table with names of files and line numbers,
  but no code. Nobody can load it from the app's address, and a visitor of the live app sees no stack at all. Of a server that a framework built, the files are those of the build.
- Every run of a [scheduled job](https://flowstack.build/docs/scheduled-jobs) is counted, also one that logged nothing.
- Lines appear a few seconds after the answer. Those of a WebSocket, or of a stream that is filled while the visitor reads it, wait for the next request and can get lost.
- When a request uses up its CPU time or memory, the log says that it stopped, but not what it logged before.
- The visitor never waits for the log. If it cannot be reached, the lines are lost and the app goes on.

## Inputs

All optional.

| Input | Default | Use it when |
|---|---|---|
| `build-command` | your `build` script | your build command is something else |
| `migrate-command` | none | the app's database needs changes before a new version goes live, such as `prisma migrate deploy`. It runs after the build, with the app's variables, and not for previews |
| `output-dir` | detected | detection picks the wrong folder |
| `working-directory` | detected | several folders have an app, or the deploy asks for it |
| `server` | detected | the deploy leaves out the page's own Node.js server: name the file that starts it, relative to the repository, such as `backend/server.js`. `none` runs no server. See [which server runs](https://flowstack.build/docs/own-server#how-the-server-is-found) |
| `public-variables` | none | the deploy stops for a value that everyone may have: names of variables, separated by commas. See [secrets in the page](https://flowstack.build/docs/variables#if-a-secret-is-in-the-page) |
| `github-token` | the workflow's token | you want another token to read which branch is the default |
| `api-url` | `https://api.flowstack.build` | you are testing against another deploy API |

Source: built from `packages/deploy-action` in the Flowstack monorepo.
