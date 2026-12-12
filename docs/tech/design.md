# Technical design

How the app is built. Behavior is in `docs/spec/`; this file says how.

## Constraints

- Web app installed on the iPhone from Safari (no Mac, no native app).
- Runs fully in the browser, offline. No server.
- One user. Data stays on the phone; export / import is the only way out.

## Stack

| Topic | Choice | Why |
|---|---|---|
| Language | TypeScript, `strict` | Decided in the brainstorm (D4) |
| UI | React | The framework AI agents know best |
| Build | Vite | Fast, standard for React + TS |
| Package manager | pnpm | Fast, strict about dependencies |
| Node | Current LTS, pinned in `.nvmrc` | Same version locally and in CI |
| Offline, install | `vite-plugin-pwa` (manifest + service worker) | Works offline, installable on the home screen |
| Storage | IndexedDB through Dexie | Structured data, large enough, reactive queries |
| Validation | Zod | One schema for validation, types and JSON Schema |
| Routing | React Router, hash mode | Works on any static hosting with no server rewrite |
| Tests | Vitest; Playwright (WebKit) later | Fast unit tests; WebKit is the engine of iOS |
| Lint, format | ESLint + Prettier | Standard |
| Hosting | GitHub Pages, public repo | Free, HTTPS (needed for a PWA). No personal data in the repo |
| CI/CD | GitHub Actions | Typecheck, lint, test, build on each push; deploy `main` |

Exact versions are pinned in `package.json` at setup.

## Architecture

Three layers. Dependencies go one way: `ui` → `domain`, `ui` → `platform`.
`domain` depends on nothing.

```
src/
  domain/     pure TypeScript: all spec rules, no DOM, no storage
  platform/   adapters for browser APIs: clock, audio, wake lock,
              storage, share, file picker
  ui/         React screens; thin: call domain, show the result
```

- **domain** holds everything that the spec scenarios test:
  - file schema and validation, with French error messages;
  - steps of a timed session (`buildSteps`);
  - workout engines (timed and reps), as pure reducers:
    `(state, event, now) → state`;
  - target reps and « Dernière fois »;
  - week status and suggestion;
  - import merge and export selection.
- **platform** hides each browser API behind a small interface. Tests use
  fakes (fake clock, silent audio, in-memory storage).
- **ui** has one folder per screen: `today`, `workout`, `editor`,
  `transfer` (export / import).

## Data

### Stores (IndexedDB)

| Store | Content |
|---|---|
| `programs` | One row per program: an internal `id` + the program as in the file format |
| `workouts` | One row per saved workout, as in the file format |
| `current` | The workout in progress (0 or 1 row): engine state |
| `settings` | Active program id, date of the last export |

- The program and workout shapes are the ones of `file-format.md`. One
  model for storage and files: no conversion layer.
- Inside a program, sessions are referenced by name (names are unique in
  a program). Simple for the coach to write.
- On first start, the app calls `navigator.storage.persist()`. Data on
  the phone can still be lost: the weekly export is the backup.

### Workout in progress

- The engine state is saved in `current` after each event.
- When the app goes to the background (`visibilitychange` → hidden), the
  workout is paused, then saved. So after a call or a closed app, it
  comes back paused where I left it (spec week.md, S10).
- At the end, the workout is saved in `workouts` (if at least one set
  or effort step was done) and `current` is cleared.

### Week status

Computed each time from the workouts, never stored.

- Each workout started from a slot keeps the slot: its position in the
  week plan and its list of sessions.
- Workouts of this week (Monday 00:00 to Sunday 23:59, local time), not
  outside the plan, are grouped by slot. Each group marks one slot:
  1. the slot at the same position, if it has the same sessions;
  2. else the first slot not done that contains one of the group's
     sessions (the plan or the active program changed).
- This works after a restore too: the file holds the slot of each
  workout.

### Identity

- Workouts have a UUID. An import skips a workout whose id is already in
  the app (spec coach-loop.md, S9).
- Programs have no id in files. « Same program » = same name and same
  content (compared as canonical JSON).

## Timers

- A running step stores the time when it ends (`endsAt`). Time left =
  `endsAt − now`. It stays exact when the browser slows down timers.
- Pause stores the time left; resume sets a new `endsAt`.
- The UI checks the time about 10 times per second. It plays the beeps
  at 3, 2, 1 s and sends `stepEnded` to the engine at 0.
- Reps rest at 0: the engine does not move on; the UI shows the time
  over (« +0:15 »).

## Sound

- Web Audio API. Beeps are generated (oscillator), no audio files.
- The `AudioContext` is created or resumed on the tap on « Démarrer » (iOS
  needs a user gesture).
- `navigator.audioSession.type = "playback"` so the silent switch does
  not mute the beeps. Safari only; documented on MDN
  (`AudioSession.type`). Some WebKit bugs report cases where it fails:
  to test on the iPhone first (plan, slice 1).

## Screen on

- Screen Wake Lock API, requested at the start of a workout, released at
  the end.
- iOS releases it when the app goes to the background: the app requests
  it again on `visibilitychange` → visible.
- Works in home screen apps since iOS 18.4 (WebKit bug 254545, fixed).
  To test on the iPhone (slice 1).

## Export and import

- Export: build the file in `domain`, then `navigator.share({ files })`
  to open the iPhone share menu. Fallback (desktop): download the file.
- Import: `<input type="file" accept=".json,application/json">`.
- Validation: Zod schema first (shape), then the editor rules (names,
  ranges, references). All errors are collected, with their place, in
  French. Nothing is added if there is one error.
- The file format is the contract with the coach: `file-format.md`, and
  `file-format.schema.json` generated from the Zod schema. A test fails
  if the JSON Schema file is out of date.

## Tests

- Each spec scenario has a test, named with its file and id:
  `timed-session S5 — Round rest replaces the set rest`.
- Domain scenarios: Vitest, no browser.
- UI flows: a few Playwright tests with WebKit, added when the screens
  exist.
- Sound, wake lock, share menu, install: manual checks on the iPhone.
  They cannot be automated.

## CI/CD

- On each push and pull request: `pnpm typecheck`, `pnpm lint`,
  `pnpm test`, `pnpm build`.
- On `main`: deploy `dist/` to GitHub Pages (official Pages actions).
- URL: `https://nostalya59.github.io/sport-app/`. The app lives under
  `/sport-app/`: Vite `base` and the PWA `scope` / `start_url` use it.
- The repo is public: never commit exports or personal notes.
- A new version reaches the iPhone the next time the app starts (service
  worker update). The app shows « Nouvelle version disponible » and a
  button to reload; it never reloads during a workout.
