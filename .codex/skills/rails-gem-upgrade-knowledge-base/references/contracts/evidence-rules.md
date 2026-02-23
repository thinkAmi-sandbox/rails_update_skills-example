# Evidence Rules

`investigator` と `reference-author` が共有して守る根拠ルール。

## 優先原則

- 一次情報優先（公式repo, release notes, changelog, gemspec, CI）
- 二次情報は補助として使う
- 推測は `推測` と明記する

## 根拠の記録方法

- `根拠` セクションに URL または repo path を列挙する
- 何を裏付ける根拠かが分かる短い説明を添える
- 確認できていないものは `未確認項目` に残す

## 安全性

- secrets, tokens, keys, credentials の値を記載しない
- 個人アカウント固有情報を記載しない

## 不確実性の扱い

- 根拠が曖昧な主張は `要確認` とする
- 実装差分がプロジェクト依存のものは `プロジェクト依存` として分ける
