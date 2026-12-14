# Iconcat

[![npm](https://img.shields.io/npm/v/@iconcat/cli?color=a1b858&label=%40iconcat%2Fcli)](https://www.npmjs.com/package/@iconcat/cli)
[![docs](https://img.shields.io/badge/docs-iconcat.vercel.app-blue)](https://iconcat.vercel.app/docs)

Ship only the icon CSS your pages actually use.

Iconcat walks your app's dependency graph from framework entries, collects the
icon classes each entry reaches, and emits hashed icon CSS files split by load
timing. Icons stay out of your main stylesheet, so they no longer block first
paint on every page.

- **Entry-driven extraction**: icons are collected from code reachable from
  `_app`, pages, routes, or any entry you list, not from a global content glob.
- **Layered output**: a small blocking layer for above-the-fold icons, a
  layout-only layer that reserves size, and a non-blocking paint layer, so
  nothing shifts while the paint layer loads.
- **Framework adapters**: Next.js (Pages Router and App Router) and Vite /
  React Router render the right `<link>` tags, including a per-request
  `assetPrefix`.
- **Any Iconify icon set**, plus local SVG directories, local Iconify JSON and
  Figma components through the Tailwind adapter.

## Packages

| Package                                                                      | What it does                                                    |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [`@iconcat/cli`](./packages/cli)                                             | CLI: `iconcat extract` builds the icon catalog and CSS          |
| [`@iconcat/next`](./packages/next)                                           | Next.js integration (Pages Router `_document` head, App Router) |
| [`@iconcat/vite`](./packages/vite)                                           | Vite plugin and production stylesheet injection                 |
| [`@iconcat/tailwind`](./packages/tailwind)                                   | Tailwind CSS adapter for icon classes                           |
| [`@iconcat/extractor`](./packages/extractor)                                 | Entry-driven catalog extractor                                  |
| [`@iconcat/core`](./packages/core)                                           | Catalog and icon parsing utilities                              |
| [`@iconcat/presets`](./packages/presets)                                     | Framework entry presets                                         |
| [`@iconcat/adapter-utils`](./packages/adapter-utils)                         | Shared adapter utilities                                        |
| [`tailwindcss-plugin-iconify`](./packages/compat-tailwindcss-plugin-iconify) | Compatibility package for existing users                        |

## Getting started

Docs: **[iconcat.vercel.app/docs](https://iconcat.vercel.app/docs)**

- [Catalog extraction flow](./docs/concepts/iconcat-flow.md)
- [Next.js Pages Router](./docs/frameworks/next-pages-router.md),
  [Next.js App Router](./docs/frameworks/next-app-router.md),
  [React Router with Vite](./docs/frameworks/react-router-vite.md)
- [Custom icon libraries](./docs/reference/custom-icon-libraries.md)
- [Performance](./docs/concepts/performance.md)

## Coming from `tailwindcss-plugin-iconify`

This repository was previously `tailwindcss-plugin-iconify`. The old package
keeps working as a compatibility layer over `@iconcat/tailwind`; the
[migration guide](./docs/reference/iconcat-tailwind-api-migration.md) moves you
over step by step.

## Development

```bash
pnpm install
pnpm run build
pnpm test
```

Releases use [changesets](https://github.com/changesets/changesets): add one
with `pnpm changeset`. Merging to `master` opens a release PR; merging that PR
publishes to npm from GitHub Actions with provenance. See
[package build](./docs/reference/package-build.md).

## Credits

- [@egoist/tailwindcss-icons](https://github.com/egoist/tailwindcss-icons)
- [@iconify/tailwind](https://github.com/iconify/iconify/tree/main/plugins/tailwind)

## License

[MIT](./LICENSE) License © 2022 [Yuns](https://github.com/yunsii)
