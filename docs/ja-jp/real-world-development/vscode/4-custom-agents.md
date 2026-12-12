---
title: "演習 4 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

[Custom agent][custom-agents-concept]を使うと、特定のタスクや領域に合わせた専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` に Markdown ファイルを定義し、Copilot に instruction、ベスト プラクティス、コーディング パターン、ドメイン知識を提供できます。

各 custom agent は、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。ファイルには `name` と `description` を含む YAML フロントマターと、agent の動作を定義する Markdown プロンプトがあります。

Custom agent と [agent skill][agent-skills-concept] は重複する部分がありますが、**custom agent** が作業者、**skill** がツールという区別で考えられます。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## シナリオ

Tailspin Toys は、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにします。テキストと背景のコントラスト不足により、現在のダーク テーマを読みにくいとするフィードバックを受け、オン・オフできるハイ コントラスト モードを実装します。

この演習では、次の内容を行います。

- アクセシビリティ custom agent を確認する。
- Copilot Chat でアクセシビリティ agent を使い、ハイ コントラスト モードを実装する。

## アクセシビリティ custom agent を確認する

1. `main` を更新し、アクセシビリティ作業用の新しいブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> Custom agent にフロントマターの `name` と `description` は必須です。

4. アクセシブルな Web サイトを実装する責務、アクセシビリティのベスト プラクティス、HTML/CSS/JavaScript の例、よくある問題を確認します。

## Copilot Chat で custom agent を使用する

VS Code の Copilot Chat 下部にある agent ドロップダウンから、定義済みの custom agent を選択できます。

1. Agent が選択されていない場合は **Agent** を選択します。
2. agent ドロップダウンから **Accessibility agent** を選択します。
3. 次のプロンプトを送ります。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot Chat がコードベースを調査し、変更案を作成してファイルを編集します。
5. **Files changed** を確認して変更対象を確認します。

> [!NOTE]
> この処理には数分かかる場合があります。Astro コンポーネント、CSS、テストなどが更新されることがあります。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門的な AI アシスタントである custom agent を確認し、アクセシビリティ作業で使用しました。

次は、[agent の作業を監視して操作][next-lesson]し、実行中のセッションにライト モードを追加します。

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
