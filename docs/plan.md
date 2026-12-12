# Plan — first version

Small slices. Each slice ends with something I can use or check on the
iPhone, and with all its spec scenarios tested.

## 1. Setup and sound spike

- Project: Vite, React, TypeScript, pnpm, ESLint, Prettier, Vitest.
- PWA: manifest, icon, service worker. Installable from Safari.
- CI on GitHub (typecheck, lint, test, build), deploy to GitHub Pages.
  Repo: `nostalya59/sport-app`, public.
- A test page: beeps 3-2-1 + end sound, with the silent switch on and
  off; screen stays on for 5 min.
- Done when: the app is installed on my iPhone, and I hear the beeps
  with the silent switch on. If not: find another way before slice 3.

## 2. File format and first program

- Zod schema, validation with French errors, `file-format.schema.json`.
- Storage (Dexie): programs and settings.
- « Importer » (basic): a valid file adds its programs; the first one
  becomes active. Errors are listed.
- Claude turns `Programme.md` into a file (D20); I import it.
- A simple screen lists the sessions of the active program.
- Spec: coach-loop S4b, S5, S6; editor allowed values.

## 3. Timed workout

- `buildSteps`, timed engine, « Prêt ? », pause, « Passer », « Arrêter ».
- Run screen: big name and time, « Tour », « Série », « Ensuite ».
- Sound and wake lock from slice 1.
- Workout saved; in progress kept when the app closes.
- Started from the session list (no week yet).
- Spec: timed-session S1–S10.
- Done when: I do a real Abs and a real Rope workout.

## 4. Reps workout

- Target reps, « Dernière fois », reps engine.
- Set screen: « Valider », change reps and load, fix a set, rest timer
  with time over, pick or skip an exercise, add or remove a set,
  « Terminer la séance ».
- Spec: reps-session S1–S11.
- Done when: I do a real Push, Pull and Legs workout.

## 5. Week

- « Aujourd'hui »: suggestion, slots « Fait » / « À faire », count,
  « Autre séance », empty states.
- End of a workout: « Enchaîner » / « Terminer ».
- « Reprendre la séance ».
- Spec: week S1–S12, editor S9.

## 6. Export and full import

- « Exporter »: choices, periods, file name, share menu.
- Import merge: same program not added twice, name suffix, workouts by
  id, « Activer maintenant ? », « Rien de nouveau ».
- Spec: coach-loop S1–S9.
- Done when: one coach loop works (export → Claude → import).

## 7. Editor: programs

- Set active, rename, duplicate, delete, with confirmations.
- Spec: editor S1–S3, S8.

## 8. Editor: sessions and week plan

- Create, rename, delete sessions; add, change, reorder, delete
  exercises and circuits; edit the week plan. Validation on save.
- Spec: editor S4–S7.

## 9. Real week

- One full week with the app only, then one coach loop (D25).
- Fix what is missing; update the spec first.

## Order

Slices 3 and 4 come before the week: I can train with the app as soon as
possible, and find timer problems early. The editor comes last: until
then, Claude edits the program and I import it.
