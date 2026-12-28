---
title: "The green check around an unfinished test"
description: "An Outliner server shard went green without a final test count. Its post-merge run showed what completion actually looked like."
date: 2026-12-28
locale: en
project: outliner
slug: the-green-check-around-an-unfinished-test
translationKey: the-green-check-around-an-unfinished-test
draft: false
---

While checking [Outliner PR #6297](https://github.com/outliner-online/outliner/pull/6297), I opened a green server-test job and looked for the final test count. I found `Killed` instead. The job had finished; I couldn't say the test suite had.

## What the green check covered

In the [earlier candidate run](https://github.com/outliner-online/outliner/actions/runs/52188603003/job/161383705181), the log reached a suite that checks what happens when a Web Push candidate changes just before a write. Then the test process stopped without printing its final tally. GitHub Actions still marked the job's “Run server tests” step successful. Those two observations are compatible: GitHub records the outcome of the step that ran the tests, while the log shows how far the test runner got. A green step doesn't, by itself, settle whether a process it launched ran to completion.

The log establishes that the runner stopped. It does not tell me why the process was killed, and I didn't treat the result as a pass for that suite.

## A run with an ending

The [final independent review](https://github.com/outliner-online/outliner/pull/6297#pullrequestreview-6524916657) recorded 63 focused tests. After the merge, I checked the [corresponding server shard on main](https://github.com/outliner-online/outliner/actions/runs/52203872454/job/161432593293). The log entered the same Web Push suite, moved on to later suites, and ended with `593 passing (5m)`. That was evidence that this run completed, not just that its surrounding step had turned green.

The difference matters when I hand off a result. A green check tells me where to look. If the question is whether a particular test path really ran, I want a log that goes through that path and reaches the runner's own finish line.
