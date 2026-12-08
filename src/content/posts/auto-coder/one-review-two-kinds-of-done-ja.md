---
title: "レビューの「完了」は二つある"
description: "レビューの判定が終わっても、GitHubには未解決のスレッドが残る。その二つを区別して、同じレビューを最初からやり直さないようにした。"
date: 2026-12-08
locale: ja
project: auto-coder
slug: one-review-two-kinds-of-done
translationKey: one-review-two-kinds-of-done
draft: false
---

レビューのスレッドが未解決なのに、同じPRにPASSが何度も出る、という報告を調べていた。片方ずつ見ればおかしくない。レビュアーは変更そのものを可と判断した。一方、GitHubではまだスレッドの解決が確認できていない。並べてみると、レビューが終わったのか、まだなのかが分からない。[Issue #3072](https://github.com/outliner-online/auto-coder/issues/3072)では、この食い違いを直す条件を決めた。

[mainに入った修正 #3084](https://github.com/outliner-online/auto-coder/pull/3084)では、終わった判定を保存し、スレッドの解決待ちであることを表示する。待機中は最終PASSも承認も出さず、マージもしない。同じ入力で再評価がかかっても、レビュアーに同じコードを読ませ直すのではなく、残っているスレッドの確認を続けられる。

ところが、[Release向けの移植](https://github.com/outliner-online/auto-coder/pull/3087)を用意しているとき、独立レビューで、せっかく保存した判定が別の箇所でも消えうると分かった。通常レビューだけを使う経路では、スレッドの解決をようやく確認した直後に、公開を待っていた判定を捨ててしまうことがあった。そのまま次の評価に入ると、入力が変わっていないのにもう一度判定が始まりうる。スレッドが開いている間だけでなく、閉じた瞬間もレビューを始め直す理由にはならない。

[移植側で加えた修正](https://github.com/outliner-online/auto-coder/commit/288660760407b150bd5806c188207b31fd963426)では、その境目を越えて既存の判定を引き継ぐ。回帰テストは、解決をまだ確認できない応答、保存状態からの再起動、解決を確認できる応答を使って、処理全体を通す。判定と最終承認はそれぞれ一度だけで、途中に最終PASSもマージもないことを確かめる。最後の承認だけを見ていたら、今回の余計な一周は見逃していたはずだ。

[移植PRはマージ済み](https://github.com/outliner-online/auto-coder/pull/3087)で、マージ後の保守コミットを対象にした[配布前CIも22ジョブすべて成功](https://github.com/outliner-online/auto-coder/actions/runs/47969470830)した。ここまでで確かめたのは配布候補とそのテスト結果だ。切り替え後のワーカーが実際のレビューをどう処理したかは、まだ別の確認が要る。
