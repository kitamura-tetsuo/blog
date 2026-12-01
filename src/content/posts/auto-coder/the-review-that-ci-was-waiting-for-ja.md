---
title: "CIが待っていたレビュー指摘"
description: "OutlinerのCIは赤いまま。修正の手がかりになるレビュー指摘は、CIが緑になるのを待っていた。送達記録から次のコミットまでを追った。"
locale: ja
date: 2026-12-01
project: auto-coder
slug: the-review-that-ci-was-waiting-for
translationKey: the-review-that-ci-was-waiting-for
draft: false
---

[OutlinerのPR #6065](https://github.com/outliner-online/outliner/pull/6065)を追っていて、私は三つを分けて見ることになった。失敗したチェック、前回の修正依頼のあとに届いたレビュー指摘、そして既に作業を担当しているCodexタスクだ。Auto-CoderはそのタスクにCI修正の継続を頼めた。一方、新しい指摘を渡す処理は、CIが通ったあとにしか動かない。私は継続依頼がまた出たことではなく、新しい指摘が実際に担当へ届いた証拠を探した。

このPRでは、サーバーのデバッグイメージを作る処理と、必須ではないキャッシュ書き出しを分けていた。わざと失敗させるテストでは、失敗すること自体は想定内だ。それでも、狙ったステップが狙った理由で失敗したかは確かめないといけない。次のコミットが手を入れたのはそこだった。「CIの失敗を直して」という依頼だけでは伝わらない違いだ。

## CIの通過条件はそのまま、指摘を先に届ける

[Auto-Coder #2960](https://github.com/outliner-online/auto-coder/pull/2960)では、既存のCodex担当に一般的なCI修正の継続依頼を送る前に、対応が必要な未解決のレビュー指摘を確認する。レビュー指摘を扱う設定が有効なら、新たに対応すべき指摘を既存の送達経路に載せる。担当者の照合、コメントの識別、保存済みの送達記録はそのまま使う。送達できたらその回の処理は終了。指摘を取得できない場合や送達が不明な場合も、続けて別の依頼は送らない。該当する指摘がすべて送達済みなら、再送せず通常のCI修正に進める。

変えたのは処理の順序で、CIの判定ではない。既存の指摘は届けるが、新たな判定を出したり、スレッドを解決済みにしたり、失敗を成功に変えてマージを許可したりはしない。[PRの回帰テスト](https://github.com/outliner-online/auto-coder/pull/2960/files)では、CI失敗中の新規指摘、送達済みの指摘、送達不明のケースを確かめた。[マージ後のランタイム用ソースのチェック](https://github.com/outliner-online/auto-coder/actions/runs/46351377838)も別途通過している。

## 送達記録、コミット、それからCI

[#2960に記録された実機検証](https://github.com/outliner-online/auto-coder/pull/2960)では、失敗したチェックが残ったまま、既存のCodexタスクが新しい指摘を受け取った。[#6065の送達記録](https://github.com/outliner-online/outliner/pull/6065#issuecomment-7268268295)で、そこまでは確認できる。約6分後、[新しいコミット](https://github.com/outliner-online/outliner/commit/501b1e3e5c0ddab1131b4736f2c21e0a594430cd)で、意図した失敗を見分ける検証が厳密になり、回帰テストも追加された。ここでようやく、実装が進んだと分かった。

[そのコミットのCI](https://github.com/outliner-online/outliner/actions/runs/46350362875)は開始したものの、後でキャンセルされた。[後続のリビジョン](https://github.com/outliner-online/outliner/actions/runs/46407331416)はCIを通過し、OutlinerのPRはマージされた。途中のキャンセルも書いておきたい。CIが緑に戻る前に、引き継ぎは機能していたからだ。緑だけを進捗の目印にしていたら、担当が必要な修正に取りかかった証拠を見落としていた。
