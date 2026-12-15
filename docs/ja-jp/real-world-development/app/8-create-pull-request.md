---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、instruction、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、instruction の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、1 つのブランチに保存されています。これらをまとめてレビューし、pull request を作成しましょう。星評価の pull request (PR) は自分でマージしましたが、今回は**Agent Merge**にマージの作業を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡略化するため、フィルタリングと品質確認の一連の作業を 1 つのセッションとブランチで進め、この PR にまとめています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを学びます。
- 機能の PR 全体と検証の根拠を確認します。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルタリング機能の開発を通じて、Copilot による計画、実装、検証を行いました。Tailspin Toys では、マージを許可する権限は開発者が保持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app で pull request をマージするために必要な残りの作業を自動化します。有効にすると、アプリのセッションが PR を読み取り、ブロッカーに対処します。たとえば、失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じたリベースなどを行い、GitHub が許可するとマージします。バックグラウンドで実行され、アプリを再起動しても動作を続け、PR がマージされると自動的に停止します。

これまでは、自分で **Merge pull request** を選択しました。Agent Merge にその役割を任せることもできますが、コードの編集とマージには、引き続き明示的な許可が必要です。許可されている操作と作業内容を確認してから、マージ権限を与えてください。

## Agent Merge で PR を管理する

すべてのコードを作成してレビューできたので、Agent Merge に PR のプロセスを任せましょう。

1. エージェント選択メニューで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンのオプションを選ぶだけでは開始されません。

Agent Merge が開始され、次の処理を行います。

- タイトルと説明を付けて pull request を作成します。
- issue からセッションを開始した場合は、説明本文で関連する issue を参照します。
- ターゲット ブランチにリベースするか、マージ時の競合に対処します。
- CI を監視して、すべてのチェックが成功することを確認します。
- ほかの開発者や Copilot コードレビューからのフィードバックがないか PR を監視し、コメントを解決する変更を加えます。
- すべて成功した後、PR を自動的にマージするよう設定できます。

すべてのチェックが成功したら、Agent Merge に PR のマージも任せましょう。

5. マージを許可する前に、PR の差分と検証の根拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックがあることを確認します。
8. 次のように、マージを明示的に依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 作業の進行状況を確認し、報告されたブロッカーに対処します。続行する前に、PR の状態が **Merged** になっていることを確認してください。マージ権限が有効になっていることや、エージェントが動作中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限の不足を回避しません。続行する前に、ブロッカーを解決してください。

## まとめと次のステップ

コードの生成やテストと検証に加えて、pull request のプロセスも自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを学びました。
- 機能の PR 全体と検証の根拠を確認しました。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認しました。

次は、[既存の Canvas を使い、triage Canvas を作成します][next-lesson]。エージェントを使って、より豊かな方法で作業を確認、計画、可視化します。

## リソース

- [GitHub Copilot app で issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
