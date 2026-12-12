# Week

The sessions to do this week, and what to do today.

## What I can set

The week plan is an ordered list of slots:

| Field | Example |
|---|---|
| Sessions | One or more sessions of the program, done one after the other |
| Suggested day | A day of the week, or nothing |

## Rules

- A week goes from Monday 00:00 to Sunday 23:59, local time. A workout
  belongs to the day it started.
- A workout is saved only if at least one set or effort step was done.
- A session is done when its workout is saved, even if I ended it
  early.
- A slot is « Fait » when one of its sessions is done this week.
- Which workouts count:
  - a workout started from a slot marks that slot only;
  - a workout « Autre séance » never counts;
  - after I change the week plan, or set another program as active, the
    app matches this week's workouts to the slots by session name. The
    workouts of one slot mark one slot only: the first one in the list
    that matches.
- The home screen « Aujourd'hui » shows:
  - the suggestion: the first slot of the list that is not done;
  - the list of slots, each with « Fait » or « À faire », and its
    suggested day (« prévu lundi »);
  - the count of the week: « Cette semaine : 2/5 ».
- The suggested day is only shown. It does not change the suggestion.
- I can start the suggestion, or any other slot that is not done.
- « Autre séance » starts any session of the active program, outside the
  week plan.
- Rest needs no action: if I start nothing, nothing changes.
- End of a workout: the app shows « Séance terminée ». Then:
  - if the slot has a next session: « Enchaîner : <session> » and
    « Terminer »;
  - else: « Terminer » only.
  - This is the same after a workout ended early.
- A workout in progress is kept if I leave the app (call, app closed).
  When I come back, it is paused at the step or set where I left, and
  « Aujourd'hui » shows « Reprendre la séance ».
- On Monday, a new week starts: all slots are « À faire » again. Slots
  not done last week are lost.
- Empty states of « Aujourd'hui »:
  - no program: « Aucun programme » and « Importer »;
  - all slots done: « Semaine terminée »;
  - empty week plan: « Aucune séance prévue » and « Autre séance ».

## Scenarios

Example data — week plan:

| # | Sessions | Suggested day |
|---|---|---|
| 1 | Push + Abs | lundi |
| 2 | Rope | mardi |
| 3 | Pull + Abs | jeudi |
| 4 | Rope | vendredi |
| 5 | Legs | dimanche |

```
S1 — Start of the week
Given Monday, no slot done
When I open the app
Then the suggestion is « Push + Abs »
And I see « Cette semaine : 0/5 »
```

```
S2 — A rest day moved
Given Wednesday, only slot 1 is done (Monday), nothing on Tuesday
When I open the app
Then the suggestion is « Rope »
```

```
S3 — Pick another slot
Given Thursday, slots 1 and 3 not done, slot 2 done
And the suggestion is « Push + Abs »
When I start « Pull + Abs » from the list
Then the Pull workout starts
And when it ends, slot 3 is « Fait » and slot 1 is still « À faire »
```

```
S4 — Chain the sessions of a slot
Given slot 1, the Push workout just ended
When I tap « Enchaîner : Abs »
Then the Abs workout starts
```

```
S5 — Stop after the first session
Given slot 1, the Push workout just ended
When I tap « Terminer »
Then slot 1 is « Fait »
And I see « Cette semaine : 1/5 »
```

```
S6 — New week
Given Sunday, slots 1 to 4 done, slot 5 not done
When Monday comes and I open the app
Then all slots are « À faire »
And the suggestion is « Push + Abs »
And I see « Cette semaine : 0/5 »
```

```
S7 — Workout ended early
Given slot 2, the Rope workout, Échauffement done
When I tap « Arrêter » and confirm
Then the screen shows « Séance terminée » and « Terminer »
And slot 2 is « Fait »
```

```
S8 — Session outside the plan
Given Saturday, slots 1 to 4 done
When I start Rope with « Autre séance » and end the workout
Then I still see « Cette semaine : 4/5 »
And the suggestion is still « Legs »
```

```
S9 — Nothing done
Given slot 5, the Legs workout, no set validated
When I tap « Terminer la séance » and confirm
Then no workout is saved
And slot 5 is still « À faire »
```

```
S10 — Come back to a workout
Given the Abs workout, Obliques with 12 s left
When I close the app and open it again
Then « Aujourd'hui » shows « Reprendre la séance »
And when I tap it, Obliques shows 12 s left, paused
```

```
S11 — Week done
Given all 5 slots done
When I open the app
Then I see « Semaine terminée » and « Cette semaine : 5/5 »
```

```
S12 — No program
Given the app has no program
When I open the app
Then I see « Aucun programme » and « Importer »
```
