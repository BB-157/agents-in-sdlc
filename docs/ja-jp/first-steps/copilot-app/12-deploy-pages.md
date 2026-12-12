---
title: "レッスン 12 - GitHub Pagesでサイトをデプロイする"
description: "GitHub Copilot appを使ってPagesワークフローを構成し、プル リクエストをレビューし、公開されたSpace Quizを確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub PagesでSpace Quizをデプロイし、公開した場所を作ります。Copilotはworkflowの準備とデプロイを支援しますが、変更のレビューと公開されたサイトの確認はユーザーの責任です。

このレッスンでは、次の内容を行います。

- CopilotにGitHub Pagesのデプロイ設定を依頼する。
- マージ前にworkflowとプル リクエストをレビューする。
- デプロイを確認し、公開されたサイトを検証する。

## Copilotにデプロイを準備させる

> [!WARNING]
> プル リクエストを作成するとコードをコミットしてプッシュする場合があります。承認設定と対象リポジトリを確認してからプロンプトを送ってください。**Approve all** を使っている場合は、個別の確認プロンプトは表示されない場合があります。

`space-quiz`のCopilot appセッションで次のプロンプトを送ります。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## workflowとプル リクエストをレビューする

1. READMEはリポジトリにない場合のみ追加されていることを確認します。
2. ビルド、デプロイ、トリガー、権限を含むPRの変更をレビューします。
3. workflowが未マージのPRではなくデフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージ承認前に必須チェックが成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプル リクエストをマージし、Pages設定を変更してサイトを公開することをエージェントに許可します。レビューと対象リポジトリおよびPRの確認が完了した後に送ってください。

`<PR_NUMBER>` をレビューしたプル リクエスト番号に置き換えます。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3段階の図: マージされたspace-quizのプル リクエスト、Build website、Upload artifact、Deploy to Pagesステップを含む成功したGitHub ActionsのDeploy website実行、公開されたyourname.github.io/space-quiz/のSpace Quiz](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actionsのデプロイ実行が成功するまで確認します。
2. 報告されたURLを開き、Space Quizが読み込まれることを確認します。

## まとめと次のステップ

Space Quizをライブサイトとして公開し、デプロイを確認しました。[レッスン13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
