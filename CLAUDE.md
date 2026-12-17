# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands
- `npm run dev` – dev server (uses `--webpack`, not Turbopack, because of next-pwa)
- `npm run build` / `npm start` – production build and serve (also regenerates the PWA service worker)
- `npm run lint` – ESLint (flat config in `eslint.config.mjs`)
- `npm run cypress:open` – Cypress UI; E2E specs expect the dev server on http://localhost:3000.
  There are no unit tests. Only `cypress/e2e/spec.cy.ts` is project-specific; the other specs under
  `cypress/e2e/1-getting-started` and `2-advanced-examples` are Cypress scaffolding.

## Architecture
Personal portfolio site: Next.js App Router (v16), React 19, Tailwind v4, shadcn/ui (new-york style,
add components via the `shadcn` CLI per `components.json`), GSAP animations, next-themes. Alias `@/*` -> `src/*`.

- **Pages are thin wrappers.** Each `src/app/**/page.tsx` just renders a component from
  `src/components/<section>/`. Put UI and logic in the component, not the page. Most components are
  `"use client"` because of GSAP / `useGSAP`.
- **Content is hard-coded, not fetched.**
  - Portfolio list: the `projects` array in `src/components/portfolio/portfolio.tsx`.
  - Tech stack: the `items` array in `src/components/tech-stack/techstack-items.tsx` (`learning: true` marks
    in-progress skills; custom logos live in `src/components/ui/logos/`).
- **Adding a portfolio project** touches three places: an entry in `projects`, a page at
  `src/app/portfolio/<slug>/page.tsx`, a component at `src/components/portfolio/<slug>.tsx`
  (images go in `public/images/<project>/`).
- **Root layout** (`src/app/layout.tsx`) wraps everything in `ThemeProvider` (class-based, default light)
  and renders `Nav` on every page.
- **PWA**: `next.config.ts` wraps the config in `next-pwa`, active only when `NODE_ENV=production`.
  `npm run build` rewrites `public/sw.js` and `public/workbox-*.js`, which are committed to git.
  `RegisterSW` is currently commented out in the layout.
