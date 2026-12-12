---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、Copilot と連携して、ユーザー体験の改善や機能追加を行いました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、ハイ コントラスト モードとライト モードを含むアクセシビリティ機能の実装を依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックして改善を依頼します。

## セキュリティと Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全を確保する制約があります。

- Copilot のリポジトリへの権限は読み取り専用です。書き込み権限はコードを配置するブランチにのみ与えられます。
- cloud agent は GitHub Actions 内の個別で一時的な環境で動作します。
- GitHub Actions workflow の実行には人間の承認が必要です。
- MCP サーバーを含む外部リソースへのアクセスは、既定で制限されています。

##生成されたドキュメントをレビューする

GitHub Copilot cloud agent が生成した最初のプル リクエスト、コードへのドキュメント追加から確認します。

1. リポジトリに戻ります。
2. **Pull Requests** を選択します。
3. **Add missing documentation** などのタイトルのプル リクエストを開きます。
4. **Files changed** タブで変更をレビューします。
5. 新しく追加された TSDoc コメントやドキュメントを含むコードを確認します。
6. 問題がなければ **Conversation** タブに戻り、承認待ちの workflow がある場合は **Approve and run workflows** を選択します。

## Copilot に変更を依頼する

Copilot へのフィードバックは、プル リクエストのコメントやコードのインライン コメントから送れます。たとえば次の変更を依頼できます。

- 各コードファイルの先頭に目的を説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc ドキュメント コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

変更が完了したら新しいコミットと差分を確認し、問題がなければドラフト PR をレビュー準備完了にして `main` にマージします。

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue 用に Copilot が生成したプル リクエストを確認します。**Files changed** タブでコードをレビューし、必要な workflow を承認します。必要に応じて Codespace のブランチを切り替え、手動で機能をテストできます。

```bash
git fetch origin
git checkout <branch-name>
```

## アクセシビリティ機能をレビューする

アクセシビリティ用 custom agent が実装した機能をレビューします。

- ハイ コントラスト モードとライト モードを切り替える UI
- ユーザー設定を保持するローカルストレージ
- ハイ コントラスト モードとライト モードの CSS
- ARIA ラベルやキーボード ナビゲーションなどのアクセシビリティ属性
- モード切り替えを管理する JavaScript / TypeScript

変更が問題なければ workflow を承認します。任意で Codespace のブランチを切り替え、ブラウザーで機能をテストします。

## まとめ

Cloud agent ワークショップを完了しました。この演習では、カスタム instruction の効果を確認し、Copilot cloud agent に Issue を割り当て、アクセシビリティ用 custom agent を作成して使用し、agents ページでセッションを監視し、プル リクエストをレビューして反復改善しました。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall の構成][agent-firewall]

[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
