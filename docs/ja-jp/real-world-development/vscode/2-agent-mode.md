---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへのごく小さな更新でも、複数のファイルを変更し、テストを実行するなど、さまざまな作業が必要になることがあります。開発者は、必要なファイルを探し、変更を加え、テストを実行し、デバッグし、見落としたファイルを特定して、さらに変更を加えることになります。作業は次々と続きます。

ここで Copilot のエージェントモードが役立ちます。

Copilot のエージェントモードは、IDE 内でより自律的に動作します。開発者と同様に、既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。エージェントモードを使って、サイトに新しい機能を追加する方法を見ていきましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは異なる体験を提供します。エージェントモードは IDE 内でタスクを実行するため、短いフィードバックサイクルと対話に適しています。クラウドエージェントはチームメンバーのように非同期で作業し、issue とプルリクエストを介してやり取りするピアプログラマーとして設計されています。

この演習では、次の方法を学びます。

- Copilot エージェントモードでプロジェクトを調査し、関連ファイルを特定して、複数のファイルに連携した変更を加えます。
- GitHub Copilot エージェントモードで UI とデータレイヤーをまたぐ新機能を実装します。
- Copilot エージェントモードが生成した変更とテストをレビューしてから、コードベースにマージします。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加しました。Copilot エージェントモードを使い、データレイヤー、UI、テストに残りの変更を加えましょう。

## Tailspin Toys のウェブサイトを実行する

変更を加える前に、Tailspin Toys のウェブサイトを確認し、現在の機能を理解しましょう。

このウェブサイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示できます。単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。各ページはフロントマター内で Drizzle ORM を使ってローカルの SQLite データベースを直接検索します。独立したバックエンド API やクライアントサイドの UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブな機能は標準の DOM API を使う小さなスコープ付き Astro `<script>` で追加します。

### ウェブサイトを起動する

ウェブサイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。次の手順で GitHub Codespace から実行できます。

1. codespace に戻ります。前の演習の後なので、`main` ブランチにいるはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内で新しいターミナルウィンドウを開きます。
3. 絞り込み機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行してウェブサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザーウィンドウを開くように促すダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して、ウェブサイトを開きます。

> [!NOTE]
> codespace では、Codespace ターミナルから localhost の URL を選ぶと、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは、ウェブサーバーをホストする codespace へのプライベートトンネルです。

### ウェブサイトを確認する

ウェブサイトを起動したら、機能を確認できます。主な機能は次のとおりです。

- **ホームページ**: ボードゲームの一覧と、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなど、詳細を表示するページが開きます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。演習によってモードとモデルの選択が異なります。必要な箇所で説明します。

ウェブサイトの初期実装は機能していますが、新しい機能を追加して強化したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトをセットアップしたときに issue のバックログが自動的に作成されています。GitHub Copilot に表示してもらいます。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** エージェントは、自律的に計画し、複数のファイルに変更を加え、ターミナルコマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が、特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。より一貫したコード提案を得て、スムーズに学習できることを期待しています。ただし、LLM は確率的に動作するため、ワークショップに記載されているものとは異なる提案が表示される場合があります。これは正常であり、想定どおりです。

> [!NOTE]
> LLM の確率的な性質により、Copilot は別の MCP コマンドを使う場合がありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信し、issue のバックログを表示してもらいます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択し、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot は、ユーザーにとって特に役立つと判断した項目を優先して表示します。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、Copilot に作業のコンテキストを提供する指示ファイルを確認しましょう。ウェブサイトに機能を追加する方法を説明する [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の方法に関する全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト可能性、アクセシビリティの原則
   - 次のような各種ファイル向けの指示ファイルへのリンク
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所からの相対パスです。これにより指示を再利用し、複雑な内容を管理しやすい単位に分け、例やテンプレートを示せます。

## 絞り込み機能を実装する

絞り込みを完成させるには、アプリケーションに少なくとも次の 3 つの変更が必要です。

- データレイヤー (`src/lib/`) に、残りの絞り込みロジックを追加または調整します。
- 絞り込み動作のテストを追加または更新します。
- ゲーム一覧ページを更新して、絞り込み UI を追加します。

さらに、コードベースにマージする前にテストを実行し、成功することを確認する必要があります。Copilot エージェントモードを使うと、これらのタスクを実行できます。機能を追加しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを指定します。

   ![UI 指示ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで、**Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関連するファイルを見つけます。データレイヤーのヘルパー、UI、テストなどを探してから、ファイルを変更し、テストを実行します。

   ![Copilot がプロジェクトファイルを調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行など、複数のタスクを行います。タスクとコードベースの複雑さによっては、数分かかる場合があります。作業中にコードエディターに **Keep** と **Undo** ボタンが表示されることがあります。完了時にはすべての変更に対して **Keep** または **Undo** を選べるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテストの実行を確認するダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に処理が一時停止したり、テストが失敗したりする場合があります。問題ありません。Copilot はタスクを完了してエラーが検出されなくなるまで、コード生成とテストを交互に実行します。

   ![Copilot エージェントモードの完了したチャットセッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI ツールが生成したコードは、必ずレビューしてください。

10. ウェブサイトを開いているブラウザーに戻り、新しい機能を試します。
11. すべてが動作することを確認し、コードのレビューが終わったら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot エージェントモードを使って Tailspin Toys のウェブサイトに機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot エージェントモードで UI とデータレイヤーをまたぐ新機能を実装する方法
- Copilot エージェントモードでプロジェクトを調査し、関連ファイルを特定して、複数のファイルに連携した変更を加える方法
- Copilot エージェントモードが生成した変更とテストをレビューしてから、コードベースにマージする方法

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを開きましょう。

### ボーナス演習 — ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだことを使って、サイトにページネーションを実装するよう Copilot に依頼します。次の点を検討してください。

- 既存の指示ファイルを使うなど、既存のベストプラクティスに従います。
- ユーザーが 1 ページあたりの項目数を選べるようにするか、固定値にするかなど、ページネーションの方法を検討します。
- 希望する実装に必要なガイダンスを Copilot に提供するよう、プロンプトを作成します。
- GitHub Copilot と対話して、変更を依頼したりコンテキストを伝えたりする必要がある場合があります。これは Copilot を使うときの通常の流れです。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
