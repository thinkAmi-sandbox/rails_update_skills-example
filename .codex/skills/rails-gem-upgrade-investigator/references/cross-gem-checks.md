# Cross Gem Checks

複数gemを同時に調査する際の横断整理観点。

## 1. 依存方向の確認

- `rails` の更新が `devise` / `doorkeeper` のサポート範囲に収まるか。
- `ruby` バージョン要件が gem ごとに衝突しないか。
- 関連 gem（例: `warden`, `rack`, `responders` など）が間接的に制約にならないか。

## 2. 変更点の発生箇所

- `config/initializers/*`
- `config/routes.rb`
- 認証/認可フローのコントローラ・middleware
- token / session / callback 周辺

## 3. 更新順の決め方（初期指針）

- 互換性の土台になる `rails` / `ruby` 制約を先に確認する。
- `devise` / `doorkeeper` は `rails` 候補との整合性を見て順序を決める。
- 互換性不確定なら「同時更新候補」ではなく「保留」にする。

## 4. 横断サマリに必ず残すもの

- 推奨更新順と理由
- 同時更新が必要/推奨な組み合わせ
- 追加調査項目（不足している一次情報）
- 手動検証で重点的に見るフロー（ログイン、認可、token発行など）

## 5. 境界

- 最終的な version bump 実装や lockfile 更新はこのスキルの責務外。
- knowledge-base 追記は `rails-gem-upgrade-reference-author` の責務。
