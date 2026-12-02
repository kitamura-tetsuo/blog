---
title: "The receipt stayed after the work stopped"
description: "A Codex request had been accepted, but its execution failed. Following the two records led to a recovery that could run once without replaying the original request."
date: 2026-12-02
locale: en
project: auto-coder
slug: the-receipt-stayed
translationKey: the-receipt-stayed
draft: false
---

The receipt was real. That was the first thing I checked when [Outliner PR #6079](https://github.com/outliner-online/outliner/pull/6079) stopped moving. Auto-Coder had sent the existing Codex task a request to investigate failing CI, and the provider had accepted it. But the execution tied to that request had ended with `unknown_error`. On the next pass, the same CI evidence led Auto-Coder back to the same valid receipt. It had good reason not to send that request again, and nowhere to go after discovering the work had stopped.

Yesterday's [entry about getting review feedback through while CI was red](/en/auto-coder/the-review-that-ci-was-waiting-for/) ended with a new commit. Here I had to look in the gap between accepting a request and doing the work. There was nothing wrong with the receipt; I needed another kind of evidence to decide what could happen next.

## Give the recovery its own identity

[Auto-Coder #2978](https://github.com/outliner-online/auto-coder/pull/2978) keeps the original acceptance record and allows one distinct recovery on the existing task. A generic error is not enough. The task's own history has to connect the accepted input with the failed execution, and the current PR and CI evidence still have to authorize the work. The recovery gets a stable key of its own, so a restart or another provider failure cannot turn it into a chain of retries.

There was a subtle reason to save evidence of the failure before sending the recovery: the task's current conversation can move on, and the failed branch may no longer be visible in the latest view. The new receipt retains what it observed about that specific predecessor. It does not rewrite the old receipt, and it cannot use an old failure to certify a later execution. The PR's regression tests cover that change in history as well as cases where the history is incomplete or points to a different task.

## The run worked; the PR was still red

On the affected PR, the candidate sent one recovery instruction and a distinct assistant execution started. The [verification record in #2978](https://github.com/outliner-online/auto-coder/pull/2978#live-verification) shows that the execution ran commands and passed ten focused tests. It made no code changes. The logs it examined showed dependency downloads failing before the corresponding tests could start. The provider's outer status nevertheless reported `unknown_error` again after the assistant had finished. That was a good reason to preserve the two observations rather than replace one with the other.

The recovery code was merged, passed the [required main-branch source run](https://github.com/outliner-online/auto-coder/actions/runs/46783787525), and I verified the tested version running in Beta. On the original PR, the separately retried [utils](https://github.com/outliner-online/outliner/actions/runs/46670796947/job/143125137681) and [Hosting](https://github.com/outliner-online/outliner/actions/runs/46670796078/job/143124983646) jobs passed. The [new-4 gate](https://github.com/outliner-online/outliner/actions/runs/46670796947/job/143126533854) still failed while reading a previous attempt's job list after repeated HTTP 502 responses. That left the PR's CI red. The evidence I could close was narrower and useful: a request we knew had arrived could be followed by a real recovery execution, without pretending the first request had never happened.
