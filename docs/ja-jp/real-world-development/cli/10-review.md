---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで、GitHub Copilot CLI を使いました。このワークショップでは、次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、用意されたフィルタリングの issue を見つけました。
- 星評価を追加して、転送されたブラウザーで結果をレビューし、最初の pull request (PR) を手動でマージしました。
- フィルタリングの issue から始め、Plan モードで方針を決め、Autopilot モードで実装して、Interactive モードでレビューしました。
- カスタム instruction でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの確認結果を評価しました。
- フィルタリングの変更全体をレビューし、フィルタリングの PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使えるスラッシュ コマンドを確認しました。

## 実装したもの

このワークショップでは、更新された `main` からそれぞれのブランチを作成し、2 つの PR をマージしました。

1. **星評価:** ゲーム カードに既存の `starRating` と、評価がない場合の明示的な表示を追加します。
2. **フィルタリングと品質確認のワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポート形式をカスタマイズして、関連するテストを含む QA プロファイルを作成します。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡略化するため、それらの作業は 1 つの PR にまとめました。

## さまざまな方法で検証する

自動テスト、自分で行うブラウザー確認、MCP を使った Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はこれらの結果に要件とテスト範囲のレビューを加え、その内容を PR の作成前にまとめました。

追加するテストは、実際の不足を補うものである必要があります。QA の実行で新しいテストが不要と判断される場合もあります。マージを許可する前にコードと根拠をレビューし、変更後は影響する検証結果を更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールが、作業の結果を左右します。このワークショップでは、instruction の更新、スキルのカスタマイズ、QA プロファイルの作成、MCP サーバーの設定を行いました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、スキルは繰り返し行うタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。構築の前に方針を検討するには **Plan**、範囲を絞った変更に最後まで関わるには **Interactive**、範囲を明確にしたタスクを進めるには **Autopilot** を使います。定型的な編集には応答の速いモデル、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じように、コンテキストも重要です。**何を**、**なぜ**、**どのように**作るかを明確に説明すると、結果が大きく変わります。

## さらに試す

中心的なワークフローは完了しました。Copilot CLI には、次のような便利な機能もあります。

- `/review` で、コード レビュー エージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を相談し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールも、使い続けることで活用方法を身に付けられます。本番コード、趣味のコード、以前から作ろうと思っていた小さなアプリなどで試してみましょう。チームで学んだことを共有し、ほかの人の知見も取り入れてください。ドキュメントも引き続き確認しましょう。

ターミナルで Tailspin Toys を拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進んでください。別の環境で学ぶ場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
