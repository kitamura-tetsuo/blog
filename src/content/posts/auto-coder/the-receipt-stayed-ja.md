---
title: "作業が止まっても、受領記録は残る"
description: "Codexが受け取った依頼の実行が止まった。受領と実行の記録をたどり、元の依頼を再送せずに一度だけ復旧できるようにした。"
date: 2026-12-02
locale: ja
project: auto-coder
slug: the-receipt-stayed
translationKey: the-receipt-stayed
draft: false
---

受領記録は本物だった。[OutlinerのPR #6079](https://github.com/outliner-online/outliner/pull/6079)が止まっていると分かり、私が最初に確かめたのはそこだった。Auto-Coderは、CIの失敗を調べるよう既存のCodexタスクに頼み、相手は受け取っていた。しかし、対応する実行は `unknown_error` で終わっていた。次に見に行っても、同じCIの情報からたどり着くのは、同じ有効な受領記録だ。二重に送らない判断は正しい。困ったのは、そのあと進む道がなかったことだ。

昨日の[CIが赤い間にレビューを届けた話](/ja/auto-coder/the-review-that-ci-was-waiting-for/)では、その先に新しいコミットが出た。今回は、依頼を受け取ってから仕事をするまでの間を追うことになった。受領記録に誤りがあるわけではない。次に何をしてよいか決めるには、別の証拠が要った。

## 復旧を別の操作として扱う

[Auto-Coder #2978](https://github.com/outliner-online/auto-coder/pull/2978)では、元の受領記録を残し、同じタスクに一度だけ、別の復旧指示を出せるようにした。単にエラーが表示されただけでは送らない。タスク自身の履歴から、受領された入力と失敗した実行が結びつくことを確認し、現行のPRとCIの状態でもその作業を続けてよい場合に限る。復旧には固有のキーを持たせた。再起動や次の実行失敗をきっかけに、再試行が連鎖することはない。

失敗の根拠は、復旧指示を出す前に取っておく必要があった。会話が先へ進むと、失敗した分岐が最新の表示から見えなくなることがあるからだ。新しい受領記録には、直前のどの実行について何を観測したかを残す。元の記録は上書きせず、古い失敗を新しい実行の証明にもしない。PRの回帰テストでは、この履歴の変化に加え、履歴が不完全な場合や、別のタスクの証拠しかない場合も確かめた。

## 復旧は動いた。PRのCIはまだ赤かった

対象PRで、候補版から復旧指示を一度送り、別のアシスタント実行が始まった。[#2978の実機検証記録](https://github.com/outliner-online/auto-coder/pull/2978#live-verification)では、コマンドが実行され、対象を絞ったテスト10件が成功した。コード変更はなかった。調べたログでは、該当するテストが始まる前に依存ファイルのダウンロードが失敗していた。一方、アシスタントが処理を終えたあとも、提供側の外側のステータスには再び `unknown_error` が出た。片方で片方を上書きせず、両方を記録しておく理由がよく分かる結果だった。

復旧コードはマージされ、[mainの必須ソーステスト](https://github.com/outliner-online/auto-coder/actions/runs/46783787525)を通過した版がBetaで稼働していることを確認した。元のPRでは、別途再試行した [utils](https://github.com/outliner-online/outliner/actions/runs/46670796947/job/143125137681) と [Hosting](https://github.com/outliner-online/outliner/actions/runs/46670796078/job/143124983646) は成功した。それでも [new-4の集約](https://github.com/outliner-online/outliner/actions/runs/46670796947/job/143126533854)は、前の試行のジョブ一覧を読む際にHTTP 502が続いて失敗し、PRのCIは赤いままだ。今回確かめられたのは、もっと狭いが実用的な一歩だった。届いたと分かっている依頼を、なかったことにせず、実際の復旧作業につなげられた。
