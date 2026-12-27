---
title: "レッスン 8 - 機能の PR の作成とマージ"
description: "フィルター機能、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルター機能の実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストを1つのブランチに保存しました。これらをまとめてレビューし、pull request を開きます。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスの管理を任せます。

> [!NOTE]
> 通常は、機能、指示の更新、スキルの更新、QA エージェントをいくつかの別々の PR に分けます。ワークショップを簡潔にするため、フィルター機能と品質ワークフロー全体を1つのセッションとブランチで進め、この PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge の概要と、マージのライフサイクルを自動化する仕組みを学びます。
- 機能全体の PR と検証の証拠を確認します。
- レビュー後に Agent Merge を許可し、PR のマージを確認します。

## シナリオ

フィルター機能のワークフロー全体を通じて、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys は、マージの承認を開発者の管理下に置きながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** を使うと、GitHub Copilot app で pull request をマージするまでの最終工程を自動化できます。有効にすると、アプリのセッションが pull request を読み取り、マージを妨げる問題に対処します。たとえば、失敗した継続的インテグレーション (CI) チェックを修正し、レビューコメントに対応し、必要に応じてリベースしてから、GitHub が許可次第 PR をマージします。バックグラウンドで動作し、アプリを再起動しても継続します。pull request がマージされると、自動的に無効になります。

ここまでは、自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せることもできますが、コード編集やマージには引き続き明示的な承認が必要です。マージを許可する前に、許可される操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが完了したので、Agent Merge に PR プロセスを管理させます。

1. agent picker で **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンの表示が **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの項目を選んだだけでは、処理は始まりません。

Agent Merge の処理が開始され、次の作業を行います。

- タイトルと説明を付けて pull request を作成します。
- Issue からセッションを開始した場合は、説明文の本文で関連する Issue を参照します。
- ターゲット ブランチに対してリベースを行うか、マージ競合に対処します。
- CI プロセスを監視し、すべてのチェックが成功することを確認します。
- 他の開発者や Copilot code review からのフィードバックがないか PR を監視し、コメントを解決するための更新を行います。
- すべてが成功した後、必要に応じて PR を自動的にマージします。

必要な条件がすべて満たされたら、Agent Merge に PR のマージも依頼します。

5. マージの許可を与える前に、PR の差分と検証の証拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが付いていることを確認します。
8. 次の prompt で、エージェントに明示的にマージを依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 進行状況を確認し、報告されたブロッカーを解決します。続行前に PR の状態が **Merged** であることを確認してください。マージ権限が有効になったことやエージェントの実行中であることだけでは、マージ完了の確認になりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行する前にブロッカーを解決してください。

## まとめと次のステップ

コードの生成、テストと検証、pull request のプロセスなど、開発プロセスの複数の部分を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge の概要と、マージのライフサイクルを自動化する仕組みを学びました。
- 機能全体の PR と検証の証拠を確認しました。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認しました。

次は、[既存のキャンバスを使用してトリアージキャンバスを作成します][next-lesson]。エージェントと一緒に作業を確認、計画、視覚化するための、さらに便利な方法を学びます。

## リソース

- [GitHub Copilot app で Issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
