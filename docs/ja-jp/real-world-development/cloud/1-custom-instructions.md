---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストにアクセスできるようにします。[指示ファイル][instruction-files]を使うと、コード生成に関するガイダンスを提供し、何を実行するかだけでなく、どのように実行するかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI の環境とは異なり、ここでは同じプロンプトを更新の前後に実行して比較しません。Copilot cloud agent は GitHub Issue で非同期に動作するため、リアルタイムで影響を比較するのが難しいためです。この環境では、後のレッスンで cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには、必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な印象にします。
- TSDoc のドキュメント コメントを使って、コードにドキュメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使って Copilot に適切な情報を提供し、強調したプラクティスに沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示は、コーディング スタイルや要件を Copilot に伝えるコンテキストです。コーディング規約、ライブラリ、記述したいコメントの種類などを指定し、より適切な提案やコード スニペットを生成できるようにします。リポジトリ全体に適用する指示も、特定のファイルやタスクに限定した指示も作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの **すべての** リクエストで Copilot に送られる単一の指示ファイルです。Copilot へのチャットや CLI のリクエストの多くに関係する、プロジェクト レベルの情報を記載します。使用する技術スタック、構築するものの概要、ベスト プラクティス、全体に適用するガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に指示を適用します。TypeScript や Astro などの言語、UI コンポーネントやユニット テストの作成などのタスクに関するガイダンスを指定できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルのファイルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使ってコードを生成します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準に基づく指示ファイル][custom-instructions-support]にも対応しています。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法を詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的には、次のようにします。

- `copilot-instructions.md` には、構築するものの説明、プロジェクトの構造、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ユニット テスト、Astro コンポーネント、データレイヤーなどのファイルの種類や、特定のタスクに関する指示を記載します。
- 自然な言葉を使い、明確なガイダンスと、コードのよい例・悪い例を示します。

AI の使い方に唯一の正解がないように、指示ファイルの作り方にも決まった方法はありません。試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、指示ファイルを充実させることをお勧めします。このプロジェクトのファイルを調べると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示が見つかります。
>
> Copilot に指示ファイルを生成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境によって操作が異なります。必要な場合は、利用中の環境に合わせたレッスンで説明します。
>
> テンプレートや出発点を探す場合は、指示ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに用意されている指示ファイルを読みます。コアの `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** に関するガイダンスもあります。これらの指示は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの glob で適用対象を指定しています。たとえば、`**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトでユニット テストを作成するときの指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。他の指示ファイル（`unit-tests.instructions.md` など）やプロジェクトの既存ファイルへのリンクがあります。大きな指示を小さく再利用可能なファイルに分け、Copilot が参照できる例を提示できます。ここに記載されたパスはリポジトリのルートではなく、指示ファイルの場所からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で TSDoc のドキュメント コメントとファイル ヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

次に行う編集は 1 つです。コード内に TSDoc のドキュメント コメントとファイル ヘッダーを追加するよう、プロジェクト全体のルールを `.github/copilot-instructions.md` に追加します。この後の演習で Issue を割り当てるとき、cloud agent がこのルールを読み取ります。

編集の前に、作業用のブランチを作成します。cloud agent は Issue の対象ブランチから指示を読み取りますが、作業を明確に管理できるよう変更をコミットします。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供するファイルです。コードの提案を改善するために、リポジトリのコーディング標準を明記しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。ここではプロジェクトのコーディング標準を説明していますが、生成されたヘルパーにドキュメント コメントがなかった理由と同様に、コード内ドキュメントのルールはまだありません。
3. 既存の標準の直後に、ファイル ヘッダーと TSDoc のドキュメント コメントを追加する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで説明したように、指示ファイルはリポジトリ レベル（`.github/copilot-instructions.md`）にも、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` にも作成できます。ここで追加したドキュメント コメントのような、プロジェクト全体に適用する標準はリポジトリ レベルのファイルに記載します。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は、Issue の対象ブランチにある指示ファイルを読み取ります。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、指示を `main` にマージしておく必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。次の演習で Issue を割り当てるとき、cloud agent はこの指示を読み取ります。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチを作成せず、`main` に直接コミットしてもかまいません。実際のプロジェクトと同じ手順を体験できるよう、ここではブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの指示ファイルからコンテキストを取得する方法を確認し、リポジトリ全体に適用する標準を `.github/copilot-instructions.md` に追加しました。残りのハーネスで cloud agent が作成する PR をレビューすると、この標準が適用されていることを確認できます。

次は、Copilot cloud agent に[最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
