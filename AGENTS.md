# Agent instructions

This repository is public and accepts external pull requests. Keep lint, typecheck, and tests in `.github/workflows/ci.yml`. Do not delete that workflow.

## Before pushing or merging to `main`

Run the same commands CI runs, and fix failures locally before you push:

```bash
pnpm install --frozen-lockfile
pnpm run build
pnpm run ci
```

`package.json` defines those scripts as:

- `pnpm run build` — `tsup && mkdir -p dist/theme && cp src/styles.css dist/styles.css && cp src/theme/*.css dist/theme/`
- `pnpm run ci` — `pnpm run lint && pnpm run test:run && pnpm run check-types`
- `pnpm run lint` — `biome check .`
- `pnpm run test:run` — `vitest run`
- `pnpm run check-types` — `tsc --noEmit`

Use these commands. `pnpm test` is `vitest` in watch mode and is not the CI check. The package manager is pnpm (`packageManager` is `pnpm@11.12.0`).

If you change dependencies, run `pnpm install`, commit `pnpm-lock.yaml`, then run `pnpm install --frozen-lockfile` before `pnpm run build` and `pnpm run ci`.

## Publish

Publishing stays `npm publish --access public --provenance` with `NODE_AUTH_TOKEN` set from `secrets.NPM_TOKEN`. `prepublishOnly` is `pnpm run build`, and npm runs it during publish. Do not add a second build step to `.github/workflows/publish.yml`.
