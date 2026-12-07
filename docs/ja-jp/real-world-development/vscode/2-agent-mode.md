---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数のファイルを変更し、テストを実行するなどの作業が必要です。開発者は、必要なファイルを探し、変更を加え、テストを実行し、デバッグし、変更し忘れたファイルを見つけて、さらに更新することになります。作業は次々と続きます。

そこで役立つのが、Copilot のエージェントモードです。

Copilot エージェントモードは、IDE 内でより自律的に作業します。開発者と同じように、まず既存のプロジェクト構成を調べ、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。エージェントモードを使って、サイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは、異なる体験を提供する機能です。エージェントモードは IDE 内で動作し、すぐにフィードバックを受けながらやり取りできます。クラウドエージェントはチームの一員のように非同期で作業し、issue やプルリクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot エージェントモードがプロジェクトを調べ、関連ファイルを見つけ、複数のファイルにわたって変更する方法。
- GitHub Copilot エージェントモードで、UI とデータレイヤーに新機能を実装する方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリやパブリッシャーで絞り込めるようにします。前の演習ではパブリッシャーヘルパーを追加しました。次は Copilot エージェントモードを使い、残りのデータレイヤー、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを開いて現在の機能を確認しましょう。

この Web サイトは、開発者向けのテーマを取り入れたボードゲームのクラウドファンディングプラットフォームです。ゲームの一覧や詳細を表示できます。このサイトは単一の Astro アプリで、ビルド時に静的 HTML としてページを生成します。ページは、Drizzle ORM を使ってフロントマターからローカルの SQLite データベースを直接参照します。別のバックエンド API やクライアントサイド UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、操作性は標準の DOM API を使う小さな範囲限定の Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一 Astro 開発サーバーを起動する `npm run dev` タスクを用意しています。次の手順で GitHub Codespace から実行できます。

1. Codespace に戻ります。前の演習の後であれば、`main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を含むバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは、Web サーバーをホストしている Codespace へのプライベートトンネルです。

### Web サイトを確認する

Web サイトを起動したら、現在の機能を確認できます。主な機能は次のとおりです。

- **ホームページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなど、詳しい情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**新しいチャット**を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で手順を説明します。

Web サイトの初期実装は動作しますが、さらに機能を追加したいと考えています。まず、バックログを確認しましょう。テンプレートからプロジェクトをセットアップしたときに、issue のバックログが自動的に作成されています。GitHub Copilot に内容を表示してもらいましょう。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** エージェントは、複数ファイルにまたがる変更の計画と実装、ターミナルコマンドの実行、ツールの利用を自律的に行います。

   ![Chat ビューでエージェントピッカーを表示したスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時には Claude Sonnet 4.5 を使ったため、手順にも記載しています。参加者の体験を揃えるため、比較的一貫したコードの提案が得られることを期待しています。ただし、大規模言語モデル (LLM) は確率的に動作するため、ワークショップの例とは異なる提案が返る場合があります。これは正常な動作です。

> [!NOTE]
> LLM の性質上、Copilot が異なる MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot は、ユーザーに最も役立つと考えた項目から優先順位も付けてくれます。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、作業のコンテキストを Copilot に与えるための指示ファイルを確認しましょう。このサイトへの機能追加方法に関する情報を含む [ユーザーインターフェイス (UI) の指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能を追加する際の全体的な指針を確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則。
   - ファイル種別に応じた指示ファイルへのリンク。たとえば、次のものがあります。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。指針を再利用し、複雑な内容を管理しやすい単位に分け、例やテンプレートを示すのに役立ちます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つの変更が必要です。

- データレイヤー (`src/lib/`) に、残りのフィルタリングロジックを追加または調整します。
- フィルタリング動作のテストを追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

さらに、コードベースにマージする前にテストを実行し、すべて成功することを確認します。Copilot エージェントモードにこれらの作業を任せましょう。

1. Copilot との現在の会話を続けるか、**新しいチャット**を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して、指示ファイルを追加します。

   ![UI 指示ファイルを選択する例を示したスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで、引き続き **Agent** が選択されていることを確認します。

   ![Chat ビューでエージェントピッカーを表示したスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルが引き続き **Claude Sonnet 4.5** であることを確認します。
5. 次のプロンプトを使い、バックログ内の関連 issue に基づいて機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、必要な機能に関連するファイルを探します。データレイヤーのヘルパー、UI、テストが見つかった後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクトファイルを調査している様子を示したスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行など、複数の作業を行います。タスクやコードベースの複雑さによっては、数分かかることがあります。作業中、コードエディターに **Keep** と **Undo** のボタンが表示されることがあります。Copilot の作業が終わると、すべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot から求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat ペインに表示されたテスト実行の確認ダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はコード生成とテストを繰り返し、タスクを完了してエラーが見つからなくなるまで作業します。

   ![Copilot エージェントモードを使った Chat セッションの完了画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. すべてが動作し、コードのレビューも終わったら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot エージェントモードを使って Tailspin Toys の Web サイトに機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot エージェントモードで、UI とデータレイヤーに新機能を実装する方法。
- Copilot エージェントモードがプロジェクトを調べ、関連ファイルを見つけ、複数のファイルにわたって変更する方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする方法。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### おまけの演習 - ページネーションを実装する

ゲーム一覧が増えるにつれて、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを実装してもらいましょう。次の点を検討してください。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかなど、ページネーションの動作を決めます。
- 希望する実装に必要な指示を Copilot に伝えるプロンプトを作成します。
- Copilot に追加の変更を依頼し、コンテキストを与えながら反復する必要がある場合があります。これは Copilot を使う通常のワークフローです。

## 参考資料

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
