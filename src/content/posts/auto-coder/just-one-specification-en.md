---
title: "One specification, no implementation"
description: "I checked that one specification had been adopted. Then I checked that twenty-four old records were still exactly where I had left them."
date: 2026-12-31
locale: en
project: auto-coder
slug: just-one-specification
translationKey: just-one-specification
draft: false
---

One of the numbers I wanted to see after running Auto-Coder was zero. I was getting ready to try an implementation on a real issue. Starting that implementation now would have spoiled the test.

The issue was [a caret that had stopped blinking in Outliner](https://github.com/outliner-online/outliner/issues/6300). Its [specification PR](https://github.com/outliner-online/outliner-spec/pull/89) was already open. I needed Auto-Coder to review the specification and, if it passed, adopt it. The ordinary workers were paused on purpose. I wanted to leave them that way.

## Twenty-four things I didn't want to do

[Auto-Coder #3540](https://github.com/outliner-online/auto-coder/issues/3540) describes the missing operation. I could name the PR I wanted to advance. How much other work would that set in motion?

While checking the proposed change, we found a problem in the opposite direction. The controller still had 24 records of earlier cleanup operations. All 24 had finished. Treating the mere presence of a record as unfinished business could keep the one PR I wanted from moving at all.

I needed those records left in place. If a previous merge request went out and the reply never came back, I wouldn't want another process to send it again just because it was working on a different PR. The [fix](https://github.com/outliner-online/auto-coder/pull/3541) checks whether the recorded outcome matches the operation. A settled operation can stay in the history without holding up the next one. Missing or contradictory evidence still stops the merge.

## What changed between two and three

I ran [`advance-specification`](https://github.com/outliner-online/auto-coder/blob/384faf742dfcb84714a819266540142db196e644/docs/client-features/operator-specification-progression.md) on the development build. Along with PR 89, I supplied the exact commit I had checked and the controller's generation for issue 6300: 2. If someone had updated the proposal in the meantime, the same PR number would have pointed me at a different text.

I checked the [independent review](https://github.com/outliner-online/outliner-spec/pull/89#pullrequestreview-6567773777) against that commit. GitHub then showed the [merge](https://github.com/outliner-online/outliner-spec/commit/dbcf849d7697e49e90ed34601e21845a12915f23). That told me what was in the specification repository. To find out what a future implementer would be asked to build, I had to look in a different place.

The controller had recorded the merged specification as adopted at generation 3. I compared the hashes of the unrelated work, specifications, adoptions and cleanup records before and after the run. They matched. The number of product implementation attempts created by that command was zero.

I still had to find out why the caret had stopped blinking. This time I knew which version of the instructions would go with it.
