# Gem Version File Format Contract

`references/gems/<gem>/<gem>_<major>_<minor>.md` に適用するフォーマット契約。

## 命名規則

- 形式: `<gem>_<major>_<minor>.md`
- 例: `rails_7_2.md`, `devise_4_9.md`
- patch単位の分割は原則禁止（必要時のみ例外）

## 必須見出し（固定順序）

1. `# <gem名> <major.minor>`
2. `## この版の位置づけ`
3. `## 破壊的変更 / 移行注意点`
4. `## 互換性メモ（Ruby / Rails / 関連gem）`
5. `## 調査ポイント（repo / issue / PR / CI / gemspec）`
6. `## 推奨確認クエリ`
7. `## 根拠（一次情報）`
8. `## 未確認項目`
9. `## 更新日`

## 記述ルール

- `破壊的変更 / 移行注意点` は、確認できた範囲で箇条書きにする。
- `互換性メモ` は断定できない場合に `推測` を明記する。
- `根拠` は URL か repo path を列挙する。
- `未確認項目` は空欄にせず、無ければ `なし` と書く。

## 禁止事項

- 根拠なしの断定
- secrets / tokens の記載
- `index.md` と重複する総論を大量に書くこと
