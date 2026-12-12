# Spec

What the app does, for the user.

## Files

Read `overview.md` first: the other files use its concepts.

| File | Content |
|---|---|
| `overview.md` | Goal, scope, main concepts |
| `timed-session.md` | Timed sessions: steps, rounds, timers, sound |
| `reps-session.md` | Reps sessions: sets, reps, load, rest, targets |
| `week.md` | Week plan, today's suggestion, end of a workout |
| `editor.md` | Program editor, several programs, allowed values |
| `coach-loop.md` | Export and import: coach loop and backup |

## How to read

- **Rules**: short bullets, what is always true.
- **Scenarios**: concrete examples, one behavior each. They use my real
  program as example data; the app works with any program.

  ```
  S1 — Next step starts by itself
  Given Abs: Crunch 30 s, then Obliques 30 s, no rest between them
  When the Crunch timer reaches 0
  Then Obliques starts with 30 s
  ```

- Text shown on screen is in French, in « »: « Terminer la séance »,
  « Programme décembre ».

## Notation

- **1 H / 2 H**: one dumbbell / two dumbbells.
- **3 × 8–12**: 3 sets of 8 to 12 reps.
- **2 H de 10 kg**: two dumbbells of 10 kg each.
