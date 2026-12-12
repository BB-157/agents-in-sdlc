---
title: "レッスン 5 - quality-checks skillをカスタマイズして使用する"
description: "既存の quality-checks skillを確認し、結果レポートの形式をカスタマイズし、フィルタリングを検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コード作成以外にも、テスト、lint、継続的インテグレーション（CI）の作業があります。こうしたタスクには**agent skill**が適しています。skillは、Copilotが操作を正しく実行する方法を理解するためのガイダンスを提供します。

このレッスンでは、次の内容を行います。

- 既存の `quality-checks` skillを確認する。
- 結果レポートの形式をカスタマイズする。
- skillを再読み込みして実行する。

## シナリオ

Tailspin Toysでは、`quality-checks` skillを使って単体テスト、lint、型チェックを実行します。チームは結果を読みやすくするためレポートを改善します。

## instruction、script、リソース

Agent skillは、再利用可能なタスクinstruction、実行可能script、サポートリソースをまとめます。コアはスキル名のフォルダーと、その中の `SKILL.md` Markdownファイルです。

skillはプロジェクトの `.github/skills` またはユーザーの `~/.copilot/skills` に配置できます。

## skillを確認する

1. Codespaceで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 上部の `name` と `description` を確認します。
3. テストとlintの手順を示すinstructionを確認します。
4. まだ**Results output formatting**セクションがないことを確認します。

## 変更前にskillを実行する

1. Interactiveモードのフィルタリング会話に戻ります。
2. 次のプロンプトを送ります。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. レポートを確認します。

## レポートをカスタマイズする

1. `.github/skills/quality-checks/SKILL.md` を開きます。
2. ファイル末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動保存されます。

## 更新したskillを実行する

1. `/skills reload`を実行します。
2. 変更前と同じプロンプトを送ります。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 新しいレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

このレッスンでは、既存のagent skillをカスタマイズして使用しました。フィルタリング機能とともにフィーチャーPRへ含めます。次は [Playwright MCPサーバー経由でサイトを直接検証][next-lesson]します。

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
