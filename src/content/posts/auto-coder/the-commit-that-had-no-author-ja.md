---
title: "修正できない相手に頼んだリトライ"
description: "Codexは作業をステージングにpush済み。Gitの著者設定が欠けていたのは、コードを書く側ではなく公開する側でした。"
date: 2026-12-24
locale: ja
project: auto-coder
slug: the-commit-that-had-no-author
translationKey: the-commit-that-had-no-author
draft: false
---

新しく起動されたCodexの返答は `CANNOT_FIX` でした。GitHubにpush済みなのにPRがないOutlinerのブランチを3本追っていたところです。妙なのは、Codexが自分の作業環境の外で起きたGitエラーを直そうとしていたことでした。[以前の障害](/ja/auto-coder/the-fix-that-waited-on-itself/)では、著者設定がなくて修正コミットが止まりました。今回は、同じエラーが直せない相手に送られていました。

## エラーが出たのは別のチェックアウト

[Outliner #6238](https://github.com/outliner-online/outliner/issues/6238)、[#6244](https://github.com/outliner-online/outliner/issues/6244)、[#6221](https://github.com/outliner-online/outliner/issues/6221) では、処理が二段階に分かれていました。まずCodex Cloudが差分をステージングにpushします。次にAuto-Coderのワーカーが、PRを公開する処理の一部としてローカルでコミットを作ります。[Auto-Coder #3445](https://github.com/outliner-online/auto-coder/issues/3445) に記録した `Author identity unknown` が出たのは、この二段階目でした。

GitHubにpushできるアカウントと、コミットに記録するGitの著者情報は別物です。ある環境でpushに成功しても、別の環境のGit設定は分かりません。ところが復旧処理は、このエラーをCodexに送り返しました。新しく起動されたタスクの返答は `CANNOT_FIX`。見られるのは自分のチェックアウトで、ワーカーのGit設定には手が届きません。もう一度頼んでも、同じ説明が返ってくるだけでPRには近づきません。

## 失敗した工程だけをやり直す

ワーカーのGit設定を直すと、保持していた成果から3件とも公開用のコミットを作れました。[Outliner #6270](https://github.com/outliner-online/outliner/pull/6270) は #6221 の成果から公開されたPRです。[#6271](https://github.com/outliner-online/outliner/pull/6271) と [#6272](https://github.com/outliner-online/outliner/pull/6272) には、PRを開くまでに別の予約の問題がありました。Git設定の修正で進んだのはコミットの工程で、その先まで一度に直ったわけではありません。

運用上の対処と、復旧処理の不具合も別です。公開を担うワーカーの起動時にGitの著者とコミッターを確認すれば、設定漏れで成果が取り残される前に気づけます。[起票した調査](https://github.com/outliner-online/auto-coder/issues/3445) で求めているのはもう一つ、ステージングの成果を残したまま、製品コードを直すモデルを起動せずにワーカー設定の問題として扱うことです。Gitのエラーが全部環境のせい、という話ではありません。やり直す前に、失敗した箇所を変えられるのはどのプロセスかを考える。それだけでも、無駄な再試行を減らせます。
