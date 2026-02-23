# rails

## 概要

- Rails本体。アプリ全体の互換性・初期化・middleware・routes・Active Record など広範囲に影響する。
- 調査時は Ruby / Rails / 関連認証gem（devise, doorkeeper 等）の整合性を最優先で確認する。

## 調査時の読み順

1. `index.md`（本ファイル）
2. `common.md`（Rails共通の調査観点）
3. 対象候補に応じた版ファイル（例: `rails_7_0.md`, `rails_7_1.md`, `rails_7_2.md`）

## 共通調査ポイント

- 公式 release notes / upgrade guide / changelog の有無
- Ruby サポート範囲
- app defaults / framework defaults の変更点
- deprecation / initializer / config の変更点
- CI matrix や gemspec のサポート軸

## バージョン別ファイル一覧

- `rails_7_0.md`
- `rails_7_1.md`
- `rails_7_2.md`

## 版ファイルを読む判断基準

- 目標Rails候補が `7.0` / `7.1` / `7.2` を含む
- 中継アップグレードを検討する
- 破壊的変更や config defaults の差分を版ごとに確認したい

## 推奨検索クエリ（issue / PR / CI）

- `repo:rails/rails 7.0 release notes`
- `repo:rails/rails 7.1 release notes`
- `repo:rails/rails 7.2 release notes`
- `repo:rails/rails deprecation`
- `repo:rails/rails ci ruby`

## 根拠の取り方（一次情報優先）

- Rails公式の release notes / guides / changelog を優先する
- issue / PR は背景や移行例の補足に使う
- 推測は `推測` と明記する

## 更新ルール（reference-author向け）

- 新しい major/minor を調査対象に含める場合は `rails_<major>_<minor>.md` を追加する
- 追加時は `バージョン別ファイル一覧` と `版ファイルを読む判断基準` を更新する
- Rails共通の論点は `common.md` に寄せ、版固有差分は版ファイルへ寄せる
