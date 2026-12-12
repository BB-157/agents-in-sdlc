---
title: "レッスン 7 - QA agent を作成して使用する"
description: "Issue 要件、quality-checks skill、Playwright MCP を統合する QA custom agentを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skillで自動チェックを実行し、Playwright MCPでブラウザー上のフィルタリングを確認しました。次に、明確に定義されたQAプロセスを持つ custom agent にこれらの機能を統合します。

このレッスンでは、次の内容を行います。

- custom agent が instruction、skill、MCPツールと連携する仕組みを確認する。
- 再利用可能な品質保証プロファイルを作成して確認する。
- QA agentを選択し、フィルタリング Issueに対する結果をレビューする。

## QA プロファイルを作成する

フィーチャー PR を作成する前に、再利用可能なQAプロファイルを作成します。

1. Codespaceに戻り、フィルタリングの会話がInteractiveモードであることを確認します。
2. 次のプロンプトでcustom agentを作成します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

1. `/diff`を入力し、`.github/agents/qa.agent.md` を開きます。
2. フロントマターで `name` と必須の `description` を確認します。
3. プロファイルが要件、リポジトリ instruction、`quality-checks` skill、Playwright MCPを使用することを確認します。
4. 根拠付きで結果を報告し、実装コードの変更前に確認し、コミットやPR作成を行わないことを確認します。

## Issueに対してQAを実行する

1. プロファイル作成後、フィルタリングの会話を再開します。
2. `/agent QA`でQA agentを有効にします。
3. 次のプロンプトでレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

4. QAレポートを確認します。

## まとめと次のステップ

再利用可能な専門ロールをワークフローに追加し、フィルタリング Issueに対する結果をレビューしました。次は [フィーチャー PR を作成し、Agent Mergeを使用][next-lesson]します。

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
