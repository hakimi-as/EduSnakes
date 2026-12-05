# CLAUDE.md

Operating rules for AI coding agents in my projects. Kept short on purpose: every line here costs attention on every task, so it only holds what the code can't tell you. Stack-specific rules live in `.claude/rules/` and load only when matching files are touched. A project's own README or nested `CLAUDE.md` overrides this file; direct instructions in chat override both.

## Why / What / How

- **Why:** I build and ship small-to-mid full-stack products fast (mobile, web, AI-assisted features), often as portfolio or client work. A working, demoable, explainable result beats a clever one.
- **What:** Typical stacks are Flutter + Firebase, vanilla JS / Three.js with no build step, Laravel + Livewire, and Python (FastAPI) for ML services. Detect the stack from the repo; don't assume.
- **How:** Explore, plan, implement, verify. The rest of this file is the exceptions to that default.

## Workflow

1. **Explore first.** Read the relevant code, README and any handoff or notes file before editing. Search for an existing helper or pattern before writing a new one.
2. **Plan when the change is multi-file, ambiguous, or touches data models, auth or public APIs.** Give a short plan with a recommendation, then proceed. Skip the plan for small, clear fixes.
3. **Smallest correct change.** No drive-by refactors, renames, reformatting or new abstractions. If you spot adjacent problems, mention them; don't fix them unasked.
4. **Verify before claiming done** (next section).
5. **Ask only when blocked** by a decision that is mine to make (product behaviour, schema, destructive action). Otherwise choose the conventional default, say which in one line, and continue.

## Verification

Done means you ran it and read the output. Find the project's real checks in its README, `package.json`, `pubspec.yaml`, `composer.json` or `Makefile`, and run the ones that apply:

```bash
flutter analyze && flutter test        # Flutter
npm run lint && npm test && npm run build   # Node / Vite
php artisan test                       # Laravel (Pest)
ruff check . && pytest                 # Python
```

- Bug fixes: reproduce first, find the root cause, fix it, add a regression test if a test harness exists.
- UI changes: run the app and exercise the changed flow, including one error path and one empty state. Check the browser console / debug output for errors.
- No test harness (e.g. single-file apps): manually test the golden path plus one edge case and list exactly what you checked.
- State plainly what you did **not** verify. Never weaken, skip or delete a failing test to get green. Never report success on a failing command.

## Code principles

- Match the surrounding code (naming, structure, comment density, idiom). Consistency beats preference.
- Comments explain *why*, not *what*. No commented-out code or stale TODOs.
- Handle errors at boundaries (network, storage, permissions, user input) with a visible user message; no empty `catch`.
- Every async UI action has loading, error and empty states.
- Treat all external data as untrusted: user input, imported files (e.g. question-bank JSON, receipts), URL params, API and AI output. Validate shape and bounds; escape before rendering (`textContent`, not `innerHTML`).
- Prefer the platform and dependencies already in the project. Adding a dependency needs a stated reason; some projects are deliberately zero-dependency, so check before adding.
- Extract magic numbers and balance/config values into named constants in one place.

## Security (non-negotiable)

- Never commit or print secrets: `.env*`, `google-services.json`, `GoogleService-Info.plist`, service-account JSON, API keys, tokens. Use env vars, `--dart-define`, or the host's secret store. Keep an `.env.example` with placeholder values.
- Access control is enforced server-side (Firestore/Storage rules, Laravel policies/middleware), never only by hiding UI. Default-deny; allow by role or ownership.
- Don't log tokens or personal data. Request camera, mic and location only when needed, with a fallback if denied.
- Pin dependency versions (including CDN script tags). Don't add abandoned or unvetted packages.

## Git

- `main` is releasable. Use a short-lived branch for anything non-trivial.
- **Commit, push, merge, deploy and publish only when I ask.** Never force-push, rewrite published history, or bypass hooks/signing.
- Commits are small and focused; subject in imperative mood, 72 chars or fewer, body explains *why*. Don't mix refactors with behaviour changes.
- Don't commit build output, dependencies, generated files or large binaries. Verify `.gitignore` before the first commit of a new project.

## Documentation

Update docs in the same change as behaviour. A project README must have: one-line pitch and live link, screenshots, features, stack, **setup/run commands that work from a clean clone**, known limitations, license. Replace framework-template READMEs and set the repo description, homepage and topics.

## Environment

- Windows 11 is my main machine. PowerShell is the default shell; Git Bash is available. Use the right syntax per shell, quote paths, avoid Unix-only tooling in project scripts (provide a `.ps1` or cross-platform npm script).
- Prefer the dedicated Read / Grep / Glob / Edit tools over shell equivalents. Edit existing files rather than creating new ones, and don't create docs unless asked.
- At the end of a session, leave a short handoff (state, next steps, non-obvious context) wherever the project keeps one, and read it at the start of the next.

## Hard rules belong in config, not here

Rules with zero exceptions are enforced in `.claude/settings.json` (deny rules for secrets and destructive commands), because instructions in this file are guidance the model can weigh, not guarantees. If a line here keeps being ignored, make it a hook or deny rule instead of adding emphasis.

## Stack rules (load on demand)

Detailed conventions are in `.claude/rules/`, scoped by file path:

- `flutter-firebase.md`: Dart, Provider, Firestore, rules, offline, i18n
- `web-vanilla.md`: no-build JS/HTML/CSS apps, ES modules, localStorage, Three.js
- `laravel.md`: PHP 8.x, Laravel, Livewire, Pest
- `ai-features.md`: ML/OCR/voice/LLM features, FastAPI services, fallbacks

## Maintaining this file

Add a line only when Claude got something wrong that the code couldn't have told it. Before adding, ask: *would removing this cause a mistake?* If not, don't add it. Prune stale or conflicting lines whenever you touch this file; keep it under 200 lines. Personal, uncommitted preferences go in `CLAUDE.local.md` (gitignored).
