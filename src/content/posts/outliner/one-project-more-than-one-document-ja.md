---
title: "プロジェクトは一つ、ドキュメントは一つとは限らない"
description: "OutlinerのGridを一括更新するIssueで、トランザクションの境界を取り違えた。コードを読み直して、何を観測すれば確かめられるかを整理した。"
date: 2026-12-29
locale: ja
project: outliner
slug: one-project-more-than-one-document
translationKey: one-project-more-than-one-document
draft: false
---

Gridの一括編集を、一つの変更として反映したくて、私は[Outliner #6322](https://github.com/outliner-online/outliner/issues/6322)を立てた。最初の本文には「1プロジェクトは1つのYjsドキュメントを使う」と書いた。レビューを受けてコードを読み直すと、プロジェクトのルートは一つでも、更新しようとしていたTableの行がすべてそこにあるわけではなかった。

## ルートを囲んでも、子の更新はまとまらない

OutlinerはTableごとに[別の子 `Y.Doc`](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/src/services/yjstable/tableDocs.ts#L92-L150)を持つ。アウトラインはプロジェクトのルートにある。[Tableの書き込み処理](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/src/services/yjstable/tableRelationProvider.ts#L186-L208)は、同じTableへの一括編集を、すでにそのTableのドキュメント内で一つのトランザクションにまとめている。二つのTableへの書き込みをルートのトランザクションで囲んでも、別々の子ドキュメントの更新は一つにならない。

Gridには、書き込み先を特定できる場合に[複数のソースをまたいで編集する機能](https://github.com/outliner-online/outliner/issues/5657)がすでにある。後の書き込みが失敗しても、何も変わらなかったことにせず、反映済みの内容を報告できる。一括編集を拒否するようにすれば、使えていた操作を失う。[見直した方針](https://github.com/outliner-online/outliner/issues/6322#issuecomment-8171078569)では、既存の編集を残し、新しい保証は実体が同じ一つのドキュメントに限った。ロールバックを約束する話ではない。

## 何を見たら、一つと言えるか

同じTableの一括編集をもう一度試すより、良い候補がある。[既存のブラウザテスト](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/e2e/new/tbl-unioned-row-identity-editability-1cdf0ceb.spec.ts#L108-L142)で、Gridからアウトラインの項目へ書き戻せることが分かる。[アウトラインへの書き込み処理](https://github.com/outliner-online/outliner/blob/0973372ba9cce721f73bf2bf1a76d50253b3a350/client/src/services/yjstable/itemsRelation.ts#L299-L368)は、書き込みごとにトランザクションを開く。実際のアウトラインの2行を一つの操作で編集し、ルートのトランザクションが閉じるたびに両方の値を記録したい。Undoが1回で済んでも、別々のトランザクションが一つのUndoにまとまった可能性がある。

更新後のSQLの結果も、別に確かめたい。Yjsのトランザクションから分かるのは元のデータがどう変わったかで、読み取り側まで追いついたかは分からない。2行の試験も修正もまだ行っていない。今回は、何を観測すればよいかと、そのために壊してはいけない操作を特定したところまでだ。
