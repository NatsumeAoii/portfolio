# Architecture Overview (githubportfolio-v1)

## Runtime model
- Static single-page application built with Vite.
- React renders into `#root` from `src/main.tsx`.
- Vite `base` is currently set to `/` in `vite.config.ts` (changed by `f5896ba`). Note: some static metadata files still reference `/portfolio/` paths; keep them in sync when changing base/deployment target.

## Startup flow
1. `index.html` sets initial `data-theme` / `lang` / `data-initial-*` attributes before app mount.
2. `src/main.tsx` reads `?redirect=` (GitHub Pages SPA fallback) via `src/redirect.ts` and restores the original path with `history.replaceState`.
3. `main.tsx` mounts `SettingsProvider` and `App`.
4. `App.tsx` selects `PortfolioPage` or `NotFound` based on pathname/base.

## Main modules
- `src/components/*`: presentational sections (Hero/About/Experience/Skills/Projects/Contact/Footer/Nav).
- `src/context/settings.tsx`: theme + locale state, localStorage persistence, document metadata updates.
- `src/i18n/*`: typed translations (`en`, `id`) and shared language-neutral constants.
- `src/hooks/useActiveSection.ts`: scroll-based active section tracking for nav.
- `src/redirect.ts`: safe same-origin redirect parsing for 404 fallback.

## Styling/build behavior
- Global styles and tokens in `src/index.css`.
- Tailwind v4 is enabled through `@tailwindcss/vite`; styles are mostly handcrafted CSS with shared tokens.
- `vite.config.ts` includes a custom build plugin that inlines the generated CSS into `index.html` and removes the CSS asset.

## Testing
- Vitest + jsdom (`vite.config.ts` test config).
- Tests live in `src/test/` and cover rendering, controls, contact behavior, project filtering, redirect parsing, and accessibility-related behaviors.


