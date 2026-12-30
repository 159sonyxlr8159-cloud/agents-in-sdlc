---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot のクラウドエージェントは、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒な作業を任せて開発を加速し、開発者はより大きな課題に集中できます。

Copilot クラウドエージェントを使って、次のことを確認します。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- issue の範囲を明確に定めることの重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には、対応したい技術的負債があります。最初のサイトを作成した委託業者は、ドキュメントを十分に整備しませんでした。実際にはドキュメントがまったくありません。まず、アプリケーション内のすべてのエクスポートされた関数に TSDoc のドキュメントコメントを追加したいと考えています。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのタイトルを関連ゲームとして表示し、閲覧を続けられるようにしたいそうです。まずは UX の受け入れテストに使える、完成度を問わない実装を求めています。これは現在ブロッカーですが、ほかに優先度の高い issue もあります。

どちらも優先度が下がりやすいタスクの例で、Copilot クラウドエージェントに割り当てるのに適しています。Copilot クラウドエージェントに非同期で作業を任せると、開発者はほかの作業に集中できます。その後、Copilot の作業をレビューし、期待どおりであることを確認できます。

## GitHub Copilot クラウドエージェントについて

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同じように、バックグラウンドでタスクを実行できます。人間の開発者に作業を依頼するときと同様、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で作業を開始できます。割り当てると、Copilot は進捗を記録するドラフトプルリクエストを作成し、環境をセットアップして、タスクに取りかかります。進行中でも完了後でも Copilot のセッションを確認できます。提案された解決策をレビューする準備ができると、Copilot がプルリクエストであなたにメンションします。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える手間を省けるわけではありません。一見簡単そうな操作でも、詳しく見ると複雑な場合があります。そのため、[Copilot クラウドエージェントに依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペアプログラマーとして、段階的に作業し、学び、試しながら改善してください。生成 AI を使っても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot を導く方法を学びました。カスタム指示のハンズオンをすでに行った場合は、`.github/copilot-instructions.md` が機能する様子を確認しています。まだの場合は、この機会に簡単に確認しましょう。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認し、後でその影響を見つけられるようにします。

実行中の codespace がある場合はその中で、またはリポジトリの GitHub ウェブ UI で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規則と TSDoc のドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターを確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` issue をクラウドエージェントに割り当てたら、作成されたプルリクエストに TSDoc のドキュメントコメント、TypeScript の規則、コメントヘッダーが反映されているか確認します。後の演習で PR をレビューする際にも、もう一度取り上げます。

## Copilot クラウドエージェントの開発環境を準備する

誰がコードを書く場合でも、通常は適切な状態で作業を始められるよう、特定の環境とセットアップスクリプトが必要です。ソフトウェアエンジニアと同様に作業する Copilot にタスクを割り当てる場合も同じです。

クラウドエージェントは作業環境として [GitHub Actions][github-actions]を使います。作業開始前に実行する[専用のセットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成して、環境をカスタマイズできます。これにより、必要な開発ツールと依存関係を利用できるようになります。ラボの流れを円滑にし、学習機会を提供するため、このファイルはあらかじめ構成されています。単一の Astro アプリに必要な Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、移行とシードを済ませた SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot は操作用のトークンを別途受け取ります。ここでは、手順に必要な最小限の権限を設定してください。
    permissions:
      # 依存関係をインストールするためにセットアップ手順の一部としてリポジトリをクローンする場合などは、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js (現在、アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカルの SQLite データベースをマイグレーションしてシードし、ビルドとテスト用のデータを準備します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルと同じように見えますが、重要な点がいくつかあります。

- `copilot-setup-steps` というジョブが 1 つ含まれています。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot が実行するまで待たずに、ワークフローが正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古いままか、ドキュメントが不足しています。この種の技術的負債を放置すると、生産性が下がり、コードベースの保守や新しい開発者の受け入れが難しくなります。Copilot はドキュメントの作成を得意としているため、Copilot クラウドエージェントに割り当てるのに適した issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` など、同様のタイトルが付いた新しいプルリクエスト (PR) を開きます。一覧に新しい PR がない場合は、少し待ってからブラウザーを更新します。
12. 数分後に、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot は、前に説明したワークフローを実行して環境を作成し、プロジェクトを分析して、問題に取り組むための方法を検討しています。

13. リストと、Copilot が完了する予定のタスクを確認します。
14. プルリクエストのタイムラインを下へスクロールし、Copilot が issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウを更新する必要がある場合があります。

16. セッションをリアルタイムでスクロールし、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を検討して適切な方法を決め、コードを作成する様子も確認できます。

完了まで数分かかる場合があります。Copilot クラウドエージェントの主な目的の 1 つは、タスクを非同期で実行し、ほかの作業に集中できるようにすることです。この機能を活用するため、別のタスクも Copilot クラウドエージェントに割り当ててから、アプリケーションへの機能追加に取りかかります。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot クラウドエージェントの大きな利点の 1 つは、作業を分担できることです。デザインチーム向けの関連ゲーム機能は時間のかからない作業かもしれませんが、その時間をほかのタスクに使えます。Copilot クラウドエージェントに割り当てましょう。

1. GitHub.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことがわかります。

![目の絵文字で issue の作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot クラウドエージェントはソフトウェアエンジニアと同じように動作するため、常に監視する必要はありません。完了したらレビューしてください。次は、カスタムエージェントの作成と使用に進みます。

## まとめと次のステップ

[GitHub Copilot クラウドエージェント][copilot-agents]について学びました。クラウドエージェントに issue を割り当て、非同期に作業させることができます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに活用できます。

このレッスンでは、次のことを確認しました。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- issue の範囲を明確に定めることの重要性を理解する。
- issue を Copilot に割り当てる。

クラウドエージェントがバックグラウンドで作業している間に、カスタムエージェントの作成と使用に進みます。[Copilot クラウドエージェントでは MCP サーバーも利用できます][cloud-agent-mcp]。また、前のモジュールで扱ったカスタム指示も使用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
