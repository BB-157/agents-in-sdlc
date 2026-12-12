---
title: "レッスン 9 - GitHub Copilot CLI の slash command"
description: "コンテキスト、モデル、セッション共有、cloud agentへの任意の委任を管理する slash commandを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLIには、高度な機能、内部情報、追加設定を利用する多くのslash commandがあります。ここでは、コンテキスト、モデル、セッション共有、cloud agentへの任意の委任を確認します。

このレッスンでは、次の内容を行います。

- `/context` と `/compact`でコンテキスト管理を確認する。
- `/model`で利用可能なモデルを確認する。
- `/share`でセッションをエクスポートまたは共有する方法を学ぶ。
- 並列作業、worktree、cloud agentへの委任を確認する。

## コンテキストを確認する

1. `/context`を入力します。
2. モデル、トークン使用量、system instructions、ツール、メッセージ、空き領域を確認します。
3. `/compact`で会話を圧縮します。
4. 再度 `/context`を実行して結果を比較します。

> [!NOTE]
> `/compact`はコンテキストウィンドウが埋まる前に手動で圧縮できます。無関係なタスクへ切り替える場合は `/clear` または `/new`を使用します。

## モデルを選択する

1. `/model`を入力します。
2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを維持するか、別のモデルを選択します。

## セッションを共有する

`/share`を使うと、セッションをMarkdownやHTMLとしてエクスポートしたり、共有リンクやGitHub gistを作成できます。公開前にプロンプト、回答、プロジェクト情報が含まれないか確認してください。

## 任意：並列化または委任する

- `/fleet`: 独立したサブタスクをサブエージェントに分割して並列実行します。
- `/worktree`: 独立したタスク用にGit worktreeを作成します。
- `/delegate`: タスクをCopilot cloud agentに送ります。

これらのコマンドは追加のworktreeやリモート作業を作成する場合があるため任意です。

## まとめと次のステップ

slash commandを使ってCopilot CLIの設定、セッション共有、内部状態を確認しました。[学習内容を振り返る][next-lesson]ため次のレッスンに進みます。

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
