---
title: "The refusal that stuck"
description: "Release kept retrying a denied review-thread rollback. I followed the change that retained the refusal without treating it as a successful resolution."
date: 2026-12-06
locale: en
project: auto-coder
slug: the-refusal-that-stuck
translationKey: the-refusal-that-stuck
draft: false
---

About every five minutes, Release tried to reopen the same review thread and received the same denial. On [Auto-Coder PR #3053](https://github.com/outliner-online/auto-coder/pull/3053), a previously resolved thread had stale closure evidence. Auto-Coder needed to undo that resolution, but repeating the request did not give it the authority to do so.

I read [issue #3056](https://github.com/outliner-online/auto-coder/issues/3056) and followed the change through Codex. We narrowed the fix to a positively identified native authorization refusal for that exact rollback. The refusal had to survive the next evaluation together with the identity of the operation and its verified sender. Otherwise, every pass would rediscover the obligation and ask GitHub the same question again.

## What the next evaluations did

I checked the tests and qualified source before using the established graceful Release update. Then I watched the ordinary evaluation path. Its first natural evaluation received one structured `FORBIDDEN`. The next two real evaluations suppressed the same mutation. The PR stayed `OPEN`, and the merge gate stayed in place. Those are my runtime observations; the public implementation and source checks establish different parts of the story.

[PR #3061](https://github.com/outliner-online/auto-coder/pull/3061) contains the implementation; [#3062](https://github.com/outliner-online/auto-coder/pull/3062) backported the same change to Release, landing at [`f6b8ed4f`](https://github.com/outliner-online/auto-coder/commit/f6b8ed4f5fcb9b41bfb207e6da5f8cd8c59cb6be). The PRs report 362 focused tests using controlled responses. The separate [post-merge source qualification](https://github.com/outliner-online/auto-coder/actions/runs/47594513164) succeeded in all 22 jobs. Passing those checks qualified the source; watching the later evaluations was how I checked its live behavior.

## What counts as a refusal

The important boundary is what counts as a refusal. The [landed contract](https://github.com/outliner-online/auto-coder/blob/f6b8ed4f5fcb9b41bfb207e6da5f8cd8c59cb6be/docs/client-features/stale-thread-rollback-authorization-refusal.md) requires fresh, structured GitHub evidence for the exact mutation, with no successful data. A message containing familiar words, an HTTP status alone, mixed errors or a lost response cannot establish that. An uncertain write still needs authoritative readback before another attempt: the operation might have happened even if its response did not arrive.

For a confirmed refusal, the retained record binds the repository, PR, thread and closure operation to the verified sender. Reevaluation and restart preserve that binding. A new PR head alone gives no authority to retry; a verified sender change can make a fresh attempt eligible. This is deliberately local to the stale rollback, rather than a policy for every GitHub failure.

Read-only reconciliation continues. A later native GitHub read may show that a person has already reopened the thread. Auto-Coder can recognize that without sending another unresolve, but it must still settle the existing receipt and markers. Missing evidence or failed cleanup keeps the blocker.

No permission changed. I did not establish that #3053 itself was fixed, unstuck, approved or merged. What changed was the next decision: Release could retain a definite refusal, keep uncertainty separate, and leave the unresolved obligation visible without repeating the denied write.
