---
title: "レッスン 2 - 星評価を追加する：初めての小さな変更"
description: "Copilot CLI を使ってゲームカードを小さく変更し、転送されたブラウザーで確認して、最初のプル リクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したので、いよいよプロジェクトに最初の変更を加えます。変更は小さくします。ゲームデータには星評価が既にありますが、ホームページのゲームカードには表示されていません。エージェントに既存の評価を表示させ、変更をレビューし、最初のプル リクエストとしてマージします。

このレッスンでは、次の内容を行います。

- 機能ブランチで Copilot の会話を開始する。
- エージェントに小さな変更を依頼する。
- `/diff`で変更をレビューする。
- 転送されたブラウザーでアプリを起動して変更を確認する。
- 最初のプル リクエストを作成してマージする。

## 会話を開始して変更を依頼する

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` を実行して新しいセッションを開始します。
5. 次のプロンプトを送ります。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot がプロジェクトを調査し、ゲーム詳細を表示するファイルを特定してコードを作成します。

## 差分をレビューする

1. `/diff` を入力し、変更されたすべてのファイルを確認します。
2. 評価がある場合は数値が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. 両方の状態をテストがカバーしていることを確認します。
4. チェック結果を確認し、失敗があれば修正を依頼します。
5. <kbd>Esc</kbd>で差分画面を終了します。

## 変更を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. ポート `4321` が利用可能になったら **Open in Browser** を選択します。
3. ゲームカードに評価が表示されることを確認します。
4. Copilot にサーバーの停止を依頼します。

## プル リクエストを作成してマージする

1. 変更をコミットするよう依頼します。
2. `/pr create` を実行します。
3. Copilot CLI が表示する PR URL を開きます。
4. 変更とチェックを確認し、**Merge pull request** を選択します。
5. `/exit`で Copilot CLI を終了し、`main` を更新します。

```bash
git checkout main
git pull
```

## まとめと次のステップ

GitHub Copilot CLI を使って初めての変更をマージしました。次は [フィルタリング Issue を使い、プラン モードと Autopilot モードで大きな機能を構築][next-lesson]します。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
