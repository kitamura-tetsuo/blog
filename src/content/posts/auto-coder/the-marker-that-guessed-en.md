---
title: "The marker that guessed"
description: "Auto-Coder labeled a cloud-authored pull request as local. We checked which evidence the publisher could actually trust."
date: 2026-12-23
locale: en
project: auto-coder
slug: the-marker-that-guessed
translationKey: the-marker-that-guessed
draft: false
---

I was following why a pull request created by a cloud agent was being treated as local. There was a clue in [Outliner #6248](https://github.com/outliner-online/outliner/pull/6248): it carried Auto-Coder's local marker. The marker looked like a fact about who did the work, but it was a string our own publisher had added.

## Did the publisher know where the work ran?

The transferred-job publication path [added that marker without distinguishing the backend](https://github.com/outliner-online/auto-coder/issues/3427). [An earlier change](https://github.com/outliner-online/auto-coder/pull/3369) had already dealt with routing CI failures and review follow-ups, but that was not the path that wrote the marker. Fixing where a message goes does not fix how a pull request describes its origin.

The [proposed change in #3428](https://github.com/outliner-online/auto-coder/pull/3428) asks for something narrower: durable dispatch evidence that identifies a local provider for that execution. If the evidence says cloud, is missing, or belongs to another execution, the publisher omits the local marker. It does not fill in a different origin by guessing.

## Unknown is a useful answer

The separate development check ran the normal publication path against temporary Git repositories and a simulated GitHub transport. It covered real local attribution as a positive control, as well as cloud, missing evidence, and an execution mismatch. The six GitHub workflows passed for the proposed head. That is evidence about the publication behavior tested here, not a live cloud run. The PR is still open, and existing pull requests were not rewritten.

The distinction I want to keep is small: if a label carries operational meaning, its absence can be better than a confident label written by code that never knew the answer.
