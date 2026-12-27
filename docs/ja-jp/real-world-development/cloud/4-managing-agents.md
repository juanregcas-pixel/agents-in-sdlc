---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、ユーザー体験の改善や機能追加を目的とした 3 つの作業を GitHub Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するツールは複数あります。GitHub.com の[agents ページ][agents-page]もその 1 つです。この mission control では、オープンなプル リクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べ、進行中のセッションにガイダンスを送ることもできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼して、作業の方向を調整します。

## シナリオ

ハイ コントラスト mode の作成をエージェントに依頼した後、チームはライト mode も追加するのに適したタイミングだと気付きました。すでにサイトのスタイルを更新し、切り替え機能を追加しているので、同じ作業に含めるのが妥当です。ハイ コントラストに加えてライト mode も作成されるよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左側のペインにあるタスク一覧を確認します。割り当てた次のタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイ コントラスト mode を追加する。
3. 実行中のタスクを選択し、Copilot が実施した作業を確認します。次のような操作が表示されます。
   - リポジトリからコードを checkout する。
   - Copilot の作業環境を作成する。
   - MCP server を設定する。
   - 割り当てられたタスクを完了するために実施した各種作業。

> [!NOTE]
> 表示される手順は、Copilot の作業状態や採用した方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。PR と変更されたファイルを確認して、進行状況を監視できます。

## Cloud agent の作業を調整する

現在の作業を確認したので、ハイ コントラスト mode に取り組んでいる Copilot に、ライト mode も追加するよう依頼します。

1. ハイ コントラスト mode の追加に関するセッションを選択します。Copilot が付けたタイトルや現在の作業状態によって、正確な表示は異なります。

   ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. Copilot がセットアップを終え、実装を始めるまで数分間セッションを確認します。次のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに、次の prompt を追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Agents ページで、Copilot の実行中セッションを調整するダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を確認し、作業に取り入れる様子を確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順が完了した後、新しい依頼が作業に取り入れられます。

今回も完了まで数分かかるため、ここまでに学んだ内容を振り返る時間にできます。

## まとめと次のステップ

Copilot agents ページを使い、GitHub Copilot cloud agent のタスクを監視してガイドする方法を確認しました。この mission control では、実行中と完了済みのタスクを追跡し、作業内容をレビューし、進行中のタスクの範囲を変更したり追加のガイダンスを送ったりできます。

この演習では、次のことを学びました。

- mission control と agents ページで cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、次は[Copilot が作成したプル リクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
