---
title: "演習 2 - Copilot Agent Mode を使った新機能の追加"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

複数ファイルにまたがる更新では、関連ファイルの特定、変更、テスト実行、デバッグ、漏れの修正などが必要になります。Copilot Agent Mode は、IDE 内でより自律的に作業し、プロジェクト構造を調査し、必要な更新を行い、テストを実行し、問題を修正します。

> [!NOTE]
> Agent mode は IDE 内で短いフィードバック サイクルを提供します。cloud agent はチームメンバーとして Issue とプル リクエストを通じて非同期に作業します。

この演習では、次の内容を学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して調整された変更を行う仕組み。
- UI とデータ層にまたがる機能を実装する方法。
- マージ前に生成された変更とテストをレビューする方法。

## シナリオ

ゲーム数が増えるため、カテゴリと出版社でフィルタリングできるようにします。前の演習で出版社ヘルパーを追加済みなので、Agent Mode を使って残りのデータ層、UI、テストを実装します。

## Tailspin Toys Web サイトを実行する

1. 前の演習後に `main` に戻ります。
2. ターミナルでフィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Web サイトを起動します。

   ```bash
   npm run dev
   ```

4. ターミナルに表示された `http://localhost:4321` をブラウザーで開きます。Codespace では、プライベート トンネル経由で自動的にリダイレクトされる場合があります。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 新しい会話を開始し、Chat view で **Agent** を選択し、Claude Sonnet 4.5 を選択します。

次のプロンプトを送ります。

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

Copilot が Issue を確認し、優先順位付けした一覧を提示します。

## instruction ファイルをレビューする

`.github/instructions/ui.instructions.md` を開き、アーキテクチャ、コンポーネント設計、テスタビリティ、アクセシビリティ、Astro、Tailwind CSS、Drizzle の instruction を確認します。

## フィルタリング機能を実装する

フィルタリングには、次の更新が必要です。

- `src/lib/` のフィルタリングロジックを追加または更新する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加または更新する。

1. Copilot Chat で **New Chat** を選択するか、現在の会話を続けます。
2. **Add Context**、**Instructions** の順に選択し、`ui` instruction ファイルを追加します。
3. Agent と Claude Sonnet 4.5 を選択したままにします。
4. 次のプロンプトを送ります。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Copilot がプロジェクトを調査し、データ層、UI、テストを変更し、テストを実行します。
6. テスト実行の確認が表示されたら **Continue** を選択します。
7. テストが失敗した場合は Copilot がコードとテストを反復して修正します。
8. 生成されたコードを確認し、ブラウザーでフィルタリング機能を確認します。
9. 問題がなければ **Keep** を選択して変更を確定します。

> [!CAUTION]
> AI が生成したコードは必ずレビューしてください。

## まとめと次のステップ

この演習では、Copilot Agent Mode を使って UI とデータ層にまたがる新機能を実装しました。生成された変更とテストをレビューし、問題を修正してからマージします。

[次のレッスン: Playwright MCP サーバーで機能をテストする][next-lesson]

## リソース

- [Copilot Ask、Edit、Agent mode の違い][choose-mode]
- [VS Code の Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
