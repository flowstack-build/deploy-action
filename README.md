# Deploy to Flowstack

Push to git and your app is live on Flowstack. This action builds your app on
your own GitHub Actions minutes, turns your `api/` folder into API routes, and
deploys it. No deploy secret is needed: GitHub's OIDC token proves which repo
the deploy comes from.

- Pushes to `master` or `main` go live at `https://<repo>.flowstack.build`. If your repository has
  both, only the default branch goes live, and the other one gets a preview. A default branch with
  another name also gets a preview: rename it to `main`, or push to `main`, to go live.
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

The first deploy to a new address waits until the address works, which usually takes 15 to 40
seconds. Later deploys do not wait.

## Bringing an existing app

Add the workflow file and push a branch first. It gets its own preview, and your old host keeps
running. Flowstack serves your built static files and runs the routes in `api/`. It does not run a
framework's server.

- Vite, Create React App, static Astro and plain HTML work as they are.
- Next.js needs `output: 'export'`, without `cacheComponents` and `partialPrefetching`. Move
  `app/api/x/route.ts` to `api/x.ts`.
- SvelteKit needs `@sveltejs/adapter-static` with `fallback: 'index.html'` and `ssr = false`.
  React Router needs `ssr: false`. Nuxt needs `nuxt generate`.
- In a monorepo, set `working-directory` to the app's folder.
- Vercel routes must return a `Response` in place of calling `res`.
- Set variables again: `FLOWSTACK_ENV_NAME` for routes, and the plain name, such as `VITE_API_URL`,
  for the build.

A page that loaded prices on a server now shows those from the moment it was built. Load them in
the browser or from an `api/` route.

Rewrites, redirects and headers in `vercel.json` and `netlify.toml` have no effect. Move them to
[`_redirects` and `_headers`](#redirects-and-headers).

## What it detects

- Package manager from your lockfile (Yarn, pnpm, npm or Bun), then runs your
  `build` script if there is one.
- Output folder: Vite, Astro and Vue CLI `dist`, Next.js `out`, SvelteKit and Create React
  App `build`, React Router `build/client`, Nuxt `.output/public`, a `public` folder, or an
  `index.html` at the repo root.
  If your build also writes a page to `dist`, `build` or `out`, the deploy asks you to
  choose with `output-dir`. A root `index.html` cannot load files from `src/`; put the
  page and its files in `public/`.
- API routes: `api/hello.ts` serves `/api/hello`, and `api/users/[id].ts` serves
  `/api/users/:id` with the value on `request.params.id`. Each file exports a
  default handler `(request, env, ctx) => Response`. Everything else is served
  from your static files.
- Unknown addresses: your `404.html` if you have one and `_redirects` does not say otherwise, otherwise your home page, so that
  client-side routers work. An unknown address under `/api/` answers 404 with JSON.
- A route that crashes answers 500 with JSON. A preview includes the error message and the
  stack, which anyone with its address can read. The live app never shows them.
- Only `.ts` and `.js` files become routes. Code outside the handler also runs once
  during the deploy, so do not call `fetch`, set timers or create random values there.

## Redirects and headers

Put a file called `_redirects` or `_headers` where your build copies it to the root of the static
output: usually `public/`, or `static/` in SvelteKit. Neither file is served.

```txt
# _redirects: from, to, status (302 if left out)
/old /new 301
/coin/* /coin 200
```

```txt
# _headers
/*
  X-Frame-Options: DENY
```

The syntax and limits are Cloudflare's, for
[redirects](https://developers.cloudflare.com/workers/static-assets/redirects/) and
[headers](https://developers.cloudflare.com/workers/static-assets/headers/).

- An invalid rule fails the deploy, and your live version stays. The log names the line. Typical
  causes are `301!`, conditions such as `Country=us`, status 404, and a 200 rule to another host.
- A redirect also applies where a file exists.
- `/* /index.html 200` works: files are still served, and every other address gets your home page.
- Both files apply to static files only. A route in `api/` sets its own headers, and a 200 rule
  cannot call one.
- Do not set a long `max-age` or `immutable` for a whole folder such as `/assets/*`. The rule also
  applies to the answer for a missing file, so a visitor could keep a wrong page in place of a
  script.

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

- Only `api/` routes can read these. Never put a key in page code, which is public.
- Your app is public, so anyone can call a route that uses a paid key. Let the route
  make only the requests your app needs, and set a spending limit at the provider.
- Never store a trader's exchange keys here.
- Every deploy sends the full list. A changed secret, or a line you remove, takes effect
  with the next deploy.
- The deploy warns about a variable that a route reads and the workflow does not set.
- An empty value fails the deploy, because that is what GitHub gives for a secret that
  does not exist. Dependabot's branches cannot read your secrets, so their deploys fail.
- Names use letters, numbers and underscores, and start with a letter. `ASSETS` is
  reserved. An app can have 64 variables of up to 5 KB each.
- The action logs the names, never the values. GitHub masks secrets in the log, but
  prints a value that you write directly in the workflow file.

## Inputs

All optional.

| Input | Default | Use it when |
|---|---|---|
| `build-command` | your `build` script | your build command is something else |
| `output-dir` | detected | detection picks the wrong folder |
| `working-directory` | `.` | the app lives in a subfolder |
| `github-token` | the workflow's token | you want another token to read which branch is the default |
| `api-url` | `https://api.flowstack.build` | you are testing against another deploy API |

Source: built from `packages/deploy-action` in the Flowstack monorepo.
