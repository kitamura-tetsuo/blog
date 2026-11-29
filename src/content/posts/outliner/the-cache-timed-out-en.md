---
title: "The cache timed out. Did the image still get tested?"
description: "I followed a five-minute Docker cache timeout to two smoke checks, then looked at what the green failure controls could actually prove."
locale: en
date: 2026-11-29
project: outliner
slug: the-cache-timed-out
translationKey: the-cache-timed-out
draft: false
---

I opened [the timeout job for Outliner #6065](https://github.com/outliner-online/outliner/actions/runs/46213512511/job/141192933732) and looked past the green check. The cache export started at 02:03:55 UTC. At 02:08:56 it ended, the workflow printed a warning, and the next two lines of work began. Those were the lines I wanted to see: both smoke checks had run after the actual five-minute timeout.

I'd left [an earlier review note](https://github.com/outliner-online/outliner/pull/6065#discussion_r4729440607) because pausing a shell command for a minute showed how the runner handled *that command*, not what it did when the Docker Buildx export itself hit its limit. The later control pointed the same export action at a local endpoint that accepted connections without replying. This time it was the action used by CI, not a stand-in, that ran into the deadline.

## Build the image before asking for a cache

The [Outliner issue](https://github.com/outliner-online/outliner/issues/6063) separates two jobs that had been tied together. CI needs a freshly built local debug image so it can load the native modules and Firebase bindings, then check both SQLite bindings and SQL engines without network access. Publishing reusable build cache helps later runs, but it doesn't produce the image those checks need.

The [proposed workflow](https://github.com/outliner-online/outliner/blob/d4c8a3b74c9dcae543e0061ea843b73d2bbbddbc/.github/workflows/ci-docker-build.yml) builds and loads that image first. It runs the optional cache export separately and caps it at five minutes. On the timeout run, the warning fired, both smoke steps succeeded, and the job's assertion checked that the two steps reported the same nonempty image ID. The job finished in about six minutes, within its existing 30-minute limit. The [prompt export error](https://github.com/outliner-online/outliner/actions/runs/46213512511/job/141192933735) also reached both smoke checks.

## A green failure control has limits

I then opened [the build-failure control](https://github.com/outliner-online/outliner/actions/runs/46213512511/job/141192933660). Both smoke steps were skipped, and the job was green. That's deliberate in this test matrix: it allows the expected failure and checks the underlying step outcome. The two smoke-failure controls do the same. That's useful evidence that the fixture reached those failure paths. It does not, by itself, show that the ordinary, unmasked job would finish red.

[That distinction is still open in the review](https://github.com/outliner-online/outliner/pull/6065#discussion_r4729681156). I can point to a real cache timeout that no longer prevented the smoke checks in the proposed workflow. I can't call the full verification finished or say the change is on main. For the remaining check, I want to see the actual job fail when the required work fails, not only a green job telling me it saw a failed step.
