# <gem名>

## 概要

- このgemの役割:
- 影響範囲（高/中/低）:
- 初回調査時の注意:

## 調査時の読み順

1. `index.md`（本ファイル）
2. `common.md`（共通論点）
3. 必要に応じて版ファイル（例: `<gem>_<major>_<minor>.md`）

## 共通調査ポイント

- repo で見る場所:
- gemspec で確認する要件:
- CI で確認する軸（Ruby/Rails）:
- issue/PR で見たい論点:

## バージョン別ファイル一覧

- 現時点では版ファイルなし

## 版ファイルを読む判断基準

- 破壊的変更が多い major/minor がある
- `common.md` に差分を書き切れない
- 移行メモを版ごとに分離した方が読みやすい

## 推奨検索クエリ（issue / PR / CI）

- `"<gem>" rails support`
- `"<gem>" ruby support`
- `repo:<org>/<repo> CI ruby rails`
- `repo:<org>/<repo> breaking change`

## 根拠の取り方（一次情報優先）

- releases / changelog / gemspec / CI を優先
- issue / PR は補足に使う
- 推測は `推測` と明記する

## 更新ルール（reference-author向け）

- 版差分が増えたら `*_major_minor.md` を追加する
- 追加時は `バージョン別ファイル一覧` と `版ファイルを読む判断基準` を更新する
