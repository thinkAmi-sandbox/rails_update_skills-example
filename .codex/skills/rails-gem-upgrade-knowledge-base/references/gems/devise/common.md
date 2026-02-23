# devise common

Devise 全般で共通して確認する論点。

## 共通調査ポイント

- Rails / Ruby サポート範囲（gemspec, CI, releases）
- `warden` や `responders` など関連依存の制約
- `config/initializers/devise.rb` の設定差分
- セッション管理、rememberable、confirmable、omniauth連携の影響

## ローカルコードで見やすい場所

- `config/initializers/devise.rb`（存在時）
- `config/routes.rb`
- `app/controllers/*`（custom sessions/registrations/passwords）
- `app/views/devise/*`（カスタムしている場合）

## 推奨検索クエリ（補助）

- `repo:heartcombo/devise rails support`
- `repo:heartcombo/devise ruby support`
- `repo:heartcombo/devise changelog`
- `repo:heartcombo/devise CI`

## 運用メモ

- 破壊的変更が増えた minor が出たら版ファイルを追加する。
- `index.md` は入口、詳細はこのファイルと版ファイルに分離する。
