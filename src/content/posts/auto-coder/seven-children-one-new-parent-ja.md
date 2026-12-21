---
title: "子は7件のまま、親だけを作り直した"
description: "GitHubの親子リンクは直った。それでもAuto-Coderが覚えていた計画は別物だった。"
date: 2026-12-21
locale: ja
project: auto-coder
slug: seven-children-one-new-parent
translationKey: seven-children-one-new-parent
draft: false
---

[Outliner #6236](https://github.com/outliner-online/outliner/issues/6236) に7件目の子Issueが表示され、これで復旧はほぼ終わりだと思った。GitHubで親と子の両側を開き、すべて正しい親に戻ることを確かめた。本文のチェックリストとGitHubの親子関係は、ようやく一致した。ところがAuto-Coderに残っていた計画のメンバーは、親1件だけだった。

## リンクは正しい。計画は違う

親Issueは二つの段階を束ねるためのもので、それ自体が実装対象ではない。チェックリストには実装を担う7件が並んでいた。以前の受付には、[子Issueの宣言をGitHubの親子リンクに変える処理](https://github.com/outliner-online/auto-coder/blob/c7ed650842b5136f4ed67bea8f2892c7cf070923/src/auto_coder/automation_engine.py#L1738-L1799)があった。新しい[仕様の受付はGitHubに登録済みの子を読む](https://github.com/outliner-online/auto-coder/blob/c7ed650842b5136f4ed67bea8f2892c7cf070923/src/auto_coder/managed_family.py#L546-L556)。今回、最初に読んだ時点では子が0件だったので、単独の計画が残り、親自身の仕様作成まで登録されていた。

仕様PRがなかったので、まだ何も始まっていないように見えた。しかし[既存の復旧手順](https://github.com/outliner-online/auto-coder/issues/3278)が扱えるのは、仕様作成をまだ引き受けていない単独計画だけだ。今回はその境界を越えていた。本文に宣言された依存関係をGitHubに同期すると、グラフは直る。それでも古い作成記録は消えない。

## 作り直したのは親だけ

子7件をそのまま[Outliner #6245](https://github.com/outliner-online/outliner/issues/6245)に移した。子の番号も要件も、どれが先に必要かを示す依存関係も変えていない。旧親には後継へのリンクを残して閉じ、新しい親は親子リンク7件と依存関係7本を照合してから受付に回した。旧親を閉じたのは引き継ぎのためで、実装が終わったわけではない。

今回の復旧と再発防止は別だ。新しい親を通常受付に出した段階では、仕様の承認も実装もまだ確認できていない。[Auto-Coder #3362](https://github.com/outliner-online/auto-coder/issues/3362) は、新しい経路でも受付前に親子リンクを作れるようにするためのIssueだ。そこで守りたいのは単純なことだ。家族全体が揃ったと確かめられないなら、たまたま見えた一部だけで仕様を書き始めない。
