---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ課題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなど、さまざまな問題があります。GitHub Copilot のクラウドエージェントは、コードの更新や機能の追加などを自律的に実行します。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者がより大きな課題に集中できるようにします。

Copilot クラウドエージェントを使って、次のことを学びます。

- コード生成環境をカスタマイズする方法。
- 操作を安全に行う方法。
- issue の範囲を明確に定めることの重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した開発者は、ドキュメントを十分に整備していませんでした。まず、アプリケーションのエクスポートされたすべての関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリのほかのタイトルを「関連ゲーム」として表示し、閲覧者がゲームを見続けられるようにします。現時点では、受け入れテストで UX を試せる程度の実装があれば十分です。この作業はブロッカーですが、優先度がより高い issue もあります。

このような作業は優先順位が下がりやすく、Copilot クラウドエージェントに任せるのに適しています。クラウドエージェントに非同期で作業させれば、開発者はほかのタスクに集中し、作業完了後に戻って結果をレビューできます。

## GitHub Copilot クラウドエージェントとは

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub issue を Copilot に割り当てる][start-copilot-session]など、いくつかの方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフトプルリクエストを作成し、環境を準備してタスクに取りかかります。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストであなたに通知します。

## 範囲を適切に定めた指示の重要性

GitHub Copilot は魔法ではありません。考える作業を省略できるわけではありません。一見簡単そうな作業でも、詳しく見ると複雑なことがあります。[Copilot クラウドエージェントに依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot の作業に与える影響を確認しました。カスタム指示を実際に試している場合は、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、この機会に確認してください。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認しておくと、後でその影響を見つけられます。

リポジトリの GitHub Web UI、または起動中の Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメントコメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` フロントマターを確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで **Code lacks documentation** issue をクラウドエージェントに割り当てるときは、生成されたプルリクエストに TSDoc ドキュメントコメント、TypeScript の規約、コメントヘッダーが反映されているか確認してください。これらの指針は指示ファイルに記載されています。後の演習で PR をレビューするときに、改めて確認します。

## Copilot クラウドエージェントの開発環境をセットアップする

コードを作成するときは、誰が作業する場合でも、適切な環境とセットアップスクリプトが必要です。これは Copilot にタスクを割り当てる場合も同じです。Copilot はソフトウェアエンジニアのように作業します。

クラウドエージェントは、作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップワークフロー][setup-workflow]を作成し、作業開始前に実行できます。これにより、必要な開発ツールや依存関係を利用できるようになります。このラボの流れと学習機会を支えるために、すでに設定してあります。Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、単一 Astro アプリ用にマイグレーションとシードを適用した SQLite データベースを、Copilot が利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # セットアップ手順の一部としてリポジトリをクローンする場合 (依存関係のインストールなど) は、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカルの SQLite データベースにマイグレーションとシードデータを適用し、ビルドとテスト用のデータを準備します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じ形式ですが、いくつかの重要な点があります。

- `copilot-setup-steps` という単一のジョブが含まれています。Copilot がプルリクエストの作業を始める前に、GitHub Actions でこのジョブが実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot の作業を待たずにワークフローが成功するか確認できます。

## ドキュメントを追加する

誰もがドキュメントの重要性を理解していますが、情報が古かったり、ドキュメントがなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されがちで、生産性を低下させ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成が得意なので、この issue をクラウドエージェントに割り当てるのに適しています。バックグラウンドで必要なドキュメントを作成してもらい、後の演習でレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、空の issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が ToDo リストを作成したことを確認できます。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで、数分かかることがあります。Copilot は環境を作成し (前述のワークフローを実行)、プロジェクトを分析して、タスクに取り組む方法を決めています。

13. リストを確認し、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が出るまで、ウィンドウの再読み込みが必要な場合があります。

16. ライブセッションをスクロールして、Copilot がコードを調査し、状態を理解し、方針を考えて、コードを作成していく様子を確認します。

完了まで数分かかることがあります。Copilot クラウドエージェントの主な利点は、タスクを非同期で実行し、こちらがほかの作業に集中できることです。その利点を活かすために、別のタスクもクラウドエージェントに割り当ててから、アプリケーションの機能を追加するコードに取りかかります。

## ゲーム詳細ページに関連ゲームを追加する

前述のとおり、GitHub Copilot クラウドエージェントの利点の 1 つは、作業を分けられることです。デザインチームのために関連ゲームのセクションを追加する作業は短時間で終わるかもしれませんが、その時間をほかのタスクに使えます。クラウドエージェントに割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次のテキストを入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![issue に取り組んでいることを目の絵文字で示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組み始めました。Copilot クラウドエージェントはソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。作業が完了してからレビューできます。次は、カスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot クラウドエージェント][copilot-agents]を確認しました。クラウドエージェントに issue を割り当てると、非同期で作業を任せられます。技術的負債の解消、新機能の追加、別のフレームワークからのコード移行などに Copilot を使えます。

次のことを学びました。

- コード生成環境をカスタマイズする方法。
- 操作を安全に行う方法。
- issue の範囲を明確に定めることの重要性。
- issue を Copilot に割り当てる方法。

クラウドエージェントがバックグラウンドで作業している間に、カスタムエージェントの作成と使用に進みます。[Copilot クラウドエージェントは MCP サーバー][cloud-agent-mcp]も利用でき、前のモジュールで扱ったカスタム指示にも対応しています。

## 参考資料

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
[start-copilot-session]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
