---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、workspace の基本操作を確認し、簡単なチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェントを使った開発向けのデスクトップ アプリケーションです。GitHub Copilot CLI を基盤として GitHub と直接統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分ですべての作業を行うのではなく、それぞれ独立した workspace で複数のエージェントに並行して作業を指示し、繰り返し作業を自動化するワークフローに適しています。Node.js をインストールし、プロジェクトのコピーを用意できたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートから作成したバックログなど、workspace の基本操作を確認します。
- 簡単なチャットを試して、アプリについて質問します。

## シナリオ

チームは、増え続けるバックログに AI エージェントを活用し始めています。Copilot app では、issue の対応、エージェントの実行、変更のレビュー、pull request のマージといった作業を 1 か所から指示できます。このレッスンでは、アプリをインストールしてプロジェクトを接続し、会話を始める方法を確認します。

> [!NOTE]
> 対象の Copilot プランが必要です。利用できるのは Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) です。Copilot Business または Copilot Enterprise をお使いの場合は、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。

## GitHub Copilot app をインストールして設定する

GitHub Copilot app を使うには、まずアプリをインストールします。Windows、macOS、Linux 版があります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用しているプラットフォーム向けのアプリをダウンロードし、ランディング ページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインする手順に従います。データ所在地を指定した GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、最初にクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account** の順に選択して、**GitHub Enterprise Server** を選びます。[Enterprise Server のサインイン ガイド][ghes-sign-in]にあるように、ブラウザーでアプリを認証する手順に従ってください。

5. オンボーディングでリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリ選択を省略して、オンボーディングの後にプロジェクトを追加することもできます。
6. テーマを選ぶよう求められたら選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** の下にリポジトリが表示されているか確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた owner と repository name を使います。
9. サイドバーにリポジトリが表示されたことを確認します。ここで使うレイアウトでは、`tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にまとめられ、それぞれのリポジトリの下に個別のセッションが表示されます。

## workspace の基本操作を確認する

プロジェクトを接続したら、アプリ内の場所を確認しましょう。サイドバーには、主に次のセクションがあります。

- **New** — Copilot との新しいチャット セッションを開始します。
- **Pull requests** — アプリに GitHub が直接統合されているため、pull request を一覧表示して絞り込み、CI の状態を確認し、レビューできます。アプリから移動する必要はありません。
- **Issues** — issue を一覧表示して絞り込み、issue からセッションを開始できます。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みのエージェント タスクです。todo リスト、定期的なプロジェクト保守、そのほか任せたい繰り返し作業の管理に便利です。まとめでは今後のステップとして紹介しますが、ワークショップの演習には含まれません。
- **Customize** — MCP サーバー、プラグイン、スキル、そのほかの component を追加して Copilot app の機能を拡張します。Playwright MCP の設定で使用します。
- **Chats** — branch や専用 workspace が必要ない質問やブレインストーミング向けの簡易的な会話です。最初のチャットを開始した後に表示されます。表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを始めます。
- **Sessions** — リポジトリ フォルダーと、その中のエージェント セッションをまとめます。`tailspin-toys` などのリポジトリ名を選択するとリポジトリ ビューが開き、その下のセッションを選択すると会話に戻ります。各セッションは独立した workspace で実行されるため、変更が競合せずに複数のセッションを同時に実行できます。星評価を追加するときに、最初のセッションを開始します。

ワークショップを進めながら、workspace の使い方を確認していきます。

> [!TIP]
> わからないときは Copilot に質問してください。操作方法や実現できることがわからない場合、Copilot が案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどありません。Tailspin Toys も同様です。テンプレートからリポジトリを作成したときに用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** の下にある Tailspin Toys リポジトリ フォルダーを選択します。リポジトリの下にある個別セッションではありません。その後、リポジトリ上部のナビゲーションで **Issues** を選択します。
2. issue 番号を決めつけず、タイトルを使って次の issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。各 issue からエージェント セッションを開始できます。最初の変更が終わったら、フィルタリングの issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。ほかのリポジトリの作業項目も確認する場合は、そのリポジトリをアプリに追加してください。

## 簡単なチャットを試す

アプリの使い方に慣れるには、*アプリ自体*について質問するのがおすすめです。**簡易チャット**を使うと、branch や worktree を作成せずに質問やブレインストーミングができます。セッションを開始する必要がないため、すぐに答えが必要な質問に適しています。

1. サイドバーで **Chats** の横にある **+** を選択して新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横の **+** を選択して最初のチャットを始めます。その後 **Chats** が表示されます。
2. アプリのセッションについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションは独立した Git worktree で実行されるため、変更が競合せずに複数のエージェントを並行して実行できます。必要に応じて会話を続けたり、いつでも新しいチャットを開始したりできます。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app をインストールしてプロジェクトを接続し、workspace の使い方を確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- workspace の基本操作を確認し、**Issues** で用意されたバックログを探す。
- 簡易チャットで、すぐに答えが必要な質問をする。

次は、[最初のエージェント セッションを開始し][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app でエージェント セッションを使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
