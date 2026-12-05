---
paths:
  - "**/*.html"
  - "**/*.css"
  - "**/*.js"
  - "**/*.mjs"
  - "**/vite.config.*"
---

# Web (vanilla JS / static / Three.js)

If the project has a `package.json` and bundler, follow it. If it doesn't, it's deliberately no-build: do not add npm, a bundler, TypeScript or a framework unless asked.

## No-build projects
- Native ES modules (`<script type="module">`) with relative paths and explicit `.js` extensions. No bare specifiers.
- Serve over HTTP to test (ES modules fail on `file://`): `npx serve .` or `python -m http.server 8080`.
- CDN scripts and styles pin an exact version. Never `@latest`.
- Large single-file apps: read the whole relevant section before editing; sections are tightly coupled. Keep banner comments that delimit sections, and put new state, UI and logic with their siblings.

## Persistence
- `localStorage` keys are namespaced and versioned (`app_feature_v1`). Wrap reads and writes in `try/catch` (private mode and quota errors), parse JSON defensively, bump the version suffix to migrate.
- Never store real credentials or tokens client-side. Client-only "auth" is a demo placeholder and must be labelled as one.

## Safety and quality
- Never put user-supplied text into `innerHTML`; use `textContent` or build nodes. This includes imported JSON, names, and form fields.
- Semantic HTML, labelled inputs, visible focus, keyboard operability, adequate contrast.
- Respect `prefers-reduced-motion` and `prefers-color-scheme`. Layout works at 375px wide.
- Feature-detect newer APIs (Web Speech, Web Audio); provide a non-supporting fallback.
- Audio starts only after a user gesture.
- File names have no spaces or symbols (`style-price.html`, not `style&price.html`).
- Optimise images and add `alt`; prefer local assets over hotlinks for production.

## Three.js / canvas / games
- Reuse geometries, materials and vectors; don't allocate inside the render loop. Dispose of removed geometry, materials and textures.
- Use `InstancedMesh` for repeated meshes. Pre-allocate lights at startup; adding lights at runtime recompiles shaders and stutters.
- Clamp the frame delta (for example `Math.min(dt, 0.05)`) so a backgrounded tab can't explode simulation.
- Procedural generation takes a seed so bugs are reproducible.
- Balance numbers and tables live in one constants block or file.
- Run expensive AI (pathfinding) on an interval, not every frame.

## Vite projects
`npm run dev` to develop, `npm run build` outputs to `dist/` (set that as the output dir on Vercel/Netlify). Environment variables exposed to the client must be prefixed `VITE_` and are public.
