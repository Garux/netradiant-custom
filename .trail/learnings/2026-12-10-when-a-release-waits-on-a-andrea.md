---
title: "When a release waits on a macOS runner that never comes, rerun only the failed jobs; do not change the workflow or retag"
author: Andrea-dintino
date: 2026-12-10
branch: main
cost: { minutes: 81, tokens: 400304 }
id: l-a22425ea
scope: repo
status: active
src: agent
touches:
  - ".github/workflows/auto-pigeon-release.yml"
---

## Decided
A release tag run publishes only when every required platform built and passed its smoke check, macOS arm64 included. When
GitHub cancels such a job with "not acquired by Runner of type hosted", nothing is published. Rerun the failed jobs of the
same run: jobs that passed keep their artifacts, so the published bytes are the ones already built. Release 3052 needed
five attempts over about 75 minutes (four cancellations, each after about 15 minutes in the queue).

## Tried and ruled out
Waiting once: GitHub's status page reported all systems operational the whole time, so there is no incident to wait out.
Making macOS arm64 optional (as the EricW fork does) would need a new commit, a new version and a release-policy decision.

## Watch out
The candidate artifacts of the waiting run can be downloaded and qualified while the missing job is still queued; compare
the published zip with them byte for byte afterwards.

In the code: `.github/workflows/auto-pigeon-release.yml` (matrix `candidate: false`, job `publish`);
`gh run rerun <run> --failed`.
