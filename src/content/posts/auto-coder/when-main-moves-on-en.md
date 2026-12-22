---
title: "When main moves on"
description: "Auto-Coder's old main checks kept running after another merge. I checked what happened when we let one workflow stop superseded runs."
date: 2026-12-22
locale: en
project: auto-coder
slug: when-main-moves-on
translationKey: when-main-moves-on
draft: false
---

I opened three Auto-Coder runs and found the same workflow testing three different snapshots of `main`. That was useful if I wanted to know precisely which merge broke something. It was less useful when I wanted to know whether the version at the tip of `main` was ready: the older runs could still be using runners to answer a question I wasn't asking first.

## Only main pushes share this group

The old rule already let a new commit supersede a run for the same pull request. Pushes had a different group for each run ID, so a second push to `main` did not stop the first one. [Auto-Coder #3406](https://github.com/outliner-online/auto-coder/issues/3406) scoped the change to one workflow, **Test Source for Runtime**. The [merged change in #3407](https://github.com/outliner-online/auto-coder/pull/3407/files) puts push events on `refs/heads/main` into the same group and allows a later arrival to cancel the active run.

Pull-request runs still group by PR number within the workflow. Release pushes, manual dispatches (even on `main`), and other non-PR events do not join the new group. The workflow tests evaluate the actual expressions with those event cases. That catches a change that accidentally puts a manual run in the same group; it doesn't tell me whether the hosted scheduler really stopped an active job.

## A cancellation is not a pass

That took another look at Actions. The runs for [`c34d723`](https://github.com/outliner-online/auto-coder/actions/runs/50931985917) and [`5a3e101`](https://github.com/outliner-online/auto-coder/actions/runs/50934540893) both ended as cancelled. GitHub named a subsequent run in the same group in each cancellation notice. The [run for `e83a0ac`](https://github.com/outliner-online/auto-coder/actions/runs/50935010780) now shows success for its own commit.

I no longer expect a result for every merge when several arrive close together. That's a real loss if I'm trying to isolate the first bad commit. It's also a deliberate trade: when I need evidence for the version at the tip, the checks that finish must belong to that version. Neither a cancelled run nor a passing run for its neighbor can supply it.
