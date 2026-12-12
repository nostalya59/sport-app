# Coach loop

Export my data for the coach (Claude) or as a backup. Import the coach's
new program, or restore a backup.

## The loop

1. In the app, « Exporter »: one file with my program and the workouts I
   choose.
2. I give the file to Claude (Cowork, on the iPhone or the PC).
3. Claude writes a new program file.
4. In the app, « Importer »: the file adds a new program.

## Files

One file format for export and import. A file can hold:
- programs: name, sessions, exercises and their targets, week plan;
- which program is active;
- workouts: date, session, each set or step as I did it, what I skipped,
  outside the week plan or not.

A file from the coach holds only one program. An export holds what I
choose.

The exact format is a technical document, written in the dev phase in
`docs/tech/`. I give it to Claude, so it writes valid files.

## Export

- « Exporter » asks what to include:
  - « Programme actif + séances » (default): the active program and the
    workouts of a period, from all programs:
    - « Depuis le dernier export » (default): workouts started after the
      date and time of the last export; all workouts if there was no
      export before;
    - « 4 dernières semaines »: the last 28 days, today included;
    - « Période » : from one date to another, both days included;
  - « Tout » : all programs, which one is active, all workouts. This is
    my backup.
- Then it opens the iPhone share menu: I choose where the file goes
  (iCloud Drive, Claude app…).
- File name: `sport-export-<date>-<time>.json`, e.g.
  `sport-export-2026-12-13-1830.json`.

## Import

- « Importer » opens a file picker.
- Import never deletes or changes what is already in the app. It only
  adds.
- Before adding anything, the app checks the file, with the same rules
  as the editor.
  - Wrong file: the app lists each error with its place (« Push,
    exercice 3 : 0 série »). Nothing is added.
  - Valid file: the app adds its content, then shows what it added
    (« Ajouté : 1 programme, 12 séances »), or « Rien de nouveau » if
    everything was already in the app.
- Programs:
  - each program of the file is added as a new program;
  - a program with the same name and the same content as one in the app
    is not added again;
  - a name already used with other content gets a suffix: « Programme
    janvier (2) ».
- Workouts: each workout of the file is added, except one already in
  the app.
- Active program:
  - if the app had no program, the program marked active in the file
    becomes active, or else the first program of the file;
  - else, if the import added exactly 1 program, the app asks
    « Activer maintenant ? »: « Oui » makes it active, « Non » leaves it
    not active;
  - else (several programs added) no question: I choose in the editor.
- Restore after data loss = import of a « Tout » export into the empty
  app.
- The first program comes the same way: Claude turns my current notes
  into a file, and I import it.

## Scenarios

Example data: today is Sunday 13/12/2026, 18:30. « Programme décembre »
is active. Last export on Sunday 06/12/2026 at 19:00. This week: Push
(Monday), Rope ended early (Tuesday), Pull (Thursday), and one Rope
outside the plan (Saturday).

```
S1 — Export
Given the example data
When I tap « Exporter » with the default choices
Then the share menu opens with the file sport-export-2026-12-13-1830.json
```

```
S2 — Export since the last one
Given the example data
When I export with « Depuis le dernier export »
Then the file holds « Programme décembre » and the 4 workouts of this week
And the Rope ended early shows the rounds done
And the extra Rope is marked outside the week plan
```

```
S3 — Export a period
Given workouts since 01/11/2026
When I export with « Période » from 01/12/2026 to 07/12/2026
Then the file holds only the workouts of this period
```

```
S4 — Import a coach's program
Given a file with the program « Programme janvier », with no error
When I import it
Then « Programme janvier » is added, not active
And « Programme décembre » and my workouts do not change
And the app asks « Activer maintenant ? »
```

```
S4a — Activate after import
Given the question « Activer maintenant ? » after S4
When I tap « Oui »
Then « Programme janvier » is active
```

```
S4b — First import
Given the app has no program
When I import a file with only « Programme décembre », not marked active
Then « Programme décembre » is active
And no question is asked
```

```
S5 — Import with errors
Given a file where Push, exercise 3 has 0 sets
When I import it
Then the app shows « Push, exercice 3 : 0 série »
And nothing is added
```

```
S6 — Not a program file
Given a photo or a text file
When I import it
Then the app shows « Fichier non reconnu »
And nothing is added
```

```
S7 — Name already used
Given « Programme janvier » exists
When I import another program named « Programme janvier »
Then it is added as « Programme janvier (2) »
```

```
S8 — Restore after data loss
Given a « Tout » export of 13/12/2026: 2 programs, « Programme janvier »
active, 20 workouts
And the app is empty
When I import it
Then the app has the 2 programs, « Programme janvier » active, and the
20 workouts
```

```
S9 — Import the same file twice
Given I imported the « Tout » export of 13/12/2026
When I import it again
Then nothing is added
And the app shows « Rien de nouveau »
```
