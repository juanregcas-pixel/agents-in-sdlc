---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム エージェント][previous-lesson] |
|:--|

GitHub Copilot を agent mode にすると、コードベースを調査し、変更を提案し、ファイルを編集してコマンドを実行します。VS Code の Copilot Chat では、すべてのツール呼び出しとファイル編集がリアルタイムで表示されます。各差分をその場でレビューし、変更ごとに適用または取り消しを選び、エディターを離れずに追加の prompt で会話を調整できます。

この演習では、次のことを行います。

- アクセシビリティ エージェントの作業をリアルタイムで監視します。
- 提案されたファイル編集をレビューして適用します。
- セッションの途中でエージェントにライト mode の toggle を追加するよう依頼します。

## シナリオ

[演習 4][previous-lesson] で使ったアクセシビリティ カスタム エージェントが、ハイ コントラスト mode を実装しています。作業中にデザイン チームから追加の依頼がありました。既定のテーマが暗すぎると感じるユーザー向けにライト mode の toggle も追加したいとのことです。新しい会話を始めるのではなく、既存のセッションに依頼して作業を拡張します。

## Copilot の進行状況を監視する

Copilot Chat ビューには、エージェントが調査したファイル、実行したコマンド、提案した編集など、各作業が表示されます。ファイル編集は差分と **Keep** / **Undo** の操作とともにチャット内に表示されます。

1. 演習 4 で使用した Copilot Chat ビューに戻ります。
2. エージェントの作業中にチャットをスクロールし、ツール呼び出しを確認します。ファイルの読み取りや編集、実行を求められる terminal command が表示されます。
3. エージェントがファイル編集を提案すると、差分がその場に表示されます。
   - **Keep** を選択して変更を適用します。
   - **Undo** を選択して変更を取り消し、エージェントに別の方法を試してもらいます。
4. チャット上部の **Files changed** を開くと、セッション中にエージェントが変更したファイル全体を確認できます。

> [!NOTE]
> terminal command の実行などに権限が必要な場合、エージェントは一時停止して **Allow** を求めます。許可する前にコマンドを確認してください。

5. エージェントがハイ コントラスト mode の実装を終えるまで待ちます。変更内容をまとめた最終メッセージが表示されます。

## ライト mode を追加するようエージェントに依頼する

ハイ コントラスト mode ができたので、同じ会話でライト mode の toggle を追加します。同じチャット セッションを続けると、エージェントは前の作業で触れた component、styling の方法、設定を local storage に保存する方法などのコンテキストを維持できます。

1. Copilot Chat の入力欄に次の follow-up prompt を送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントは前の変更を確認し、ライト mode の追加を提案します。
3. ハイ コントラスト mode のときと同様に、新しい編集を確認し、差分ごとに **Keep** または **Undo** を選択します。
4. エージェントの方針が希望と異なる場合 (たとえば toggle UI を望まない方法で refactor しようとする場合) は、チャット入力欄の横にある **Stop** ボタンで停止し、意図を説明する follow-up message を送信します。

> [!TIP]
> 進行中のセッションを調整すると、最初からやり直すより短時間で済みます。follow-up prompt で調整を依頼できます (「CSS を簡潔にして、selector を重複させず CSS variable を使う」)、方向を修正できます (「3 つ目の toggle は追加せず、既存の設定パネルにライト mode を統合する」)、範囲を広げられます (「両方の toggle にキーボード ショートカットも追加する」)。

## 変更内容をレビューする

commit する前に、エージェントが変更したすべての内容を確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更されたファイルの一覧を確認します。Astro component、style、関連 test などが更新されています。
3. 変更されたファイルをいくつか開き、差分を確認します。カスタム エージェントのアクセシビリティ パターンが反映されていることを確認します。ARIA 属性、キーボード ナビゲーション、semantic HTML、local storage による設定保存などが対象です。
4. 問題がなければ、Source Control パネルから変更を stage して commit します。次の[レッスン][next-lesson]で公開します。

## まとめと次のステップ

Copilot Chat agent mode を使い、セッションの進行状況を監視して調整しました。ファイル編集を確認し、個別に適用または取り消し、コンテキストを失わずに follow-up prompt で作業を拡張しました。

このレッスンでは、次のことを学びました。

- エージェントの作業をリアルタイムで監視する。
- 個々のファイル編集を適用または取り消す。
- follow-up prompt を使って進行中のセッションを調整する。

次の[レッスン][next-lesson]では、アクセシビリティ作業をプル リクエストとして公開し、このラボでローカル カスタム エージェントが行った変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode を使う][agent-mode]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
