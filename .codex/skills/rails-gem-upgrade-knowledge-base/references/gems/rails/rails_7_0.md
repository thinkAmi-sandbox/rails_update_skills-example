# rails 7.0

## この版の位置づけ

- 対象となる更新パス: Rails 6.x から 7.0 系への更新を検討するとき
- この版を分けた理由: major 更新で破壊的変更や設定差分が出やすいため

## 破壊的変更 / 移行注意点

- 公式 release notes / upgrade guide で 6.x -> 7.0 の breaking changes を要確認
- `config.load_defaults` 変更に伴う挙動差分を要確認
- 認証まわり（session/cookies/callback）に影響する middleware / defaults 変更を要確認

## 互換性メモ（Ruby / Rails / 関連gem）

- Ruby: 公式サポート範囲を一次情報で確認する
- Rails: 本ファイルは `7.0` 系のみ対象
- 関連gem: `devise`, `doorkeeper`, `warden`, `rack` 等の対応状況を要確認

## 調査ポイント（repo / issue / PR / CI / gemspec）

- repo / docs: Rails 7.0 release notes, upgrade guide
- issue / PR: 移行時に頻出する破壊的変更や deprecation 対応例
- CI: Rails 本体の CI 軸（参考）
- gemspec: アプリ側利用時は直接の根拠になりにくいが補足として確認可

## 推奨確認クエリ

- `repo:rails/rails 7.0 release notes`
- `repo:rails/rails 7.0 upgrade guide`
- `repo:heartcombo/devise rails 7.0 support`
- `repo:doorkeeper-gem/doorkeeper rails 7.0 support`

## 根拠（一次情報）

- TBD: Rails 7.0 release notes
- TBD: Rails 7.0 upgrade guide

## 未確認項目

- このプロジェクトの `config/initializers/*` への具体影響
- 認証/OIDCフローでの回帰リスク

## 更新日

- 2026-02-23
