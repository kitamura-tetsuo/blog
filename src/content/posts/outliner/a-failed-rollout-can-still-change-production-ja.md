---
title: "失敗したデプロイでも、本番は変わる"
description: "Firebaseへの配布が途中で止まった。実行結果、配布記録、本番の状態は、それぞれ違うことを教えてくれた。"
date: 2026-12-23
locale: ja
project: outliner
slug: a-failed-rollout-can-still-change-production
translationKey: a-failed-rollout-can-still-change-production
draft: false
---

[Outliner #6229](https://github.com/outliner-online/outliner/pull/6229) のマージコミットはチェックを通過した。その後、別に走った [Firebaseへのデプロイ](https://github.com/outliner-online/outliner/actions/runs/51229698444) は失敗になった。もう一度実行する提案を出す前に、この赤が何を意味するのか確かめたかった。

## 記録が教えてくれるのは、次に何を調べるか

[配布スクリプト](https://github.com/outliner-online/outliner/blob/0032d351dc27b82dfff94679be0cb34f8919aa36/scripts/deploy-firebase-serial.py) は関数を一つずつ更新する。CLIを呼ぶ前に「送信された可能性あり」と記録し、準備ができたリビジョン、トラフィックの行き先、ソースを検証してから完了にする。Hosting、Firestoreルール、Storageは関数の後だ。

[配布記録](https://github.com/outliner-online/outliner/actions/runs/51229698444/artifacts/17620413885) では9個が検証済みで、10個目だけが「送信された可能性あり」のままだった。そこでCLIがエラー終了した。スクリプトがどこで止まったかは分かる。クラウド側で更新が適用されたかは、それだけでは分からない。

## 再実行の前に、本番の状態を読む

10個目の関数は呼び出さず、設定も変えず、状態だけを読んだ。新しいリビジョンは準備ができていて、トラフィックをすべて受けていた。配布記録の6ファイルは、配布済みの固定されたソースとすべて一致した。次の関数は旧版のまま。本番は変わっていて、それでも配布は完了していなかった。二つは矛盾しない。

この実行はHosting、ルール、Storageまで進んでいない。なぜCLIが失敗を返したかも、終了コードだけでは分からない。再実行も巻き戻しも行わなかった。CIの結果は処理がどう終わったかを示す。配布記録は、どこから先が分からないかを示す。次の一手を決めるには、その処理が実際に変えたものを読みに行く必要があった。
