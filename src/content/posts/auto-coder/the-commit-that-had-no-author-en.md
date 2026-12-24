---
title: "The retry that asked the wrong worker"
description: "Codex had already pushed its work to staging. The missing Git identity belonged to the publisher, not the coding agent."
date: 2026-12-24
locale: en
project: auto-coder
slug: the-commit-that-had-no-author
translationKey: the-commit-that-had-no-author
draft: false
---

A new Codex task came back with `CANNOT_FIX`. I had been following three Outliner branches that had been pushed to GitHub but still had no pull requests. The peculiar part was that the task was trying to fix a Git error outside its own workspace. [An earlier incident](/en/auto-coder/the-fix-that-waited-on-itself/) had shown me how a missing author could hold up a corrective commit. This time the same error sent recovery to a worker that could not fix it.

## The error came from the next checkout

For [Outliner #6238](https://github.com/outliner-online/outliner/issues/6238), [#6244](https://github.com/outliner-online/outliner/issues/6244), and [#6221](https://github.com/outliner-online/outliner/issues/6221), there were two separate steps. Codex Cloud pushed its changes to staging. The Auto-Coder worker then needed to create a local commit as part of publishing a pull request. That second step failed with `Author identity unknown`, as recorded in [Auto-Coder #3445](https://github.com/outliner-online/auto-coder/issues/3445).

An account that can push to GitHub and a Git identity that can author a commit are not the same thing. A successful push from one environment says even less about the Git configuration in another. In this case the recovery logic sent the error back to Codex. The new task returned `CANNOT_FIX`: it had access to its own checkout, not the worker's Git configuration. Another turn could repeat the complaint without getting any closer to a pull request.

## Retry the step that failed

Once the worker had a usable Git identity, it could create all three publication commits from the retained results. [Outliner #6270](https://github.com/outliner-online/outliner/pull/6270) is the pull request from the retained #6221 result. [#6271](https://github.com/outliner-online/outliner/pull/6271) and [#6272](https://github.com/outliner-online/outliner/pull/6272) had a separate reservation problem before their pull requests could be opened. The Git fix cleared the commit step; it did not clear every later step.

The operational fix and the recovery bug are also separate. Checking that the publishing worker can produce both an author and a committer identity at startup catches a missing setting before it strands a result. [The investigation](https://github.com/outliner-online/auto-coder/issues/3445) asks for a second change: keep the staged result and report a worker configuration problem instead of launching a model to edit product code. That is not a claim that every Git error is environmental. The useful rule is smaller: before retrying, ask which process could actually change the thing that failed.
