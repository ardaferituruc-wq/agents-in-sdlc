---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションで、エージェント駆動の開発を単一の作業用 workspace で実現します。並列エージェント セッション、切り替え可能なセッション モード、共有キャンバス、GitHub Issue とプルリクエストのネイティブ管理機能を備えています。さらに、リベース、レビュー フィードバック、継続的インテグレーション（CI）の修正、マージまでプルリクエストを導く **Agent Merge** も利用できます。

このワークショップでは、Tailspin Toys の一連のワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、workspace と用意されたバックログを確認します。
2. 星評価の小さな変更を加えてブラウザーで確認し、最初のプルリクエスト（PR）を手動でマージします。
3. フィルタリングの Issue から始め、**Plan** モードで方針を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの指示を更新し、フィルタリングの作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol（MCP）サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. 品質保証（QA）カスタム エージェントを作成し、要件、テスト カバレッジ、検証結果をレビューします。
8. フィルタリング機能の変更全体を確認し、2 つ目の PR に Agent Merge を使います。
9. キャンバスを利用できるか確認してから、Database Explorer を使い、リポジトリに保存するトリアージ用キャンバスを作成してテストします。必要な機能を利用できない場合は、その阻害要因を記録し、読み取り専用の代替手段を使うか、まとめに進みます。

ワークショップでは、星評価と、指示の更新、スキルの更新、QA プロファイル、テストを含むフィルタリング機能の 2 つの PR を作成します。それぞれ、更新済みの `main` から開始します。フィルタリングと品質管理のワークフローでは、1 つのセッション、worktree、ブランチを共有するため、各ツールを確認しながら前の作業を活用できます。最後のキャンバス演習は同じセッションで行い、PR ワークフローを繰り返さずに共有スペースの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーを作成する |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、workspace の基本操作を確認する |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と `null` 時の表示を追加し、最初の PR をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で実装して Interactive モードでレビューする |
| [4. カスタム指示で Copilot を導く][ex4] | コンテキスト | 指示を確認、更新し、フィルタリングの作業に適用する |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存スキルを確認し、レポート形式を変えて実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize から MCP を構成し、フィルタリングの動作を調べる |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門家のプロファイルを作成して選択し、最終的な検証結果を集める |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、指示、スキル、QA プロファイル、テストを確認し、2 つ目の PR に Agent Merge を使う |
| [9. キャンバスを確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ用キャンバスを作成してテストする |
| [10. 振り返りと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを確認する |

## 前提条件

このワークショップに参加する前に、次の準備をしてください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを持つ GitHub アカウント。
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター。
- [ ] コンピューターに[インストールされた Git][install-git]。

> [!TIP]
> 有料プランを利用していない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスも完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで動作するため、[前提条件のレッスン][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトの自分用コピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者は **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI のポリシーとは別です。

## はじめる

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
