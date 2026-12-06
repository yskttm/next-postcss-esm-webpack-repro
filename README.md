# Reproduction: ESM-only PostCSS plugin with `next build --webpack`

Minimal repro for [vercel/next.js](https://github.com/vercel/next.js) — webpack fails to load PostCSS plugins referenced **by package name** when the package is ESM-only (`postcss-nested`).

Based on the official [reproduction-template](https://github.com/vercel/next.js/tree/canary/examples/reproduction-template).

## Reproduce

```bash
npm install
npm run build:webpack
```

**Expected (bug):** build fails with e.g. `TypeError: require(...) is not a function` (with plugin options) or `TypeError: Cannot convert object to primitive value` (with `'postcss-nested': true`).

## Control

With Turbopack (default where applicable), the same PostCSS config succeeds:

```bash
npm run build
```

## Config

- `postcss.config.js` references `postcss-nested` by name.
- `app/globals.css` uses nesting so PostCSS runs during the build.

## Environment

Run `npx --no-install next info` in this directory and paste the output into the GitHub issue if needed.