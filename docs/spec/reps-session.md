# Reps session

Sessions with sets, reps and loads: I do each set, enter what I really
did, then rest.

## What I can set

A reps session is an ordered list of reps exercises:

| Field | Example |
|---|---|
| Name | Développé militaire |
| Sets | 3 |
| Reps | A range (8–12) or a number (20) |
| Target reps | 12, or empty |
| Load | A type and a weight in kg (see below) |
| Side | « par côté » / « par jambe », or nothing |
| Rest | 90 s |
| Note | « Buste penché en avant », « Échauffement : 1 série légère » |

Load types:

| Type | Weight | Shown as |
|---|---|---|
| 1 H | kg of the dumbbell | « 1 H de 14 kg » |
| 2 H | kg of each dumbbell | « 2 H de 10 kg » |
| Poids du corps | none | « poids du corps » |
| Poids du corps + lest | kg added (e.g. backpack) | « poids du corps + 4 kg » |

Weights go by steps of 0.5 kg. The coach or I write the target reps and
the load; the load of the program is the target load.

Allowed values: see `editor.md`.

## Rules

- Each set shows:
  - the target: « Objectif : <reps> × <load> »;
  - my last values for this exercise: « Dernière fois : 10 / 10 / 10 »,
    or « Dernière fois : — » if I never did it;
  - the note, if any.
- Target reps, for set N:
  1. the target reps of the program, if set;
  2. else the reps of set N in my last workout of this exercise;
  3. else the top of the range (or the number).
- Target load: the load of the program.
- « Valider » logs the set with the values shown.
- Before « Valider », I can change the reps and the load of the set.
  A new load also applies to the next sets of this exercise in this
  workout.
- After « Valider », I can tap a set to fix its reps or load.
- Per side: I enter the reps for one side (10 = 10 per side).
- After « Valider », the rest timer starts with the exercise's rest.
  - Same sounds as the timed session: 3-2-1 beeps, then the end sound.
  - At 0, the app does not move on by itself: it shows the time over
    the rest (« +0:15 »), until I validate the next set.
  - « Passer » ends the rest now.
- After the last set of an exercise, the rest timer starts too, then the
  next exercise comes.
- After the last set of the session, no rest: the app shows « Séance
  terminée » (see `week.md` for what comes next).
- During a workout, I can:
  - pick another exercise to do next, even in the middle of one: the
    sets done stay logged;
  - skip an exercise;
  - add a set, or remove a set (done or not);
  - « Terminer la séance », after a confirmation.
- The workout records each set done (reps and load), and each exercise
  not done.

## Scenarios

```
S1 — Show the target and the last values
Given Rowing un bras, 3 × 8–12, target reps 12, load 1 H de 14 kg
And my last workout: 10 / 10 / 10 with 1 H de 14 kg
When the set 1 screen shows
Then I see « Objectif : 12 × 1 H de 14 kg »
And « Dernière fois : 10 / 10 / 10 »
```

```
S2 — No target reps: last workout
Given Oiseau, 3 × 12–15, no target reps, load 2 H de 6 kg
And my last workout: 13 / 12 / 12
When the set 2 screen shows
Then I see « Objectif : 12 × 2 H de 6 kg »
```

```
S2a — No target reps, never done
Given Pompes diamant, 3 × 8–12, no target reps, poids du corps
And I never did this exercise
When the set 1 screen shows
Then I see « Objectif : 12 × poids du corps »
And « Dernière fois : — »
```

```
S3 — Validate as planned
Given Développé militaire set 1, « Objectif : 12 × 2 H de 10 kg », rest 90 s
When I tap « Valider »
Then set 1 is logged as 12 × 2 H de 10 kg
And a 90 s rest starts
```

```
S4 — Fewer reps than planned
Given Rowing un bras set 2, « Objectif : 12 × 1 H de 14 kg »
When I change the reps to 10 and tap « Valider »
Then set 2 is logged as 10 × 1 H de 14 kg
```

```
S5 — Change the load
Given Goblet squat, 3 sets, « Objectif : 12 × 1 H de 16 kg »
When I change the load of set 1 to 1 H de 14 kg and tap « Valider »
Then set 1 is logged as 12 × 1 H de 14 kg
And sets 2 and 3 show « Objectif : 12 × 1 H de 14 kg »
```

```
S6 — Fix a validated set
Given Dips set 1 logged as 12 reps, I did 10
When I tap set 1, change the reps to 10 and confirm
Then set 1 is logged as 10 reps
```

```
S7 — Rest goes over time
Given a 90 s rest
When the timer reaches 0
Then the end sound plays
And the timer shows « +0:01 », « +0:02 »… until I validate the next set
```

```
S8 — Change the order
Given Push, Dips is next, then Pompes classiques, then Pompes déclinées
When I pick Pompes déclinées instead
Then Pompes déclinées set 1 shows
And Dips and Pompes classiques stay in the list of exercises to do
```

```
S9 — Skip an exercise
Given Legs, Mollets sur une marche is next, then Relevés de pointe de pied
When I skip Mollets sur une marche
Then Relevés de pointe de pied set 1 shows
And the « Tout » export holds Mollets sur une marche as not done
```

```
S10 — End of the session
Given Pull, Curl marteau set 3, the last set of the session
When I tap « Valider »
Then no rest starts
And the screen shows « Séance terminée »
```

```
S11 — End early
Given Push, 6 exercises: the first 3 done, Développé militaire 1 of 3
sets done
When I tap « Terminer la séance » and confirm
Then the « Tout » export holds this workout with the 3 first exercises,
Développé militaire with 1 set, and the 2 last exercises as not done
```
