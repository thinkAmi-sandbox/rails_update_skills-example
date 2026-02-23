# Output Format

`rails-gem-upgrade-investigator` の出力フォーマット指針。

## 既定

- `output=stdout`
- `output=file` の場合はユーザー指定 `output_path` を使う（未指定なら提案してよい）

## 推奨章立て

1. 調査対象と前提
2. gem別サマリ
3. 横断サマリ（更新順・相互影響）
4. 追加調査項目（未確認）
5. 根拠一覧

## 2. gem別サマリの最小項目

- `gem`
- `current_version`（取得できた範囲）
- `target_version`（指定があれば）
- `主要な注意点`
- `互換性メモ`
- `影響が出やすい箇所（initializer/routes/認証フローなど）`
- `追加確認項目`
- `参照したknowledge-baseファイル`

## 3. 横断サマリの最小項目

- 推奨更新順（理由つき）
- 同時更新した方がよい組み合わせ
- 後回し候補
- CI/実行環境で先に確認すべき点
- 手動検証で重点的に見るフロー

## 出力時の注意

- 推測は `推測` と明記する。
- 根拠が弱いものは「要確認」に分類する。
- secrets や tokens の値を転記しない。
