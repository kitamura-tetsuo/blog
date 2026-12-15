---
title: "One archive, fifty-eight logs"
description: "A pull request passed CI, but the reviewer could not reach a verdict. I tried retrieving the logs for an entire workflow attempt instead of picking jobs one by one."
date: 2026-12-15
locale: en
project: auto-coder
slug: one-archive-fifty-eight-logs
translationKey: one-archive-fifty-eight-logs
draft: false
---

The corrected commit in [Outliner PR #6172](https://github.com/outliner-online/outliner/pull/6172) passed CI, but the automated review still came back inconclusive. I traced what the reviewer had seen. The main CI logs were missing, and the other logs arrived as excerpts. Those excerpts did not establish which commit had been checked out for the tests.

## Before picking a job

When the collector picks individual jobs up front, the reviewer cannot search the logs it leaves behind. I pinned the [main CI workflow attempt](https://github.com/outliner-online/outliner/actions/runs/49467229377/attempts/1), fetched its GitHub log archive, and compared its entries against the separately fetched job list. Of the 61 jobs, 58 succeeded, and the archive held a full job log for each of them. The three skipped jobs had no job log.

Getting the logs took one request to the archive API, followed by a request to the download URL it returned. The ZIP was about 4.5 MB; the job-level text came to about 49.7 MB uncompressed. The archive also contained step-level files with overlapping output. There was no reason to hand reviewers both copies.

## Of the 58 logs, 57 were searchable

I replayed the saved archive against the development candidate in isolation. It handed off 57 searchable files, and a search found a line that the excerpt did not contain. The last job exceeded the existing 4 MiB per-job cap. The collector reported this separately from a skipped job and did not claim the oversized log was complete.

In [issue #3233](https://github.com/outliner-online/auto-coder/issues/3233), I recorded the approach: give the reviewer a compact index and files it can search. [#3232](https://github.com/outliner-online/auto-coder/issues/3232) tracks the separate proposal to raise the per-job cap to 40 MiB. The collector still has to pick the right workflow attempt, and I have not verified this in an ordinary review on the running worker. The replay showed that once the attempt is identified, reviewers can search far more of the run without a separate log request for each job.
