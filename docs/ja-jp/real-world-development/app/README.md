---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は、Copilot CLI を基盤としたデスクトップ アプリケーションです。エージェントを使った開発に必要な機能を 1 つのワークスペースにまとめています。複数のエージェント セッションを並行して実行し、セッション モードを切り替え、共有 Canvas を使い、GitHub issue と pull request を直接管理できます。**Agent Merge** を使うと、pull request のリベース、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージを一連の流れとして進められます。

このワークショップでは、Tailspin Toys の一連のワークフローに沿って進めます。

1. プロジェクトを準備し、アプリをインストールして、リポジトリを接続し、workspace と用意されたバックログを確認します。
2. 星評価を表示する変更を行い、ブラウザーで確認して、最初の pull request (PR) を手動でマージします。
3. フィルタリングの issue から始め、**Plan** モードで方針を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの instruction を更新し、フィルタリング作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズして、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. QA カスタム エージェントを作成して使い、要件、テスト範囲、検証の証拠を確認します。
8. フィルタリングの変更全体をレビューし、Agent Merge を使って 2 つ目の PR をマージします。
9. Canvas が利用できることを確認し、Database Explorer を使ってリポジトリのデータに基づく triage Canvas を作成してテストします。必要な機能が使えない場合は、ブロッカーを記録し、読み取り専用の代替手段を使うか、まとめに進みます。

このワークショップでは、星評価と、instruction の更新・スキルの更新・QA プロファイル・テストを含むフィルタリングの 2 つの PR を作成します。どちらも、更新済みの `main` から始めます。フィルタリングと品質確認のワークフローは、1 つのセッション、worktree、ブランチを共有するため、ツールを試しながら作業を積み重ねられます。最後の Canvas 演習では、PR のワークフローを繰り返さず、共有 surface の作成とテストに集中できるよう、同じセッションを続けます。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成します |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールし、プロジェクトを接続して、workspace の基本操作を確認します |
| [2. 星評価を追加する: 手早く成果を出す][ex2] | 最初の変更 | 既存の評価と null の場合の代替表示を追加し、1 つ目の PR をマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | issue に基づいて機能を計画し、Autopilot で実装して、Interactive モードでレビューします |
| [4. カスタム instruction で Copilot を導く][ex4] | コンテキスト | instruction を確認・更新し、フィルタリング作業に適用します |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し使えるチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize で MCP を設定し、フィルタリングの動作を調べます |
| [7. QA エージェントを作成して使う][ex7] | 要件とテスト範囲 | 専門エージェントのプロファイルを作成して選択し、最終検証の証拠を集めます |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、instruction、スキル、QA プロファイル、テストをまとめてレビューし、Agent Merge を使って 2 つ目の PR をマージします |
| [9. Canvas を確認して作成する][ex9] | 共同作業 | Database Explorer を使い、リポジトリのデータに基づく triage Canvas を作成してテストします |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、関連リソースを確認します |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行しているコンピューター
- [ ] コンピューターに [Git][install-git] がインストールされていること

> [!TIP]
> 有料プランをお持ちでない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どの演習環境でもすべての演習を完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューター上で動作します。[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise をお使いの場合は、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。これは Copilot CLI のポリシーとは別です。

## 始める

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
