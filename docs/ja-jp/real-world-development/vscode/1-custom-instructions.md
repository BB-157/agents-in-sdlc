---
title: "演習 1 - カスタム命令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI と作業する際は、コンテキストが重要です。[instruction ファイル][instruction-files]を使うと、プロジェクト固有のガイダンスを Copilot に提供できます。

この演習では、次の内容を行います。

- リポジトリのカスタム命令とパススコープの instruction ファイルから Copilot にコンテキストが届く仕組みを確認する。
- 現在の instruction を使ってフィルタリング用の最初のデータ層ヘルパーを生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する。
- 同じプロンプトを再実行し、新しい標準がコードに反映される様子を確認する。
- instruction の更新とフィルタリング関連の変更を `main` にコミットする。

> [!CAUTION]
> Copilot の生成結果は設定した標準と完全には一致しない場合があります。Copilot は確率的に動作するため、重要なのは instruction 更新後の傾向と一貫性の変化です。

## Instruction ファイル

Tailspin Toys には、開発実務に関する次のガイドラインがあります。

- データ層では常に単体テストが必要です。
- UI はダーク モードを基調とし、モダンな見た目にします。
- コードには TSDoc ドキュメント コメントでドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの目的を説明するコメント ブロックを追加します。

### カスタム命令

instruction ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリ内の**すべて**の Copilot リクエストに送られるプロジェクトレベルの情報です。
- `.github/instructions/*.instructions.md`: TypeScript、Astro、単体テストなど、特定のファイル形式やタスク向けの instructionです。

> [!NOTE]
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの instruction と `applyTo` を持つ `*.instructions.md` をコード生成時に使用します。

## プロジェクトの instruction ファイルを確認する

1. `.github/copilot-instructions.md` を開きます。**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。
2. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの instruction を確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が `**/*.test.ts` のようなテストファイルを対象にしていることを確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、ほかの instruction ファイルへの相対パスでの参照を確認します。

## ブランチを作成する

1. ターミナルを開き、次のコマンドでブランチを作成します。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction 更新前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace の Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を開始します。

1. `src/lib/publishers.ts` を開きます。
2. Chat view で **Agent** を選択します。
3. 次のプロンプトを送ります。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Copilot がプロジェクトを調査し、helper とテストを更新します。
5. 提案されたコードに TSDoc コメントとファイルヘッダーがないことを確認します。

## リポジトリ標準を追加する

`.github/copilot-instructions.md` の既存 standards の直下に次の Markdown を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

ファイルを保存します。

## プロンプトを再実行する

1. Copilot Chat で **New Chat** を選択します。
2. `src/lib/publishers.ts` を開き、同じプロンプトを再送します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

3. 提案されたファイルにコメントブロックと TSDoc コメントが追加されることを確認します。

## instruction と helper をコミットする

```bash
git status
git add .github/copilot-instructions.md src/lib/publishers.ts
git commit -m "Add doc comment standards and publishers helper foundation"
git push -u origin custom-instructions
```

## プル リクエストを作成してマージする

Copilot Chat で Agent を選択し、instruction ファイル更新に関連する Issue を検索するよう依頼します。

```text
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

GitHub アクションを許可したら、PR が作成されたことを確認します。続いて、次のプロンプトで PR をマージし、ローカルの `main` を最新化します。

```text
Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
```

## まとめ

この演習では、instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、新しいリポジトリ標準を追加して生成コードがどのように変化するかを確認しました。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
