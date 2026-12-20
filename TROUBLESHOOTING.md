# Troubleshooting (githubportfolio-v1)

## `npm run dev` works but opening `http://localhost:5173/` looks wrong
**Cause:** Vite `base` is `/portfolio/`.
**Fix:** Open `http://localhost:5173/portfolio/`.

## Build fails in CI or locally on type/lint/test
**Checks (same order as CI):**
```bash
npm run lint
npx tsc -b
npm test
npx vite build
```
See `.github/workflows/deploy.yml` for the exact pipeline.

## Contact form does not actually send email
**Cause:** The form uses a `mailto:` link (`src/components/Contact.tsx`) and depends on the user's mail client.
**Fix:** This is expected. Use the fallback mail link shown in the UI. A backend/service is required for true delivery confirmation.

## Language/theme resets unexpectedly
**Cause:** Preferences are stored in browser `localStorage` (`portfolio-theme`, `portfolio-locale`). Storage may be unavailable or cleared.
**Fix:** Verify browser storage settings; defaults are light theme + Indonesian.

## GitHub Pages shows 404 for a route refresh
**Cause:** Base-path/redirect mismatch.
**Fix:** Confirm `vite.config.ts` base, `public/404.html` redirect target (`/portfolio/?redirect=...`), and Pages deployment source (`gh-pages` branch).
