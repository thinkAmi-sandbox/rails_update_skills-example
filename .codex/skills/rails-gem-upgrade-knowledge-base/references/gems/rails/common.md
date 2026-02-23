# rails common

Rails全般で共通して確認する論点（版固有差分は `rails_<major>_<minor>.md` に分離）。

## 共通調査ポイント

- Ruby / Bundler の前提要件
- `config.load_defaults` / framework defaults の差分
- deprecation 警告の扱い
- initializer 互換性
- `config/application.rb`, `config/environments/*` の設定差分
- Active Record / Action Pack / Active Support 由来の影響範囲

## ローカルコードで見やすい場所

- `config/application.rb`
- `config/environments/*.rb`
- `config/initializers/*`
- `config/routes.rb`
- `app/controllers/*`
- `app/models/*`

## 推奨検索クエリ（補助）

- `repo:rails/rails upgrade guide`
- `repo:rails/rails release notes`
- `repo:rails/rails deprecation <feature>`

## 運用メモ

- Railsの詳細差分は版ファイルを優先して読む。
- 本ファイルは「毎回見る共通観点」のみに限定する。
