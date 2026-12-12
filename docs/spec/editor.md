# Editor

Change programs, sessions, exercises and the week plan.

## What I can do

| On | Actions |
|---|---|
| Program | Set active, rename, duplicate, delete. A new program comes from an import or a duplicate |
| Session | Create (reps or timed), rename, delete |
| Exercise, circuit | Add, change any field, reorder, delete |
| Week plan | Add, remove and reorder slots; set their sessions and suggested day |

The fields are those of `reps-session.md`, `timed-session.md` and
`week.md`.

## Rules

- The app holds several programs. Exactly one is active: the week and
  the workouts use it.
- An import adds programs. It never changes an existing one (see
  `coach-loop.md`).
- « Dupliquer » makes a copy of a program, not active, to try changes on
  it.
- I cannot delete the active program: « Supprimer » is hidden for it.
- Delete asks for a confirmation.
- A session is reps or timed. I choose when I create it, and I cannot
  change it later.
- Deleting a session also removes it from the week plan. A slot with no
  session left is removed. The confirmation says how many slots change.
- A change applies to the next workouts. Past workouts do not change.
- The editor is not available during a workout.
- On save, the app refuses a value outside the allowed values, and says
  which field is wrong.
- « Dernière fois » finds my last values by exercise name, in any
  program. After a rename, the past values of the old name are not
  shown.

## Allowed values

The import checks the same rules.

| Field | Allowed |
|---|---|
| Name (program, session, exercise) | 1 to 60 characters |
| Program name | Unique among programs |
| Session name | Unique in its program |
| Exercise name | Unique in its session |
| Sets | 1 to 20 |
| Reps | A number from 1 to 100, or a range min–max with min < max |
| Target reps | Empty, or 1 to 100 |
| Load weight | 0.5 to 200 kg, by steps of 0.5 kg; none for « poids du corps » |
| Rest (reps exercise, set, exercise, round) | 0 s to 10 min |
| Duration of a timed set | 1 s to 60 min |
| Rounds | 1 to 20 |
| Session | At least 1 exercise or circuit |
| Circuit | At least 1 timed exercise |
| Slot | At least 1 session, from the same program |
| Week plan | 0 to 14 slots |

## Scenarios

Example data: programs « Programme décembre » (active) and « Programme
janvier » (not active). In « Programme décembre »: Push has 6 exercises;
Abs is a circuit with Crunch 30 s; the week plan is Push + Abs, Rope,
Pull + Abs, Rope, Legs.

```
S1 — Set the active program
Given « Programme décembre » is active
When I set « Programme janvier » as active
Then « Aujourd'hui » shows the week plan of « Programme janvier »
```

```
S2 — Delete an old program
Given « Programme janvier » is active, and 10 workouts are saved
When I delete « Programme décembre » and confirm
Then « Programme décembre » is no longer in the list
And the « Tout » export still holds the 10 workouts
```

```
S3 — Cannot delete the active program
Given « Programme décembre » is active
When I open its actions
Then « Supprimer » is not shown
```

```
S4 — Add an exercise
Given Push with 6 exercises
When I add « Pompes diamant », 3 × 8–12, poids du corps, rest 90 s
Then Push has 7 exercises, « Pompes diamant » last
And the next Push workout shows it last
```

```
S5 — Change a duration
Given Abs, Crunch 30 s
When I change Crunch to 35 s
Then the next Abs workout has Crunch 35 s
```

```
S6 — Delete a session used in the week
Given the week plan of « Programme décembre »
When I delete the session Abs
Then the confirmation says 2 slots change
And after I confirm, the slots are Push, Rope, Pull, Rope, Legs
```

```
S7 — Wrong value
Given I edit Gainage planche
When I set the duration to 0 s and save
Then the app refuses and shows the duration field as wrong
```

```
S8 — Duplicate
Given « Programme décembre »
When I tap « Dupliquer »
Then a new program « Programme décembre (copie) » exists, not active
```

```
S9 — Change the active program during the week
Given Thursday; this week with « Programme décembre »: Push and Abs done
from slot 1, Rope done from slot 2
And « Programme janvier » has slots Push + Abs, Rope, Pull + Abs, Rope, Legs
When I set « Programme janvier » as active
Then slot 1 « Push + Abs » and slot 2 « Rope » are « Fait »
And slot 3 « Pull + Abs » is « À faire »
And I see « Cette semaine : 2/5 »
```
