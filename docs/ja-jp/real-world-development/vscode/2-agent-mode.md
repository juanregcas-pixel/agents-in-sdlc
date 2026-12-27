---
title: "演習 2 - Copilot Agent mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの単純な更新でも、通常は複数のファイルを変更し、テストなどの作業を実行する必要があります。開発者は通常、必要なファイルを探し、変更し、テストを実行し、問題をデバッグし、変更漏れがあったファイルを見つけて、さらに更新します。作業は次々に続きます。

こうした作業には Copilot Agent mode が役立ちます。

Copilot Agent mode は IDE 内でより自律的に動作します。開発者と同様に、既存のプロジェクト構造を調べ、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent mode でサイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに設計されています。Agent mode は IDE 内で動作し、すばやくフィードバックを得ながらやり取りできます。Cloud agent はチームの開発者のように非同期で作業し、issue とプル リクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent mode がプロジェクトを調査し、関連ファイルを特定して、複数のファイルにまたがる変更を行う方法。
- GitHub Copilot Agent mode で UI とデータ レイヤーにまたがる機能を実装する方法。
- コードベースにマージする前に、Copilot Agent mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたので、カテゴリや出版社で絞り込めるようにします。前の演習では publishers helper を追加しました。Copilot Agent mode を使って、残りのデータ レイヤー、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を始める前に、Tailspin Toys の Web サイトを確認し、現在の機能を把握します。

この Web サイトは、開発者をテーマにしたボード ゲーム向けのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。これは、ビルド時にページを静的 HTML としてレンダリングする単一の Astro app です。ページは frontmatter で Drizzle ORM を通じてローカル SQLite データベースを直接検索します。別の backend API や client-side UI framework はありません。再利用可能なデータ アクセス helper は `src/lib/` にあり、インタラクティブな動作には標準 DOM API を使う小さな範囲限定の Astro `<script>` を使います。

### Web サイトを起動する

`npm run dev` タスクを使うと、単一の Astro 開発サーバーを起動できます。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習の後、`main` にいるはずです。
2. Codespace で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` をブラウザー ウィンドウで開くか尋ねるダイアログが表示されたら、**x** を選択して閉じます。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択し、Web サイトを開きます。

> [!NOTE]
> Codespace では、Codespace ターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホーム ページ**: ボード ゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、出版社、カテゴリなどの詳しい情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。mode と model の選択は演習ごとに異なります。関係する手順で説明します。

Web サイトは動作していますが、新しい機能を追加して強化しましょう。まず、バックログを確認します。template からプロジェクトを設定すると issue のバックログが自動的に作成されています。GitHub Copilot に項目を表示してもらいます。

1. Chat ビューの agent ドロップダウンから **Agent** を選択します。Agent は複数のファイルにまたがる変更を自律的に計画・実装し、terminal command やツールを実行します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 使用可能な model の一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定の model を推奨していません。ワークショップの作成時には Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案が比較的一貫し、学習しやすくなることを期待しています。ただし、LLM は確率的に動作するため、ワークショップの説明と異なる提案が表示される場合があります。これは想定どおりです。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP command を使うことがありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示する command を実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーに最も役立つと判断した順に、項目を優先付けしたことを確認できます。

## Instruction file を確認する

Copilot にコードを生成してもらう前に、作業のコンテキストを渡す instruction file を確認します。Web サイトの機能追加の方法を説明する [user interface (UI)][ui-instructions] ファイルを使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の進め方に関するガイダンスを確認します。次の内容があります。
   - アーキテクチャの概要。
   - component の設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル種別ごとの instruction へのリンク。

> [!TIP]
> Instruction file からほかの instruction file やプロジェクトのファイルを参照できます。パスは instruction file からの相対パスです。これにより再利用しやすくなり、複雑な instruction を小さな単位に分け、Copilot に例や template を提示できます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つを更新する必要があります。

- データ レイヤー (`src/lib/`) の残りのフィルタリング ロジックを追加または調整する。
- フィルタリングの動作をテストする test を追加または更新する。
- ゲーム一覧ページを更新してフィルタリング UI を追加する。

さらに、コードベースにマージする前にテストを実行し、成功することを確認する必要があります。Copilot Agent mode にこれらの作業を依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、instruction file を追加します。

   ![UI instruction file の選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. model が引き続き **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関係するファイルを探す様子を確認します。データ レイヤー helper、UI、test を見つけてから、ファイルの変更と test の実行を始めます。

   ![Copilot がプロジェクト ファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更して test を実行します。タスクとコードベースの複雑さによっては数分かかる場合があります。作業中にコード エディターに **Keep** と **Undo** が表示されることがあります。処理中に選択する必要はありません。Copilot の完了後、すべての変更に対して **Keep** または **Undo** を選択できます。

7. Copilot に求められたら **Continue** を選択して test を実行します。

   ![Copilot Chat ペインで test の実行許可を求めるダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり test が失敗したりすることがあります。問題ありません。Copilot はタスクが完了しエラーが検出されなくなるまで、コード生成と test を繰り返します。

   ![Copilot Agent mode の Chat セッションが完了した状態を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを起動しているブラウザーに戻り、新しい機能を試します。
11. すべてが動作することを確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent mode を使い、Tailspin Toys の Web サイトに新しい機能を追加しました。次の方法を学びました。

- Copilot Agent mode で UI とデータ レイヤーにまたがる新機能を実装する。
- Copilot Agent mode でプロジェクトを調査し、関連ファイルを見つけ、連携した変更を行う。
- コードベースにマージする前に、Copilot Agent mode が生成した変更と test をレビューする。

次は、[Playwright MCP server で機能をテストし][next-lesson]、プル リクエストを開きます。

### 追加の演習 - ページネーションを実装する

ゲームの一覧が増えたら、ページネーションが必要になります。この演習で学んだことを活用して、Copilot にサイトのページネーションを依頼します。次の点を検討してください。

- 既存の instruction file を含む、既存のベスト プラクティスに従います。
- ページサイズをユーザーが選択できるようにするか、固定値にするかなど、ページネーションの方法を決めます。
- 希望する実装に必要なガイダンスを、プロンプトで Copilot に伝えます。
- Copilot に変更を依頼したり、コンテキストを追加したりして、何度か調整する場合があります。これは通常の作業方法です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの機能と使いどころ][choose-mode]
- [VS Code の Agent mode][vs-code-agent-mode]

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
