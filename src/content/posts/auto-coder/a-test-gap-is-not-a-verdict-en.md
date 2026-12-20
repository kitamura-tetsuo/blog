---
title: "A test gap is not a verdict"
description: "A review found a missing test and still could not start the repair. The fix was to separate permission to repair from permission to merge."
date: 2026-12-20
locale: en
project: auto-coder
slug: a-test-gap-is-not-a-verdict
translationKey: a-test-gap-is-not-a-verdict
draft: false
---

I was looking at a green set of checks on [Outliner #6227](https://github.com/outliner-online/outliner/pull/6227) and a review that said `NEEDS_TESTS`. That wasn't a contradiction. The existing tests had run successfully. The [review](https://github.com/outliner-online/outliner/pull/6227#pullrequestreview-6426395034) pointed out a case they didn't cover: whether an otherwise valid agent credential is rejected by an operation reserved for a human owner. The review did not establish that the product accepted such a credential. It established that the test didn't tell us.

## The finding was already there

The review returned two separate things. It marked the requirement `UNVERIFIED`, and it recorded a concrete gap explaining what a new test should check. Auto-Coder was asking both for that gap and for a requirement already marked `VERIFIED` or `VIOLATED` before sending it for test repair. In this case, the reason to write the test was precisely why the controller wouldn't ask for it.

I filed [Auto-Coder #3300](https://github.com/outliner-online/auto-coder/issues/3300) to change the handoff, not the verdict. Being able to name a missing test is enough to start writing it, provided the finding is current, specific, and tied to a real requirement. It isn't enough to approve the pull request.

## Repair can start while review stays open

The regression in [#3301](https://github.com/outliner-online/auto-coder/pull/3301) found a second obstacle. Once the finding qualified, an unanswered question about coverage could still be mistaken for an ongoing test repair, leaving the handoff waiting. The fix keeps that question in the review but leaves its matching placeholder out of the handoff. The regression checks for a single repair request even if processing is repeated, with coverage still marked `UNVERIFIED` and no approval issued.

The controller fix is on main. At the time I checked, #6227 was still open; the ordinary handoff on that PR is a separate check. The distinction is the part I want to keep: a review can know enough to ask for more evidence without already knowing enough to let the change through.
