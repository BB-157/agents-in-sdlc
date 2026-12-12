---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agent →][next-lesson]

Agent mode でフィルタリング機能を構築しました。プル リクエストを作成する前に、ブラウザーで実際に動作することを確認します。**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーで機能をテストさせます。

この演習では、次の内容を行います。

- Model Context Protocol（MCP）と MCP サーバーが Copilot にどのようなツールを追加するかを理解する。
- Playwright MCP サーバーをワークスペースに追加する。
- Copilot を使ってブラウザー上でフィルタリング機能をテストする。
- ブランチを公開し、フィルタリング作業のプル リクエストを作成する。

## MCP とは

MCP は、Copilot がエディター外のツールやサービスにアクセスするための標準的な方法です。

![Agent mode の内部と、MCP サーバーや VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[MCP サーバー](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AI agent が外部ツールやサービスと通信する橋渡しです。

代表的な MCP サーバーには次があります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: リポジトリ、Issue、プル リクエストを管理する API にアクセスできます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ってブラウザーを操作できます。

> [!CAUTION]
> MCP サーバーはプロジェクトの依存関係と同様に扱います。使用前にソースコードと公開元を確認し、セキュリティへの影響を検討してください。信頼できるサーバーのみを使用し、機密リソースへのアクセス権付与には注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` にこのワークスペースで利用可能な MCP サーバーが設定されています。

1. `.vscode/mcp.json` を開きます。
2. `github` サーバーが設定されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

## Playwright MCP サーバーを追加する

1. `.vscode/mcp.json` に `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

`playwright` はローカル サーバーで、`npx @playwright/mcp@latest` により起動します。`--headless` はブラウザーをウィンドウ表示なしで実行します。

## サーバーを起動して信頼する

MCP サーバーは必要になったタイミングで VS Code が起動します。`mcp.json` 上の **Start** を選択して開始し、信頼の確認が表示されたら設定を確認して信頼します。

## フィルタリング機能をテストする

次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot がブラウザーを起動して各ステップを実行し、結果を報告します。

## ブランチを公開してプル リクエストを作成する

1. Source Control パネルで Copilot が変更したファイルを確認します。
2. **+** アイコンで変更をステージします。
3. **Publish** を選択してブランチを公開します。
4. Copilot Chat で新しい会話を開始し、Agent を選択します。
5. 次のプロンプトを送ります。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

6. Copilot が Issue を検索して PR を作成したら、リンクを選択してレビューします。まだマージしないでください。

## まとめと次のステップ

この演習では、MCP の概念、Playwright MCP サーバーの追加、ブラウザーでのフィルタリング機能テスト、ブランチ公開、プル リクエスト作成を行いました。次は [custom agent を作成][next-lesson]します。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
