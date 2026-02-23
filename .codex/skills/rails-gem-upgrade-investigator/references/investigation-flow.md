# Investigation Flow

このファイルは `rails-gem-upgrade-investigator` の共通調査フローを定義する。

## 1. 対象gemの確定

- `target_gems` 指定があればそれを優先する。
- 未指定時は `Gemfile` から `rails`, `devise`, `doorkeeper` を検出する。
- `Gemfile.lock` があれば現状版を補完する。

## 2. 共有ナレッジの入口解決

- `rails-gem-upgrade-knowledge-base/references/gems/gems-index.yaml` を読む。
- `gems.<gem>.entrypoint` を解決して `index.md` を読む。
- `gems-index.yaml` が使えない場合だけ `references/gems/<gem>/index.md` をフォールバックとして試す。

## 3. gem単位の読み分け

- `index.md` を必ず先に読む。
- `調査時の読み順` と `版ファイルを読む判断基準` に従う。
- 必要な `common.md` と `*_major_minor.md` のみ読む。
- 版ファイルが無い場合は `index.md` + `common.md` だけで進める。

## 4. プロジェクトローカル差分の確認

- `/.codex/upgrade-investigation/*.md` を読む（存在時）。
- ここではプロジェクト固有の初期化コード、認証フロー、CI制約を優先して拾う。

## 5. サマリ作成

- gem単位: 現状版/目標版（あれば）、注意点、互換性論点、追加調査項目。
- 横断: 更新順、相互依存、同時更新候補、後回し候補。
- 根拠: ローカルファイルと knowledge-base の参照先一覧。

## 6. 境界

- knowledge-base の更新はしない。
- 新規gemの再利用価値が高い場合は `rails-gem-upgrade-reference-author` を提案する。
