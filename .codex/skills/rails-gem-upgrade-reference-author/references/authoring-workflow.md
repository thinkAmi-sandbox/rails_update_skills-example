# Authoring Workflow

`rails-gem-upgrade-reference-author` の作業順序。

## 1. 契約確認

- `rails-gem-upgrade-knowledge-base/references/contracts/*` を先に読む。
- 特に `gem-index-format.md`, `gem-version-file-format.md`, `evidence-rules.md` は必須。

## 2. 登録状況確認

- `gems-index.yaml` を読み、対象gemの有無を確認する。
- 無ければ新規追加 (`create`)。
- あれば `update` または `split-versioned` を選ぶ。

## 3. テンプレート経由で下書き作成

- `index.md` は `gem-index-template.md` を使う。
- 版ファイルは `gem-version-template.md` を使う。
- `common.md` は軽量メモとして作る（契約外だが推奨見出しを揃える）。

## 4. 一次情報収集

- 公式repo / releases / changelog / gemspec / CI を優先する。
- issue / PR は破壊的変更の補足と移行例の確認に使う。

## 5. `index.md` 更新

- `バージョン別ファイル一覧`
- `版ファイルを読む判断基準`
- `推奨検索クエリ`
- `更新ルール`

を忘れず更新する。

## 6. `gems-index.yaml` 更新

- `entrypoint`
- `layout`
- `notes`（任意）

を整合させる。

## 7. 品質チェック

- 見出し順序
- 根拠の有無
- 未確認項目の明示
- secrets 非記載
