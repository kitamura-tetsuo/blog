---
title: "The review needed an editor"
description: "A stale shard limit was easy to spot. Giving someone else a narrow way to fix it, without letting the reviewer approve their own rewrite, took more work."
date: 2026-12-03
locale: en
project: auto-coder
slug: the-review-needed-an-editor
translationKey: the-review-needed-an-editor
draft: false
---

The numbers that stopped me were 12 and 18. I was looking at [Auto-Coder #2971](https://github.com/outliner-online/auto-coder/issues/2971), an issue about speeding up the source tests without dropping coverage. Its implementation guide still said the shard limit was 12. The current profile allowed 18, and the issue itself linked to an [18-shard run](https://github.com/outliner-online/auto-coder/actions/runs/46614702020/job/142529705237) with a job that took more than 17 minutes. Correcting the number in the guide would help the next implementer start from the right baseline. The timing evidence still had to tell them whether to split tests, rebalance them, or look at setup.

I could point to the stale sentence. Editing it and then checking my own revision would leave the original problem with the review process: one perspective would be responsible for both the rewrite and its sign-off. The feature I worked on was a handoff to a separate editor for this small class of changes.

## Let the editor propose, then read what GitHub saved

[Issue #3005](https://github.com/outliner-online/auto-coder/issues/3005) limits the edit to the nonbinding implementation guide of a standalone issue. [PR #3006](https://github.com/outliner-online/auto-coder/pull/3006) adds three operations to the management MCP: request a correction, read the status and proposal hash, and use that hash to request publication. The proposal comes from a fresh model invocation. The issue's title, labels, requirements, and acceptance criteria are outside the edit. The independent review still has to happen after saving.

The publication operation checks that the issue still matches the version used for the proposal. That catches an edit it can see before writing. GitHub does not give this path an atomic compare-and-set, so someone can still edit between the last read and the write. If the response to a write is lost, the worker can confirm the saved body by reading it back; without that evidence, it keeps the outcome uncertain instead of sending the write again.

## The tool list was part of the change

The first [required source run](https://github.com/outliner-online/auto-coder/actions/runs/47011515665) caught a test I had missed. A discovery test expected the old list of management tools. I updated that test to check the three new entries and their read and write properties without dropping the checks for the existing tools. The [next required run](https://github.com/outliner-online/auto-coder/actions/runs/47020724823) passed all 17 jobs.

At that point I had a tested PR with the feature off by default. I had not merged or deployed it, and I had not changed #2971. The check I still wanted to see was the one that started this work: a separate editor proposes the small correction, the saved issue is read back, and a reviewer checks that the guide now fits the evidence without changing what the issue requires.
