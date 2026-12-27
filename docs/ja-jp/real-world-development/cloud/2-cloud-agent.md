---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instruction][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残っている機能要求などがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に行えます。作業が完了すると、人間がレビューできる draft PR を作成します。手間のかかる作業を委任して開発プロセスを早め、開発者がより大きな課題に集中できるようにします。

この演習では、Copilot cloud agent を使って次のことを行います。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- 範囲を明確に定めた issue の重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した開発者は、ドキュメントが不足した状態でプロジェクトを残しました。まず、アプリケーションのすべての export 関数に TSDoc の doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、閲覧を続けられるようにします。洗練された実装ではなく、UX の受け入れテストに使えるものが必要です。この作業はブロッカーになっていますが、優先度がさらに高い issue もあります。

どちらも、優先順位が下がりやすい作業です。Copilot cloud agent に割り当てれば、開発者がほかの作業をしている間に非同期で取り組めます。その後、Copilot の作業をレビューして期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じように、バックグラウンドでタスクを実行できます。[GitHub issue を Copilot に割り当てる][assign-issue]など、複数の方法で作業を依頼できます。割り当てると、Copilot は進捗を記録する draft pull request を作成し、環境を設定してタスクに取り組みます。作業中でも完了後でも Copilot のセッションを確認できます。提案された解決策をレビューできる状態になると、プル リクエストで通知されます。

## 範囲を明確にした instruction の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見単純な作業も、詳しく見ると複雑な場合があります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instruction

前の演習では、カスタム instruction と Copilot をガイドする方法を学びました。カスタム instruction の演習を完了していれば、`.github/copilot-instructions.md` の動作を確認しています。まだの場合は、この機会に確認してください。cloud agent に作業を割り当てる前に、リポジトリに含まれる instruction file を読み取り専用で確認し、後から影響を確認できるようにします。

リポジトリの GitHub Web UI または、起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクションを確認し、特に TypeScript の規約と TSDoc の doc comment に関するガイダンスに注目します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter で、この instruction が `**/*.test.ts` に適用されることを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てます。作成されたプル リクエストでは、instruction file から TSDoc の doc comment、TypeScript の規約、コメント ヘッダーが適用されていることを確認してください。後の演習で PR をレビューするときにも説明します。

## Copilot cloud agent の開発環境を設定する

誰がコードを作る場合でも、環境の準備や、正しい状態にするためのセットアップ スクリプトが必要になることがあります。Copilot にタスクを割り当てる場合も同じです。cloud agent はソフトウェア エンジニアと同様に作業します。

Cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[セットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係を用意できます。このラボの流れを支えるため、設定は事前に追加されています。単一の Astro app に必要な Node.js、プロジェクト依存関係、end-to-end test 用のブラウザー、migration 済みで seed データのある SQLite database を利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 自分の手順に必要な最小限の権限を設定します。Copilot は操作に独自の token を使用します。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部としてリポジトリを clone する場合は `contents: read` 権限が必要です。手順で clone しない場合は、完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js (app 全体が Astro + Drizzle/libSQL になりました)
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

      # build と test に必要なデータがあるよう、ローカル SQLite database を migration して seed します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow ファイルと同じように見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という job が 1 つあります。Copilot がプル リクエストの作業を始める前に、この job が GitHub Actions で実行されます。
- `workflow_dispatch` trigger を使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに、ワークフローが成功するかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、情報が古い、またはまったくないプロジェクトは多くあります。この種の技術的負債は放置され、生産性を下げたり、コードベースの保守や新しい開発者の参加を難しくしたりします。Copilot はドキュメントの作成が得意なので、この作業は cloud agent に割り当てるのに適しています。バックグラウンドで必要なドキュメントを作成してもらい、後の演習でレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![issue を Copilot に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 作成されたプル リクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。新しい PR が表示されない場合は、少し待ってブラウザーを更新します。
12. 数分後、Copilot が todo list を作成したことを確認します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで数分かかることがあります。Copilot は環境を作成し (先ほどのワークフローを実行)、プロジェクトを分析して、問題に取り組む方法を決めています。

13. todo list と実行予定のタスクを確認します。
14. プル リクエストのタイムラインを下へスクロールし、Copilot が issue の作業を開始したことを確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が出るまで、ブラウザーのウィンドウを更新する必要がある場合があります。

16. 実行中のセッションをスクロールし、Copilot が問題に取り組む様子を確認します。コードと状態を調べ、計画を検討し、コードを作成する様子が表示されます。

完了まで数分かかることがあります。Copilot cloud agent の主な目的は、タスクを非同期で実行し、ほかの作業に集中できるようにすることです。この機能を活用し、もう 1 つの作業を cloud agent に依頼してから、アプリに機能を追加する作業に移ります。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の 1 つは作業を分担できることです。デザイン チーム向けの関連ゲーム機能は時間がかからないとしても、その時間をほかの作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. 空白の template を使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![issue を Copilot に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![Copilot が issue の作業中であることを目の絵文字で示す](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアのように動作するため、作業中ずっと監視する必要はありません。完了後にレビューできます。次は、カスタム エージェントの作成と使用を行います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使い、issue を Copilot に割り当てて非同期で作業させる方法を確認しました。cloud agent は技術的負債への対応、新機能の作成、別の framework からのコード移行などに使えます。

この演習では、次のことを学びました。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- 範囲を明確に定めた issue の重要性を理解する。
- issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントを作成して使います。[Copilot cloud agent は MCP server][cloud-agent-mcp] とカスタム instruction も利用できます。カスタム instruction は前のモジュールで扱いました。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
