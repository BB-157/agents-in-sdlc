---
title: "レッスン 8 - フィーチャー PR を作成してマージする"
description: "フィルタリング、instruction、skill、QAプロファイル、テストをまとめてレビューし、PRを作成してAgent Mergeを使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction更新、skill更新、QAプロファイル、テストは1つのブランチに保存されています。これらをまとめてレビューし、プル リクエストを作成します。star-rating PRは手動でマージしましたが、今回は **Agent Merge** にマージ処理を任せます。

このレッスンでは、次の内容を行います。

- Agent Mergeがマージ ライフサイクルをどのように自動化するかを理解する。
- フィーチャー変更と検証結果を確認する。
- フィルタリング PRを作成する。
- レビュー後にのみAgent Mergeを有効にし、マージを確認する。

## Agent Merge を使用する

1. Codespaceに戻ります。
2. `/agent`でagentダイアログを開きます。
3. **Default**を選択します。
4. `/pr create`で新しいPRを作成します。
5. `/pr agentmerge`でAgent Mergeを有効にします。
6. CopilotがPRのCI処理を監視し、すべて成功したらマージします。

> [!IMPORTANT]
> Agent Mergeは必須承認、ブランチ保護、merge queue、リポジトリ設定、権限をバイパスしません。ブロックされた場合は理由を確認し、リポジトリで許可されている場合は手動でマージします。

## まとめと次のステップ

コード生成、テスト、検証、プル リクエスト処理の一部を自動化しました。次は [Copilot CLI の便利な slash command][next-lesson]を確認します。

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
