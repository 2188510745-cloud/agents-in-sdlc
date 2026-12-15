---
title: "演習 2 - Copilot Agent Mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数のファイルを変更し、テストを実行するなどの作業が必要です。開発者は、必要なファイルを探して変更し、テストを実行し、問題をデバッグし、変更漏れのファイルを特定して、さらに更新するという作業を繰り返します。

こうした作業に役立つのが Copilot Agent Mode です。

Copilot Agent Mode は、IDE 内でより自律的に作業できるように設計されています。開発者と同じように、既存のプロジェクト構造を調べ、必要な更新を行い、テストなどのタスクを実行し、問題が見つかった場合は自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。agent mode は IDE 内で作業するため、短いフィードバック サイクルでやり取りできます。cloud agent はチームの一員のように非同期で動作し、issue と pull request を通じてやり取りします。

この演習では、次の方法を学びます。

- Copilot Agent Mode でプロジェクトを調べ、関連するファイルを特定し、複数のファイルにまたがる変更を行う。
- GitHub Copilot Agent Mode で UI とデータ レイヤーの両方に新機能を実装する。
- Copilot Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリや出版社で絞り込めるようにします。前の演習では publishers helper を追加しました。次は Copilot Agent Mode を使い、残りのデータ レイヤー、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認し、現在の機能を把握しましょう。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。サイトは Astro アプリケーション 1 つで構成され、ビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照するため、別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス helper は `src/lib/` に置き、インタラクティブな動作には標準の DOM API を使う小規模な Astro `<script>` を使用します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、Astro の開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習後なので、`main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL のリンクを選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは、Web サーバーをホストしている Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホーム ページ**: タイトル、画像、説明とともにボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、出版社、カテゴリなど、ゲームの詳しい情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

Web サイトの初期実装は動作していますが、新しい機能を追加して改善しましょう。まずバックログを確認します。テンプレートからプロジェクトを作成したときに issue のバックログも自動作成されています。GitHub Copilot に内容を表示してもらいましょう。

1. Chat ビューのエージェント選択メニューで **Agent** を選択します。**Agent** は自律的に計画を立て、複数のファイルを変更し、ターミナル コマンドを実行して、ツールを呼び出します。

   ![Chat ビューの agent 選択メニュー](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者は、特定のモデルを推奨しているわけではありません。このワークショップは Claude Sonnet 4.5 を使って作成したため、手順にも同じモデルを記載しています。提案の一貫性を高め、スムーズに進めるためです。ただし、LLM は確率的に動作するため、ワークショップの説明と異なる提案が表示されることがあります。これは通常の動作であり、想定されています。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使うことがありますが、タスクは同じように完了できるはずです。

3. 次のプロンプトを Copilot に送信して、issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot が利用者にとって有用だと考える項目を基準に、優先順位も付けていることがわかります。

## instruction file を確認する

エージェントにコードを生成させる前に、Copilot にコンテキストを渡すための instruction file を確認します。Web サイトに機能を追加する方法を説明する[ユーザー インターフェイス (UI) instruction file](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能を追加するときの全体的なガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要。
   - component の設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、さまざまなファイル種別向けの instruction file へのリンク。

> [!TIP]
> instruction file から、別の instruction file とプロジェクト内のファイルの両方を参照できます。パスは instruction file の場所からの相対パスです。これにより、再利用や、大きく複雑な内容の分割、例やテンプレートの提示ができます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、アプリケーションに少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) で、残りのフィルタリング ロジックを追加または調整する。
- フィルタリングの動作に対するテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

また、コードベースにマージする前にテストを実行し、成功することを確認する必要があります。Copilot Agent Mode にこれらの作業を任せましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して、instruction file を追加します。

   ![UI instruction file を選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択メニューで **Agent** が選択されていることを確認します。

   ![Chat ビューの agent 選択メニュー](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関係するファイルを探す様子を確認します。データ レイヤーの helper、UI、テストを探したあと、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行など、複数の作業を行います。タスクやコードベースの複雑さによっては、数分かかることがあります。作業中、コード エディターに **Keep** と **Undo** が表示される場合があります。Copilot の作業が完了すると、すべての変更に **Keep** または **Undo** が表示されます。作業中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインにテスト実行の確認ダイアログが表示された画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業の途中で一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot は、タスクが完了してエラーが見つからなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode の Chat セッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. すべてが動作し、コードのレビューも終わったら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに新機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot Agent Mode を使って、UI とデータ レイヤーに新機能を実装する。
- Copilot Agent Mode でプロジェクトを調べ、関連するファイルを特定し、複数のファイルにまたがる変更を行う。
- Copilot Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする。

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、pull request を作成します。

### 追加の探索演習 — ページ分割を実装する

ゲーム一覧が増えるにつれて、ページ分割が必要になります。この演習で学んだことを使い、Copilot にページ分割を実装してもらいましょう。次の点を検討してください。

- 既存の instruction file を使うなど、現在のベスト プラクティスに従います。
- 利用者がページ サイズを選べるようにするか、値を固定するかなど、ページ分割の方法を検討します。
- 希望する実装に必要なガイダンスを Copilot に渡すプロンプトを作成します。
- 変更を依頼してコンテキストを提供しながら、GitHub Copilot と何度かやり取りする必要がある場合があります。Copilot を使うときの通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
