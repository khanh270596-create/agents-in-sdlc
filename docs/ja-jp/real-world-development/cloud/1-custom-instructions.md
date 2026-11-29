---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知っておくべき背景情報がある場合は、必要なコンテキストを参照できるようにします。[指示ファイル][instruction-files]でガイダンスを提供すると、Copilot は実行する内容だけでなく、その方法も理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスを指定した指示ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では実行前後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を非同期で処理するため、その影響をリアルタイムで並べて示すのは困難です。cloud agent が作成したプルリクエストを後の演習でレビューする際に、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。例を示します。

- データ レイヤーには、必ずユニットテストを用意します。
- UI はダーク モードで、現代的な印象にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行するための情報を提供します。

### カスタム指示

カスタム指示では、Copilot がコーディング スタイルや要件を理解できるよう、コンテキストと希望を指定できます。コーディング規約、ライブラリ、コメントの書き方などを Copilot に伝え、より適切な提案やコード スニペットを得るために役立ちます。リポジトリ全体に適用する指示ファイルも、特定の種類のファイルやタスクに適用する指示ファイルも作成できます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md`: リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。Copilot へのチャットや CLI リクエストの大半に関係するコンテキストなど、プロジェクト レベルの情報を記載します。技術スタック、開発中のものの概要、ベスト プラクティス、全般的なガイダンスなどが該当します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式に対する指示を記載します。TypeScript や Astro などの言語、UI コンポーネントの作成、新しいユニットテストの作成などについてガイダンスを指定できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat でのコード生成にのみ使われます。コード補完や次の編集候補には適用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの指示ファイルと、`applyTo` フロントマターを持つ `*.instructions.md` ファイルを両方使用します。
>
> AGENTS.md や CLAUDE.md など、[ほかの標準に基づく指示ファイル][custom-instructions-support]にも Copilot は対応しています。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法を詳しく扱うのは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法を示す例が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` では、開発中のもの、プロジェクトの構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスに焦点を当てます。
- `*.instructions.md` は、ファイル形式 (ユニットテスト、Astro コンポーネント、データ レイヤーなど) や特定のタスクに関する指示に使います。
- 自然な言葉で、明確なガイダンスを書きます。コードの良い例と悪い例を示してください。

AI の使い方に唯一の正解がないように、指示ファイルの作り方にも決まった方法はありません。プロジェクトに合った方法を試しながら見つけましょう。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した指示ファイルを用意しましょう。このプロジェクトに含まれるファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用の指示があることが分かります。
>
> Copilot に指示ファイルの作成を依頼することもできます。操作方法は環境によって異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。必要に応じて、それぞれの環境のレッスンで説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを確認しましょう。コアの `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明や、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** に関するガイダンスがあります。これらの指示は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドでは、リポジトリのルートからの相対パスに対して、指示の適用先となる glob を指定します。ここでは、`**/*.test.ts` に一致するファイルなど、TypeScript のテスト ファイルが対象になります。
5. このプロジェクトのユニットテスト作成に関する指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さく再利用可能なファイルに分け、Copilot がコードを生成する際に参考となる例を示せます (ここでのパスはリポジトリのルートではなく、指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc のドキュメント コメントとファイル ヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

ここで編集するのは、コード内に TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーを追加する、プロジェクト全体のルールです。cloud agent は、このハーネスの後半で割り当てる issue に取り組む際に、この指示を読み込みます。

編集の前に、作業用のブランチを作成します (cloud agent は issue の対象ブランチにある指示を読み込みますが、変更を整理してコミットします)。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。コードの提案を改善するために、リポジトリのコーディング標準を記述しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントのルールはありません。そのため、生成されたヘルパー関数にドキュメント コメントがありませんでした。
3. 既存の標準の直下に次の Markdown を追加し、ファイル ヘッダーと TSDoc のドキュメント コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、指示ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) で全体的なガイダンスを示すことも、特定の言語、ファイル形式、タスク向けの `*.instructions.md` ファイルとして作成することもできます。今回追加したドキュメント コメントのルールのように、プロジェクト全体に適用する標準はリポジトリ レベルのファイルに記載します。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は、issue の対象ブランチにある指示ファイルを読み込みます。次の演習で Copilot に issue を割り当てると、`main` からブランチが作成されます。そのため、cloud agent が指示を読み込めるよう、変更を `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。次の演習で割り当てる issue に取り組む際、cloud agent はこの指示を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチを作成せずに `main` にコミットしてもかまいません。実際のプロジェクトと同じ手順で進めるため、ここではブランチを使っています。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。残りのハーネスで cloud agent が作成するプルリクエストを確認する際に、この標準が適用されているか確かめます。

次は、Copilot cloud agent に[最初の issue を割り当て][next-lesson]ます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [効果的なカスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
