# devise

## 概要

- Railsアプリの認証機能で広く使われる gem。
- Rails更新時に session/cookies/router/controller hooks などへ影響しやすい。

## 調査時の読み順

1. `index.md`（本ファイル）
2. `common.md`（共通論点）
3. 必要時のみ版ファイル（例: `devise_4_9.md`）

## 共通調査ポイント

- サポート Rails / Ruby 範囲
- `warden` / `responders` など関連依存の制約
- initializer 設定差分
- controller/view/helpers への影響

## バージョン別ファイル一覧

- 現時点では版ファイルなし（`common.md` 中心で運用）

## 版ファイルを読む判断基準

- 特定 major/minor で破壊的変更が増えた
- `common.md` に差分が収まらない
- 移行メモを版ごとに分離した方が読みやすい

## 推奨検索クエリ（issue / PR / CI）

- `repo:heartcombo/devise rails support`
- `repo:heartcombo/devise ruby support`
- `repo:heartcombo/devise CI rails`
- `repo:heartcombo/devise breaking change`

## 根拠の取り方（一次情報優先）

- releases / changelog / README / gemspec / CI を優先する
- issue / PR は補足として使う
- 推測は `推測` と明記する

## 更新ルール（reference-author向け）

- 破壊的変更が増えたら `devise_<major>_<minor>.md` を追加する
- 追加時は `バージョン別ファイル一覧` と `版ファイルを読む判断基準` を更新する
