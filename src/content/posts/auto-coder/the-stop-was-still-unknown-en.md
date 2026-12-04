---
title: "The worker was gone, but the stop was still unknown"
description: "A legacy worker could not leave the record its successor expected. I brought it back for one maintenance job without declaring the old work safely finished."
date: 2026-12-04
locale: en
project: auto-coder
slug: the-stop-was-still-unknown
translationKey: the-stop-was-still-unknown
draft: false
---

The Release worker was gone. Its shutdown record still said UNKNOWN. Normally I would look for the supervisor's record of an abnormal exit, but this worker was older than the code that could write that record. I could keep looking, but I wasn't going to find a record the old worker had never learned to make.

I needed the worker back for a much smaller job than its usual queue: correcting the implementation guidance on [Auto-Coder issue #2971](https://github.com/outliner-online/auto-coder/issues/2971). That made the choice clearer. I didn't need to decide what had happened to all the old jobs. I needed to work out whether I could start a new process without making that decision for them.

## A new process doesn't settle the old ones

[Auto-Coder #3009](https://github.com/outliner-online/auto-coder/pull/3009) adds a separate startup path for this legacy state. The supervisor verifies that the known legacy profile matches and that the old process, locks and sockets cannot still own local work. It retains the original journal byte for byte. Those checks answer whether a new worker can start; they don't answer whether a prior request reached GitHub or another service. An unknown outcome stays unknown, and the old work isn't replayed.

The new worker can run in maintenance mode for one authenticated Issue correction. The operation and Issue version are pinned, and ordinary automation stays suspended. The PR records 163 focused Linux tests, including a real supervisor start, stop and maintenance restart over a Unix socket. The [main source checks](https://github.com/outliner-online/auto-coder/actions/runs/47122375487) are separate from that PR verification, and neither substitutes for checking the running worker.

## Startup worked. The first draft didn't.

After the merge, I verified that Release started in maintenance mode and suspended again when the maintenance window expired. The Issue correction exposed another boundary: the configured model accepted the draft request but failed before returning any text. I could verify that it hadn't written to GitHub, but the retained outcome didn't explain why generation failed.

A separate Codex session produced the draft that was used to update #2971. The Issue body changed; its review status didn't. That distinction mattered as much as the distinction in the journal. I could verify that Release had restarted for maintenance and that the correction was saved, without claiming that normal automation was back or that the Issue had passed review.
