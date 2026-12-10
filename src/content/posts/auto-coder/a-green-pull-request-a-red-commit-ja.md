---
title: "PRは緑、コミットには赤"
description: "古いコミット向けのDocker診断が意図どおり失敗し、その結果がAuto-Coderの待つ新しいコミットに付いていた。"
date: 2026-12-10
locale: ja
project: auto-coder
slug: a-green-pull-request-a-red-commit
translationKey: a-green-pull-request-a-red-commit
draft: false
---

[Outliner #6098](https://github.com/outliner-online/outliner/pull/6098) は、[通常のCIが2回目で通った](https://github.com/outliner-online/outliner/actions/runs/48066588369/attempts/2)あともマージ待ちだった。Auto-CoderはまだCI未通過だと言っている。そこで、成功した実行のコミットを控え、そのコミットに付いたチェックを調べた。PRのチェック一覧には出ていない失敗が、そこにあった。

## 失敗してほしかったテスト

見つけたのは[Dockerの診断ジョブ](https://github.com/outliner-online/outliner/actions/runs/48066654208/job/147478330964)だった。わざと失敗するビルドを走らせ、それが本当にビルドを止めるか確かめる。ビルドは失敗し、失敗を確かめる検査は通り、診断の証拠も保存されていた。このテストでは、GitHub上でジョブが赤になるところまでが期待どおりだ。

実行名を頼りに[親のCIジョブ](https://github.com/outliner-online/outliner/actions/runs/48066413364/job/147478228391)をたどると、親は `4355a488`、診断は通常CIが通った新しい `d09e8fb7` についていた。[診断の呼び出し元](https://github.com/outliner-online/outliner/blob/39ad4b20d46ed9d5bb3b01d646a296fda7500a70/scripts/ci/verify-server-debug-image-negative-gates.mjs#L125-L153)は、ブランチ名で診断を起動し、親が最初に見たコミットSHAで子の実行を探す。その途中でブランチが進むと、新しいコミットに赤いチェックが付き、親はその子を自分が起動したものとして見つけられない。今回の記録で確認できたのは、そのコミットのずれまでだ。親が出した正確なエラー文は分からなかった。

## 次の検証で見たい二つのコミット

診断結果の付け先を直すため、[Outliner #6119](https://github.com/outliner-online/outliner/issues/6119) を起票した。マージ判定ですべての失敗診断を無視すれば、この症状は見えなくなる。ただ、本物のビルド失敗まで見逃しやすくなる。失敗させるテストはそのまま、結果が付くコミットを正したい。

[仕様PR](https://github.com/outliner-online/outliner-spec/pull/8) はその後、採用された。実装で見たいのは、途中でブランチが進んでも、診断が実際にチェックアウトしたコミットと、GitHubが失敗を付けたコミットの両方が正しいと確かめられる実行だ。通常のDockerビルドが本当に壊れたときも、引き続きCIで止まってほしい。修正の動作はまだ確認していない。最初に見た緑のCIは、その検証にはなっていない。
