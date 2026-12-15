---
title: "レッスン 2 - 星評価を追加する: 手早く成果を出す"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲーム カードに小さな変更を加えて、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認し、簡易チャットを試したので、**エージェント セッション**を開始し、プロジェクトに最初の変更を加えましょう。変更は小さくします。ゲームのデータには星評価がすでにありますが、ホーム ページのゲーム カードには表示されていません。エージェントに評価を表示してもらい、変更をレビューして、最初の pull request としてマージします。

このレッスンでは、次のことを行います。

- エージェント セッションを開始し、セッションの構成を確認します。
- エージェントに、目的を絞った小さな変更を依頼します。
- workspace の差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲームの詳細ページにはすでに表示されています。一方、ホーム ページのゲーム カードに表示されるのは、タイトル、カテゴリ、出版社、説明だけです。練習として、各カードに既存の評価を表示するようエージェントに依頼します。範囲が小さく、単独で完結するため、最初のセッションにぴったりの変更です。

## セッションの構成

**セッション**は、独立した workspace でエージェントと会話する作業単位です。各セッションには専用の **Git worktree と branch** が用意されます。そのため、あるセッションで機能を追加しながら、別のセッションでバグを修正するなど、変更が競合せずに複数のセッションを実行できます。セッションはサイドバーでリポジトリごとにまとめられています。セッションを選択して切り替えます。

セッション内には、エージェントとの**会話**、ファイルの調査や編集に使ったエージェントの**ツール操作**、差分付きの**変更ファイル一覧**が表示されます。

## セッションを開始して変更を依頼する

プロジェクトを確認して機能を実装するため、新しいセッションを始めましょう。[アプリのセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリの新しいセッションを作成して、変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバー上部の **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト欄の下で **new working tree** と **Interactive** モードを選択し、次のプロンプトを送信します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. <kbd>Enter</kbd> を押して、Copilot にプロンプトを送信します。

Copilot app は、最初にプロジェクトの分離されたコピーである新しい worktree を作成します。続いてプロジェクトを調べ、新機能の追加に必要なファイルを探し、コードを作成します。これで Copilot app を使って新機能を追加できました。

## 差分をレビューする

小さな変更であっても、AI が生成した変更はすべてマージ前にレビューします。Copilot app で変更を確認しましょう。

1. アプリの右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選択すると、変更されたファイルと差分が表示されます。

   ![右側の Create PR ボタンを指す矢印と、GitHub Copilot app の上部ツールバーにある Toggle review panel ボタン](../../../_images/app-2-review-panel.png)

2. ゲームの詳細を表示する中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` の場合は `No rating yet` を表示する、次のような小さなブロックになっているはずです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> ほかの生成 AI ツールと同様に、Copilot は決定論的ではなく確率的に動作するため、コードは例と異なる場合があります。似た実装になるはずです。

## 変更を確認する

ブラウザーを開く前に、エージェントが実行した自動チェックの結果を確認します。数値の `starRating` と `null` の場合の代替表示の両方をテストで確認してください。前提条件が不足していたり、チェックがスキップされたりした場合は、成功したと見なさないでください。インストールの要求があれば、許可する前に内容を確認します。

コードを読むだけで正しく動作すると判断することはできません。Copilot に Web サイトを起動してもらい、更新された UI を確認しましょう。Web サイトを起動してブラウザー Canvas で開くよう依頼します。

> [!TIP]
> Canvas は Copilot app 内で使えるインタラクティブな widget です。後の演習ではカスタム Canvas を確認して自分でも作成しますが、ここでは組み込みのブラウザー Canvas を使います。

1. Copilot にアプリを起動してブラウザー Canvas でページを開くよう、次のプロンプトで依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. 少し待つとアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. 評価があるゲーム カードに 5 段階の値が表示されることを確認します。
4. 確認が終わったら、次のプロンプトで、このセッション用に起動した開発サーバーを停止するよう Copilot に依頼します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 最初の pull request を作成してマージする

機能を実装できました。コードを既存のコードベースにマージするため、pull request (PR) を作成しましょう。

1. 右上の **Create PR** を選択します。
2. 求められた場合は、**Sign in with your browser** を選択して認証手順に従います。
3. PR を作成する前に関連する issue が必要だと Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR の作成を開始します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビュー ペインで PR を開きます。ここで必要に応じてレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しいダイアログで **Merge pull request** を選択し、pull request をマージします。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app を使って最初の変更をリリースしました。このレッスンでは、次のことを行いました。

- エージェント セッションを開始し、その構成を確認しました。
- エージェントに、ゲーム カードへの小さく目的を絞った変更を依頼しました。
- workspace の差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- 1 つ目の PR を作成し、チェックをレビューして、自分でマージしました。

次は、[フィルタリングの issue から始めて、Plan モードと Autopilot モードを使い][next-lesson]、より大きな機能を実装します。

## リソース

- [GitHub Copilot app でエージェント セッションを使う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue と pull request を管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして設定する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
