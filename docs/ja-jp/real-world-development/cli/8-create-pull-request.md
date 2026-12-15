---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、instruction、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、1 つのブランチに保存されています。これらをまとめてレビューし、pull request を作成しましょう。星評価の pull request (PR) は自分でマージしましたが、今回は**Agent Merge**にマージの作業を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡略化するため、フィルタリングと品質確認の一連の作業を 1 つの会話とブランチで進め、この PR にまとめています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを学びます。
- 機能の変更全体と検証の根拠を確認します。
- フィルタリングの PR を作成します。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルタリング機能の開発を通じて、Copilot による計画、実装、検証を行いました。Tailspin Toys では、残りの PR 作業を自動化しつつ、マージを許可する権限は開発者が保持したいと考えています。

## Agent Merge とは

**Agent Merge** は、pull request をマージするために必要な残りの作業を自動化します。有効にすると、Copilot は PR を妨げている項目に対処します。たとえば、失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じたリベースなどを行い、リポジトリで許可されている場合は GitHub の自動マージを有効にします。

これまでは、自分で **Merge pull request** を選択しました。今度は Agent Merge にその役割を任せられます。有効にする前に作業をレビューし、問題がないことを確認してください。

## Agent Merge で PR を管理する

すべてのコードを作成したので、まとめてレビューし、PR を作成して、残りのプロセスを Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力して、エージェント ダイアログを開きます。
3. 選択肢から **Default** を選び、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを確認します。すべてのチェックが成功すると、マージが実行されます。
7. Copilot から「PR #14 was squash-merged successfully.」のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限の不足を回避しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可されていればレビュー済みの変更を手動でマージしてください。

## まとめと次のステップ

コードの生成やテストと検証に加えて、pull request のプロセスも自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを学びました。
- 機能の変更全体と検証の根拠を確認しました。
- フィルタリングの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、任意のクラウド委任に役立つ[ほかの Copilot CLI スラッシュ コマンドを確認します][next-lesson]。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
