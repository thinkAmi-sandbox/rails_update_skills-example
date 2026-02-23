# doorkeeper

## 概要

- OAuth 2 provider 実装で使われる gem。認可フロー・token 発行・routes/initializer への影響が大きい。
- Rails更新時は `doorkeeper` の Rails サポート範囲と関連拡張（OIDC 等）の整合性確認が重要。

## 調査時の読み順

1. `index.md`（本ファイル）
2. `common.md`（共通論点）
3. 必要時のみ版ファイル（例: `doorkeeper_5_6.md`）

## 共通調査ポイント

- Rails / Ruby サポート範囲
- token / grant flows への影響
- `config/initializers/doorkeeper.rb` の設定差分
- routes DSL / controller customization / extension gem（OIDC等）の整合性

## バージョン別ファイル一覧

- 現時点では版ファイルなし（`common.md` 中心で運用）

## 版ファイルを読む判断基準

- 特定 major/minor で破壊的変更や設定変更が増えた
- OIDC拡張との整合性を版ごとに分離したい
- `common.md` に差分が収まらない

## 推奨検索クエリ（issue / PR / CI）

- `repo:doorkeeper-gem/doorkeeper rails support`
- `repo:doorkeeper-gem/doorkeeper ruby support`
- `repo:doorkeeper-gem/doorkeeper CI rails`
- `repo:doorkeeper-gem/doorkeeper breaking change`

## 根拠の取り方（一次情報優先）

- releases / changelog / gemspec / CI / docs を優先する
- issue / PR は移行時の補足として使う
- 推測は `推測` と明記する

## 更新ルール（reference-author向け）

- 破壊的変更が増えたら `doorkeeper_<major>_<minor>.md` を追加する
- 追加時は `バージョン別ファイル一覧` と `版ファイルを読む判断基準` を更新する
