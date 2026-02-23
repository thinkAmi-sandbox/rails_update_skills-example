# gems-index.yaml Schema (v1)

`references/gems/gems-index.yaml` の最小スキーマ契約。

## 目的

- `investigator` / `reference-author` の両方が、gem固有referenceの入口を同じ方法で解決できるようにする。
- `index.md` の位置やレイアウト種別を明示する。

## 必須キー（v1）

- `schema_version`（整数）
- `gems`（map）
- `gems.<gem>.entrypoint`（文字列。`references/gems/` からの相対パス）
- `gems.<gem>.layout`（`single` または `versioned`）

## 任意キー（v1）

- `gems.<gem>.notes`（短い補足）

## 例

```yaml
schema_version: 1
gems:
  rails:
    entrypoint: rails/index.md
    layout: versioned
    notes: "Railsは版差分が大きいため版ファイルを使う"
```

## 解決ルール

- `entrypoint` は `references/gems/` を基準に解決する。
- `entrypoint` が壊れている場合、`investigator` は規約ベースのフォールバック（`<gem>/index.md`）を試してよい。
- `reference-author` は更新時に `entrypoint` と実ファイルを一致させる。
