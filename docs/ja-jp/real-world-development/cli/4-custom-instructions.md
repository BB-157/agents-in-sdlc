---
title: "レッスン 4 - カスタム命令で Copilot をガイドする"
description: "リポジトリ instruction を確認し、ドキュメント標準を追加してフィルタリングコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI と作業する際は、コンテキストが重要です。[Instruction ファイル][instruction-files]には、Copilot が生成するコードの種類だけでなく、構造や規約を記述できます。フィルタリングを構築した今、使用された instruction を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の内容を行います。

- リポジトリ instruction とパススコープの instruction ファイルがエージェントに届く仕組みを確認する。
- coding standards を遵守するため instruction ファイルを更新する。
- instruction ファイルがコードに与える影響を確認する。

## Instruction ファイル

- `.github/copilot-instructions.md`: リポジトリ内のすべてのリクエストに送られるプロジェクトレベルの情報です。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル形式、タスク向けのガイドラインです。

> [!NOTE]
> instruction の形式とサポート状況は環境によって異なる場合があります。[カスタム instruction のサポート][custom-instructions-support]を確認してください。

## instruction ファイルを確認する

1. `.github/copilot-instructions.md` を開き、プロジェクト概要とコーディング ガイダンスを確認します。
2. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの instruction を確認します。
3. `.github/instructions/unit-tests.instructions.md` の `applyTo` が適用対象を決める glob を設定していることを確認します。
4. `.github/instructions/drizzle.instructions.md` にある他の instruction ファイルや既存ファイルへのリンクを確認します。

## instruction をチームのガイドラインに更新する

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。
2. 次の Markdown を最後の bullet として追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

## 更新したガイダンスを使用する

Copilot CLI は会話開始時にリポジトリ instruction を読み込みます。

1. フィルタリングの会話が開いている場合は `/exit`で終了します。
2. `game-filters-cli` ブランチのリポジトリルートから会話を再開します。

   ```bash
   copilot --resume
   ```

3. 更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff`で変更された TypeScript ファイルを確認し、新しい TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい標準をフィルタリング機能に適用しました。次は [再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
