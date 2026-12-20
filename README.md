# portfolio

Personal portfolio site for Wardana Dwi Mulia. It is a single-page React app with hero, profile, experience, capabilities, selected work, and contact sections, plus a downloadable resume PDF.

- Live site: <https://natsumeaoii.github.io/portfolio/>
- Source of truth for content: `src/i18n/en.ts`, `src/i18n/id.ts`, and `src/i18n/types.ts`

## What this project is

This repository builds a static portfolio site and deploys it to GitHub Pages at the site root (`base: '/'` in `vite.config.ts`). The app renders one main portfolio page and a 404 view for unknown paths. Initial theme/locale are set before React mounts to reduce flash of incorrect theme/language.

## Tech stack

- Vite 6
- React 19
- TypeScript (strict)
- Tailwind CSS v4 (via `@tailwindcss/vite`)
- Vitest + Testing Library + jsdom
- ESLint

## Quick start

```bash
npm install
npm run dev
```

Then open `http://localhost:5173/` (the Vite base is `/`, not `/`).

## Scripts

| Command | Purpose | Source |
|---|---|---|
| `npm run dev` | Start Vite dev server | `package.json` |
| `npm run build` | Typecheck (`tsc -b`) then build with Vite | `package.json` |
| `npm run preview` | Preview the production build locally | `package.json` |
| `npm run lint` | Lint `src/` with ESLint | `package.json` |
| `npm test` | Run Vitest once | `package.json` |
| `npm run test:watch` | Run Vitest in watch mode | `package.json` |

## Configuration

- No `.env` file or runtime environment variables are required by the checked-in code.
- Vite base path is set to `/` in `vite.config.ts`.
- Theme and locale are persisted in `localStorage` keys `portfolio-theme` and `portfolio-locale` (client-side only).
- The contact form opens a `mailto:` link to the configured email address; it does not submit to a backend.

## Project structure

```text
.
├── .github/workflows/deploy.yml   # CI: lint, typecheck, test, build, deploy dist/ to gh-pages
├── public/                        # Static assets (404 redirect page, fonts, images, resume PDF, icons)
├── src/
│   ├── main.tsx                   # Entry point: restores GH Pages redirect, mounts React
│   ├── App.tsx                    # Root layout: home page or 404 view
│   ├── index.css                  # Global styles/theme tokens
│   ├── constants.ts               # Section IDs/order
│   ├── redirect.ts                # Safe ?redirect= parsing
│   ├── context/settings.tsx       # Theme + locale state, document metadata
│   ├── hooks/useActiveSection.ts  # Active nav section tracking
│   ├── i18n/                      # Locale content + shared types/constants
│   ├── components/                # UI sections/components
│   ├── pages/NotFound.tsx         # 404 view
│   └── test/                      # Vitest + Testing Library tests
├── index.html                     # HTML shell, metadata, initial theme/locale script
├── vite.config.ts                 # Vite/Vitest config, root base (`/`), CSS inlining
└── package.json
```

## Editing content

- English copy: `src/i18n/en.ts`
- Indonesian copy: `src/i18n/id.ts`
- Shared data/types (links, repo URLs, tags, `Translation` type): `src/i18n/types.ts`
- Section order/IDs: `src/constants.ts` and `src/App.tsx`
- Static assets (resume, images, icons, sitemap/robots): `public/`

Both locale files must satisfy the same `Translation` shape.

## Testing and quality checks

```bash
npm run lint
npm test
npm run build
```

`npm run build` includes TypeScript project build (`tsc -b`) before the Vite bundle.

## Deployment

GitHub Actions workflow `.github/workflows/deploy.yml` runs on pushes to `main` (and manual dispatch). It installs dependencies, runs lint, runs `tsc -b`, runs tests, builds, then publishes `dist/` to the `gh-pages` branch using `peaceiris/actions-gh-pages`.

Repository setting required outside this codebase: GitHub Pages must be configured to serve from the `gh-pages` branch (ASSUMED; not stored in repo).

## Troubleshooting

<details>
<summary><strong>The dev server loads but the page is blank or assets 404?</strong></summary>

Check the URL path. This app is configured with `base: '/'`, so the dev server is expected at `http://localhost:5173/`. If this changes again, keep `vite.config.ts`, `public/404.html`, and static metadata URLs in sync.

</details>

<details>
<summary><strong>Deep links break on GitHub Pages?</strong></summary>

The repo includes `public/404.html` and `src/redirect.ts` to restore SPA routes through `?redirect=`. If you change the base path or domain, update `vite.config.ts`, `index.html` canonical/asset URLs, `public/404.html`, and `public/sitemap.xml`/`robots.txt` together.

</details>

<details>
<summary><strong>Contact form says it opened email but no message was sent?</strong></summary>

This is expected behavior. The form uses a `mailto:` link and cannot confirm delivery. The UI keeps the draft and offers a manual mail link.

</details>

## Q&A

<details>
<summary><strong>Where do I change portfolio text?</strong></summary>

Edit `src/i18n/en.ts` and `src/i18n/id.ts`. Shared structured data (links, project repo URLs, tags) lives in `src/i18n/types.ts`. Keep both locale objects compatible with the `Translation` type.

</details>

<details>
<summary><strong>Where do I change section order or nav order?</strong></summary>

Update `src/constants.ts` (`SECTION_IDS`) and the rendered order in `src/App.tsx` / labels in `src/components/Nav.tsx`. Section numbers are derived from `SECTION_IDS`.

</details>

<details>
<summary><strong>Why does the app use `mailto:` instead of a form backend?</strong></summary>

The current implementation builds a `mailto:` URL and triggers it client-side (`src/components/Contact.tsx`). There is no API endpoint or serverless form handler in this repository.

</details>

<details>
<summary><strong>Do I need environment variables?</strong></summary>

No environment variables are referenced by the app code or build config. Theme/locale preferences are stored in browser `localStorage`.

</details>

<details>
<summary><strong>How do I update the resume?</strong></summary>

Replace `public/Wardana-Dwi-Mulia-CV.pdf`. The download link is built from `shared.resumeUrl` in `src/i18n/types.ts` using `import.meta.env.BASE_URL`.

</details>

## Contributing

- Keep content changes synchronized across English and Indonesian locale files.
- Run `npm run lint`, `npm test`, and `npm run build` before opening changes.
- For larger behavior changes, update or add tests in `src/test/`.

## Security

See [SECURITY.md](./SECURITY.md).

## License

MIT. See [LICENSE](./LICENSE).

