---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCPツール、プル リクエスト自動化を学びながら、Tailspin Toysの変更を計画、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで GitHub Copilot をエージェント型コーディング アシスタントとして利用できます。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールに接続します。グラフィカル エディターに切り替えずに作業を続けられます。

ワークショップでは、次の一連のTailspin Toysワークフローを進めます。

1. GitHub Codespacesでプロジェクトを準備し、Copilot CLIをインストールして操作方法を確認します。
2. 星評価の変更を行い、ブラウザーでレビューし、最初のプル リクエストを手動でマージします。
3. フィルタリング Issueを起点に、Planモードでアプローチを定義し、Autopilotモードで構築し、Interactiveモードでレビューします。
4. リポジトリ instructionを更新し、フィルタリング作業に適用します。
5. `quality-checks` skillをカスタマイズし、プロジェクトチェックを実行します。
6. Playwright Model Context Protocol（MCP）サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. 要件、カバレッジ、検証結果をレビューするQA custom agentを作成します。
8. フィルタリング変更全体をレビューし、フィルタリング PRでAgent Mergeを使用します。
9. コンテキスト、モデル、共有、任意のcloud委任に使うslash commandを確認します。

ワークショップでは、星評価とフィルタリングの2件のPRを作成します。フィルタリングでは、instruction更新、skill更新、QAプロファイル、テストをまとめて扱います。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリとCodespaceを作成する |
| [1. Copilot CLIをインストールする][ex1] | インストール | Copilot CLIをインストールし、認証して操作方法を確認する |
| [2. 星評価を追加する：初めての変更][ex2] | 最初の変更 | 既存の評価と未評価のフォールバックを表示し、最初のPRをマージする |
| [3. エージェントモード：PlanとAutopilot][ex3] | エージェントモード | Issueから機能を計画し、Autopilotで構築し、Interactiveでレビューする |
| [4. カスタム命令でCopilotをガイドする][ex4] | コンテキスト | instructionを確認して更新し、フィルタリングに適用する |
| [5. quality-checks skillをカスタマイズして使用する][ex5] | 再現可能なチェック | 既存skillを確認し、レポート形式を変更して実行する |
| [6. Playwright MCPで機能を検証する][ex6] | ブラウザー観察 | CLIでMCPを構成し、フィルタリング動作を確認する |
| [7. QA agentを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成し、最終的な検証結果を収集する |
| [8. フィーチャーPRを作成してマージする][ex8] | レビューとマージ | 完全な変更をレビューし、PRを作成してAgent Mergeを使用する |
| [9. Copilot CLIのslash command][ex9] | CLI機能 | コンテキスト、モデル、共有、任意のcloud委任を確認する |
| [10. まとめと次のステップ][ex10] | 概要 | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認する |
| [オプション: Foundryを組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログを基盤にエージェントをデプロイしてWebサイトに接続する |

## 前提条件

ワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise**のいずれかが有効なGitHubアカウント
- [ ] リポジトリとCodespaceを作成できる権限
- [ ] ターミナルまたはコマンドライン操作の基本的な知識

> [!TIP]
> 有料プランがありませんか。認証済みの学生は[GitHub Education][student-plan]を通じてGitHub Copilotを無料で利用できます。**Copilot Student**プランには、このワークショップで使用するagent、MCP、コードレビュー、Copilot CLIの機能が含まれます。

> [!NOTE]
> Copilot BusinessまたはCopilot Enterpriseを使用する場合は、管理者がCopilot CLIを有効にしていることを確認してください。

## はじめる

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
