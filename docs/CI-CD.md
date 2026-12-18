# KalMag Mixer: CI/CD

![CI/CD flow for KalMag Mixer](ci-cd.svg)

> Snapshot: 2026-12-19. Inspected `main` at `a17d8b936c26`. This page describes the observed process; it does not define new checks or deploy rules.

## What runs and where

### Develop

- Open the project in Unity 2022.3 LTS.

### QA · manual

- Open Assets/Scenes/MainMazeScene.unity and press Play.
- No automated CI workflow was found.

### Delivery · not verified

- No automated Unity build or publishing workflow was found.

## Operational notes

See README and Unity project settings. This audit did not launch Unity or test gameplay.

Editor playtesting is not CI. External publication was not verified.

## Source of truth

- [`README.md`](https://github.com/DotanVG/KalMagMixer/blob/main/README.md)
