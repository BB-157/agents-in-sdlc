---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

多くの組織で技術的負債が課題になっています。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がないためバックログに残っている機能要求などがあります。GitHub Copilot cloud agent は、コード更新や機能追加を自律的に実行できます。作業を完了すると、ドラフト PR を生成し、人間の開発者がレビューします。

この演習では次の内容を学びます。

- コード生成用の環境をカスタマイズする
- セキュリティを確保する
- Issue のスコープを明確にする重要性を理解する
- Issue を Copilot に割り当てる

## シナリオ

Tailspin Toys には解消したい技術的負債があります。初期のサイト作成に関わった請負業者がドキュメントを不十分な状態のまま残したため、すべてのエクスポート関数に TSDoc コメントを追加することが最初のタスクです。

また、デザインチームはゲームの発見体験を改善しようとしています。各ゲームの詳細ページに、同じカテゴリの関連ゲームを表示する機能を実装します。現在は UX の受け入れテストに使える状態を目指しており、洗練された実装は必要ありません。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)と、Copilot は進捗を追跡するドラフト PR を作成し、環境をセットアップして作業を開始します。セッション中または完了後に内容を確認でき、レビュー対象が準備できるとプル リクエストで通知されます。

## スコープを明確にした instruction の重要性

GitHub Copilot に魔法のような省略はありません。簡単に見える操作でも、詳細を確認すると複雑になる場合があります。[Copilot cloud agent のタスクスコープの決め方][cloud-agent-best-practices]を意識してください。生成 AI とペアプログラミングするように段階的に作業し、学習、試行、適応を繰り返します。

## カスタム命令

リポジトリの `.github/copilot-instructions.md` と `.github/instructions/unit-tests.instructions.md` を確認します。特に TypeScript の規約、TSDoc ドキュメント コメント、テストファイルへの `applyTo` スコープを確認してください。

> [!IMPORTANT]
> タスクにカスタム setup workflow が必要な場合は、`.github/workflows/copilot-setup-steps.yml` を構成します。ラボでは Node.js、npm dependencies、Playwright browsers、データベースのセットアップが事前構成されています。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

## ドキュメント追加 Issue を作成する

1. GitHub.com のリポジトリで新しいブラウザー タブを開きます。
2. **Issues** タブを選択し、**New issue** を選択します。
3. **Title** に `Code lacks documentation` と入力します。
4. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. Issue を作成し、右側の **Assign to Copilot** を選択して割り当てます。
6. 数分待つと、PR に Copilot の todo リストが表示されます。セッションを確認し、問題をどのように解決するかを確認します。

> [!CAUTION]
> ライブセッションの表示には更新やリフレッシュが必要な場合があります。

## 関連ゲーム セクションを追加する

デザインチーム向けに、ゲーム詳細ページへ関連ゲーム セクションを追加する別のタスクも Copilot に割り当てます。

1. 新しい Issue を作成します。
2. **Title** に `Show related games on the game details page` と入力します。
3. 次の要件を **Description** に設定します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Issue を作成し、**Assign to Copilot** を選択します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を使用し、Issue を非同期に割り当てました。技術的負債の解消、新機能の作成、フレームワーク移行支援などに利用できます。[次の演習で custom agent を作成して使用します][next-lesson]。

| [次のレッスン: Custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
