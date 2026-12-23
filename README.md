# Character Consistency Benchmark

A reusable method for testing whether a character remains recognizable across poses, expressions, costumes, lighting, and scene context.

## Scope

This repository provides test design, annotation fields, and a scoring sheet. It does not claim model performance. No scores are reported until a run includes the model or workflow version, prompts, seeds where available, source images, and reviewer notes.

## Test task

Create five reference views for one fictional character, then render twelve scene prompts. Keep identity anchors fixed: hair silhouette, eye color, accessory, body proportion, and palette. Vary pose, expression, camera distance, lighting, weather, and costume layer according to the task matrix.

## Scoring rubric

Score each image from 0 to 2 on five dimensions. `0` means failed, `1` means partially preserved, and `2` means clearly preserved.

| Dimension | Question |
|---|---|
| Face | Are facial proportions and key features recognizable? |
| Hair | Does the silhouette and color remain stable? |
| Palette | Do the anchor colors remain within the declared range? |
| Accessory | Is the identity accessory present and coherent? |
| Body | Are height, build, and proportions consistent? |

Maximum per image is 10. Report mean, median, and failure notes by scene. Treat this as an evaluation protocol, not a leaderboard.

## Status labels

- `unmeasured` means a task has no run data.
- `measured` means the required evidence is attached.
- `blocked` means the task cannot be reproduced with available inputs.

## Files

- `task-matrix.csv` contains five characters by twelve scene slots.
- `score-sheet.csv` contains the scoring columns and evidence fields.
