---
title: "演習 1 - カスタム instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使って作業するときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを確実に利用できるようにします。[instruction file][instruction-files] を使うとガイダンスを伝えられるため、Copilot は必要なことだけでなく、その進め方も理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位で適用される instruction file により、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、ここではプロンプトの実行前後を比べません。Copilot cloud agent は GitHub issue を使って非同期で作業するため、リアルタイムの比較が難しいからです。このハーネスの後半で cloud agent が作成したプル リクエストをレビューする際に、instruction file の影響を確認できます。

## Instruction file

### シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にする必要があります。
- ドキュメントは TSDoc の doc comment としてコードに追加します。
- 各ファイルの先頭に、そのファイルの機能を説明するコメント ブロックを追加します。

instruction file を使うことで、これらのプラクティスに沿って作業するための情報を Copilot に提供できます。

### カスタム instruction

カスタム instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を理解させることができます。関連性の高い提案やコード スニペットを引き出すのに役立ちます。好みのコーディング規約、使用するライブラリ、含めたいコメントの種類などを指定できます。リポジトリ全体向けにも、特定のファイル種別向けにも instruction を作成できます。

instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。使用する技術スタック、開発中のものの概要、ベスト プラクティス、その他の全体的なガイダンスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語や、UI component の作成、unit test の追加などの作業向けにガイドラインを提供します。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使用されます。コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と `applyTo` frontmatter がある `*.instructions.md` ファイルをどちらも使用します。
>
> Copilot は [ほかの標準を使った instruction file][custom-instructions-support] もサポートしており、AGENTS.md や CLAUDE.md ファイルも利用できます。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく説明することは、ワークショップの範囲外です。ただし、サンプル プロジェクトの例は代表的な方法を示しています。大まかには、次のようにします。

- `copilot-instructions.md` では、開発中のものの説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスを扱います。
- `*.instructions.md` ファイルは、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスク向けの具体的な instruction に使います。
- 自然な言葉で明確にガイダンスを記述し、コードの望ましい例と望ましくない例の両方を示します。

instruction file の作成方法にも、AI の使い方にも、唯一の正解はありません。試行錯誤しながらプロジェクトに適した方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトには、充実した instruction file のセットがあるべきです。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、多くのタスク向けのファイルがあります。
>
> Copilot は instruction file の生成も支援できます。各 surface で公開方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や、Copilot CLI の `/init` など)。現在の surface のレッスンで、関係する場面に案内があります。
>
> template や出発点を探していますか。instruction file、カスタム エージェント、そのほかのリソースが集まったリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

リポジトリに含まれる instruction file を読みます。中核となる `copilot-instructions.md` と、さまざまな作業向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の中にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、instruction の適用対象を決める glob (repo root からの相対パス) が設定されています。この例では `**/*.test.ts` に一致する TypeScript test ファイルが対象です。
5. このプロジェクトの unit test 作成に特化した instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾まで確認します。`unit-tests.instructions.md` など、ほかの instruction file やプロジェクト内のファイルへのリンクがあります。大きな instruction を小さく再利用しやすい単位に分け、Copilot に例を示せます。(ここにあるパスは repo root ではなく instruction file からの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

ここで行う編集は、コード内に TSDoc の doc comment とファイル レベルのコメント ヘッダーを追加する、プロジェクト全体向けのルールです。cloud agent は、このハーネスの後半で割り当てる issue に取り組むときにこのルールを読み込みます。

編集の前に作業用ブランチを作成します。cloud agent は issue の対象ブランチから instruction を読み込みますが、ここでは変更を整理して commit します。

1. Codespace のターミナルでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。コード提案を改善するため、リポジトリのコーディング標準を記載します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、ファイル コメント ヘッダーと TSDoc の doc comment を追加するよう、次の markdown 行を記載します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たとおり、instruction file はグローバル ガイダンス向けのリポジトリ レベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。いま追加した doc comment ルールのようなプロジェクト全体の標準を置く場所としては、リポジトリ レベルのファイルが適切です。

## instruction の更新を commit、push、merge する

Cloud agent は issue の対象ブランチから instruction file を読み込みます。次の演習で issue を Copilot に割り当てると、cloud agent は `main` からブランチを作成します。変更を利用できるようにするには、instruction を `main` にマージする必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを開いてマージします。次の演習で issue に取り組む際、cloud agent がこの instruction を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチの作成を省略して `main` に commit できます。実際のプロジェクトの進め方を反映するため、このレッスンではブランチを使っています。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの残りで cloud agent が作成するプル リクエストに、その標準が反映されます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム instruction をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
