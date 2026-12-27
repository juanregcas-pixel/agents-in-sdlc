---
title: "レッスン 5 - quality-checks skill のカスタマイズと使用"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、フィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、さまざまな作業があります。これまで、コードが動作することを手動で確認し、instruction file を使ってプロジェクトの標準に従わせてきました。テストや lint など、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

こうした作業には **agent skill** が適しています。Skill は、Copilot が作業を適切に実行する方法を理解するためのガイダンスを提供します。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果のレポート形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` skill を使っています。チームは結果を読みやすくするため、レポートを改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用可能なタスクの instruction、実行可能な script、補助 resource をまとめ、エージェントが必要に応じて読み込めるようにします。基本的には skill 名のフォルダーと、その中の `SKILL.md` ファイルで構成されます。Markdown ファイルには skill の名前と説明を定義する frontmatter、skill の概要、呼び出すべき状況のガイダンスを記載します。フォルダー内には、script やその他の resource を含むサブフォルダーを配置することもできます。

> [!NOTE]
> Skill に追加フォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

Skill は、チーム内で共有・再利用するためにプロジェクトの `.github/skills` フォルダーに配置するか、ユーザー用の `~/.copilot/skills` フォルダーに配置します。

## Skill を確認する

単体テスト、lint、型チェックを実行するために Tailspin Toys チームが作成した `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。description によって、Copilot が skill をいつ呼び出すか判断しやすくなります。
3. instruction を読み、テストと lint の手順を Copilot にどう案内するかを確認します。
4. Skill に **Results output formatting** セクションがまだないことを確認します。

## 変更前の skill を実行する

Copilot CLI から直接、または自然言語で依頼して skill を呼び出せます。skill に 3 つのチェックを実行してもらいます。

1. Interactive モードのフィルタリング会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されたレポートを確認します。

## レポートをカスタマイズする

どのチェックを実行したか、成功したか、ツールが実際にどのような結果を報告したかを示すレポートに改善しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイル末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

Copilot CLI は会話を再起動せずに、編集した skill を再読み込みできます。カスタマイズした skill を実行してみましょう。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと**同じプロンプト**を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- 単体テスト、lint、型チェックを実行する `quality-checks` skill を確認しました。
- 結果レポートの形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィルタリング機能の PR に含まれます。次は、[Playwright MCP server を通じて Copilot がサイトを直接操作できるようにします][next-lesson]。

## Skill の例をさらに見る

次のコミュニティの例は参考資料であり、追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
