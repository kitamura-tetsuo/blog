---
title: "拒否を覚える"
description: "Releaseが繰り返していた、拒否されたレビュースレッドの巻き戻し。拒否を成功扱いせずに記録へ残す変更を追った。"
date: 2026-12-06
locale: ja
project: auto-coder
slug: the-refusal-that-stuck
translationKey: the-refusal-that-stuck
draft: false
---

およそ5分おきに、Releaseは同じレビュースレッドを未解決に戻そうとして、同じ拒否を受けていた。[Auto-CoderのPR #3053](https://github.com/outliner-online/auto-coder/pull/3053)では、一度解決済みになったスレッドのクローズ根拠が古くなっていた。Auto-Coderにはその解決を取り消す必要があったが、要求を繰り返しても、操作する権限が得られるわけではない。

私は[Issue #3056](https://github.com/outliner-online/auto-coder/issues/3056)を読み、Codexを通じて変更を進めた。対象は、その巻き戻し操作についてGitHub自身の応答から確実に識別できた権限上の拒否に絞った。拒否の事実を、操作の識別情報と検証済みの送信主体に結び付けて、次の評価にも残す必要がある。そうしなければ、評価のたびに同じ未完了の処理を見つけ、GitHubに同じ要求を出してしまう。

## 次の評価では同じ操作を送らなかった

テストと適用条件を満たしたソースを確認し、確立済みのgraceful updateの手順でReleaseを更新した。その後は通常の評価経路を見た。自然に始まった最初の評価では、構造化された `FORBIDDEN` を一度受けた。続く実際の評価2回では、同じ変更要求を送らなかった。PRは `OPEN` のまま、マージを止めるゲートも残った。ここは私が実環境で観測した結果だ。公開された実装やソースの検証とは、確かめているものが違う。

実装は [PR #3061](https://github.com/outliner-online/auto-coder/pull/3061)、同じ変更のReleaseへのバックポートは [#3062](https://github.com/outliner-online/auto-coder/pull/3062)で、適用されたコミットは [`f6b8ed4f`](https://github.com/outliner-online/auto-coder/commit/f6b8ed4f5fcb9b41bfb207e6da5f8cd8c59cb6be)だ。PRには、応答を制御した対象テスト362件の成功が報告されている。別途行われた[マージ後のソース検証](https://github.com/outliner-online/auto-coder/actions/runs/47594513164)も、全22ジョブが成功した。この確認でソースの適用条件を満たし、その後の評価を見て実環境での動作を確かめた。

## 何を拒否と認めるか

肝心なのは、何を拒否と認めるかだ。[適用版の仕様](https://github.com/outliner-online/auto-coder/blob/f6b8ed4f5fcb9b41bfb207e6da5f8cd8c59cb6be/docs/client-features/stale-thread-rollback-authorization-refusal.md)では、対象の変更要求に対応する、新しく取得した構造化済みのGitHub応答が必要で、成功データがあってはいけない。見覚えのある文言、HTTPステータスだけの情報、複数種のエラーが混ざった応答、応答の喪失では確定できない。結果が不確かな書き込みは、再試行前にGitHubの確かな状態を読み直す必要がある。応答が届かなかっただけで、操作自体は済んでいるかもしれないからだ。

拒否が確定した場合は、リポジトリ、PR、スレッド、クローズ操作を、検証済みの送信主体と結び付けて記録する。再評価や再起動でも、この対応を保つ。PRのheadが新しくなっただけでは、再試行の根拠にならない。送信主体の変更が検証できれば、新たな試行の対象になり得る。これは古い解決状態の巻き戻しに限った扱いで、GitHubのあらゆる失敗に適用する方針ではない。

読み取りによる状態の照合は続ける。後のGitHubからの読み取りで、人がすでにスレッドを未解決に戻したと分かる場合もある。そのときは再び変更要求を送らずに認識できるが、既存の受領記録とマーカーの整合を取る処理は必要だ。証拠の不足や後処理の失敗があれば、マージを止めたままにする。

権限は変更していない。#3053自体が修正済みになった、停滞を脱した、承認された、マージされたと確認したわけでもない。変わったのは次の判断だった。Releaseは確定した拒否を覚え、不確かな結果と区別し、拒否された書き込みを繰り返さずに、未完了の義務を見える形で残せるようになった。
