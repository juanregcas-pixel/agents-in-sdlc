---
title: "演習 1 - カスタム instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使って作業するときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを確実に伝えることが大切です。Copilot に特定のコンテキストを渡す方法はいくつかあります。重要な方法の 1 つが [instruction file][instruction-files] です。コード生成に関するガイダンスを伝えるために使います。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位で適用される instruction file を使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- 現在の instruction を使い、フィルタリング用の最初のデータ スライス (publishers helper) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に従う様子を確認します。
- instruction の更新とフィルタリングの最初のコードを `main` に commit し、次の演習で Copilot が更新したガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが、設定した標準と異なる場合があります。Copilot は確率的に動作します。この演習の目的は、instruction を更新した後の傾向の変化を確認することであり、出力を 1 文字単位で一致させることではありません。

## Instruction file

### シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にする必要があります。
- ドキュメントは TSDoc の doc comment としてコード内に追加する必要があります。
- 各ファイルの先頭には、そのファイルの役割を説明するコメント ブロックを追加する必要があります。

instruction file を使うことで、これらのプラクティスに沿ってタスクを行うための情報を Copilot に渡せます。

### カスタム instruction

カスタム instruction を使うと、コンテキストや設定を Copilot に渡せるため、コーディング スタイルや要件をより正確に理解させられます。関連性の高い提案やコード スニペットを引き出すのに役立つ強力な機能です。好みのコーディング規約、使用するライブラリ、含めたいコメントの種類などを指定できます。リポジトリ全体にも、特定のファイル種別にも instruction を作成できます。

instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。技術スタック、開発中のものの概要、ベスト プラクティスなど、ほとんどの Copilot Chat や CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語や、UI component の作成、unit test の追加などのタスクに関するガイドラインを提供します。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使用されます。コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と `applyTo` frontmatter がある `*.instructions.md` ファイルをどちらも使用します。
>
> Copilot は [ほかの標準を使った instruction file][custom-instructions-support] もサポートしており、AGENTS.md や CLAUDE.md ファイルも利用できます。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトに含まれる例は、代表的な方法を示しています。大まかには、次のようにします。

- `copilot-instructions.md` では、開発中のものの説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスを扱います。
- `*.instructions.md` ファイルは、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスク向けに具体的な instruction を提供します。
- 自然な言葉で明確なガイダンスを記述し、コードの望ましい例と望ましくない例の両方を示します。

instruction file の作成方法にも、AI の使い方にも、唯一の正解はありません。試行錯誤しながらプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトには、充実した instruction file のセットがあるべきです。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot は instruction file の生成も支援できます。各 surface で公開方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や、Copilot CLI の `/init` など)。現在の surface のレッスンで、関係がある場面に案内があります。
>
> テンプレートや出発点を探していますか。instruction file、カスタム エージェント、そのほかのリソースが集まったリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリに含まれる instruction file を読んでみましょう。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて中を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、instruction の適用対象を決める glob (repo root からの相対パス) が設定されています。この例では `**/*.test.ts` に一致する TypeScript test ファイルが対象です。
5. このプロジェクトの unit test 作成に特化した instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾まで確認します。`unit-tests.instructions.md` などの instruction file やプロジェクト内の既存ファイルへのリンクがあります。これにより、大きな instruction セットを小さく再利用しやすい単位に分け、Copilot が従う例を示せます。(ここに記載されているパスは repo root ではなく instruction file からの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ベスト プラクティスに沿って、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。mode と model の選択は演習ごとに異なります。関係する手順で説明します。

カスタム instruction の効果を見るため、まず現在の instruction を使ったプロンプトを送信します。次に instruction を更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で使ったエディター タブを閉じ、Copilot が必要なコンテキストだけを読み取れるようにします。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に知らせます。
3. Chat ビューの agent ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査してコードを更新します。helper と test の両方が変更されることがあります。
6. helper が型付き関数として提案され、最初の引数として `db` client を受け取り、型付き publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc の doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction を更新した後に一貫性が向上することが、この演習のポイントです。

## 新しいリポジトリ標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供するファイルです。コード提案の質を高めるため、リポジトリのコーディング標準を記録します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントに関するルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の markdown 行を追加して、ファイル コメント ヘッダーと TSDoc の doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たとおり、instruction file はグローバル ガイダンス向けのリポジトリ レベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。いま追加した doc comment ルールのようなプロジェクト全体に適用する標準は、リポジトリ レベルのファイルに置きます。

## プロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をリセットします。
2. `src/lib/publishers.ts` をもう一度開き、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 今度は提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準に従わせ、それを次の演習で使う実際のコードに適用できました。

## instruction を commit してブランチを push する

instruction file も、ほかのファイルと同様にソース管理します。変更を commit してリポジトリに push します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. 次のコマンドを実行して、instruction と helper の変更が存在することを確認します。

   ```bash
   git status
   ```

3. instruction の更新と helper の土台について Copilot が変更したすべてのファイルを stage し、commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチを push したので、バックログのドキュメント標準に関する issue をプル リクエストに関連付けます。手動でもできますが、GitHub ツールを使って Copilot に依頼します。issue を見つけ、issue をクローズする PR を作成してから、マージを依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、今回が初めてです。プロジェクトの template では GitHub のツールがあらかじめ workspace に接続されています。Copilot が初めてツールを使う際に VS Code から GitHub へのサインインを求められることがあります。表示される手順に従って許可してください。この接続の仕組み (Model Context Protocol) は後の演習で学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する issue を探し、現在のブランチから PR を作成して、instruction の更新と今後のフィルタリング作業に使う publishers helper の土台を説明するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探し、PR を作成します。
5. Copilot が GitHub 操作の **Allow** を求めたら、コマンドを確認して許可します。
6. PR が作成されたら、PR をマージしてローカル ブランチを `main` に戻すよう、次のプロンプトで依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作や shell command の実行を許可するよう求めたら、操作を確認して許可します。

GitHub Copilot の支援を使って、プル リクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- コード生成プロンプトを送り、*既存の* instruction で Copilot が何を生成するか確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、提案されたコードが新しい標準に従う様子を確認しました。
- instruction の更新と helper の土台を `main` に commit し、次の演習の準備をしました。

次は、Copilot がコードベース全体に新機能を追加するときに、[agent mode][next-lesson] で instruction を適用します。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム instruction をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
