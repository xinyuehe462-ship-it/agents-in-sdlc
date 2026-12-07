---
title: "演習 1 - カスタム指示 (クラウドエージェント)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウドエージェント →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストにアクセスできるようにします。[指示ファイル][instruction-files]を使うと、何をしてほしいかだけでなく、どのように進めてほしいかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス単位の指示ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する規約を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの変更前後を比較しません。Copilot クラウドエージェントは GitHub issue に対して非同期で動作するため、リアルタイムの比較が難しいためです。このハーネスの後半で、クラウドエージェントが作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使って、Copilot がこれらの開発慣行に沿ってタスクを実行するための情報を提供します。

### カスタム指示

カスタム指示を設定すると、コーディングスタイルや要件を Copilot に伝え、意図に合った提案やコードを生成できるようになります。希望するコーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用する指示も、特定の種類のファイルだけに適用する指示も作成できます。

指示ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに関するすべての依頼で Copilot に送信される単一の指示ファイルです。Copilot への多くのチャットや CLI の依頼に関係する、プロジェクト全体の情報を記載します。使用する技術スタック、開発対象の概要、ベストプラクティス、全体に適用する指針などを記述できます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に指示を適用します。TypeScript や Astro などの特定の言語、UI コンポーネントの作成やユニットテストの追加などのタスク向けに、ガイドラインを記載できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、リポジトリ単位の指示と、`applyTo` フロントマターで適用先を指定した `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成に関する詳しい説明は、このワークショップの範囲外です。サンプルプロジェクトの例では、代表的な方法を紹介しています。基本として、次の点を意識してください。

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体的なコーディング規約など、プロジェクト全体に関する指針を記載します。
- `*.instructions.md` は、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定のタスク向けに使います。
- 自然な言葉で、分かりやすく指針を記述します。望ましいコードと避けたいコードの例も示します。

AI の使い方と同様に、指示ファイルの作成方法も 1 つではありません。試しながら、プロジェクトやシナリオに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルが含まれています。
>
> Copilot に指示ファイルを作成してもらうこともできます。環境によって手順は異なります。たとえば、VS Code では **チャットの構成 → エージェント指示を生成**、Copilot CLI では `/init` を使います。詳細は、利用中の環境に対応するレッスンで説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、共通の `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルが含まれています。エディターまたは GitHub の Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。これらの指示は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob はリポジトリのルートからの相対パスで、指示の適用先を決めます。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトでユニットテストを作成する際の指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` などの別の指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示を再利用できる小さなファイルに分け、Copilot が生成時に参考にできるファイルを示せます。ここにあるパスは、リポジトリのルートではなく指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記載されていますが、コード内のドキュメントに関する規則はまだありません。次の手順で追加します。

## リポジトリ全体の規約を追加する

ここで行う編集は 1 つです。コード内に、TSDoc のドキュメントコメントとファイル単位のコメントヘッダーを追加する規則を、プロジェクト全体に適用します。クラウドエージェントは、このハーネスの後半で割り当てる issue に取り組むときに、この規則を参照します。

編集の前に、作業用のブランチを作成します。クラウドエージェントは issue の対象ブランチにある指示を読みますが、変更を整理してコミットするため、自分のブランチも作成します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` はプロジェクト全体の情報を Copilot に提供します。コードの提案を改善するために、リポジトリのコーディング規約を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング規約が書かれていますが、コード内のドキュメントに関する規則はまだありません。そのため、生成されたヘルパーにドキュメントコメントがありませんでした。
3. 既存の規約のすぐ下に次の Markdown を追加し、Copilot にファイルコメントヘッダーと TSDoc のドキュメントコメントを追加するよう指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体の指示には `.github/copilot-instructions.md` を、特定の言語、ファイルの種類、タスクに関する指示には `*.instructions.md` を使います。ここで追加したドキュメントコメントの規則のような、プロジェクト全体の規約はリポジトリ単位のファイルに記載します。

## 指示の更新をコミット、プッシュ、マージする

クラウドエージェントは、issue の対象ブランチにある指示ファイルを読み込みます。次の演習で issue を Copilot に割り当てると、`main` からブランチが作成されます。そのため、クラウドエージェントが更新した指示を使えるように、変更を `main` にマージする必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で割り当てる issue に取り組むとき、クラウドエージェントがこの指示を読み込みます。

> [!TIP]
> このワークショップでは、`main` に直接作業してもかまいません。その場合はブランチ作成を省略して、`main` に直接コミットできます。ここでは、実際のプロジェクトでよく使われる方法に沿って、ブランチの手順を紹介しています。

## まとめと次のステップ

Copilot がこのプロジェクトの指示ファイルからコンテキストを取得する方法を確認し、リポジトリ全体に適用する規約を `.github/copilot-instructions.md` に追加しました。このハーネスの後半で、クラウドエージェントが作成するプルリクエストを通じて、その規則が使われる様子を確認します。

次は、[最初の issue を Copilot クラウドエージェントに割り当てます][next-lesson]。

## 参考資料

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [効果的なカスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けの優れたカスタム指示を作成する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルやその他のリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
