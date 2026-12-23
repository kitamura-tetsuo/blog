---
title: "推測で付いた印"
description: "クラウドが作ったPRにローカルの印が付いていた。発行処理が何を根拠にできるかを確かめた。"
date: 2026-12-23
locale: ja
project: auto-coder
slug: the-marker-that-guessed
translationKey: the-marker-that-guessed
draft: false
---

クラウドのエージェントが作ったPRが、なぜローカル扱いになるのかを追っていた。[Outliner #6248](https://github.com/outliner-online/outliner/pull/6248) には、Auto-Coderのローカル印が付いていた。誰が作業したかの証拠に見えるが、その印を付けたのは私たちの発行処理だった。

## 発行時点で、実行元は分かっていたか

作業を引き継いでPRを発行する経路は、[バックエンドを区別せずにその印を付けていた](https://github.com/outliner-online/auto-coder/issues/3427)。[先行の修正](https://github.com/outliner-online/auto-coder/pull/3369) はCI失敗やレビュー対応の送り先を直していたが、印を付ける経路は別だった。伝言の届け先が正しくなっても、PRに書かれた実行元まで正しくなるわけではない。

[修正案 #3428](https://github.com/outliner-online/auto-coder/pull/3428) では、その実行をローカルに送ったという永続記録がある場合にだけ印を付ける。クラウドの記録、記録なし、別の実行の記録なら、ローカル印は付けない。分からない実行元を別の推測で埋めることもしない。

## 分からないままにしておく

独立した開発検証では、一時的なGitリポジトリとGitHubの模擬応答を使い、実際の発行経路を通した。ローカルの印が正しく付く対照に加え、クラウド、記録なし、実行の不一致を確認した。修正案の同じコミットでGitHubの6ワークフローも通ったが、実際のクラウド実行を確認したわけではない。PRはまだオープンで、既存のPRも書き換えていない。

実行元のように後の処理に意味を持つ印なら、分からないまま空欄にする方が、根拠もなく断言するより役に立つ。
