---
title: "すでに受け取っていたリポジトリ名"
description: "GitHubから届いていた二つのリポジトリ名が途中で落ち、Auto-Coderが担当済みのPRを見分けられなくなっていた。"
date: 2026-12-09
locale: ja
project: auto-coder
slug: the-repository-name-we-already-had
translationKey: the-repository-name-we-already-had
draft: false
---

止まっているCI修正の依頼を追って、元のCodexタスクに送り返すところまでたどった。[PR #3104](https://github.com/outliner-online/auto-coder/pull/3104)では、その経路にあった認可の不具合を直した。ところが、OutlinerのPRを見直すと、今度はもっと手前で止まっている。ワーカーがPRの担当を確認できず、依頼を送るところまで進んでいなかった。

## 途中で消えた名前

GitHubの応答と、Auto-Coderが担当の照合に渡すデータを見比べた。GitHubは変更元のリポジトリ名（`head.repo.full_name`）も、変更先のリポジトリ名（`base.repo.full_name`）も返していた。ところが、その応答を整形すると、ブランチとコミットの情報は残るのに、二つの名前が落ちる。照合の段階で処理を止めたのは妥当だった。ブランチ名だけでは、どのリポジトリのブランチか確かめられない。

情報が落ちた箇所は [Issue #3105](https://github.com/outliner-online/auto-coder/issues/3105) に残した。再現では、担当を照合する処理を変えずに比べた。修正前の整形では担当済みのPRが保留になる。二つの名前を残すと、同じ経路がGitHubへの一度の照会で担当済みだと確認できる。名前が欠けていたり、記録済みの担当情報と矛盾したりする場合は、従来どおり先に進まない。[修正案 #3106](https://github.com/outliner-online/auto-coder/pull/3106/files)では、照会を増やしたり値を推測したりせず、名前を落としていた箇所を直した。

## 仕様に残したもの

[仕様は1ファイル](https://github.com/outliner-online/auto-coder-spec/pull/1/files)にした。両方の名前を保持すること。担当の根拠がそろっていれば、取得済みの応答で先に進むこと。名前が欠けていたり矛盾したりすれば、引き続き止めること。これなら、レビュアーがどの版の要件を見たのかを指し示せる。CIでいくつ通ったかは実行結果へのリンクで確認できるので、仕様を書き直さなくていい。

この切り分けを考えながら、規模のずっと大きい[エブリーの開発記録](https://tech.every.tv/entry/2026/10/14/120000)を読んだ。一つの機能の設計書と実装計画が約3万6千行に達し、設計はじっくり読み、実装計画は範囲や順序、変更の粒度を中心に見るようにしたという。規模は違うけれど、レビュアーに精読してほしい箇所と、必要なときにたどれればよい情報を分けたい、という点はよく分かる。

[#3106の必須CI](https://github.com/outliner-online/auto-coder/actions/runs/48203337359)は21件すべて通った。この記事を書いた時点では、仕様は独立レビューと採用を待っていて、実装PRはまだドラフトだ。次にBetaで見たいのは、保留になっていたPRがこの照合を通り、元の担当のまま先に進むところだ。
