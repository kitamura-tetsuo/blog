---
title: "The review that CI was waiting for"
description: "Outliner's CI was still red, and the review feedback that could help fix it was waiting for green. I followed the evidence from a delivery receipt to the next commit."
locale: en
date: 2026-12-01
project: auto-coder
slug: the-review-that-ci-was-waiting-for
translationKey: the-review-that-ci-was-waiting-for
draft: false
---

While following [Outliner PR #6065](https://github.com/outliner-online/outliner/pull/6065), I had three things to keep straight: the failed checks, the review feedback that had arrived since the last repair request, and the Codex task that already owned the work. Auto-Coder could ask that task to continue repairing CI. The new feedback, though, was waiting in a part of the process that ran only after CI passed. I went looking for evidence that the task had received the new comments, rather than counting another request to continue as progress.

The distinction mattered on this PR. It separated a server debug image build from an optional cache export. Some failures in the deliberately negative test runs were expected; the verification still had to check that the right step failed for the right reason. The next commit was about that distinction, something a generic “fix the failing CI” request didn't spell out.

## Let the feedback through while keeping the gate closed

[Auto-Coder #2960](https://github.com/outliner-online/auto-coder/pull/2960) checks unresolved blocking review threads before sending a general CI-repair continuation to an existing Codex owner. When the review-thread gate is enabled, newly actionable feedback takes the existing delivery path, with the same ownership checks, comment identities and stored receipts. A successful delivery ends that pass. If thread lookup fails or delivery is uncertain, the pass also stops rather than sending a second, broader request. If all relevant feedback was already delivered, the usual CI-repair route can continue without replaying those comments.

The change is to the order of two operations, not to what CI is allowed to mean. It sends existing feedback; it doesn't run a new assessment, resolve threads, convert red checks to green or authorize a merge. The [regressions in the PR](https://github.com/outliner-online/auto-coder/pull/2960/files) cover fresh feedback during failed CI, already-delivered feedback and uncertain delivery. The [runtime source checks after merge](https://github.com/outliner-online/auto-coder/actions/runs/46351377838) passed separately.

## A receipt, a commit, and another CI result

In the live verification documented on [#2960](https://github.com/outliner-online/auto-coder/pull/2960), the failing checks were still present when the existing Codex task accepted the new feedback. The [delivery record on #6065](https://github.com/outliner-online/outliner/pull/6065#issuecomment-7268268295) establishes that handoff. About six minutes later, [a new commit](https://github.com/outliner-online/outliner/commit/501b1e3e5c0ddab1131b4736f2c21e0a594430cd) tightened the negative-case verifier and added a regression test. That's the point where I could see the code move.

[CI on that commit](https://github.com/outliner-online/outliner/actions/runs/46350362875) started and was later cancelled. A [subsequent revision](https://github.com/outliner-online/outliner/actions/runs/46407331416) passed, and the Outliner PR merged. The cancelled run belongs in the story: the handoff had worked before the checks passed. If I'd used green CI as the only sign of progress, I'd have missed the evidence that the right task was working on the right thing again.
