# Source Priority

reference作成/更新時の根拠優先順位。

## 優先順位（高 -> 低）

1. 公式 repo の release notes / changelog / tags / docs
2. gemspec（依存要件・サポート範囲の手掛かり）
3. CI 設定（対応 Ruby/Rails の実態確認）
4. README / migration guide
5. Issue / PR（背景・移行例の補足）
6. Blog / third-party article（補助情報）

## ルール

- 互換性主張は可能な限り一次情報を付ける。
- 推測は `推測` と明記する。
- 二次情報だけで断定しない。
- 根拠不足なら `未確認項目` に残す。
