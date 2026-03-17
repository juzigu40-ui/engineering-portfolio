# Engineering Portfolio

This repository is a short index of public work that is easier to understand as case studies than as raw forks.

## FinMind hosted deployment proof

**Problem**

FinMind had an open deployment bounty that was easy to discuss in theory but harder to review in practice. The branch needed a clear deployment path, validation scripts, and a hosted proof a maintainer could inspect without rebuilding everything locally.

**What I changed**

- Packaged the submission around Docker, Kubernetes, and Tilt deployment paths
- Added review-oriented validation scripts and proof assets
- Produced a hosted Render proof path for the PR branch

**How I validated it**

- Green GitHub checks on the submission branch
- Hosted Render proof with frontend, health endpoint, and runtime evidence
- Public proof assets: smoke log, UI log, screenshot, metadata, and a deployment proof video

**Link**

- PR: [rohitdash08/FinMind#308](https://github.com/rohitdash08/FinMind/pull/308)

## Kuberift optional OpenCost integration

**Problem**

The project needed a cost-awareness path without forcing OpenCost on every user or turning the terminal workflow into a heavier default install.

**What I changed**

- Added an optional OpenCost-aware path for kuberift
- Kept the scope focused so the change could be reviewed as an isolated feature

**How I validated it**

- Opened the work as a focused public PR with a limited file set and a reviewable diff
- Kept the integration optional instead of making it a mandatory dependency path

**Link**

- PR: [syedazeez337/kuberift#63](https://github.com/syedazeez337/kuberift/pull/63)

## Robin Base Tools server-side Privy auth

**Problem**

The auth path needed to move server-side and tighten replay protection instead of relying on a looser client-oriented flow.

**What I changed**

- Implemented server-side Privy authentication
- Added replay-protection work in the same focused change set

**How I validated it**

- Opened the work as a focused public PR with the auth and replay-protection changes kept together
- Kept the submission narrow enough to review as a concrete auth change rather than a broad refactor

**Link**

- PR: [lbbcym/robin-base-tools#3](https://github.com/lbbcym/robin-base-tools/pull/3)

## AMPTemplates code-server template

**Problem**

AMPTemplates needed a code-server template added as a standalone contribution instead of as a broad repository rewrite.

**What I changed**

- Added a new code-server template
- Kept the contribution limited to the files needed for that template

**How I validated it**

- Submitted the work as a small public PR with five changed files
- Kept the change self-contained so the template could be reviewed on its own

**Link**

- PR: [CubeCoders/AMPTemplates#1848](https://github.com/CubeCoders/AMPTemplates/pull/1848)
