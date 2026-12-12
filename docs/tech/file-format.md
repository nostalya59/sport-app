# File format

The format of export and import files. Give this file to the coach
(Claude) so it writes valid program files.

The JSON Schema `file-format.schema.json` (next to this file) is the
exact definition. This page explains it.

## Top level

```json
{
  "format": "sport-app",
  "version": 1,
  "exportedAt": "2026-12-13T18:30:00+01:00",
  "activeProgram": "Programme décembre",
  "programs": [],
  "workouts": []
}
```

| Field | Required | Content |
|---|---|---|
| `format` | yes | Always `"sport-app"` |
| `version` | yes | Always `1` |
| `exportedAt` | no | Date and time of the export (ISO 8601 with offset) |
| `activeProgram` | no | Name of the active program; must be in `programs` |
| `programs` | yes | List of programs, can be empty |
| `workouts` | no | List of workouts |

A coach file holds one program and no workouts.

## Program

```json
{
  "name": "Programme décembre",
  "sessions": [],
  "week": [
    { "sessions": ["Push", "Abs"], "day": "monday" },
    { "sessions": ["Rope"], "day": null }
  ]
}
```

- `sessions`: the sessions of the program (see below).
- `week`: the week plan, 0 to 14 slots, in order.
  - `sessions`: names of sessions of this program, done one after the
    other. At least 1.
  - `day`: `monday` … `sunday`, or `null`.

## Reps session

```json
{
  "name": "Push",
  "kind": "reps",
  "exercises": [
    {
      "name": "Développé militaire",
      "sets": 3,
      "reps": { "min": 8, "max": 12 },
      "targetReps": 12,
      "load": { "type": "two-dumbbells", "kg": 10 },
      "side": null,
      "restSec": 90,
      "note": "Échauffement : 1 série légère"
    }
  ]
}
```

| Field | Content |
|---|---|
| `name` | 1 to 60 characters, unique in the session |
| `sets` | 1 to 20 |
| `reps` | A number 1 to 100 (`20`), or `{ "min": 8, "max": 12 }` with min < max |
| `targetReps` | 1 to 100, or `null` |
| `load` | See below. The target load |
| `side` | `"per-side"` (« par côté »), `"per-leg"` (« par jambe ») or `null` |
| `restSec` | 0 to 600 |
| `note` | Text, or `null` |

Load:

| `type` | `kg` | Shown as |
|---|---|---|
| `one-dumbbell` | kg of the dumbbell | « 1 H de 14 kg » |
| `two-dumbbells` | kg of each dumbbell | « 2 H de 10 kg » |
| `bodyweight` | absent | « poids du corps » |
| `bodyweight-plus` | kg added | « poids du corps + 4 kg » |

`kg`: 0.5 to 200, by steps of 0.5.

## Timed session

```json
{
  "name": "Rope",
  "kind": "timed",
  "items": [
    { "type": "exercise", "name": "Échauffement", "sets": 1, "durationSec": 300, "restSec": 0 },
    {
      "type": "circuit",
      "rounds": 4,
      "restBetweenExercisesSec": 0,
      "restBetweenRoundsSec": 120,
      "exercises": [
        { "name": "Corde", "sets": 4, "durationSec": 50, "restSec": 10 }
      ]
    }
  ]
}
```

| Field | Content |
|---|---|
| `items` | At least 1. Each is an `exercise` or a `circuit` |
| `name` | 1 to 60 characters, unique in the session (circuit exercises included) |
| `sets` | 1 to 20 |
| `durationSec` | Duration of one set: 1 to 3600 |
| `restSec` | Rest between sets: 0 to 600 |
| `rounds` | 1 to 20 |
| `restBetweenExercisesSec`, `restBetweenRoundsSec` | 0 to 600 |
| circuit `exercises` | At least 1 timed exercise (same fields, without `type`) |

Session names: 1 to 60 characters, unique in the program. Program
names: 1 to 60 characters.

## Workout

Written by the app. The coach reads them; it never writes them.

```json
{
  "id": "6f1c2a9e-1b7d-4a53-9a43-0c2f5c3e8d11",
  "program": "Programme décembre",
  "session": "Push",
  "kind": "reps",
  "startedAt": "2026-12-07T18:02:00+01:00",
  "endedAt": "2026-12-07T18:51:00+01:00",
  "endedEarly": false,
  "slot": { "position": 1, "sessions": ["Push", "Abs"] },
  "exercises": []
}
```

| Field | Content |
|---|---|
| `id` | UUID |
| `program`, `session` | Names at the time of the workout |
| `startedAt`, `endedAt` | ISO 8601 with offset |
| `endedEarly` | `true` if stopped with « Arrêter » or « Terminer la séance » before the end |
| `slot` | The slot it was started from: position (1 = first) and its sessions. `null` = outside the plan (« Autre séance ») |

Reps workout, `exercises` in the order I did them:

```json
{
  "name": "Dips",
  "plannedSets": 3,
  "status": "done",
  "sets": [
    { "reps": 10, "load": { "type": "bodyweight" } },
    { "reps": 10, "load": { "type": "bodyweight" } }
  ]
}
```

- `status`: `"done"` (at least one set) or `"not-done"` (skipped, or
  not reached), with `sets: []`.
- Per side: `reps` is for one side.

Timed workout, `steps`: the effort steps reached, in order (no rest
steps):

```json
{ "name": "Corde", "round": 3, "set": 2, "plannedSec": 50, "doneSec": 20, "status": "partial" }
```

- `round`: `null` outside a circuit. `set`: 1 if the exercise has one set.
- `status`: `"full"`, `"partial"` (stopped during the step) or
  `"skipped"` (« Passer »). Steps not reached after a stop are not
  listed.

## Errors at import

The app checks the file before adding anything. It shows each error
with its place, in French, for example:

- « Fichier non reconnu »: not JSON, or `format` is not `"sport-app"`.
- « Version de fichier non prise en charge : 2 ».
- « Push, exercice 3 : 0 série ».
- « Semaine, créneau 2 : séance inconnue « Corde » ».
