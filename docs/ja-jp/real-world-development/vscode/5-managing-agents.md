---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agent][previous-lesson] |
|:--|

Copilot を agent mode で使用すると、コードベースを調査し、変更を提案し、ファイルを編集し、コマンドを実行します。VS Code の Copilot Chat では、ツールの呼び出しとファイル編集をリアルタイムに確認できます。

この演習では、次の内容を行います。

- アクセシビリティ agent の作業をリアルタイムに監視する。
- 提案されたファイル編集をレビューして確定する。
- 実行中のセッションにライト モードを追加するよう指示する。

## Copilot の進捗を監視する

1. 演習 4 の Copilot Chat に戻ります。
2. agent がファイルを読み取り、編集し、コマンドを実行する様子を確認します。
3. ファイル編集が提案されたら、差分を確認します。
   - **Keep** で変更を確定します。
   - **Undo** で変更を取り消し、別の案を検討させます。
4. **Files changed** を開き、セッション中に変更されたファイルを確認します。

> [!NOTE]
> ターミナル コマンドなどのツール呼び出しには **Allow** プロンプトが表示される場合があります。実行してよいコマンドのみを承認してください。

## ライト モードを追加するよう agent を操作する

ハイ コントラスト モードに加えてライト モードを追加します。同じ会話を続けるため、agent は先ほどのコンテキストを保持します。

次のフォローアップ プロンプトを送ります。

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

新しい変更を確認し、必要に応じて **Keep** または **Undo** を選択します。

## 変更セットをレビューする

1. VS Code の **Source Control** を開きます。
2. 変更されたすべてのファイルを確認します。
3. Astro コンポーネント、スタイル、テストの差分を確認します。
4. ARIA 属性、キーボード ナビゲーション、セマンティック HTML、ローカルストレージによる設定保持を確認します。
5. 問題がなければ変更をステージしてコミットします。

## まとめと次のステップ

このレッスンでは、agent の作業をリアルタイムに監視し、ファイル編集を承認または拒否し、フォローアップ プロンプトでセッションのスコープを拡張しました。

[次のレッスン][next-lesson]では、アクセシビリティの変更をプル リクエストとして公開し、レビューします。

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
