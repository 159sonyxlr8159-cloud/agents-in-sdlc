---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザーエクスペリエンスの改善や機能追加を目的とするいくつかのタスクで、GitHub Copilot と一緒に作業してきました。コードにドキュメントを追加し、デザインチームが改善を続けられる関連ゲーム機能を作成し、ハイコントラストモードとライトモードの切り替えを含むアクセシビリティ機能を実装するよう Copilot に依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝えて、作業を改善しましょう。

### シナリオ

これまでに何度も確認したように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業する必要があります。GitHub Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能の提案をレビューしてから、チームによるレビューを有効にしましょう。

## セキュリティと GitHub Copilot クラウドエージェント

Copilot クラウドエージェントは非同期かつ監視なしでタスクを実行するため、安全性を保つためにいくつかのセキュリティ制約が設けられています。

- Copilot はリポジトリへの読み取りアクセス権を持ち、コードの変更に使うブランチに限って書き込みアクセス権を持ちます。
- クラウドエージェントは GitHub Actions 内で実行され、作業用に独立した一時的な環境を作成します。
- GitHub Actions ワークフローを実行するには、人による承認が必要です。
- [外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot クラウドエージェントが作成した最初のプルリクエスト (PR)、つまりコードにドキュメントを追加した変更を確認します。GitHub.com の標準的な PR インターフェイスを使ってレビューします。

> [!NOTE]
> PR を開いたときに、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。MCP サーバーなどの外部リソースへのアクセスは既定で制限されているため、これは**想定どおり**です。必要に応じて、[Copilot クラウドエージェントのファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、PR の一覧を開きます。
3. **Add missing documentation** など、同様のタイトルが付いたプルリクエストを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は Copilot の作業が終わるまで待ちます。完了まで数分かかる場合があります。その間、休憩したり、ここまでに学んだことを振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選択して変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc のドキュメントコメントなど、更新されたコードを確認します。具体的な変更は異なる場合があります。

    変更を確認する際は、TSDoc のドキュメントコメント、TypeScript の規則、コメントヘッダーに注目してください。これらは演習 2 の最初に確認したカスタム指示ファイルに基づいています。

6. 更新内容をレビューして問題がなければ、**Conversation** タブに戻って下へスクロールします。
7. 一部のワークフローが承認待ちであることを示すメッセージを確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェックセクションに、ワークフローがキューに追加されたことが表示されます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot と PR で作業する際は、一方向に依頼するだけではありません。チームメンバーと同じように、PR のコメントやコードへのインラインコメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するための新しいセッションを開始します。結果は非決定的なため、依頼文をひとつに定めることはできません。たとえば、次のような更新を依頼できます。

- 各コードファイルの先頭に、ファイルの役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc のドキュメントコメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. **@copilot** にメンションして、生成されたドキュメントの変更をコメントで依頼します。上記の例や、コードベースに追加してほしいドキュメントについて別の提案を使ってください。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot が更新用に新しいセッションを開始することに注目してください。
3. **Back to pull request** を選択すると、PR に戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して、変更をレビューします。

満足するまで反復改善を続けてください。準備ができたら、PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージできます。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して、Copilot が作成した PR に戻ります。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 更新内容をレビューして問題がなければ、**Conversation** タブに戻って下へスクロールします。
6. 一部のワークフローが承認待ちであることを示すメッセージを確認します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェックセクションに、ワークフローがキューに追加されたことが表示されます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同じように、Copilot クラウドエージェントに更新を依頼し、反復改善できます。たとえば、関連ゲームの表示数を調整したり、コメントヘッダーと TSDoc のドキュメントコメントが追加されるよう依頼したりできます。後者は、カスタム指示を更新する**前**に割り当てたタスクだったことを思い出してください。前の PR と同様に、**Conversation** タブで新しいコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティのカスタムエージェントを使って実装したアクセシビリティ機能をレビューします。この PR には、演習 3 で割り当てたハイコントラストモードと、演習 4 のミッションコントロールで追加を依頼したライトモードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選びます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は作業が終わるまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 実装をレビューし、特に次の点を確認します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定の保存に使うローカルストレージ
   - ハイコントラストモードとライトモードの CSS またはスタイル変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モードの切り替えを管理する JavaScript/TypeScript コード

6. 更新内容をレビューして問題がなければ、**Conversation** タブに戻って下へスクロールします。
7. 一部のワークフローが承認待ちであることを示すメッセージを確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェックセクションに、ワークフローがキューに追加されたことが表示されます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動してブラウザーでハイコントラストモードとライトモードの切り替えを試し、ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティのカスタムエージェントが、アクセシビリティのベストプラクティスに沿った実装を Copilot に促したことがわかります。アクセシビリティ上の懸念や改善点を見つけた場合は、前の PR と同様にコメントで **@copilot** にメンションして変更を依頼できます。

## 任意の演習 — さらに作業を委任する

実際のバックログ項目をエージェントに任せ、ほかの作業に取り組む方法は、クラウドエージェントの効果的な使い方です。この方法に慣れるため、リポジトリに issue を追加して Copilot に割り当ててみましょう。たとえば、次のようなタスクがあります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

クラウドエージェントのハーネスを完了しました。各レッスンを通じて、次のことを行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認し**、クラウドエージェントの出力に与える影響を把握しました。
- **issue を Copilot クラウドエージェントに割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **アクセシビリティ用のカスタムエージェントを作成して使い**、ハイコントラストモードとライトモードの切り替えを追加しました。
- **Copilot agents ページをミッションコントロールとして使い**、作業中にアクセシビリティセッションを監視して誘導しました。
- **クラウドエージェントのプルリクエストをレビューして改善し**、`@copilot` に変更を依頼して、ワークフローを承認しました。

## レビューと次のステップ

クラウドエージェントのハーネスを完了しました。さらに学びたい場合は、ここで取り組んだ内容を補う次のハーネスを確認してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP 連携を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan モードと Autopilot モード、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、クラウドエージェントに戻る任意の `/delegate` ブリッジを使い、ターミナルからレビュー済みの 2 つの変更をリリースします。

自分のリポジトリで、次のアイデアを試してみましょう。

- リファクタリングやテストカバレッジに関する issue をクラウドエージェントに割り当てる。
- 別の分野向けにカスタムエージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]
- [Copilot クラウドエージェントのファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
