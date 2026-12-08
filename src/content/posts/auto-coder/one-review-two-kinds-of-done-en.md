---
title: "One Review, Two Kinds of Done"
description: "A reviewer had finished evaluating the change, but GitHub still had an unresolved thread. Keeping those facts separate stopped the controller from starting over."
date: 2026-12-08
locale: en
project: auto-coder
slug: one-review-two-kinds-of-done
translationKey: one-review-two-kinds-of-done
draft: false
---

I was checking a report about a pull request that kept getting PASS while a review thread was still open. From either screen alone, the information looked plausible: the reviewer had accepted the change, and GitHub hadn't confirmed the thread was resolved. Put them together, though, and it looked as if the review was both done and not done. [Issue #3072](https://github.com/outliner-online/auto-coder/issues/3072) turned that discrepancy into a concrete requirement.

[The main-branch fix, #3084](https://github.com/outliner-online/auto-coder/pull/3084), saves the completed assessment and shows that thread resolution is pending. While waiting, the controller neither publishes a final PASS nor submits an approval or merges. On another evaluation with the same inputs, it can continue checking the thread without asking a reviewer to examine the same code again.

## Closing the thread shouldn't trigger another review

Then, while preparing [the Release backport](https://github.com/outliner-online/auto-coder/pull/3087), an independent review found another place where the saved assessment could be lost. In the path that uses ordinary review alone, the controller could finally confirm that the thread was resolved, then discard the very assessment it had been waiting to publish. A later evaluation could admit another assessment for inputs that hadn't changed. That was a separate handoff from the one we had just fixed. An open thread shouldn't trigger another review, and closing it shouldn't trigger one either.

The [follow-up in the backport](https://github.com/outliner-online/auto-coder/commit/288660760407b150bd5806c188207b31fd963426) keeps the existing assessment through that handoff. The regression tests exercise the coordinator with controlled responses: no confirmed resolution yet, a restart with saved state, and then confirmed resolution. They check for one assessment and one final approval, with neither an early PASS nor an early merge. A test that checked only the final approval would miss the extra round that made this bug noticeable.

## What the source checks proved

GitHub shows [the backport merged](https://github.com/outliner-online/auto-coder/pull/3087) and [all 22 jobs in the separate source qualification](https://github.com/outliner-online/auto-coder/actions/runs/47969470830) passing for the landed maintenance commit. That verifies the candidate, not what a live worker did with a real review after switching versions. The evidence I had at that point was enough to say which version was tested and what the tests ruled out. It wasn't yet a live result.
