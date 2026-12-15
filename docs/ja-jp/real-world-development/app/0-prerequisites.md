---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app の演習に向けて、Tailspin Toys プロジェクト用に Node.js をインストールし、テンプレートからリポジトリのコピーを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub をまとめて使えるデスクトップ アプリです。issue や pull request にすばやくアクセスでき、GitHub Copilot を使った開発もできます。このワークショップではローカルで作業し、Astro を使った Tailspin Toys アプリを GitHub Copilot app で更新します。始める前に、まずローカルに Node.js がインストールされていることを確認し、その後 Copilot app をインストールします。

このレッスンでは、次のことを行います。

- プロジェクトのテストをコンピューターで実行できるように Node.js をインストールします。
- テンプレートから Tailspin Toys プロジェクトのコピーを作成します。

## Node.js をインストールする

エージェントに機能を実装させ、Tailspin Toys のテスト スイートをローカルで実行するレッスンがいくつかあります。そのために必要なのは、プロジェクトが使用するランタイムである **[Node.js][nodejs]** です。最新の **LTS** リリースをインストールします。

どのプラットフォームでも、公式インストーラーを使うのが最も簡単です。

1. Windows Terminal、macOS のターミナル、または普段使っているアプリで、OS 上にターミナル ウィンドウを開きます。
2. 次のコマンドを実行し、インストールされている Node.js のバージョンを確認します。

   ```shell
   node --version
   npm --version
   ```

3. どちらのコマンドも成功し、Node.js のバージョンがプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進みます。

> [!TIP]
> Node.js がインストールされていない場合や、更新が必要な場合にのみ、この手順を実行してください。

4. [Node.js のダウンロード ページ][node-download]を開きます。
5. 使用している OS 向けの **LTS** 版をダウンロードします。
6. インストーラーを実行し、既定の設定を選びます。Windows では **Add to PATH** を選択したままにします。
7. インストール後、新しいターミナル ウィンドウを開きます。
8. 新しいターミナルで次のコマンドを実行して、インストールを確認します。

   ```bash
   node --version
   npm --version
   ```

9. インストール済みの Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app のエージェントも `node --version` と `npm --version` を実行できる必要があります。普段使っているターミナルで成功しても、アプリから利用できるとは限りません。Node.js のインストール後、または PATH の変更後は、アプリを完全に終了して再起動してください。セッション内でまだどちらかのコマンドに失敗する場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]を確認してください。

> [!IMPORTANT]
> 各 worktree でも、プロジェクトの依存関係と E2E チェック用の Playwright Chromium が必要です。worktree を準備するときは Tailspin Toys リポジトリの README に従い、インストールを許可する前に要求内容を確認してください。

## 演習用リポジトリをセットアップする

Tailspin Toys プロジェクトのコピーを使って作業します。[テンプレート リポジトリ][template-repository]から、いまコピーを作成してください。新しいリポジトリには演習に必要なファイルがすべて含まれています。アプリのインストール時にこのリポジトリを接続します。

1. 新しいブラウザー ウィンドウで、この演習の GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` に移動します。
2. 演習用リポジトリのページで **Use this template** ボタンを選択し、次に **Create a new repository** を選択して、自分用のコピーを作成します。

   ![Use this template ボタンと、ドロップダウンで Create a new repository が選択された画面](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップに参加している場合は、メンターの案内に従ってください。それ以外の場合は、GitHub Copilot を利用できる組織に新しいリポジトリを作成します。

   ![テンプレートが github-samples/tailspin-toys に設定され、リポジトリ名が入力された Create a new repository フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) を控えてください。演習の後半で使います。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップではこれらの issue を使って作業するため、自分で issue を登録する必要はありません。

ワークショップのテンプレートは、必ず新しいコピーを使ってください。テンプレートにはリポジトリの instruction、アプリケーション コード、テスト、`quality-checks` スキル、既存の Canvas 拡張機能が含まれています。ワークショップではスキルをカスタマイズし、QA エージェントを作成します。古いコピーを使う場合は、必要なファイルが揃っているか、進行役に確認してください。

## まとめと次のステップ

準備ができました。このレッスンでは、次のことを行いました。

- コンピューターでプロジェクトのビルドとテストを実行できるように Node.js をインストールしました。
- テンプレートから Tailspin Toys リポジトリのコピーを作成しました。

次は、[GitHub Copilot app をインストール][next-lesson]し、作成したリポジトリを接続して、workspace の基本操作を確認します。

## リソース

- [Node.js をダウンロード][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#issue-からセッションを始める
