---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、準備を整える必要があります。[template][template-repository]から Tailspin Toys リポジトリのコピーを作成し、作業用の [codespace][codespaces] を起動し、エディターで GitHub Copilot Chat を利用できる状態にします。

## ラボ リポジトリをセットアップする

作成するコード用のリポジトリのコピーを作るには、[template リポジトリ][tailspin-template]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれます。演習を進める間、このリポジトリを使用します。

1. 新しいブラウザー ウィンドウで [Tailspin Toys template][tailspin-template]に移動します。
2. ラボ リポジトリ ページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. 作成したリポジトリに GitHub Copilot にアクセスできる組織を選択します。

    ![リポジトリ テンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモしておきます。ラボの後半で使用します。

> [!NOTE]
> **バックログの準備は完了しています**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。ワークショップではこの Issue を利用します。自分で Issue を作成する必要はありません。

## Codespace を作成する

続いて、Codespace を使ってラボの演習を完了します。

[GitHub Codespaces][codespaces] は、ブラウザー上でコードの作成、実行、デバッグを直接行えるクラウドベースの開発環境です。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する画面](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成する画面](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、すべてのサービスを手動でインストールする場合と比べると大幅に短縮されます。

> [!CAUTION]
> 後の演習でこの Codespace に戻ります。今はブラウザーのタブで開いたままにしておいてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらでもスムーズに進めるために必要な前提条件が環境に揃います。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、メッセージが表示されたら **Reopen in Container** を選択します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使用する

GitHub Copilot Chat の agent mode を利用するには、IDE に GitHub Copilot Chat 拡張機能がインストールされている必要があります。GitHub Codespace を使用している場合は、通常はすでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]からインストールできます。または VS Code の Extensions ビューで **GitHub Copilot Chat** を検索し、**Install** を選択します。

拡張機能をインストールしたら、GitHub アカウントで認証が必要になる場合があります。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、Codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウで "Hello world" のようなメッセージを入力し、Enter キーを押します。これにより Copilot Chat が起動します。
4. 認証されていない場合は、GitHub アカウントへのサインインを求められます。手順に従って認証します。

    ![Copilot Chat 認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボ リポジトリのコピーを作成できました。また、コードの作成を始める際に使用する Codespace の作成も開始しました。

## 次のステップ

Copilot を実際に使い始めます。[演習 1 - カスタム命令][next-lesson]に進み、Copilot にプロジェクトの規約を教えてください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
