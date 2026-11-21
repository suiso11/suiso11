# oh-my-posh #7992 — `POSH_STREAMING` で streaming を有効化

- PR: https://github.com/JanDeDobbeleer/oh-my-posh/pull/7992 （merged 2026-11-21）
- 関連 issue: https://github.com/JanDeDobbeleer/oh-my-posh/issues/7991
- 差分: 6 files, +203 / -4

## 背景

streaming はテーマ設定の `streaming` プロパティでしか有効にできなかった。bundled theme の
`pure` を使う場合、テーマを `export` してコピーを手で書き換え、そのコピーを保守し続ける必要がある。
環境変数は `POSH_DISABLE_STREAMING` という既存の逃げ道があるのに、有効化側には何もなかった。

## 設計判断

| 判断 | 理由 |
| --- | --- |
| 環境変数は `POSH_STREAMING`（ミリ秒） | 既存の `POSH_DISABLE_STREAMING` と同じ場所・同じ粒度。CLI フラグを増やすより、既に init スクリプトが読む環境変数の流儀に合わせる。 |
| 設定の `streaming` が常に優先 | テーマ側で明示した値が環境で上書きされると、テーマ作者の意図が壊れる。env は「未設定テーマのためのフォールバック」に限定。 |
| 未設定・非数値・0・負値は「無効」 | タイポで意図せず streaming が有効になるより、黙って無効のほうが安全。env は opt-in 専用。 |
| 解決は `newEngine` で 1 回だけ | セグメントごとに `Getenv` を呼ぶと同じ値を何度も取りに行く。engine に `envStreamingTimeout` として保持し、非 streaming のレンダーでは読まない。 |
| `Features()` 経由で有効化 | init スクリプト（pwsh / zsh / fish / cmd）は feature flag を見て streaming を組み立てるので、シェル側の分岐を足さずに全対応シェルへ届く。 |

## 実装

- `config.StreamingTimeout(env runtime.Environment) int` — `Streaming` → `POSH_STREAMING` → 0 の順で解決。`streamingEnabled` はこれが `> 0` かだけを見る。
- `prompt.Engine.envStreamingTimeout` — `newEngine` で `flags.Streaming` のときだけ解決。
- `segmentTimeout()` — 設定値が常に優先、なければ engine が保持した env 値。並列書き込み側の既存条件をここに集約。
- `website/docs/configuration/streaming.mdx` — bundled theme での使い方を追記。

## 検証

| やったこと | 何を保証するか |
| --- | --- |
| `go test ./...`（`src`） | 既存の挙動が壊れていない。 |
| `golangci-lint run ./config/... ./prompt/...` と `fieldalignment ./prompt/ ./config/` | lint / 構造体アラインメント。どちらもクリーン。 |
| `npm run build`（`website`） | ドキュメントのビルドが通る。 |
| `TestStreamingTimeout` | 値の解決そのもの: 未設定・0・負値・非数値・設定優先。 |
| `TestFeaturesStreaming` | env だけで feature flag が立つ／設定が勝つ／不正値では立たない。 |
| `TestStreamPrimary_StreamingEnvTimeout` | 実際の streaming 経路を `newEngine` から駆動。env 20ms + 200ms 遅延セグメントで placeholder が出る、設定 20 が env 500 に勝つ、env 未設定なら通常描画、非 streaming は env を無視する。 |
| 失敗確認 | `newEngine` の配線を外すと env ケースが落ちることを確認済み（テストが配線そのものを見ている）。 |

CI のバイナリサイズレポート: windows -41.3 KB、darwin / linux ±0。

## レビュー結果

- メンテナから "This is pure magic 🪄!" と Holopin バッジ。
- `@all-contributors` で code / doc として登録（#7995 で反映）。

## 次にやる

- #7990（nushell の streaming 対応）は今回の隣接領域。まず nushell 側の実装が要るので、動向を見てから docs の Shell support 表を更新する。
- `up for grabs` / `🐣 good first issue` ラベルは現在オープン 0 件。新着を週 1 回確認し、読んで理解できたものを 1 件ずつ拾う。
- 同じやり方（既存の逃げ道に合わせる、設定 > env、不正値は無効側、engine で 1 回解決）は他の設定項目にも流用できる。
