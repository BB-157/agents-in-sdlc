---
title: "演習 3 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

[Custom agent][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを定義し、特定の作業を効果的に進めるための instruction、ベスト プラクティス、コーディング パターン、ドメイン知識を Copilot に提供できます。チームは専門知識を再利用可能な agent として定義できます。たとえば、[WCAG][wcag] を遵守するアクセシビリティ agent、セキュア コーディングを行うセキュリティ agent、テスト パターンを統一するテスト agent があります。

各 custom agent は、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。ファイルには `name` と `description` を含む YAML フロントマターと、agent の動作、専門知識、instruction を定義する Markdown プロンプトがあります。

### Custom agent と agent skill の比較

Custom agent と [agent skill][agent-skills-concept] には一部共通点があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。区別する簡単な方法は、**custom agent** は作業者であり、**skill** はツールであるという考え方です。

この演習では、アクセシビリティ custom agent がアクセシビリティガイドラインに沿ってサイトをレビューし、必要に応じて更新します。

> [!NOTE]
> Custom agent の作成には唯一の正解はありません。AI と同じように、テストと反復を通じて環境やシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにすることを目指しています。現在のダーク テーマではテキストと背景のコントラストが十分でなく、一部のユーザーが読みにくいというフィードバックを受けました。この問題に対処するため、ユーザーがオン・オフできるハイ コントラスト モードの実装が依頼されています。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent がすでに用意されています。内容を確認し、Copilot をどのようにガイドするかを理解します。

1. Codespace に戻ります。
2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> Custom agent には `name` と `description` を含むフロントマターが必要です。

4. 次のセクションを確認します。
   - アクセシブルな Web サイトを生成するための主要な責務
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある落とし穴と誤り

## Issue を作成して割り当てる

Mission control では、環境内のすべての agent に対する作業を管理できます。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加ガイダンスを提供できます。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択し、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と設定します。
6. **Description** に次の内容を設定します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Issue を作成し、**Assign to Copilot** を選択します。
8. custom agent のリストから **Accessibility agent** を選択します。
9. **Assign** を選択します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門的な AI アシスタントである GitHub Copilot の [custom agent][custom-agents] を確認しました。チームの専門知識と標準を再利用可能な agent として定義し、Copilot をガイドできます。

高コントラスト モードの実装を進める Copilot のセッションを、[Mission control から監視して操作][next-lesson]します。

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
