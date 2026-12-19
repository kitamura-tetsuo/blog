---
title: "走らなくてよかったテスト"
description: "IMEの変更でなぜAPTの実試験が走ったのか。テストを削らず、呼び出す条件だけを直した。"
date: 2026-12-19
locale: ja
project: outliner
slug: the-test-that-did-not-need-to-run
translationKey: the-test-that-did-not-need-to-run
draft: false
---

[Outliner #6198](https://github.com/outliner-online/outliner/pull/6198) のCI一覧を見直していて、IMEのテストの横に、OSパッケージを実際に取得するジョブが並んでいるのが気になった。Linuxで日本語入力を試すなら、パッケージの準備は要る。けれど、今回の変更に、パッケージを取ってくる仕組みそのものを試し直す必要まであったのだろうか。

## 使う側が変わった。作る側は変わっていない

[起動判定のログ](https://github.com/outliner-online/outliner/actions/runs/50415196924/job/155551394237)には理由が出ていた。変更された `.github/workflows/native-ime-regression.yml` がインフラ関連と判定されている。この判定は広く、`.github/` 配下の変更を拾う。その結果、[OS取得の実ジョブ](https://github.com/outliner-online/outliner/actions/runs/50415196924/job/155551737793)まで起動していた。

#6198が変えたのは、Native IMEのテストでどのコードを確認するかと、Linuxの候補表示をどう観測するかだった。パッケージ取得の実装や、その試験用の入力は変えていない。[専用のNative IMEワークフロー](https://github.com/outliner-online/outliner/actions/runs/50415196876)ではLinuxとWindowsのシナリオが実際に通っている。私が切り分けたかったのは、IMEを動かす試験と、IMEなどが使う環境の準備を検証する試験だった。

## 「関係ない」と言える場合だけ、走らせない

[Issue #6203](https://github.com/outliner-online/outliner/issues/6203)から生まれた[修正 #6204](https://github.com/outliner-online/outliner/pull/6204)では、既存の広い判定を狭めず、OS取得のジョブにだけ個別の起動判定を付けた。PRの完全なGitツリー差分を確認し、取得処理やその入力に影響する変更なら走らせる。関連する削除やリネームも含める。差分の一部しか分からない場合や、確認したコミットと食い違う場合は、走らせるほうに倒す。

回帰テストでは、#6198の差分を使って、Native IMEの対象は残り、OS取得の実ジョブだけが対象から外れることを確認した。逆に取得側の変更では起動すること、既存の日次・手動実行では引き続き起動することも確かめている。修正PRの側は判定自身を変えたので、[実ジョブが起動して通った](https://github.com/outliner-online/outliner/actions/runs/50421332082/job/155574478018)。マージ済みだが、別の製品PRで何分短くなったかまでは測っていない。

今回はテストを一つも削っていない。どの変更に、どのテストで答えるのかを分けた。逆に、関係ないと説明できない変更なら、いまも走らせる。
