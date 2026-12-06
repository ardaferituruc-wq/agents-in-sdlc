---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースの基本操作を確認し、チャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント駆動の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤として GitHub とネイティブに連携するため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分だけですべての作業を行うのではなく、それぞれ独立した workspace で複数のエージェントを並行して動かし、繰り返し作業を自動化するワークフローに適しています。Node.js のインストールとプロジェクトの準備ができたので、次はアプリをインストールし、リポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートで準備されたバックログなど、workspace の基本操作を確認します。
- アプリについて質問し、簡単なチャットを試します。

## シナリオ

チームでは、増え続けるバックログに対応するため AI エージェントを導入しています。Copilot app を使うと、Issue の確認、エージェントの実行、変更のレビュー、プルリクエストのマージなどを 1 か所で行えます。このレッスンでは、インストールと接続を済ませ、プロジェクトについての会話を始める方法を学びます。

> [!NOTE]
> 利用資格のある Copilot プランが必要です。Copilot Student または有料プラン（Pro、Pro+、Business、Enterprise）を利用してください。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

まず GitHub Copilot app をインストールします。Windows、macOS、Linux 用のバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用するプラットフォーム用のアプリをダウンロードし、ランディング ページの手順に従ってインストールします。
3. インストール後にアプリを開きます。
4. **Sign in to GitHub** を選択し、プロンプトに従って GitHub.com または GHE.com アカウントでサインインします。データ所在地を使用する GitHub Enterprise Cloud の場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使用する場合は、先にクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account** の順に選択して **GitHub Enterprise Server** を選びます。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従って、ブラウザーでアプリを認証します。

5. オンボーディングでリポジトリを選択できる場合は、テンプレートから作成した Tailspin Toys リポジトリを選びます。リポジトリの選択を省略して、オンボーディング後に追加することもできます。
6. プロンプトが表示されたらテーマを選び、オンボーディングを完了します。
7. サイドバーの **Sessions** の下にリポジトリが表示されることを確認します。すでに表示されていれば、もう一度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた owner と repository の名前を入力します。
9. サイドバーにリポジトリが表示されることを確認します。ここで使用するレイアウトでは、`tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にまとめられ、それぞれのリポジトリの下に個別のセッションが表示されます。

## workspace の基本操作を確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーでは、主に次の項目を使います。

- **New** — ここから Copilot との新しいチャット セッションを開始します。
- **Pull requests** — アプリの GitHub ネイティブ統合でプルリクエストを表示します。アプリを離れずに PR の参照、フィルター、CI 状態の確認、レビューができます。
- **Issues** — Issue の参照、フィルター、Issue からのセッション開始ができます。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みのエージェント タスクです。ToDo リスト、定期的なプロジェクト保守、繰り返し作業などに利用できます。まとめでは次のステップとして紹介しますが、ワークショップの演習には含まれません。
- **Customize** — MCP サーバー、プラグイン、スキルなどを追加して Copilot app に機能を追加します。Playwright MCP の構成で使用します。
- **Chats** — ブランチや専用 workspace が不要な質問やブレインストーミング向けの、軽量な会話です。最初のチャットを始めると表示されます。表示されていない場合は、**Sessions** の横にある **+** を選択してチャットを開始します。
- **Sessions** — リポジトリ フォルダーと、その中のエージェント セッションをまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリの画面が開き、その下のセッションを選ぶと会話に戻ります。セッションごとに独立した workspace で実行されるため、変更が競合せずに複数のセッションを実行できます。最初のセッションは星評価の追加で作成します。

ワークショップを進めながら、workspace をさらに詳しく確認します。

> [!TIP]
> 操作方法が分からない場合や、実現できるか分からない場合は、Copilot に質問してください。手順を案内してもらえます。

### 用意されたバックログを確認する

ほとんどのプロジェクトにはバックログがあり、Tailspin Toys も例外ではありません。テンプレートの作成時に用意されたバックログを確認します。

1. サイドバーの **Sessions** の下で、個別のセッションではなく Tailspin Toys のリポジトリ フォルダーを選択します。リポジトリの上部ナビゲーションで **Issues** を選択します。
2. Issue 番号を前提にせず、タイトルで次の Issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して詳細を読みます。各 Issue からエージェント セッションを開始できます。最初の小さな変更を終えた後、フィルタリングの Issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目のみが自動的に表示されます。他のリポジトリの作業項目を表示するには、そのリポジトリをアプリに追加してください。

## 簡単なチャットを試す

アプリの使い方に慣れるには、アプリ自体について質問するのがよい方法です。**Quick chat** はブランチや worktree を作成せずに質問やブレインストーミングができるため、使い捨ての簡単な質問に適しています。セッションも必要ありません。

1. サイドバーの **Chats** の横にある **+** を選択して、新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを開始します。その後 **Chats** が表示されます。
2. 次のように質問し、アプリのセッションの動作を確認します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで応答を読みます。変更が競合せずに複数のエージェントを並行実行できるよう、セッションごとに独立した Git worktree を使用することが分かります。会話は続けることも、新しいチャットをいつでも始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、workspace を確認しました。次のことを学びました。

- アプリをインストールし、GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- workspace の基本操作を確認し、**Issues** で用意されたバックログを見つける。
- 簡単な質問に Quick chat を使う。

次は、[最初のエージェント セッションを開始し][next-lesson]、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
