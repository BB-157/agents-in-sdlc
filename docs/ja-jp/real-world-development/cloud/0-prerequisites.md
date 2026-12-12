---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、準備を整える必要があります。[template][template-repository]から Tailspin Toys リポジトリのコピーを作成し、instruction ファイルを編集して cloud agent が生成する作業をレビューできる [codespace][codespaces] を起動します。

## ラボ リポジトリをセットアップする

作成するコード用のリポジトリのコピーを作るには、[template リポジトリ][tailspin-template]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれます。演習を進める間、このリポジトリを使用します。

1. 新しいブラウザー ウィンドウで [Tailspin Toys template][tailspin-template]に移動します。
2. ラボ リポジトリ ページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを受講している場合は、メンターから提供された手順に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる組織に新しいリポジトリを作成できます。

    ![リポジトリ テンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモしておきます。ラボの後半で使用します。

## Codespace を作成する

続いて、Codespace を使ってラボの演習を完了します。

[GitHub Codespaces][codespaces] は、ブラウザー上でコードの作成、実行、デバッグを直接行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする、十分な機能を備えた IDE を提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する画面](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成する画面](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、すべてのサービスを手動でインストールする場合と比べると大幅に短縮されます。この間、次に取り組む GitHub Copilot の他の機能を確認できます。

> [!CAUTION]
> 後の演習でこの Codespace に戻ります。今はブラウザーのタブで開いたままにしておいてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらでもスムーズに進めるために必要な前提条件が環境に揃います。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、メッセージが表示されたら **Reopen in Container** を選択します。VS Code は Codespace と同じ dev container を構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボ リポジトリのコピーを作成できました。また、Copilot cloud agent と連携して作業する際に使用する Codespace の作成も開始しました。

## 次のステップ

cloud agent が従うカスタム命令を追加します。[演習 1 - カスタム命令][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
