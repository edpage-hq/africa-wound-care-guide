# africa-wound-care-guide

## Description

User guides of Africa Wound Care (Afrique Plaie): patient, practitioner and administrator, in
French and English. They describe what the apps and the console do today; business rules live in
`africa-wound-care-docs`. Screenshots show made-up data.

## Tech stack

- [VitePress](https://vitepress.dev) (Vue-powered static site generator)
- [@viteplus/versions](https://github.com/viteplus/versions) for multi-version documentation
- TypeScript for site config/theme
- pnpm

## Prerequisites

- Node.js 20+ (see `.nvmrc`)
- [pnpm](https://pnpm.io/) 9+

## Installation

```bash
pnpm install
cp .env.example .env
pnpm docs:dev
```

The site is served locally at `http://localhost:5173/docs/` (French root at `/docs/`, English at `/docs/en/`).

## Versioning the docs

The current content in `src/` is always served as the "live" version (the one visible without a version prefix). To cut a new version when the documented project releases a breaking change:

1. Copy `src/` into `archive/<version>/` (e.g. `archive/1.0.0/`), keeping the same `en/`/root structure.
2. Bump `versionsConfig.current` in `.vitepress/config/index.ts` to the new version.
3. Keep editing `src/` for the new current version going forward.

Archived versions are served under `/<version>/` (and `/en/<version>/` for the English locale). The version switcher in the nav is generated automatically from the folders under `archive/`.

## Environment variables

| Variable        | Description                                            | Example                   |
| --------------- | ------------------------------------------------------ | ------------------------- |
| `VITE_BASE`     | Public base path the site is served from               | `/docs/`                  |
| `VITE_SITE_URL` | Canonical site URL, used in Open Graph / SEO meta tags | `https://docs.edpage.net` |

## Running tests

There's no separate test suite — the production build itself is the check: it fails on broken internal links or missing referenced assets.

```bash
pnpm lint         # ESLint + Prettier + markdownlint
pnpm docs:build   # fails on broken links/markdown
```

## Environments

| Env        | URL                                                    | Deployment                           |
| ---------- | ------------------------------------------------------ | ------------------------------------ |
| Production | <https://edpage-hq.github.io/africa-wound-care-guide/> | Automatic, on every push to `master` |

`.github/workflows/deploy.yml` publishes the guide to GitHub Pages. It runs on every push to `master` (that is, when a pull request is merged) and can be started by hand from the Actions tab (**Deploy**, then **Run workflow**). It:

1. installs the dependencies and builds the site with `VITE_BASE=/africa-wound-care-guide/` and `VITE_SITE_URL=https://edpage-hq.github.io/africa-wound-care-guide/`;
2. pushes `.vitepress/build` to the `gh-pages` branch, which GitHub Pages serves (the workflow needs `contents: write`, nothing else).

The Pages settings of the repository (source: the `gh-pages` branch) are not managed by the workflow. This repository is public, history and pull requests included: GitHub Free only serves Pages from public repositories. Never commit a secret or real patient data.

## Contacts

- Tech lead: _fill in per project_
- Product owner: _fill in per project_
