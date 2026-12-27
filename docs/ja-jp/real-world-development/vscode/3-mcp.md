---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent mode でフィルタリング機能を作成しました。プル リクエストを開く前に、ブラウザーで実際に動作することを確認しましょう。アプリを手動で操作する代わりに、**Playwright MCP server** を接続して、Copilot に実際のブラウザーを操作させ、機能をテストしてもらいます。その後、ブランチを公開して PR を開きます。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP server で Copilot にツールを追加する方法を学びます。
- Playwright MCP server を workspace に追加します。
- Copilot に Playwright MCP server を使わせ、ブラウザーでフィルタリング機能を手動テストします。
- ブランチを公開し、フィルタリング作業のプル リクエストを開きます。

## Model Context Protocol (MCP) とは

Copilot がエディターの外にあるものを利用できると、Agent mode はさらに便利になります。Model Context Protocol (MCP) は、Copilot が外部のツールやサービスと通信するための標準的な方法です。

![Agent mode の内部と、コンテキスト、LLM、ツール (MCP server と VS Code 拡張機能が提供するツールを含む) との連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部ツールやサービスと通信できます。MCP を通じて最新情報にアクセスしたり、ユーザーに代わって操作したりできます。

エージェントは MCP server を介してツールやリソースにアクセスします。MCP server は、AI エージェントと外部ツールやサービスの間の通信を管理します (既存の API や NPM package などのローカル ツールを含みます)。各 MCP server は、エージェントが利用できるツールやリソースを提供します。

よく使われる MCP server には次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API へのアクセスを提供します。AI エージェントはリポジトリの作成や更新、issue とプル リクエストの管理などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。Web ページへの移動、フォーム入力、ボタンの選択などをエージェントが行えます。

さまざまなツールやリソースにアクセスできる MCP server がほかにもあります。GitHub はエコシステムの発見と貢献を促進するため、[MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP server はほかの依存関係と同じように扱います。使う前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討してください。信頼できる MCP server のみを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` ファイルで、この VS Code workspace で使える MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` server が設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` entry はプロジェクト template に含まれています。そのため、前の演習で Copilot は issue のバックログを読み取れました。これは [remote GitHub MCP server][remote-github-mcp-server] を使います。ローカルへのインストールは不要です。VS Code が HTTP 経由で接続し、Copilot が最初にツールを使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に、2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できるブラウザーを提供します。機能のテストに使えます。

1. `.vscode/mcp.json` で、`github` と並べて `playwright` entry を追加します。ファイルは次のようになります。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` server と異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は、Codespace にはブラウザーを表示するデスクトップがないため、Playwright が画面を表示せずに実行するよう指定します。

> [!NOTE]
> Tailspin Toys project は end-to-end test に Playwright を使っているため、通常は必要なブラウザーがすでにインストールされています。Copilot からブラウザーがないと報告された場合は、`npx playwright install chromium` を実行するよう依頼して、もう一度試します。

## Server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot が初めて server のツールを必要としたときに起動し、信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` entry の上に **Start** が表示されます。選択して server を起動し、設定が正しいことを確認します。
2. VS Code から server を信頼するか尋ねられたら、設定を確認して信頼することを選び、server を起動します。

手動での起動は任意です。省略した場合は、次の手順で Copilot が初めてツールを必要としたときに VS Code が server を起動し、信頼するか確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる実際のブラウザーを提供します。自分でアプリを操作しなくても、エージェントがページを開き、移動し、フィルターを適用し、結果を読み取って要約できます。会話を離れずに機能が想定どおり動作するか確認できます。

Playwright MCP server はスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。つまり、エージェントは button、link、list item など、ラベル付きの構造化された要素を使って判断します。支援技術と同じ情報を使うため、簡単な機能確認をアクセシビリティの簡易確認にも活用できます。

Server に接続し、アプリを起動した状態で、次のように Copilot にフィルタリング機能を試してもらいます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を介してブラウザーを起動し、各手順を実行して、結果を報告します。issue の受け入れ基準と照らしてレポートを確認します。問題があれば、プル リクエストを開く前に質問を続けるか、コードの修正を依頼します。

> [!NOTE]
> このテストを実行するには、アプリを `http://localhost:4321` で起動しておく必要があります。開発サーバーを停止した場合は、プロンプトを送信する前にもう一度起動してください。Copilot が初めて Playwright MCP server を使う際にブラウザーのダウンロードが必要になる場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して、もう一度試します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能が動作することを確認したので、チームがレビューできるようプル リクエスト (PR) を開きます。最初に `filtering-vscode` ブランチを公開します。

1. Codespace で **Source Control** パネルを開き、Copilot が変更した内容をレビューします。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを使って commit message を生成します。

   ![変更内容が表示された Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して、ブランチをリポジトリに push します。

## プル リクエストを作成する

github.com や GitHub command-line interface (CLI) など、PR を作成する方法はいくつかあります。GitHub Copilot を使っているので、関連 issue を見つけて紐付けた PR を作成するよう依頼します。

1. Copilot Chat パネルを開き、**New Chat** を選択して新しいセッションを開始します。
2. Copilot が GitHub ツールを使えるよう、agent ドロップダウンで **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を取得して操作を行うために求めた場合は **Continue** を選択します。GitHub ツールを初めて使う場合、GitHub の認証を求められることがあります。画面の案内に従って許可します。
5. Copilot が issue を検索し、正しいものを見つけて PR を作成する様子を確認します。
6. Copilot が作成したリンクを選択し、PR をレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP server で Copilot にツールを追加する方法を学びました。
- Playwright MCP server を workspace に追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリング作業のプル リクエストを開きました。

MCP server を使って機能を*テスト*しましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティ レビューなど、範囲を絞った作業を効率化する[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
