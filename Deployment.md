# Deployment

## GitHub Actions to the gh-pages branch

[.github/workflows/deploy.yml](https://github.com/dawidolko/FitnessGym-Project-React/blob/main/.github/workflows/deploy.yml):

| Item | Value |
| --- | --- |
| Triggers | `push` to `main` or `master`, and `workflow_dispatch` |
| Runtime | `ubuntu-latest`, Node 20 with npm cache |
| Steps | `npm ci`, `npm run optimize:images` (`continue-on-error: true`), `npm run build` with `CI=false` |
| Publish | `peaceiris/actions-gh-pages@v4` pushes `./build` to the `gh-pages` branch with `cname: fitnessgym.dawidolko.pl` |
| Permissions | `contents: write` |

GitHub Pages serves the site from the `gh-pages` branch.

`CI=false` stops Create React App from treating lint warnings as errors during the build.

## Manual alternative

`npm run deploy` builds (via `predeploy`) and runs `gh-pages -d build`, which also pushes to `gh-pages`. `public/CNAME` is copied into `build/`, so the custom domain is kept.

## Domain

`fitnessgym.dawidolko.pl`, set in [CNAME](https://github.com/dawidolko/FitnessGym-Project-React/blob/main/CNAME), [public/CNAME](https://github.com/dawidolko/FitnessGym-Project-React/blob/main/public/CNAME), the workflow `cname` input and `homepage` in `package.json`.

## Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `CI` | workflow | Set to false so build warnings do not fail the build |
| `INLINE_RUNTIME_CHUNK` | `.env` | Keep the runtime chunk as a file, not an inline script |
| `GENERATE_SOURCEMAP` | `.env` | Skip source maps in the build |
| `CHROME_PATH` | `scripts/prerender.mjs` | Optional path to the browser used for prerendering |

Secrets: `secrets.GITHUB_TOKEN` (the built-in token) is passed to the deploy action.
