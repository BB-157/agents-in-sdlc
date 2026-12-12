---
title: "演習 1 - カスタム命令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI と作業する際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知ってほしい背景情報がある場合は、そのコンテキストに確実にアクセスできるようにします。[Instruction ファイル][instruction-files]は、このガイダンスを提供し、Copilot が「何」を実行するだけでなく、「どのように」実行するかを理解するための手段です。

この演習では、次の内容を行います。

- リポジトリのカスタム命令とパススコープの instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように届くかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code と CLI の演習とは異なり、ここでは Copilot の動作を変更前後で比較しません。Copilot cloud agent は GitHub Issue 上で非同期に動作するため、その影響をリアルタイムで並べて示すことが難しいためです。後で cloud agent が作成したプル リクエストをレビューするときに、instruction ファイルの影響を確認できます。

## Instruction ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発実務に関するガイドラインと要件があります。

- データ層では常に単体テストが必要です。
- UI はダーク モードを基調とし、モダンな見た目にします。
- コードには TSDoc ドキュメント コメントでドキュメントを追加します。
- 各ファイルの先頭には、そのファイルの目的を説明するコメント ブロックを追加します。

instruction ファイルを使用すると、これらのプラクティスに沿った作業を Copilot が行えるようになります。

### カスタム命令

カスタム命令では、コーディング スタイルや要件を Copilot が理解しやすくなるように、コンテキストと設定を提供できます。リポジトリ全体の instruction または、特定のファイル形式やタスク向けの instruction を作成できます。

instruction ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリ内の**すべて**の Copilot リクエストに送られる単一の instruction ファイルです。プロジェクトの概要、テクノロジー スタック、コード規約など、広く適用されるプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式向けの instruction ファイルです。TypeScript、Astro、UI コンポーネント、単体テストなどのガイドラインを記述できます。

> [!NOTE]
> IDE 内では、instruction ファイルは Copilot Chat によるコード生成に使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction と `applyTo` フロントマターを持つ `*.instructions.md` の両方を使用します。
>
> Copilot は [AGENTS.md や CLAUDE.md を含む他の instruction 標準][custom-instructions-support]にも対応しています。

## このプロジェクトのカスタム命令ファイルを確認する

リポジトリに含まれる instruction ファイルを確認します。コアとなる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` が含まれています。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** ガイダンスも確認してください。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの instruction があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。リポジトリルートからの glob に基づき、適用対象のファイルを指定します。たとえば `**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. このプロジェクトで単体テストを作成するための instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` など他の instruction ファイルやプロジェクト内の既存ファイルへのリンクがあることを確認します。これにより、大規模な instruction を再利用可能な小さなファイルに分割し、Copilot が参照する実例を指定できます。

## リポジトリ標準を追加する

この演習で行う編集は、TSDoc ドキュメント コメントとファイルレベルのコメントヘッダーをコードに残すというプロジェクト全体のルールを追加することです。後の演習で割り当てる Issue を処理する際、cloud agent がこのルールを読み取ります。

1. ターミナルでブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. 既存の standards の直下に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## instruction の更新をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチから instruction ファイルを読み取ります。Copilot に Issue を割り当てる前に、この変更を `main` に反映させる必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHub.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成してマージします。次の演習で Issue を割り当てると、cloud agent はこの instruction を読み取ります。

## まとめと次のステップ

このプロジェクトの instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。[Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
