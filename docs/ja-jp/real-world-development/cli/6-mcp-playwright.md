---
title: "レッスン 6 - Playwright MCPで機能を検証する"
description: "Copilot CLIでPlaywright MCPを確認または構成し、ブラウザーでフィルタリング機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コード作成以外にも、データ、外部サービス、自動化を扱う必要があります。MCP サーバーを使うと、Copilot CLI が組み込み機能だけでなく追加のツールやサービスを利用できます。

このレッスンでは、次の内容を行います。

- MCP の概要と Copilot CLI での利用方法を理解する。
- Playwright MCP サーバーを追加する。
- エージェントにブラウザーを操作させ、フィルタリング機能を確認する。

## MCP とは

[Model Context Protocol（MCP）][mcp-blog-post]は、AI agent が外部ツールやサービスと通信する方法を提供します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、プル リクエストの API にアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化を提供します。

> [!CAUTION]
> MCP サーバーはプロジェクトの依存関係と同様に扱います。使用前にソースコードと公開元を確認し、セキュリティへの影響を検討してください。

## Playwright MCP サーバーを追加する

1. Copilot CLI に `/mcp add` と入力します。
2. 名前に `playwright` を入力します。
3. サーバー形式として **STDIO** を選択します。
4. **Command** に次を入力します。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）で保存します。

## Playwrightでフィルタリングを確認する

次のプロンプトを送ります。

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Copilot がサーバーを起動し、ブラウザーでフィルタリングを操作し、サーバーを停止してレポートを提供します。

## まとめと次のステップ

Copilot CLIからPlaywright MCPサーバーを使い、実ブラウザーで機能を確認しました。次は [QA custom agentを作成][next-lesson]し、skillとブラウザー検証を専門的な役割に統合します。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
