# CLAUDE.md

## What this is

EduSnakes: a classroom Snakes & Ladders game where players earn moves by answering a teacher-built question bank. Live at https://edusnakes.vercel.app. **One static file, `index.html` (~7,400 lines), no build step, no backend, no npm.** All state lives in the browser's `localStorage`. Optional tablet "controller" mode uses PeerJS (WebRTC) from a CDN.

Do not add a bundler, framework, TypeScript, package.json or server. The zero-dependency single-file shape is a product decision (teachers open it from any static host).

## Commands

```bash
npx serve .                      # or: python -m http.server 8080   (then open http://localhost:3000 / :8080)
```

There is no build, lint or test command. Verify by running the app in a browser (see Verification). Don't open `index.html` over `file://`; serve it over HTTP so PeerJS and storage behave like production.

## Things that will bite you

- **Never print or grep-match line 2122.** `DICE_MP3_B64` is a ~36,000-character base64 audio blob on a single line. A bare `grep`/`Read` that touches it floods your context. Search with `grep -n pattern index.html | cut -c1-200`, and `Read` with `offset`/`limit` that skips that line. Same caution for any new `*_B64` constant.
- **Find code by symbol, not by line number.** The file is edited constantly and numbers drift. Modules are top-level `const X = {` objects: `Store`, `Bank`, `UI`, `QM` (question manager), `GameSetup` (alias `GS`), `BoardGen`, `BoardRenderer`, `Game`, `QuestionPopup`, `Sound`, `BGMusic`, `History`, `Leaderboard`, `Settings`, `Summary`, `Remote_Controller`, `Remote_UI`, `Remote`, `App`. Locate with `grep -n "^const Game = {" index.html`.
- **All user text must go through `UI.esc()` before entering `innerHTML`.** Teachers import their own question-bank JSON and players type names, so this is the XSS boundary. A previous fix hardened exactly this in the controller question view; don't regress it.
- **Persistence is `localStorage` only.** The question bank is under `edusnakes_bank` (`STORAGE_KEY`, read/written only via `Store`), the theme under `edusnakes-theme`. Changing the shape of stored data breaks every teacher's saved bank: add fields with defaults on read, never rename or remove, and bump a version/migration rather than assuming a clean slate.
- **Power-ups are manual-use, via pending flags.** `pendingShield`, `pendingRush`, `pendingExtraTime`, `pendingDoubleRoll` are set when a player activates one and consumed (reset to false) by the next roll/question; they are also reset when a game starts. Freeze works differently: it sets `frozen = true` on the *next player* object, and the turn-advance code clears it when that turn is skipped. A new power-up must set, consume and reset its state in `Game`, or it will leak into later turns. Power-ups are defined in `POWERUPS`; board wildcard squares in `WILDCARDS`. The sidebar lists all of them, not board-specific ones.
- **Difficulty changes board counts only, not the question pool.** This is intentional. Counts live in `BOARD_COUNTS` (`{l: ladders, s: snakes}` per board size 50/75/100 and easy/medium/hard). Don't "fix" it by filtering questions.
- **Remote controller mode: the host is authoritative.** `Remote` (PeerJS, room code from `crypto.getRandomValues`) pushes state, questions and results to tablets; controllers only send actions. A controller that disconnects mid-question must not block the host (handled by `_timeUp()` / `__timeout__`). ICE config uses Google STUN plus public TURN relays so it works behind school firewalls; keep TURN, and don't swap PeerJS for another transport without asking. The PeerJS script tag is pinned to `peerjs@1.5.4` with `defer`, and the code guards against it not having loaded.
- **Phone/tablet layout is controlled by CSS classes toggled from JS** (e.g. `ctrler-q-active` for the compact phone question layout) and by media-query order (the 540px query must sit between 600px and 380px). Changing breakpoint order silently breaks the cascade.
- **Audio only starts after a user gesture** (`Sound`, `BGMusic`); browsers block it otherwise. All sound is procedural or embedded, with no asset files.

## Code conventions

- Vanilla ES2022 inside one `<script>`. New logic goes inside the owning module object, not as loose globals. Keep the banner-comment section style (`/* ═══ NAME ═══ */`) when adding a module.
- Inline `onclick="Module.method(...)"` is the existing event pattern; follow it rather than mixing in `addEventListener` for the same screens.
- Game balance numbers (board counts, timer options, power-up effects) stay in the constants blocks near `BOARD_COUNTS` / `POWERUPS` / `TIMER_OPTIONS`.
- Match the file's existing CSS-variable theming (`var(--ink2)`, `var(--text2)`); every new UI must work in both dark and light themes.
- Commit style in this repo: `feat:`, `fix:`, `style:` prefixes, imperative, one logical change per commit.

## Verification

No automated tests, so verification is manual and must be stated explicitly. After a change, serve the app and:

1. Play a full game on the smallest board (50), with at least 2 players, answering one correct and one wrong, and reach a win.
2. Exercise the feature you touched, plus one edge case (empty question bank, 1 topic, timer expiry, refresh mid-game).
3. Check the browser console for errors, and test dark and light themes.
4. If you touched `Remote*`, join a second browser tab or phone as controller via the `?join=` URL and run a question end to end.
5. Report what you checked and what you did not.

## Security

- Don't read or commit `.env*` or credentials (also blocked in `.claude/settings.json`). This app has no secrets; if one appears, something is wrong.
- Never write user-supplied strings to the DOM unescaped (see above).

## Working agreements

- Read this file and scan the relevant module before editing; `index.html` is large and tightly coupled, so read the whole function you're changing and its callers.
- Smallest correct change; no drive-by refactors or reformatting of the 7,000-line file (it wrecks diffs and review).
- Commit, push or deploy only when asked. Never force-push.
- Ask only when blocked on a product decision; otherwise pick the sensible default and say which.
- Windows 11, PowerShell primary shell (Git Bash available). Quote paths.

## More rules (loaded on demand)

Stack conventions for my other project types live in `.claude/rules/` (`flutter-firebase.md`, `web-vanilla.md`, `laravel.md`, `ai-features.md`) and load only when matching files are touched.
