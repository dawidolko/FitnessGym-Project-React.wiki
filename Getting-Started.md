# Getting Started

## Prerequisites

- Node.js and npm. `package.json` has no `engines` field; the README says Node 18 or newer and the deploy workflow uses Node 20.
- Google Chrome installed, or `CHROME_PATH` pointing to a Chrome or Chromium binary, for `npm run build` (see [[FAQ]]).

## Clone and install

```bash
git clone https://github.com/dawidolko/FitnessGym-Project-React.git
cd FitnessGym-Project-React
npm ci        # or npm install
```

## Scripts

| Command | What it runs |
| --- | --- |
| `npm start` | `react-scripts start`; dev server on http://localhost:3000 |
| `npm run optimize:images` | `node scripts/optimize-images.js`: converts JPG and PNG files in `src/assets` to WebP with sharp |
| `npm run build` | `react-scripts build`, then `node scripts/prerender.mjs` |
| `npm run deploy` | Runs `predeploy` (`npm run build`), then `gh-pages -d build` |
| `npm test` | `react-scripts test` (Jest); the repo has no test files |
| `npm run eject` | Create React App eject (one-way) |

<img src="https://raw.githubusercontent.com/dawidolko/FitnessGym-Project-React/main/docs/readme/mobile.webp" alt="FitnessGym on a phone" width="300">

## Lint

No separate lint script. ESLint runs inside `react-scripts` with the `react-app` and `react-app/jest` configs from `package.json`.

## Build settings

The committed [.env](https://github.com/dawidolko/FitnessGym-Project-React/blob/main/.env) sets two Create React App build flags:

- `INLINE_RUNTIME_CHUNK` - false, so the runtime chunk is a file instead of an inline script
- `GENERATE_SOURCEMAP` - false, so no source maps are written to `build/`
