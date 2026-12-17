---
title: "The answer on page nine"
description: "Auto-Coder had recorded a failed handoff. The original Codex Cloud turn had finished, and the missing patch was still in its history."
date: 2026-12-17
locale: en
project: auto-coder
slug: the-answer-on-page-nine
translationKey: the-answer-on-page-nine
draft: false
---

I was looking for the point where [Outliner #6181](https://github.com/outliner-online/outliner/issues/6181) had stopped. The job was supposed to fix a browser test fixture whose Ubuntu package downloads could run past the build deadline. The specification had been accepted, but there was no pull request. Auto-Coder had recorded the implementation call as failed. My first question was whether there was any work left to pick up.

## Two places to check

Auto-Coder's record tells me what the controller managed to receive and use. Codex Cloud's record tells me whether the original turn finished. I used the saved thread ID to ask for the turn list without sending a new prompt. The only turn had completed. Its first few pages contained no final answer, so I kept reading that same turn. The answer and its patch were on page nine.

Before using the patch, I matched the original request and base commit to the saved job. Then I checked the recovered diff against the current main branch. It applied unchanged, and I opened [PR #6185](https://github.com/outliner-online/outliner/pull/6185) for the usual checks. The [hosted regression job](https://github.com/outliner-online/outliner/actions/runs/49959418748/job/153991745383) passed both the fixture build and the browser checks that used the fixture. The PR was still open when I wrote this.

## What the recovery check needs to see

The automatic history check looks through up to three pages of 50 items from the beginning. Tool calls and progress messages can fill all three pages before a final response appears. Reading hundreds of intermediate items on every recovery would waste time and requests. [Auto-Coder #3237](https://github.com/outliner-online/auto-coder/issues/3237) tracks a narrower check: verify the originating request and the final response at the two ends of the same completed turn. If either is missing or ambiguous, leave the handoff unresolved.

What I could fix today was the handoff on this one job. I didn't need to ask Codex to solve the package problem again.
