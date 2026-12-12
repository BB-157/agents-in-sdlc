---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加に関する 3 件のタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。GitHub.com の [Copilot agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。

このレッスンでは、次の内容を行います。

- agents ページを確認して cloud agent のタスクを監視する。
- 実行中のセッションに追加機能のリクエストを送る。

## セッションを操作する

ハイ コントラスト モードに加えてライト モードも追加するよう、実行中のセッションに指示します。

1. ハイ コントラスト モードを追加するセッションを選択します。
2. セッションがセットアップ完了後に作業を開始するまで数分間確認します。
3. **Steer active session while Copilot is working** ダイアログで次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd> キーを押して送信します。
5. Copilot がプロンプトを認識し、作業フローに組み込む様子を確認します。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視、操作するための中央ハブである Copilot agents ページを確認しました。Mission control では、実行中または完了したタスクを追跡し、作業をレビューし、実行中のタスクのスコープを変更したり追加ガイダンスを提供したりできます。

Copilot がアクセシビリティ機能の実装を完了したら、[Copilot が作成したプル リクエストを反復改善][next-lesson]します。

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
