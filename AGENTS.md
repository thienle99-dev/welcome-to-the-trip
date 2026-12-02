# AGENTS.md

Single-page Đà Lạt trip invitation. Vue 3 + Vite + Tailwind v4 + canvas-confetti. No router, backend, tests, lint, or typecheck.

## Commands

- `pnpm dev` — dev server on :5173 (one may already be running; check `lsof -nP -iTCP:5173 -sTCP:LISTEN` before starting another).
- `pnpm build` — the only verification step. Run it after edits; there is nothing else to run.
- Use **pnpm**, not npm. `pnpm-lock.yaml` + `node_modules/.pnpm` are the real install state; `package-lock.json` is a stale leftover — do not run `npm install`.
- `pnpm-workspace.yaml` holds `minimumReleaseAgeExclude` for pnpm's supply-chain policy. A brand-new dependency version may be rejected until added there.

## Layout

- `src/App.vue` (~650 lines) — all state, timers, canvas leaf particles, and the whole template. `src/style.css` (~186 lines) — Tailwind import, `@theme` tokens, all keyframes.
- Tailwind v4 via `@tailwindcss/vite`: no `tailwind.config.js`. Theme colors/fonts live in the `@theme` block in `src/style.css` (`pine-700`, `pine-950`, `cream`, `font-display`).
- Background landscape is inline SVG in `App.vue` (sky, ridges, mist, pine pattern), not an image. `public/vf3-friends.png` is the car; `public/car.png` is unused.
- Favicon: `public/favicon.svg` is the source; the PNG/ICO sizes are rendered from it via headless Chrome + `sips` (no ImageMagick here). Re-render all sizes if you change the SVG.

## Behavior quirks

- Flow is invitation-first: `invitation` → `success` or `declined`. Confetti fires on "Tham gia" / CTA / signpost clicks, **not** on mount.
- URL query params drive content: `?name=` personalizes the heading, `?date=` or `?departure=` (YYYY-MM-DD) shows a countdown. Nothing else reads env or config.
- All user-facing copy is Vietnamese; keep it Vietnamese.

## Conventions to follow

- Every `setTimeout` must go through the `schedule()` helper (tracked in `scheduled`, cleared in `onBeforeUnmount`). Don't call `window.setTimeout` directly.
- New animations: add the keyframe in `src/style.css` **and** a neutralizer in the trailing `@media (prefers-reduced-motion: reduce)` block.
- Parallax uses CSS vars (`--parallax-*-x/y`) set on `.scene`; z-index layering is hand-tuned (landscape -2, leaves 2, grain 5, car 8/11, squirrel 9, content 10).
- Commits use `feat: ...` style messages on `main`; no git hooks.
