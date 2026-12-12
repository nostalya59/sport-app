# Overview

## Goal

An iPhone app to plan and run my home training sessions live, with good
timers. It replaces Hevy and the paper notes. A coach (Claude, outside
the app) improves the program once a week.

## First version

- Weekly plan: the sessions to do this week, and a suggestion for today.
- Run a workout live:
  - reps sessions: confirm each set, change it on the fly, rest timer;
  - timed sessions: effort and rest steps that run by themselves.
- Countdown with sound for every timer.
- Program editor: create, change and delete sessions and exercises;
  reorder exercises and slots.
- Export and import: coach loop and backup.
- One user, UI in French, works offline, data stays on the phone.

Done when (manual check, not automated tests):
1. I run a full week with the app only (no paper, no Hevy).
2. I do one coach loop: export → Claude → import.

## Not in the first version

- History screen and progress charts. The coach does the analysis.
- Phone locked during a workout.
- The app talks to Claude directly.
- Sync between devices, several users.

## Concepts

| Concept | Meaning | Example |
|---|---|---|
| Program | All the sessions and the week plan. The app holds several programs; one is active | « Programme décembre » |
| Session | A named, ordered list of exercises, reps or timed. Sessions are independent | Push, Pull, Legs, Abs, Rope |
| Reps exercise | Sets with reps and a load, and a rest after each set | Développé militaire, 3 × 8–12, 2 H de 10 kg, rest 90 s |
| Timed exercise | Sets with a duration, and a rest between sets | Crunch 1 × 30 s; Corde 4 × 50 s, rest 10 s |
| Circuit | Timed exercises done in a row, repeated for some rounds | Abs: 6 exercises × 3 rounds, rest 60 s between rounds |
| Round | One pass through all the exercises of a circuit | Abs round 2 of 3 |
| Step | One timer of a timed workout: an effort or a rest | Crunch 30 s; « Repos » 60 s |
| Week plan | The ordered list of slots to do in a week, Monday to Sunday | Push + Abs, Rope, Pull + Abs, Rope, Legs |
| Slot | One or more sessions done one after the other, with a suggested day. Done when one of its sessions is done | Monday: Push + Abs |
| Suggestion | The first slot of the week plan that is not done | « Rope » on Wednesday |
| Workout | A session I really did: date, each set or step as I did it, what I skipped. In the UI: « séance » | Push, 07/12, dips 10 / 10 / 10 |
| Outside the plan | A workout started with « Autre séance ». It never counts for the week | An extra Rope on Saturday |
| Target | What a reps set shows as « Objectif »: reps and load | « Objectif : 12 × 1 H de 14 kg » |
| Last values | What I did on the same exercise in my last workout, shown as « Dernière fois » | « Dernière fois : 10 / 10 / 10 » |

Words in the UI:
- « séance » always means a workout (what I do), never a session.
- A session is shown by its name: « Push », « Abs ».
