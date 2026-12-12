---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 件のプル リクエスト、再利用可能なカスタマイズ、関連リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って Tailspin Toys の一連のワークフローを進めました。

- Codespaceを準備し、Copilot CLIをインストールしてプロジェクトとフィルタリング Issueを確認しました。
- 星評価を追加し、転送されたブラウザーで確認して、最初のプル リクエストを手動マージしました。
- IssueからPlanモードで計画し、Autopilotモードで構築し、Interactiveモードでレビューしました。
- カスタム命令でエージェントをガイドし、`quality-checks` skillをカスタマイズして単体テスト、lint、型チェックを実行しました。
- Playwright MCPサーバーを追加し、実ブラウザーでフィルタリングを確認しました。
- QA custom agentを作成し、要件、カバレッジ、skill結果、ブラウザー検証を評価しました。
- 完全なフィルタリング変更をレビューし、フィルタリング PRでAgent Mergeを承認しました。
- コンテキスト、モデル、共有、任意のcloud委任に関するslash commandを確認しました。

## ベスト プラクティス

Copilotに与えるコンテキストとツールが作業に影響します。instructionは標準を設定し、skillは反復可能なタスクを定義し、custom agentは専門的な役割を定義し、MCPサーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果をレビューしてください。

- Plan: 実装前にアプローチを検討する。
- Interactive: 重要な変更をレビューしながら進める。
- Autopilot: スコープが明確なタスクを自律的に進める。

## 次のステップ

CLIからTailspin Toysを拡張する場合は、任意の [Foundry Backer Conciergeシリーズ][foundry]に進めます。他の環境を比較するには、[VS Codeワークショップ][vscode]、[GitHub Copilot appワークショップ][app]、[Copilot cloud agentワークショップ][cloud]を確認してください。

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
