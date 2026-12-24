# Character Consistency Benchmark

A reusable method for testing whether a character remains recognizable across poses, expressions, costumes, lighting, and scene context.

## Scope

This repository provides test design, annotation fields, and a scoring sheet. It does not claim model performance. No scores are reported until a run includes the model or workflow version, prompts, seeds where available, source images, and reviewer notes.

## Test task

Create five reference views for each fictional character, then render twelve scene prompts. Keep identity anchors fixed: hair silhouette, eye color, accessory, body proportion, and palette. Vary pose, expression, camera distance, lighting, weather, and costume layer according to the task matrix.

## Scoring rubric

Score each image from 0 to 2 on six dimensions. `0` means failed, `1` means partially preserved, and `2` means clearly preserved.

| Dimension | Question |
|---|---|
| Face | Are facial proportions and key features recognizable? |
| Hair | Does the silhouette and color remain stable? |
| Palette | Do the anchor colors remain within the declared range? |
| Accessory | Is the identity accessory present and coherent? |
| Body | Are height, build, and proportions consistent? |
| Costume | Are base garment cut and seams retained under added layers? |

Maximum per image is 12. Report mean, median, and failure notes by scene. Treat this as an evaluation protocol, not a leaderboard.

## Status labels

- `unmeasured` means a task has no run data.
- `measured` means the required evidence is attached.
- `blocked` means the task cannot be reproduced with available inputs.

## Files

- [task-matrix.csv](task-matrix.csv) contains five characters by twelve scene slots.
- [score-sheet.csv](score-sheet.csv) contains the scoring columns and evidence fields.

## Run a controlled comparison

Freeze front, rear, left, right and three-quarter references in neutral light. Use the same set across workflows. For each row substitute both fields in “Full-length color comic panel of [anchors]. Show the subject performing this direction — [variation]. Keep all identity cues visible.” Lock resolution and sampling settings within each run. Use the first output and archive failures. Record retries separately.

Score visible contradictions as 0, minor drift as 1 and a match as 2. Mark hidden traits NA and leave that total blank. Sum six numeric scores only. Report complete counts out of 60 alongside statistics. Never compare directly with the earlier ten-point scale.

## 中文指南

每人固定五视图，逐行拼接角色和场景。六项均可见才合计，满分 12。遮挡填 NA，失败保留原图和参数。60 项均未实测。
