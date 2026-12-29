---
title: "One project, more than one document"
description: "An Outliner Grid issue started with the wrong transaction boundary. The source code showed where a single edit could actually be observed."
date: 2026-12-29
locale: en
project: outliner
slug: one-project-more-than-one-document
translationKey: one-project-more-than-one-document
draft: false
---

I opened [Outliner #6322](https://github.com/outliner-online/outliner/issues/6322) to make a Grid bulk edit appear as one change. I wrote that a project used one Yjs document. The review sent me back to the code: a project has one root document, but the Table rows I had in mind don't all live in it.

## The root is not the transaction boundary for its children

Outliner puts each Table's data in a [separate child `Y.Doc`](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/src/services/yjstable/tableDocs.ts#L92-L150). The project root holds the outlines. The [Table provider already batches writes](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/src/services/yjstable/tableRelationProvider.ts#L186-L208) to one Table in that Table's document. Wrapping edits to two Tables in a transaction on the root wouldn't make the two child documents commit together.

That distinction matters because the Grid [already supports proven writes across sources](https://github.com/outliner-online/outliner/issues/5657). If a later write fails, it can report what was applied rather than pretending nothing changed. Making those commands refuse to run would remove a working feature, not make it safer by default. The [revised scope](https://github.com/outliner-online/outliner/issues/6322#issuecomment-8171078569) keeps those edits and limits the new guarantee to one actual document. It doesn't promise rollback.

## What would convince me

There's a better test candidate than doing another batch in one Table. An [existing browser test](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/e2e/new/tbl-unioned-row-identity-editability-1cdf0ceb.spec.ts#L108-L142) shows that the Grid can write back to an outline item. The [outline provider](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/src/services/yjstable/itemsRelation.ts#L299-L368) opens a transaction per write. I'd try one bulk command over two actual outline rows, observe the root document when each transaction closes, and record both values at each observation. One Undo isn't enough evidence: it can group changes that arrived in separate transactions.

I'd also check the refreshed SQL result separately. A transaction in Yjs tells me what changed in the source document, not whether the read model caught up. I haven't run the two-row scenario or implemented the change. The progress here is knowing what to test, and what not to break to make that test pass.
