---
title: "レッスン 3 - エージェント モード：Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードで Issue のフィルタリング機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小さな機能の追加は完了しました。大きな変更には、より堅牢なプロセスが必要です。GitHub Copilot CLI では、Issue を起点に計画し、実装し、検証し、プル リクエストを作成できます。

このレッスンでは、次の内容を行います。

- GitHub Issue を起点に Copilot の会話を開始する。
- Plan モードで要件を定義する。
- Autopilot モードで機能を実装する。
- コードをレビューする。
- 転送されたブラウザーで機能を手動確認する。

## 会話モード

**会話モード**はエージェントの自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd>でモードを切り替えます。

- **Interactive**: エージェントと協力し、変更前に確認を受けます。
- **Plan**: まず計画を作成し、プロジェクト ファイルの編集を行いません。
- **Autopilot**: コード作成、テスト実行、反復を自律的に行います。

## Issue から開始する

1. Codespace に戻り、リポジトリとターミナルを準備します。
2. star-rating PR がマージ済みであることを確認します。
3. `main` を更新し、フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

5. <kbd>Tab</kbd>を 2 回押して **Issues** タブを開きます。
6. <kbd>A</kbd>で全 Issue を表示し、矢印キーで **Allow users to filter games by category and publisher** を選択します。
7. <kbd>C</kbd>で Issue をプロンプトに追加します。

## 機能を計画する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>で Plan モードに切り替えます。
2. 次のプロンプトを送ります。

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot が質問した場合は、フィルタリングの動作に関する判断を回答します。
4. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）で展開します。
5. 記載内容を確認し、必要な修正を依頼します。

## Autopilot を承認する

計画をレビューしたら実装を開始します。

1. **Accept plan and build on autopilot (recommended)** を選択します。
2. モードが **Autopilot** になっていることを確認します。
3. Copilot が計画に沿ってコードを生成し、テストを実行する様子を確認します。

## 実装をレビューする

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>で Interactive モードに切り替えます。
2. `/diff`でフィルタリング実装とテストを確認します。
3. Issue と計画で決めた要件に一致しているか確認します。
4. チェック結果を確認し、失敗があれば修正を依頼します。

## 新機能を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. ポート `4321` をブラウザーで開きます。
3. カテゴリ、出版社、組み合わせフィルターを確認します。
4. リセット動作と空の結果を確認します。
5. サーバーを停止します。

## まとめと次のステップ

異なる会話モードを使って機能の構築とレビューを行いました。次は [カスタム命令を使って生成コードをガイド][next-lesson]します。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
