# Update Policy

reference更新の判断基準。

## いつ `index.md` だけ更新するか

- 推奨検索クエリの改善
- 共通調査ポイントの補足
- 版ファイル追加前の分割方針整理

## いつ版ファイルを追加するか

- 破壊的変更が増えた
- major/minor ごとの差分が `common.md` に収まらない
- `index.md` の説明だけでは読み分けが難しい

## いつ `split-versioned` を選ぶか

- 単一ファイル運用から版分割へ移行する必要がある
- ファイル肥大化で調査時の読みコストが高い

## 変更順序（依存を増やさないための固定ルール）

1. `contracts/*`
2. `templates/*`（必要時）
3. `gems/<gem>/...`
4. `gems-index.yaml`
5. `investigator` / `reference-author` の説明更新（必要時のみ）
