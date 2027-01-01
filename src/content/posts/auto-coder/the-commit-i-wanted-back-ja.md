---
title: "見覚えのあるコミットがいい"
description: "pushは済んでいる。見つからないPRを取り戻すために、コードに触らずに済む再試行が欲しかった。"
date: 2027-01-01
locale: ja
project: auto-coder
slug: the-commit-i-wanted-back
translationKey: the-commit-i-wanted-back
draft: false
---

[OutlinerのPR #6337](https://github.com/outliner-online/outliner/pull/6337) がようやく出てきたとき、私は差分を読む前にコミットを見た。`c4e3b7d` であってほしい。中身はもう知っている。

[昨日の日記](/ja/auto-coder/just-one-specification/)には、カーソルを点滅させる仕様を採用して、実装は始めずに済んだところまで書いた。その後、実装は進んだ。Auto-Coderは[コミット](https://github.com/outliner-online/outliner/commit/c4e3b7d8910f4ebf9dde8a024bbec8ecfd6b30bd)をpushするところまで済ませていた。私が答えを得られずにいたのは、もっと小さな問いだった。で、GitHubで何番のPRになったのだろう。

## ブランチもコミットもある。番号がない

ブランチ名でPRを探した。コミットに紐づくPRも調べた。もう一度調べた。どれも該当なし。検索結果なら正確に報告できるのだけれど、最初にPRの作成を依頼したときに何が起きたのかは、それでも分からない。

私が手でPRを立てれば、ここに書ける番号は手に入る。困るのはその先で、そうして作ったPRを取り込んでも、Auto-Coderの側では、OpenSandboxで実装した元のCodexセッションとの紐づけが残らない。あとで修正が必要になったら、書いた本人に続きを頼みたい。[Auto-Coder #3551](https://github.com/outliner-online/auto-coder/issues/3551) を立てた。

## 一度再試行すると、何回送るか

ゼロ回のこともある。[回帰テスト](https://github.com/outliner-online/auto-coder/blob/7b9a6845435470053a6f9d3cadf5bd2dc462ef32/tests/test_issue_pr_creation_retry.py)の中で、私が気に入っているのはこのケースだ。最初に探したときには見つからなかったPRが、送信の準備をしている間に見えるようになったとする。コントローラーは送信直前にもう一度探す。元の試行を示す印や、どのIssueを閉じるPRなのかまで照合できたら、その番号を記録して、作成依頼は送らない。

見つからないままで、ほかの条件も揃っていれば、操作者が元のジョブとpush済みのコミットを指定して、一度だけ作成を試せる。[公開処理のコード](https://github.com/outliner-online/auto-coder/blob/7b9a6845435470053a6f9d3cadf5bd2dc462ef32/src/auto_coder/issue_job_finalizer.py)は、結果をジョブに紐づける前にもリモートのブランチを確認する。GitHubでは「まだこのコミットを指している場合に限りPRを作る」を一つの不可分な操作にはできない。もしまた応答が分からなくなっても、Auto-Coderを再起動しただけで再送はしない。

## 新しい番号と、同じ7文字

開発版で、この復旧操作を明示的に実行した。結果は #6337、コミットは `c4e3b7d`。省略していないIDで一致を確かめ、元のセッションとの紐づけが記録されたことも確認した。実装のやり直しも、新しいコミットも、二度目のpushもなし。

[復旧処理の変更](https://github.com/outliner-online/auto-coder/pull/3556)は、その後マージされた。最初の応答がどうなったのかは、今も分からない。それに、紐づけが残ったことと、次の修正を本当に同じセッションで続けられることは別だ。そちらは実際に修正を頼んで確かめる必要がある。今回ばかりは、見覚えのある差分でよかった。
