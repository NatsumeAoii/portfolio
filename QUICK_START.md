# Quick Start (githubportfolio-v1)

## Prerequisites
- Node.js `>=18` (`package.json` engines)
- npm (lockfile present: `package-lock.json`)

## Run locally

```bash
npm install
npm run dev
```

Open: `http://localhost:5173/portfolio/`

> The app uses Vite `base: '/portfolio/'`, so the root path `/` is not the app URL in dev.

## Production build

```bash
npm run build
npm run preview
```

## Quality checks

```bash
npm run lint
npm test
```

## Notes
- No `.env` file is required.
- Content is edited in `src/i18n/en.ts` and `src/i18n/id.ts`.
