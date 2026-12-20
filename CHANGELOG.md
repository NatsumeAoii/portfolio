# Changelog

All notable changes to this project should be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows Semantic Versioning where version tags are used.

## [Unreleased]

### Added
- Documentation set: quick start, architecture, troubleshooting, security policy, and code of conduct. (docs-only)

### Changed
- README refreshed to match the current section order, base path, scripts, and contact-form behavior.

## [0.1.0] - 2026-12-16

### Added
- Initial portfolio site implementation (React + Vite + TypeScript + Tailwind) with sections for profile, experience, capabilities, work, and contact.
- GitHub Pages SPA redirect handling (`public/404.html`, `src/redirect.ts`).
- Tests, lint config, and deploy workflow.

### Changed
- Moved portfolio to project-site base path `/portfolio/`.
- Reordered sections to Profile, Experience, Capabilities, Work, Contact. (`5c82989`)
- Improved contact form UX (live validation, focus handling, clearer status/recovery behavior). (`86eb0bc`)

