# Character Consistency Benchmark

A reusable method for testing whether a character remains recognizable across poses, expressions, costumes, lighting, and scene context.

## Scope

## Aria pilot · 2026-12-25

![Aria scenes in row order](aria-grid.jpg)

[Reference sheet](aria-ref.png) · [Exact prompts, scores and image filenames](score-sheet.csv)

CimoraStudio-Team tested its own reference drawing tool with GPT Image 2 at 1K, low quality, 2:3. Each request used the same sheet. Seeds and backend revision were unavailable. The sheet repeats a profile, so this pilot does not cover both sides reliably.

Codex visually scored 12/60 tasks (20%). Mean 11.75/12, median 12. Nine images scored 12. In [01](aria-01.png) and [08](aria-08.png) a short second strand resembles another braid. In [02](aria-02.png) the star changes sides relative to the front view. Each ambiguity cost one point. No independent review was performed.

Scene 08 timed out and remained unresolved after a status check. The one retry shows a frontal stance without a clear turn. Identity scores exclude action accuracy. The other eleven images are first outputs. The remaining 48 tasks are unmeasured.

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

每人固定五视图，逐行拼接角色和场景。六项均可见才合计，满分 12。遮挡填 NA，失败保留原图和参数。Aria 已测 12/60，均分 11.75，中位数 12。01 和 08 疑似多出短辫，02 星夹换侧。08 首次超时，重试一次只见正面站姿，未体现回身。动作不计入身份分。母图侧面重复，结果仅为团队自测，未经独立复核。
