---
title: "緑だったのは、テストの外側"
description: "Outlinerのサーバーテストが、件数を出さないまま成功表示になった。マージ後のログで、同じテストが最後まで動いたことを確かめた。"
date: 2026-12-28
locale: ja
project: outliner
slug: the-green-check-around-an-unfinished-test
translationKey: the-green-check-around-an-unfinished-test
draft: false
---

[OutlinerのPR #6297](https://github.com/outliner-online/outliner/pull/6297)を確認していたとき、私は緑のサーバーテストを開いて、最後のテスト件数を探した。見つかったのは、代わりに `Killed` の一行だった。ジョブは終わっていた。テストまで終わったとは言えなかった。

## 緑のチェックが示していたこと

[修正途中の実行ログ](https://github.com/outliner-online/outliner/actions/runs/52188603003/job/161383705181)は、Web Pushの書き込み直前に処理対象が変わったときの挙動を調べるテストまで進んでいた。そこでテストのプロセスが止まり、最後の集計は出なかった。それでも、GitHub Actionsの「Run server tests」ステップは成功になっていた。この二つは矛盾しない。GitHubが記録するのはテストを動かすステップの結果で、ログに出るのはテストランナーがどこまで進んだかだ。ステップの成功だけでは、その中で起動したプロセスが最後まで動いたかは分からない。

ログから分かるのは、ランナーが途中で止まったことまでだ。なぜプロセスが止められたかは分からないし、このテストを合格には数えなかった。

## 最後の行まで届いた

[最終版の独立レビュー](https://github.com/outliner-online/outliner/pull/6297#pullrequestreview-6524916657)には、変更箇所を中心とする63件のテスト結果が残っている。マージ後、私は[mainの対応するサーバーテスト](https://github.com/outliner-online/outliner/actions/runs/52203872454/job/161432593293)も開いた。同じWeb Pushのテストに入り、後続のテストにも進み、最後に `593 passing (5m)` が出ていた。今度は外側のステップが緑なだけでなく、テストが完走したと分かる。

結果を引き継ぐとき、この違いは大きい。緑のチェックは、まずどこを見るかの手がかりになる。特定の経路を本当にテストできたかが問われているなら、その経路を通り、ランナー自身の終了報告まで届いたログを確かめたい。
