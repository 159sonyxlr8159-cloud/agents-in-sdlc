---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストにアクセスできるようにします。Copilot と特定のコンテキストを共有する方法はいくつかあります。重要な方法の 1 つは、コード生成についてガイダンスを提供する[指示ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に渡される方法を確認します。
- 現在の指示が適用された状態で、絞り込み機能に使う最初のデータスライス (発行元ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。
- 同じプロンプトを再度実行し、生成されたコードに新しい標準が適用されることを確認します。
- 指示の更新と絞り込みのデータスライスを `main` にコミットして、次の演習で Copilot が更新後のガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードが設定した標準から外れる場合があります。Copilot の動作は非決定的です。この演習では、指示を更新した後に動作が**どのように変化するか**を確認します。出力を文字単位で一致させることが目的ではありません。

## 指示ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発の実践に関するガイドラインと要件があります。次の内容が含まれます。

- データレイヤーには、常にユニットテストが必要です。
- UI はダークモードにし、現代的な印象にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使って、Copilot がこれらの実践に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、Copilot がコーディングスタイルや要件を理解するためのコンテキストと設定を指定できます。好みのコーディング規則、ライブラリ、含めたいコメントの種類などを伝えることで、関連性の高い提案やコードスニペットを得られます。リポジトリ全体に適用する指示ファイルや、特定のファイルを対象とする指示ファイルを作成できます。

指示ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の指示ファイルです。Copilot へのチャットや CLI リクエストの多くに関係する、プロジェクト全体のコンテキストを記述します。技術スタック、作成するものの概要、ベストプラクティス、全体的なガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類を対象とする指示ファイルです。TypeScript や Astro などの言語や、UI コンポーネントの作成、ユニットテストの作成といったタスクのガイドラインを指定できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat でのコード生成にのみ使われます。コード補完や次の編集の提案には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、リポジトリレベルの指示と `applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使ってコードを生成します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準に基づく指示ファイルにも対応しています。[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルを作成する方法を詳しく扱うことは、このワークショップの範囲外です。ただし、サンプルプロジェクトには代表的な方法が示されています。基本的な方針は次のとおりです。

- `copilot-instructions.md` には、作成するもの、プロジェクトの構成、全体的なコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` は、ファイルの種類 (ユニットテスト、Astro コンポーネント、データレイヤーなど) や、特定のタスク向けの指示に使います。
- 自然な言葉で、明確に記述します。コードの望ましい例と望ましくない例も提示します。

指示ファイルの作り方に唯一の正解がないのと同様に、AI の使い方にも決まった方法はありません。プロジェクトで何が有効か、試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した指示ファイルを用意することをお勧めします。このプロジェクトのファイルを確認すると、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、多くのタスクに対応した指示があることに気づくでしょう。
>
> Copilot に指示ファイルを生成してもらうこともできます。環境によって操作は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や、Copilot CLI の `/init`)。各環境のレッスンで、関連する場合に説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェント、その他のリソースを集めたリポジトリ [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを読んでみましょう。共通の `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub のウェブ UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** のガイダンスも確認してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。リポジトリのルートからの相対パスとして、指示を適用するファイルを決める glob を指定します。ここでは `**/*.test.ts` などに一致する TypeScript のテストファイルが対象です。
5. このプロジェクトでユニットテストを作成するための指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、既存のプロジェクトファイルへのリンクを確認します。指示を再利用できる小さなファイルに分け、コード生成時に参考にする例を示すことができます (ここに記載されているパスは、リポジトリのルートではなく指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc のドキュメントコメントとファイルコメントのヘッダーに関するルールを追加します。

## 変更用のブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。演習によってモードとモデルの選択が異なります。必要な箇所で説明します。

カスタム指示の影響を確認するため、最初に現在の指示ファイルを使ってプロンプトを送ります。後で指示を更新し、同じプロンプトを再送信して違いを確認します。

1. 以前の演習で開いたエディターのタブを閉じ、Copilot が必要なコンテキストだけを読み込むようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を Copilot に示します。
3. Chat ビューのエージェントドロップダウンで **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査してコードを適用します。ヘルパーファイルとテストなど、複数のファイルに変更が加わることがあります。
6. 提案されたヘルパーは、最初の引数として `db` クライアントを受け取り、発行元の型付き配列を返す型付き関数です。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規則によるものです。
7. 提案されたコードに TSDoc のドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合も問題ありません。指示を更新した後に一貫性が改善することを確認するのが目的です。

## リポジトリ全体に適用する標準を追加する

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供します。コード生成の提案を改善できるよう、リポジトリのコーディング標準を記録しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを見つけます。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールはまだありません。そのため、生成されたヘルパーにドキュメントコメントがありませんでした。
3. 既存の標準のすぐ下に、次の Markdown の行を追加します。これにより、Copilot にファイルコメントのヘッダーと TSDoc のドキュメントコメントを追加するよう指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリレベル (`.github/copilot-instructions.md`) には全体的なガイダンスを、特定の言語、ファイルの種類、タスクには `*.instructions.md` を作成できます。今回追加したドキュメントコメントのルールのように、プロジェクト全体に適用する標準にはリポジトリレベルのファイルが適しています。

## 同じプロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択して入力内容をクリアします。
2. `src/lib/publishers.ts` を再び選択し、Copilot が適切なファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されたことを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディングプラットフォーム用の発行元データアクセスヘルパーです。
    * データベースから発行元情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが追加されたことを確認します。

   ```typescript
   /**
    * ID と名前を含むすべての発行元の一覧を返します。
    *
    * @param db - Drizzle データベースクライアントです。
    * @returns 発行元オブジェクトの配列を解決する Promise です。
    */
   ```

これで Copilot に新しいプロジェクト標準を伝え、次の演習で引き続き使用するコードに適用できました。

## 指示をコミットしてブランチをプッシュする

指示ファイルもリポジトリ内のほかのアセットと同様に、ソース管理で管理します。指示ファイルをコミットして、ブランチをリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルウィンドウを開きます。
2. ターミナルで次のコマンドを実行し、指示の更新とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルで指示の更新と、ヘルパーの基盤として Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルからブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の issue と関連付けたプルリクエストを作成します。手動でもできますが、プロジェクトにすでに接続されている GitHub ツールを使い、Copilot に依頼しましょう。issue を探し、issue をクローズする PR を作成してから、マージしてもらいます。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、この演習が初めてです。プロジェクトテンプレートでは、GitHub ツールがワークスペースにあらかじめ接続されています。設定は不要ですが、Copilot が初めてツールを使うときに VS Code で GitHub へのサインインを求められる場合があります。表示される手順に従って許可してください。この接続 (Model Context Protocol) のしくみは後の演習で学びます。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントの選択で **Agent** が選ばれていることを確認します。
3. 指示ファイルの更新に関連する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には指示の更新と新しい発行元ヘルパーの基盤の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. Copilot に GitHub 操作を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR をマージし、ローカルのブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot に GitHub 操作とシェルコマンドを許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援を受けて、プルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを読み取る方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の指示を使ってコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。
- 同じプロンプトを再実行し、提案されたコードに新しい標準が適用されたことを確認しました。
- 指示の更新とヘルパーの基盤を `main` にコミットし、次の演習で使えるようにしました。

次は、Copilot がコードベース全体に新機能を追加する[エージェントモード][next-lesson]で、指示を活用します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [効果的なカスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
