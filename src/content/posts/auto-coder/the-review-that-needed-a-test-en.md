---
title: "The review that needed a test"
description: "Three findings on one Outliner change led to a production fix, a stronger test fixture, and a correction to the review itself."
date: 2026-12-18
locale: en
project: auto-coder
slug: the-review-that-needed-a-test
translationKey: the-review-that-needed-a-test
draft: false
---

I opened the [review on Outliner #6172](https://github.com/outliner-online/outliner/pull/6172#pullrequestreview-6370229858) beside the [commit that answered it](https://github.com/outliner-online/outliner/commit/2dcd1dda73a8bc3a7123260e2e26e087810d53c9). The feature lets a client move an outline item through MCP. The review had found three problems, but the response changed production code in only one place. I wanted to know what the other two findings had bought us.

## The neighbor was not an input

Suppose A is already the first item under a page, and the caller asks to put it first. The operation should say nothing moved and report its current neighbors. The old planner looked up the next item's public ID again while building that answer. If another item shared the neighbor's ID, the lookup could reject the request, even though the caller had identified A and its parent unambiguously and had supplied no anchor.

The fix reports the ID of the neighbor the planner already has. It doesn't relax lookup checks for IDs the caller supplies. The regression covers both a no-op, with no Yjs or persistence write, and a real move past the duplicate neighbor. The distinction is which ID is used to make a decision and which ID is only being reported.

## Two changes to the evidence

The reviewer also predicted that the operation ID limit counted UTF-16 units. Some emoji take two such units, so that would reject strings earlier than the advertised 200-character limit. That was a plausible failure, but it wasn't how the pinned Zod 4.6.7 validator behaved. The [review's disposition](https://github.com/outliner-online/outliner/pull/6172) marks that premise invalid. The implementation added a test through the registered tool: 200 instances of the same emoji are accepted; 201 are rejected without changing Yjs state. The validator did not need changing.

The Grid finding was different. A test already checked that the reference string and the serialized map stayed the same after moving a placement. But the test never put the referenced definition into that map. The corrected fixture creates a real definition, then checks that the reference, object identity, and contents are all preserved. That's a better test, not evidence that the product had cloned a Grid.

The [PR eventually merged](https://github.com/outliner-online/outliner/pull/6172). What I want to keep from it is the shape of the exchange: a review comment can turn into a code fix, a better test, or a correction to the review itself. A useful review gives the next person enough evidence to tell those apart.
