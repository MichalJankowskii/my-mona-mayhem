# Mona Mayhem

## Project Overview
- Mona Mayhem is a small Astro v5 app for a GitHub contribution battle arena.
- The app runs server-side with the Node adapter in standalone mode, so treat it as SSR-first rather than a static export.
- Core app code lives in [src/pages](src/pages); static assets live in [public](public). The [docs](docs) and [workshop](workshop) folders are reference material and should not be duplicated into agent guidance.

## Working Rules
- Keep changes minimal and aligned with the existing file structure.
- Prefer Astro and TypeScript conventions already used in the repo.
- For dynamic API routes, use `APIRoute` and set `export const prerender = false`.
- Avoid adding client-side JavaScript unless the task needs it.
- Follow the nearest existing page or route as the source of truth for formatting, structure, and naming.

## Commands
- `npm run dev` starts the local Astro dev server.
- `npm run build` is the primary validation command.
- `npm run preview` serves the production build locally.
- There is no dedicated lint or test script in [package.json](package.json), so build is the main check.

## Useful References
- [README.md](README.md) for the workshop context and high-level repository overview.
- [astro.config.mjs](astro.config.mjs) for runtime and adapter settings.
- [src/pages/index.astro](src/pages/index.astro) for the homepage structure.
- [src/pages/api/contributions/[username].ts](src/pages/api/contributions/[username].ts) for the current API route pattern.