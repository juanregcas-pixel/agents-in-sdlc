---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードへのドキュメント追加、デザイン チームが改善を重ねられる関連ゲーム機能の作成、ハイ コントラストとライト mode の切り替えを含むアクセシビリティ機能を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、結果を改善します。

### シナリオ

生成 AI を使っても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が作成した提案を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期で、監視されずにタスクを実行するため、安全性を保つためのセキュリティ制限があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みアクセスは作業用ブランチ**のみ**に限定されます。
- Cloud agent は GitHub Actions 内で実行され、作業用の一時的な環境を作成します。
- GitHub Actions workflow は、人間が承認するまで実行されません。
- MCP server を含む[外部リソースへのアクセスは、既定では制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が作成した 1 つ目のプル リクエスト (PR)、コードへのドキュメント追加を確認します。GitHub.com の通常の PR 画面を使います。

> [!NOTE]
> PR の確認中に、ファイアウォールが GitHub Copilot をブロックしたという警告が表示されることがあります。Copilot は既定で外部 MCP server などへのアクセスが制限されているため、これは**想定どおり**です。必要に応じて、[Copilot cloud agent の firewall をカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プル リクエストの一覧を開きます。
3. **Add missing documentation**、または同様のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付きます。その場合は完了まで待ちます。数分かかる場合があるため、休憩したり、ここまでに学んだ内容を振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選択し、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc の doc comment など、更新されたコードやドキュメントを確認します。変更の詳細は実行ごとに異なります。

   変更を確認する際は、TSDoc の doc comment、TypeScript の規約、コメント ヘッダーに注目します。これらは演習 2 の最初に確認したカスタム instruction file によるものです。

6. 更新内容をレビューし問題がなければ、**Conversation** タブに戻り、下へスクロールします。
7. workflow の実行が承認待ちであることを示す表示を確認します。
8. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションで workflow がキューに追加されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プル リクエストで Copilot とやり取りする方法は一方通行ではありません。チーム メンバーと同様に PR のコメントやコードへの inline comment で Copilot をメンションできます。Copilot はコメントを受け取ると、変更に対応する新しいセッションを開始します。結果は確率的に変わるため、依頼文を厳密に指定することはできません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの機能を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc の doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. **@copilot** をユーザーと同じようにメンションし、生成されたドキュメントへの変更を依頼するコメントを追加します。上記の例や、コードベースに追加したいドキュメントに関する別の提案を使います。
2. **View Session** を選択し、Copilot が変更を行う様子を確認します。更新用の新しいセッションが開始されます。
3. **Back to pull request** を選択すると PR に戻れます。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が終わると、PR に新しい commit が表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

満足できるまで反復して改善できます。問題がなければ、draft PR をレビュー可能な状態に変更し、`main` ブランチにマージします。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page**、または同様のタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容を確認し問題がなければ、**Conversation** タブに戻り、下へスクロールします。
6. workflow の実行が承認待ちであることを示す表示を確認します。
7. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションで workflow がキューに追加されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動で試すこともできます。Codespace に移動し、ターミナルを開いて、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に指定して次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を作成しました。これまでと同様に、Copilot cloud agent に更新を依頼して反復できます。たとえば、表示する関連ゲームの数を変えたり、コメント ヘッダーや TSDoc の doc comment を追加したりできます。(この issue はカスタム instruction を更新する**前**に割り当てたことを思い出してください。) **Conversation** タブにコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントが実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト mode と、演習 4 で mission control から依頼したライト mode の両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website**、または同様のタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付きます。その場合は完了まで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 次の点に注意して実装を確認します。
   - mode を切り替える UI component。
   - ユーザー設定を保存する local storage の利用。
   - ハイ コントラスト mode とライト mode の CSS または styling の変更。
   - ARIA label、キーボード ナビゲーションなどのアクセシビリティ属性。
   - mode の切り替えを管理する JavaScript/TypeScript code。
6. 更新内容を確認し問題がなければ、**Conversation** タブに戻り、下へスクロールします。
7. workflow の実行が承認待ちであることを示す表示を確認します。
8. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションで workflow がキューに追加されたことを確認します。問題がなければ、単一 Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動テストできます。Copilot が作成したブランチ名を `<branch-name>` に指定して、Codespace のターミナルで次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   次にアプリケーションを起動し、ブラウザーでハイ コントラスト mode とライト mode の toggle を試します。ページを再読み込みした後も設定が保持されることを確認します。

アクセシビリティ カスタム エージェントが、アクセシビリティのベスト プラクティスに沿って Copilot の作業をガイドしたことを確認できます。アクセシビリティ上の懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** に更新を依頼します。

## 任意の演習 - さらに作業を委任する

Cloud agent を使うと、実際のバックログ項目を割り当てて、その間に別の作業を進められます。習慣として身に付けるため、リポジトリにいくつか issue を作成し、Copilot に割り当ててみましょう。たとえば次の作業があります。

- ゲーム詳細ページに backer の関心を登録するフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。各レッスンで、次のことを行いました。

- **リポジトリに含まれるカスタム instruction file を確認し**、cloud agent の出力に反映されることを後から確認できるようにしました。
- **issue を Copilot cloud agent に割り当て**、環境を設定し、計画を立て、非同期で作業する様子を確認しました。
- **アクセシビリティ用のカスタム エージェントを作成して使い**、ハイ コントラストとライト mode の toggle を追加しました。
- **Copilot agents ページを mission control として使い**、アクセシビリティ セッションを監視し、実行中に作業を調整しました。
- **cloud agent のプル リクエストをレビューして改善し**、`@copilot` に変更を依頼して workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに学びたい場合は、ほかのハーネスで今回の内容を発展させられます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat agent mode と MCP integration を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot mode、agent skill、カスタム QA agent、Playwright MCP、Agent Merge、cloud agent に戻る任意の `/delegate` bridge を使い、ターミナルからレビュー済みの変更を 2 つ作成します。

自分のリポジトリでは、次の作業も試してください。

- refactoring や test coverage の issue を cloud agent に割り当てる。
- 別の分野向けのカスタム エージェントを作成する。
- 別の stack 用に `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall の設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
