---
title: "同じDocker更新なのに、リプレイが合わない"
description: "同じ依存更新を提案したDependabotのスモークテストが失敗した。何を揃えるべきか、何を引き続き失敗させるべきかを確かめた。"
locale: ja
date: 2026-11-30
project: outliner
slug: the-same-update-a-different-replay
translationKey: the-same-update-a-different-replay
draft: false
---

[OutlinerのDependabotスモークテスト修正](https://github.com/outliner-online/outliner/pull/6071)をレビューしながら、[mainで失敗したジョブ](https://github.com/outliner-online/outliner/actions/runs/46218013851/job/141206531342#logs)を見直した。ログには `unexpected body for create_pull_request` とある。意図しない依存更新を捕まえたように見えたが、記録と再実行でNodeの更新先は同じで、Playwrightはどちらも据え置きだった。違ったのはタイトルやコミットメッセージ、Dockerfileの空白だ。

GitHubにPRを作ろうとしたわけではない。これはローカルの試験で使うイベント名だ。まず公式のDependabot CLIを試験用のDockerプロジェクトに対して動かし、どんな提案を出すか記録する。次に別のコマンドで同じ試験を再実行し、出てきたイベントを記録と比べる。実際のCLIを通しているが、比較する項目は、私が知りたかったイメージの変更だけではなかった。

## 比較は厳密なまま、入力を揃える

[Issue #6069](https://github.com/outliner-online/outliner/issues/6069)では、公式CLIによるリプレイと、三つの選択パターンを残すことが要件だった。修正では、ケースごとに記録とリプレイが同じ参照キャッシュを使い、YAMLへの書き戻しでDockerfile本文が折り返されないようにした。失敗ログには試験用リポジトリのコミット履歴を取得できなかった記録もある。ただし、一つのHTTP応答があの日の差分すべてを生んだとまでは分からない。比較の前提になる参照内容を揃える理由として扱った。

リプレイ前には、提案されたDockerfileも調べる。「Node」という名前だけでは足りない。NodeとPlaywrightのイメージ行が両方あり、Nodeのタグだけが変わり、Playwrightのタグは変わらないことを確かめる。そのうえで厳密なCLIリプレイが通って初めて、検証済みと出力する。

## 元の失敗を、回帰テストでも起こす

[再レビュー](https://github.com/outliner-online/outliner/pull/6071#pullrequestreview-6101793488)では、成功ケースが緑になるだけでなく、最初と同じ種類のずれで赤になるかを見た。テスト用のCLIは、参照内容が揃っていないときにメタデータや空白の異なるイベントを作り、記録と実際に比較して、検証済みと出す前に失敗する。本当に対象を間違えた提案、イメージ行の欠落、CLIの二つの処理それぞれの失敗は、別のケースで確かめる。これはスクリプトの回帰試験であって、本物のCLIを動かす代わりではない。

[最終版の通常CI](https://github.com/outliner-online/outliner/actions/runs/46232842860/job/141265794707#logs)では、三つのケースすべてで公式CLIの両コマンドが完走した。Playwrightだけを除外するとNodeのみ、除外を書かないとNodeとPlaywright、広く除外すると提案なし。修正は[mainにマージされた](https://github.com/outliner-online/outliner/commit/398a901c09846eb87c3729d6f6af2a7311e92918)。ここまでで分かったのは、試験用の再現環境で何が起きたかだ。GitHub上のDependabotが実際にPRを出せるかまでは試していない。テストが見るものを揃えることと、間違いを見逃さないことは、別々に確かめるのが大事だった。
