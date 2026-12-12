# Timed session

A sequence of effort and rest steps that runs by itself.

## What I can set

A timed session is an ordered list of items. Each item is:

| Item | Fields |
|---|---|
| Timed exercise | Name, number of sets, duration of a set, rest between sets |
| Circuit | An ordered list of timed exercises, rest between exercises, number of rounds, rest between rounds |

Allowed values: see `editor.md`.

## Rules

- The app turns the items into a list of steps: effort steps and rest
  steps.
- A rest step comes:
  - between two sets of an exercise;
  - between two exercises of a circuit;
  - between two rounds of a circuit;
  - never between two items of the session;
  - never after the last step of the session.
- At the end of a round, the round rest replaces the set rest and the
  rest between exercises.
- A rest of 0 s means no rest step.
- Before the first step: a 5 s « Prêt ? » countdown.
- When a step ends, the next one starts by itself.
- Durations do not change during a workout. I change them in the
  editor.
- Sound:
  - a short beep at 3, 2 and 1 s before the end of each step (fewer
    beeps if the step is shorter than 3 s);
  - a different, longer sound when a step ends.
- The screen shows:
  - the current step (exercise name or « Repos »), in large;
  - the time left, in large;
  - « Tour 2/3 » inside a circuit, also during its rests;
  - « Série 3/4 » if the exercise has more than one set;
  - the next step (« Ensuite : Obliques »).
- The screen stays on during the whole workout.
- During a workout, I can:
  - « Pause » and « Reprendre »: the time left is kept;
  - « Passer »: end the current step now and go to the next one;
  - « Arrêter »: end the workout, after a confirmation.
- At the end, the app shows « Séance terminée » (see `week.md` for
  what comes next).
- The workout records each effort step: done in full, done in part
  (with the time done), or skipped.

## Scenarios

Example data:
- **Abs**: circuit, 3 rounds, rest 60 s between rounds. Crunch 30 s,
  Obliques 30 s, Hollow rocks 30 s, Gainage planche 45 s, Gainage latéral
  droit 25 s, Gainage latéral gauche 25 s. Rest between exercises: 0 s.
- **Rope**: Échauffement 5 min, then Pas du boxer 5 min, then a circuit
  of 4 rounds, rest 2 min between rounds: Corde, 4 × 50 s, rest 10 s.

```
S1 — Start
Given the Abs session
When I tap « Démarrer »
Then a 5 s countdown « Prêt ? » plays with the 3-2-1 beeps
And Crunch starts with 30 s
```

```
S2 — Next exercise starts by itself
Given Abs, round 1, Crunch with 1 s left
When the time reaches 0
Then the end sound plays
And Obliques starts with 30 s, with no rest
```

```
S3 — Rest between rounds
Given Abs, round 1, Gainage latéral gauche with 1 s left
When the time reaches 0
Then « Repos » starts with 60 s
And the screen shows « Ensuite : Crunch » and « Tour 2/3 »
```

```
S4 — Rest between sets
Given Rope, round 1, Corde set 1 of 4 with 1 s left
When the time reaches 0
Then « Repos » starts with 10 s
And then Corde set 2 starts with 50 s
```

```
S5 — Round rest replaces the set rest
Given Rope, round 1, Corde set 4 of 4 with 1 s left
When the time reaches 0
Then « Repos » starts with 2 min, not 10 s
```

```
S6 — End of the session
Given Abs, round 3, Gainage latéral gauche with 1 s left
When the time reaches 0
Then no rest starts
And the screen shows « Séance terminée »
And the « Tout » export holds this workout with the 18 effort steps
done in full
```

```
S7 — Pause and resume
Given Abs, Gainage planche with 20 s left
When I tap « Pause », wait 1 min, then tap « Reprendre »
Then Gainage planche goes on with 20 s left
```

```
S8 — Skip a step
Given Rope, « Repos » between rounds with 1 min 40 left
When I tap « Passer »
Then Corde set 1 of round 2 starts with 50 s
```

```
S9 — Stop early
Given Rope, round 3, Corde set 2 with 30 s left (20 s done)
When I tap « Arrêter » and confirm
Then the screen shows « Séance terminée »
And the « Tout » export holds this workout with: Échauffement, Pas du
boxer, rounds 1 and 2 done in full; round 3 set 1 done in full; round 3
set 2 done in part, 20 s
```

```
S10 — Single long step
Given Rope, Échauffement with 5 min
When I tap « Démarrer »
Then after « Prêt ? », Échauffement starts with 5 min
And the screen shows no « Tour » and no « Série »
And the 3-2-1 beeps play only at the end of the 5 min
```
