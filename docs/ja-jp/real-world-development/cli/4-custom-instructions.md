---
title: "レッスン 4 - カスタム instruction で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要がある場合は、そのガイダンスを Copilot が参照できるようにします。[instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。フィルタリング機能を実装したので、Copilot が使った instruction を確認し、ドキュメント標準を追加して、コードに適用しましょう。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file がエージェントに届く仕組みを確認します。
- コーディング標準が守られるよう、instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- コメントにはコードの内容を繰り返すのではなく、意図とわかりにくい判断の理由を記述します。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を付けます。該当する場合は、差し替え可能な `db` 引数についても記述します。
- 再利用可能な Astro コンポーネントには `Props` の仕様を記述し、関連するコードを変更した際はコメントを最新の状態に保ちます。
- 既存のフォーマットと lint のガイダンスを維持します。

instruction file を使うと、これらのプラクティスに沿って作業できるよう、Copilot に適切な情報を渡せます。

## instruction file

カスタム instruction を使うと、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件をより正確に理解させられます。プロジェクトで使うコーディング規約やライブラリ、コードに含めるコメントの種類などを指定できるため、より適切な提案やコードを引き出せます。リポジトリ全体に適用する instruction も、特定のファイル種別に適用するタスク レベルのコンテキストも作成できます。

instruction file には、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを記載します。

> [!NOTE]
> その他の instruction 形式や対応状況は、開発環境によって異なります。特定の形式に頼る前に、[カスタム instruction のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction file を確認する

プロジェクトには、すぐに試せる instruction file が用意されています。変更を加える前に、現在の内容を確認して影響を確かめましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディング ガイダンスを確認します。これらの instruction は、このリポジトリで Copilot と行うすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction が含まれています。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドには、instruction の適用対象を決める glob が設定されています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や既存のプロジェクト ファイルへのリンクを確認します。instruction のまとまりを小さく再利用しやすいファイルに分け、Copilot に参考となる例を示せます。

## instruction file を更新してチームのガイダンスを反映する

現在のファイルはよい出発点ですが、追加できる情報があります。中核となる `copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントが付くようにしましょう。

1. `.github/copilot-instructions.md` を開き、**Code formatting guidance** というセクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。instruction を保存したら、終了した会話を再開してフィルタリングのコンテキストを保ったまま、新しいガイダンスを適用します。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新したガイダンスを適用してもらいます。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認してください。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。このレッスンでは、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file がエージェントに届く仕組みを確認しました。
- コーディング標準を適用するため、instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、[再利用できる quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム instruction を追加する][instruction-files]
- [カスタム instruction のサポート][custom-instructions-support]
- [カスタム instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
