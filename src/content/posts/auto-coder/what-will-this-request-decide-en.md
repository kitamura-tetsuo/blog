---
title: "What will this request decide?"
description: "The dashboard was up and an unrelated PR had green CI. A thirteen-minute wait turned into a rule for deciding which GitHub reads are worth making."
date: 2026-12-14
locale: en
project: auto-coder
slug: what-will-this-request-decide
translationKey: what-will-this-request-decide
draft: false
---

I started the Outliner development worker. The dashboard loaded, the initial sync of open issues and pull requests had finished, and [an unrelated product PR](https://github.com/outliner-online/outliner/pull/6156) already had green CI. The queue still did not move. [The incident record](https://github.com/outliner-online/auto-coder/issues/3224) traces the wait to startup checks of sixteen managed specification families, one after another. Normal processing began about thirteen minutes after the process started. The detail I kept coming back to was that the waiting PR had no need for those checks.

## Check just before adoption

Let GitHub webhooks carry changes to specifications and dependencies. To cover a missed delivery, read back the candidate and the dependencies that matter just before adoption. If the evidence has changed, reconsider that candidate. If the evidence is unavailable, hold that adoption and let unrelated work proceed. Sending the same sweep to a background worker would still spend the calls, and the evidence could still go stale before it was needed.

## Give each read a decision

[Auto-Coder #3225](https://github.com/outliner-online/auto-coder/pull/3225), merged on December 14, gave issue authors and reviewers a shared checklist. What will this read help decide? How many calls or pages does that take? Can we stop once we have the answer? If CI has already succeeded on the exact current attempt, for example, there is no reason to page through more jobs to decide whether to retry it.

Sixteen offline prompt cases rendered. Local pytest stopped before collecting tests. The PR changed the guidance; it did not remove the startup sweep or measure a reduction in calls. When I review the runtime change, I want to see a correct decision and an unrelated PR that no longer has to wait for it.
