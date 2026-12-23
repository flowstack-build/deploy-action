# Deploy to Flowstack

Push to git and your app is live on Flowstack. This action builds your app on
your own GitHub Actions minutes, turns your `api/` folder into API routes, and
deploys it. No deploy secret is needed: GitHub's OIDC token proves which repo
the deploy comes from.

- Pushes to `master` or `main` go live at `https://<repo>.flowstack.build`.
- Other branches get a preview at `https://<repo>--<branch>.flowstack.build`.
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

## What it detects

- Package manager from your lockfile (Yarn, pnpm, npm or Bun), then runs your
  `build` script if there is one.
- Output folder: Vite or Astro `dist`, Next.js static export `out`, a `public`
  folder, or an `index.html` at the repo root.
- API routes: `api/hello.ts` serves `/api/hello`, and `api/users/[id].ts` serves
  `/api/users/:id` with the value on `request.params.id`. Each file exports a
  default handler `(request, env, ctx) => Response`. Everything else is served
  from your static files.

## Inputs

All optional.

| Input | Default | Use it when |
|---|---|---|
| `build-command` | your `build` script | your build command is something else |
| `output-dir` | detected | detection picks the wrong folder |
| `working-directory` | `.` | the app lives in a subfolder |
| `api-url` | `https://api.flowstack.build` | you are testing against another deploy API |

Source: built from `packages/deploy-action` in the Flowstack monorepo.
