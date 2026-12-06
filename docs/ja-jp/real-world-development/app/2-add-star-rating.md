---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲームカードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認し、Quick chat を試しました。次は、**エージェント セッション**を開始して、プロジェクトに最初の変更を加えます。変更は小さくします。ゲームのデータにはすでに星評価がありますが、ホームページのゲームカードにはまだ表示されていません。エージェントに評価を表示させ、変更をレビューし、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- エージェント セッションを開始し、セッションの構造を学びます。
- エージェントに対象を絞った小さな変更を依頼します。
- workspace の差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。一方、ホームページのゲームカードに表示されるのは、タイトル、カテゴリ、パブリッシャー、説明だけです。ウォームアップとして、各カードに既存の評価を表示するようエージェントに依頼します。初回のセッションにぴったりな、小さく独立した変更です。

## セッションの構成

**セッション**は、独立した workspace でエージェントと会話する単位です。各セッションには専用の Git worktree とブランチが作成されます。そのため、あるセッションで機能を追加しながら、別のセッションでバグを修正しても、変更が競合しません。サイドバーではセッションがリポジトリごとにまとめられています。選択するとそのセッションに切り替わります。

セッションには、エージェントとの**会話**、ファイルの調査や編集に使う**ツールの操作**、差分とともに表示される**変更ファイル**の 3 つがあります。

## セッションを開始して変更を依頼する

新しいセッションを開始し、プロジェクトを調べて機能を実装します。[アプリのセットアップ][prior-lesson]で GitHub リポジトリからプロジェクトを追加しました。そのリポジトリで新しいセッションを作成し、変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト ボックスの下で **new working tree** と **Interactive** モードを選びます。次のプロンプトで変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、Copilot にプロンプトを送信します。

Copilot app は新しい worktree、つまりプロジェクトの分離されたコピーを作成します。続いてプロジェクトを調べ、新機能に必要な変更対象ファイルを特定し、コードを作成します。Copilot app を使って新機能を追加できました。

## 差分をレビューする

AI が生成した変更は、たとえ小さくてもマージ前にレビューします。Copilot app で変更を確認しましょう。

1. アプリの右上にある **Toggle review panel** を選択します。パネルが開いたら **Changes** を選び、変更されたファイルと差分を確認します。

    ![「Create PR」の右側にある「Toggle review panel」ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使われる中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価がある場合は表示し、`starRating` が `null` の場合は `No rating yet` を表示する、次の例に似た小さなブロックが追加されます。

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
> Copilot を含む生成 AI ツールは確率的に動作し、決定論的ではないため、実際のコードは上記の例と異なる場合があります。似た動作になっていれば問題ありません。

## 変更を確認する

ブラウザーで開く前に、エージェントが実行した自動チェックの結果を確認します。数値の `starRating` と `null` 時の表示の両方をテストで確認します。前提条件が不足している場合やチェックが省略されている場合は、成功とはみなさず、インストールの要求を確認してから承認します。

コードを読むだけで動作すると判断することはできません。Copilot に Web サイトを起動してもらい、更新後の UI を確認します。ブラウザー キャンバスを開くよう依頼します。

> [!TIP]
> キャンバスは、Copilot app 内で使える対話型ウィジェットです。後のレッスンでカスタム キャンバスを確認して作成します。ここでは組み込みのブラウザー キャンバスを使います。

1. 次のプロンプトで、アプリの起動とブラウザー キャンバスの表示を依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 数分するとアプリが起動し、Copilot app 内にブラウザーが開きます。
3. 評価があるゲームカードに 5 段階の値が表示されることを確認します。
4. 完了したら、次のプロンプトでこのセッション用に起動した開発サーバーを停止します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次は、新しいコードを既存のコードベースにマージするため、プルリクエスト（PR）を作成します。

1. 右上の **Create PR** を選択します。
2. サインインを求められた場合は、**Sign in with your browser** を選択し、プロンプトに従って認証します。
3. リポジトリ ポリシーにより、PR の作成前に関連する Issue が必要であると Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビュー ペインで PR を開きます。ここで内容を確認できます。
6. 準備ができたら **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app を使って最初の変更をリリースしました。このレッスンでは、次のことを行いました。

- エージェント セッションを開始し、セッションの構造を学びました。
- エージェントにゲームカードの対象を絞った小さな変更を依頼しました。
- workspace の差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- 最初の PR を作成してチェック結果を確認し、明示的にマージしました。

次は、[フィルタリングの Issue から始め、Plan と Autopilot モードを使って][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
