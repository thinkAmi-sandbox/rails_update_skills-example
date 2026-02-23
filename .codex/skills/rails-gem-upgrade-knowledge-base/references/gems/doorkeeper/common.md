# doorkeeper common

Doorkeeper 全般で共通して確認する論点。

## 共通調査ポイント

- Rails / Ruby サポート範囲（gemspec, releases, CI）
- token endpoint / authorization endpoint の挙動差分
- `config/initializers/doorkeeper.rb` の設定差分
- routes DSL (`use_doorkeeper` 等) の互換性
- OIDC拡張（`doorkeeper-openid_connect` 等）利用時の整合性

## ローカルコードで見やすい場所

- `config/initializers/doorkeeper.rb`（存在時）
- `config/routes.rb`
- `app/controllers/*`（Doorkeeper拡張コントローラ）
- OIDC関連 initializer / routes（存在時）

## 推奨検索クエリ（補助）

- `repo:doorkeeper-gem/doorkeeper rails support`
- `repo:doorkeeper-gem/doorkeeper ruby support`
- `repo:doorkeeper-gem/doorkeeper changelog`
- `repo:doorkeeper-gem/doorkeeper CI`

## 運用メモ

- OIDC拡張利用時は `doorkeeper` 単体だけで判断しない。
- 版差分が増えたら版ファイルを追加し、`index.md` を入口のまま維持する。
