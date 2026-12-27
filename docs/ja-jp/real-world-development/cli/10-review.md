---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連の開発ワークフローを進めました。具体的には、次のことを行いました。

- Codespace を準備して Copilot CLI をインストールし、プロジェクトを調査して、登録済みのフィルタリング issue を確認しました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- フィルタリングの issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム instruction でエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを試しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザーでの根拠を評価しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意の cloud agent への委任にスラッシュ コマンドを使いました。

## リリースした内容

このワークショップでは、更新済みの `main` から作成した別々のブランチで、2 つの PR を作成しました。

1. **星評価**: 既存の `starRating` と、評価がない場合の明示的な状態をゲーム カードに表示します。
2. **フィルタリングと品質ワークフロー**: フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連するテストを追加します。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP を通じた Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` skill は、単体テスト、lint、型チェックを実行して、新しい形式で結果を報告しました。QA エージェントは、PR の前に要件とテスト カバレッジのレビューと、これらの結果をまとめました。

追加のテストは、実際に不足している箇所を補うものである必要があります。追加テストが不要という QA の結果が正しい場合もあります。マージを承認する前にコードと根拠をレビューし、変更があった場合は関連する検証結果を更新します。

## ベスト プラクティス

Copilot に渡すコンテキストやツールは、生成内容に影響します。このワークショップでは instruction を更新し、skill をカスタマイズし、QA プロファイルを作成して MCP サーバーを設定しました。こうしたカスタマイズを会話間で再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、skill は繰り返し行う作業を説明し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った **mode と model** を選びます。**Plan** では実装前に方針を検討し、**Interactive** では範囲を絞った変更を確認しながら進め、**Autopilot** では範囲が明確なタスクを実行します。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同様に、コンテキストも重要です。*何を*作るか、*なぜ*必要か、*どのように*進めるかを明確に説明すると、結果が大きく変わります。

## さらに試す

中心的なワークフローを完了しました。Copilot CLI には、ほかにも便利な機能があります。

- `/review` を使って、コード レビュー エージェントに変更の分析を依頼します。
- `/rubber-duck` を使って問題を説明し、別の視点を得ます。
- `/fleet` を使って、独立したサブタスクを並列で調整します。
- `/worktree` を使って、別のタスクを分離します。
- `/delegate` を使って、Copilot cloud agent にタスクを送ります。

## 次のステップ

どのツールも、使い続けることで上達します。日常のコード、趣味のコード、長年作ろうと思いながら手を付けていなかった小さなアプリなどで試してください。学びをチームと共有し、チームの学びからも学びましょう。ドキュメントも継続して確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境を確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]をご覧ください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
