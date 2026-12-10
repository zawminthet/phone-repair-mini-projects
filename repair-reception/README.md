# Zaw スマホ修理ラボ — 修理受付ページ（HTML）

HTML だけで作った、スマホ修理の受付ページです。

メインプロジェクト「Phone Repair Training Platform」の準備として作成したミニプロジェクトです。

> ※ 学習用の架空サイトです。実際の修理受付は行っていません。

## 目的

- header・nav・main・section・article・footer を使い、意味が伝わる HTML 構造を作る
- 入力内容に合わせて、フォームの入力部品（radio / select / checkbox / textarea / text / email / tel）を使い分ける
- ブラウザ側の入力チェック（required / type / pattern / maxlength）の動きを確認する

## 主な機能

| セクション | 内容 | 主な要素 |
|---|---|---|
| ナビゲーション | メニューから各セクションへ移動 | `nav`、`a href="#…"` と `id` |
| サービス | 4つの症状をカードで紹介 | `section`、`article`、`h3` |
| 修理の流れ | 受付 → 診断 → 見積もり → 修理 → お渡し | `ol`、`li` |
| 修理受付 | OS・ブランド・機種・症状・詳細・連絡先を入力するフォーム | `form`、`fieldset`、`legend`、`label` |

## 画面

### ページ上部（サイト名・ナビゲーション・サービス）

![ページ上部：サイト名、ナビゲーション、見出し、4つのサービス](screenshots/01-top.png)

### 修理の流れと修理受付フォーム

![修理の流れ（番号付きリスト）と修理受付フォーム](screenshots/02-flow-form.png)

## 使用技術・ツール

- HTML5（CSS・JavaScript・PHP はまだ使っていません）
- VS Code / Live Server
- Git / GitHub
- W3C Nu Html Checker
- Chrome DevTools（Network タブ）

## ページ構成

```
body
├── header … サイト名 + nav
├── main
│   ├── h1 + 説明文
│   ├── section#services … article × 4
│   ├── section#flow … ol（5つの手順）
│   └── section#reception … form
└── footer
```

## フォームの設計

| 項目 | 入力部品 | name | 理由 |
|---|---|---|---|
| OS | radio | `os` | 1つだけ選ぶため |
| ブランド | select | `brand` | 選択肢から1つ選ぶため |
| 機種 | select + optgroup | `model` | ブランドごとにまとめて見やすくするため |
| 症状 | checkbox | `symptoms[]` | 複数選べるため（`[]` で PHP が配列として受け取れる） |
| 症状の詳細 | textarea | `details` | 長い文章を書くため（500文字まで） |
| 名前 / メール / 電話 | text / email / tel | `customer_name` / `email` / `phone` | 種類に合った入力チェックとオートフィルのため |

## テスト

| # | テスト内容 | 期待する結果 | 結果 |
|---|---|---|---|
| 1 | 何も入力せずに送信 | 最初の必須項目（OS）でメッセージが出て、送信されない | ✅ |
| 2 | 必須項目を入力して送信 | POST で送信される（Live Server は POST を受け付けないため HTTP 405）。DevTools の Payload で送信データを確認 | ✅ |
| 3 | メールアドレスに「abc」を入力 | 「@」がないというメッセージが出る | ✅ |
| 4 | 電話番号に「123」を入力 | 形式エラーと title のヒントが出る | ✅ |
| 5 | W3C Nu Html Checker | エラー・警告 0 | ✅ |

### テストのスクリーンショット

**テスト1：何も入力せずに送信** — 最初の必須項目（OS）でメッセージが表示される

![何も入力せずに送信したときの必須メッセージ](screenshots/03-required.png)

**テスト2：DevTools の Payload** — `name` と `value` の組み合わせで、POST で送信されている

![DevTools の Network タブで確認した Payload（Form data）](screenshots/04-payload.png)

**テスト5：W3C Nu Html Checker** — エラー・警告 0

![W3C Nu Html Checker の結果：エラー・警告なし](screenshots/05-w3c.png)

## セキュリティで考えたこと

- 名前・メール・電話番号が URL に表示されないように、`method="post"` で送信する
- ブラウザ側の入力チェックは DevTools などで回避できるため、PHP を追加するときにサーバー側でも検証する
- POST だけでは通信は暗号化されないため、公開するときは HTTPS が必要

## 開発の流れ（Git コミット）

| コミット | 内容 |
|---|---|
| `ab6e78a` | ページの骨組み（header / nav / main / footer） |
| `0c0e47c` | サービスカード × 4 |
| `33f67f0` | 修理の流れ（ol） |
| `a2979a3` | 修理受付フォーム |

## 学んだこと

- 順番に意味がある「修理の流れ」には `ol`、順番に意味がないメニューには `ul` を使うように、内容に合わせて要素を選ぶこと
- フォームでは `name` と `value` が送信データになり、画面に表示される `label` の文字は送信されないこと（DevTools の Payload で確認しました）。また、チェックしていない checkbox は送信されないこと
- `method="post"` を使うとデータが URL に表示されないこと。また、`required`・`type="email"`・`pattern` のようなブラウザ側のチェックは便利だが、それだけでは安全ではないこと
- Git の `status → diff → add → commit → push` の流れで、機能ごとにコミットすること

## 苦労した点と解決方法

- **サービスカードのタグの位置を間違えた**：4つ目のカードで改行を忘れ、`<article>音が出ない</article>` という1行になり、`<p>` が `article` の外に出てしまいました。1行ずつ確認して原因を見つけ、間違えた2行を削除して書き直しました。
- **貼り付けたコードのインデントがずれた**：フォームを貼り付けたとき、1行目だけスペースが32個になりました。Enter キーで VS Code が自動で入れたスペースと、コードのスペースが重なったことが原因だと分かり、余分なスペースを削除しました。
- **`git add` を忘れてコミットした**：「no changes added to commit」と表示されたため、`git status` で状態を確認し、`git add` してからコミットし直しました。

## 今後の改善

- CSS：レイアウトの調整とスマホ対応（Phase 3）
- JavaScript：選んだブランドに合わせて機種を絞り込む（`data-brand` を使用）（Phase 4）
- PHP：フォームの受信とサーバー側の入力チェック（Phase 5）
- MySQL：受付データの保存（Phase 6〜7）

## メインプロジェクトとのつながり

このフォームの「OS → ブランド → 機種」の順番は、メインプロジェクトのデータ構造（OS → Brand → Model）と同じ考え方です。

また、4つの症状は、メインプロジェクトのトラブルシューティング機能につながります。