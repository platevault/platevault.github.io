# PlateVault docs site

This repo only serves the built docs at <https://platevault.github.io>.

GitHub Pages serves the `gh-pages` branch (root). The branch is build output from
[platevault/platevault](https://github.com/platevault/platevault): `apps/docs` (Astro Starlight)
and `docs/manual`. Its `docs.yml` workflow pushes to `gh-pages` with `DOCS_DEPLOY_KEY`.

Do not edit this repo's `main` to change the site; change the source in platevault/platevault.
