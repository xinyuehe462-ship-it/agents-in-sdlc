---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加のリソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Copilot CLI を使い、Tailspin Toys の一連の開発ワークフローを進めました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを調べ、登録済みのフィルタリング issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリングの issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- QA カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーで確認した根拠を評価させました。
- フィルタリングの変更全体をレビューし、フィルタリング PR で Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認しました。

## リリースした機能

このワークショップには 2 つの PR の節目があり、それぞれ更新済みの `main` から作成した独自のブランチで作業しました。

1. **星評価**: 既存の `starRating` と、評価がないことを示す状態をゲームカードに表示します。
2. **フィルタリングと品質ワークフロー**: フィルタリングを実装し、指示を更新して機能に適用します。`quality-checks` レポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルタリングの計画から PR の作成までは、同じ会話とブランチで作業しました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作を使って、コードを検証しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、カスタマイズした形式で結果を報告しました。QA エージェントは、PR の前にそれらの結果を要件とテスト範囲のレビューと組み合わせました。

追加のテストは、実際の不足を補うものである必要があります。QA の実行で新しいテストが不要と判断されても、それが正しい場合があります。マージを許可する前に、コードと検証の根拠をレビューしてください。変更を加えた場合は、影響を受ける検証を再実行します。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の質を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整しましょう。指示は規約を定め、スキルは繰り返し実行するタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。実装前に方針を考えるには **Plan**、範囲を絞った変更に参加しながら取り組むには **Interactive**、範囲が明確なタスクを任せるには **Autopilot** を使います。定型的な編集には応答の速いモデルを、複雑な作業にはより高性能なモデルを選びます。

ツールと同じくらい、コンテキストも重要です。何を作るのか、なぜ必要なのか、どのように作るのかを明確に伝えると、出力は大きく変わります。

## さらに学ぶ

主要なワークフローを学びました。Copilot CLI には、ほかにも便利な機能があります。

- `/review` でコードレビューエージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を整理し、別の視点から検討します。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot クラウドエージェントにタスクを送ります。

どのツールでも、使い続けることが上達への近道です。業務コードや趣味のコード、いつか作ろうと思っていた小さなアプリなどで活用してください。学んだことをチームと共有し、チームの経験からも学びましょう。必要に応じて、ドキュメントも確認してください。

Tailspin Toys をターミナルからさらに拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進んでください。別の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot アプリのワークショップ][app]、または[Copilot クラウドエージェントのワークショップ][cloud]を確認してください。

## 参考資料

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
