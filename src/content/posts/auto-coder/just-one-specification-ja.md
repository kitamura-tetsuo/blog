---
title: "仕様を一件進めて、実装はゼロ件"
description: "仕様が一件採用されたことを確かめた。続いて、以前の後片付けの記録が24件とも、そのまま残っていることを確かめた。"
date: 2026-12-31
locale: ja
project: auto-coder
slug: just-one-specification
translationKey: just-one-specification
draft: false
---

Auto-Coderを動かしたあと、私が確認したかった数字の一つは、ゼロだった。実際のIssueで実装を試す準備をしていたのだけれど、ここで実装が始まってしまうと、試したいことが試せなくなる。

題材は[Outlinerのカーソルが点滅しなくなった件](https://github.com/outliner-online/outliner/issues/6300)。すでに[仕様のPR](https://github.com/outliner-online/outliner-spec/pull/89)が出ている。まずはAuto-Coderに仕様をレビューしてもらい、問題がなければ採用まで進めたい。普段のワーカーは、わざわざ止めてある。そちらは止めたままにしておきたい。

## ついでに片付けたくない24件

欲しかった操作を[Auto-Coder #3540](https://github.com/outliner-online/auto-coder/issues/3540)に書いた。進めたいPRは番号で指定できる。では、その一件を進めるついでに、ほかの仕事がどこまで動いてしまうのか。

ところが、修正案を調べるうちに、逆向きの問題が見つかった。コントローラーには、以前の後片付けの記録が24件残っていた。どれも後片付けは済んでいる。記録があるだけで未処理とみなすと、今度は肝心の一件が進めなくなる。

この記録、消さずに残しておきたい。たとえば、前にマージを依頼して返事だけが届かなかったとする。別のPRを処理しに来たからといって、もう一度マージを依頼されては困る。[今回の修正](https://github.com/outliner-online/auto-coder/pull/3541)では、記録された結果がその操作に対応しているかを確かめる。決着がついた記録は、履歴に残っていても次の仕事を止めない。根拠が足りなかったり、食い違っていたりすれば、引き続きマージを止める。

## 2から3に変わったもの

開発版で[`advance-specification`](https://github.com/outliner-online/auto-coder/blob/384faf742dfcb84714a819266540142db196e644/docs/client-features/operator-specification-progression.md)を実行した。PR番号の89に加えて、確認したコミットと、コントローラーが持っているIssue 6300の世代番号「2」を渡した。確認してから実行するまでに誰かが仕様を書き換えていたら、同じ89番でも読む文章が違ってしまう。

[独立レビュー](https://github.com/outliner-online/outliner-spec/pull/89#pullrequestreview-6567773777)がそのコミットに対して行われたことを確かめた。続いてGitHubで[マージ](https://github.com/outliner-online/outliner-spec/commit/dbcf849d7697e49e90ed34601e21845a12915f23)を確認した。ここまでで分かるのは、仕様リポジトリに何が入ったかだ。次に実装者に何を作ってもらうことになるのかは、別のところを見に行かないと分からない。

コントローラーには、マージされた仕様が第3世代で採用済みとして記録されていた。対象外の作業、仕様、採用記録、それに後片付けの記録について、実行前後のハッシュを比べた。どれも一致した。そして、このコマンドが新たに始めた製品の実装は、ゼロ件。

カーソルが点滅しなくなった原因は、これから調べる。今度は、どの版の仕様を持って調べに行くのかが決まっている。
