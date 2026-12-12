---
title: "Compare the compiler program digest between builds, never the release zip digest"
author: Andrea-dintino
date: 2026-12-09
branch: main
cost: { minutes: 1, tokens: 5173 }
id: l-6f6b44d0
scope: repo
status: active
src: agent
touches:
  - ci/auto-pigeon/build.py
  - ci/auto-pigeon/package.py
---

## Decided
Two builds of one commit are the same release candidate when the built program, the source archive and the source record match, because those are the parts that reproduce byte for byte. The release zip is not expected to match.

## Tried and ruled out
Matching the zip digest of a second local qualification against the first. It failed although program, source archive and source record were identical, because each zip carries build-info.json, which records how long that build took (build_seconds: 24.0 in one, 24.1 in the other).

## Watch out
The packaged executable is also not the built program, because packaging rewrites its library search path. A pin therefore names the packaged file, otherwise the digest never matches what a user unpacks.

In the code: ci/auto-pigeon/build.py writes build_seconds into build-info.json; ci/auto-pigeon/package.py packages it.
