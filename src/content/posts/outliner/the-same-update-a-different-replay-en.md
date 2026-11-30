---
title: "The same Docker update, a different replay"
description: "A Dependabot smoke test failed on two versions of the same proposal. I checked what the repair stabilized and what the test still had to reject."
locale: en
date: 2026-11-30
project: outliner
slug: the-same-update-a-different-replay
translationKey: the-same-update-a-different-replay
draft: false
---

I was reviewing [Outliner's Dependabot smoke test fix](https://github.com/outliner-online/outliner/pull/6071) when I went back to [the failing run on main](https://github.com/outliner-online/outliner/actions/runs/46218013851/job/141206531342#logs). The log said `unexpected body for create_pull_request`. That looked like the test had caught an unwanted dependency update. But the recorded and replayed proposals both moved Node to the same version and left Playwright alone. The title, commit message and Dockerfile whitespace didn't match.

Nothing had tried to open a GitHub pull request. The event name belonged to the local test. The official Dependabot CLI first ran on a synthetic Docker project and recorded the proposals it would make. A second command replayed the fixture and compared the resulting events with the recording. The test was checking something real, but the comparison included more than the image changes I was looking for.

## Keep the comparison strict, not the inputs accidental

[Issue #6069](https://github.com/outliner-online/outliner/issues/6069) called for keeping the official CLI replay and the three selection cases. The fix gives recording and replay the same per-case cache for external lookups and prevents the YAML writer from wrapping the recorded Dockerfile content. The failing log had also shown errors fetching synthetic repository history. That is a reason to hold the lookup inputs steady, not proof that a particular HTTP response caused every difference in that run.

The script now checks the proposed Dockerfile itself before replay. A proposal labeled “Node” has to contain both relevant image lines, change the Node tag and leave the Playwright tag alone. A name by itself is not enough. Only after the strict CLI replay succeeds does the script print its verified result.

## Make the bad replay happen in the test

In [my follow-up review](https://github.com/outliner-online/outliner/pull/6071#pullrequestreview-6101793488), I checked whether the regression could go red for the original kind of mismatch, not just whether it could go green. The test double now creates a replay event with altered metadata and whitespace when the lookup isn't stabilized, compares it with the recorded event and fails before the verified line. A genuinely wrong proposal, a missing image line, and failures in either CLI phase have separate controls. That's a bounded check of the script, not a substitute for running the real CLI.

The [normal CI job for the final revision](https://github.com/outliner-online/outliner/actions/runs/46232842860/job/141265794707#logs) ran both official commands in all three cases. The exact Playwright ignore rule produced only Node; omitting it produced both Node and Playwright; the broad ignore produced nothing. The fix [merged into main](https://github.com/outliner-online/outliner/commit/398a901c09846eb87c3729d6f6af2a7311e92918). That establishes what the synthetic smoke did, not whether GitHub's hosted Dependabot can submit a real PR. I came away with a useful distinction: stabilize what the test sees, then make it prove it still rejects the wrong thing.
