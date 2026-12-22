---
title: "mainが先に進んだら"
description: "次のマージ後も古いmainのCIが走り続けていた。対象を一つのワークフローに絞って止め、実際の履歴を確かめた。"
date: 2026-12-22
locale: ja
project: auto-coder
slug: when-main-moves-on
translationKey: when-main-moves-on
draft: false
---

Auto-CoderのActionsを3件開くと、同じワークフローが、それぞれ異なる時点の `main` をテストしていた。どのマージで壊れたかを突き止めるには、これは役に立つ。でも最初に知りたいのが「いまの `main` は使えるか」なら、古い結果を出すためにランナーを使い続ける意味は薄い。

## 同じグループに入れるのはmainへのpushだけ

同じPRに新しいコミットが来たときは、すでに古い実行を止める仕組みがあった。一方、pushのグループは実行IDごとに別だったので、`main` に次のpushが来ても前の実行は止まらなかった。[Auto-Coder #3406](https://github.com/outliner-online/auto-coder/issues/3406) では、変更を **Test Source for Runtime** 一つに絞った。[マージ済みの #3407](https://github.com/outliner-online/auto-coder/pull/3407/files) では、`refs/heads/main` へのpushを同じグループに入れ、後から来た実行が進行中のものを止められるようにした。

PRの実行は引き続きワークフローとPR番号で分ける。リリースへのpushや手動実行は、たとえ `main` 上の手動実行でも、新しいグループに入らない。回帰テストでは、本物の設定式にそれぞれのイベントを渡して判定を確認する。手動実行を誤って同じグループに入れる変更はここで見つかるが、GitHubが走っているジョブを本当に止めたかは別に確かめる必要がある。

## 止まったCIは合格ではない

そこでActionsをもう一度見た。[`c34d723`](https://github.com/outliner-online/auto-coder/actions/runs/50931985917) と [`5a3e101`](https://github.com/outliner-online/auto-coder/actions/runs/50934540893) はどちらもキャンセルされ、GitHubの停止理由には同じグループの後続実行が記録されていた。[`e83a0ac` の実行](https://github.com/outliner-online/auto-coder/actions/runs/50935010780) は、そのコミット自身の結果として成功している。

マージが続けば、すべてのマージにCI結果が残るとは限らない。最初に壊れたコミットを切り分けるうえでは、確かに情報が減る。その代わり、いまの `main` が使えるかを判断するなら、その版を実際にテストした結果を見る。途中で止まった実行も、隣のコミットの合格も、その代わりにはならない。
