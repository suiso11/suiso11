# honojs/node-server #432 — 型付き Blob の Content-Type が落ちるバグ

- PR: https://github.com/honojs/node-server/pull/432 （merged 2026-12-14, `main`）
- 差分: 3 files, +23 / -1（本体 +2 / -1、テスト +21）
- マージコミット: `3f42ffa`

## 背景

node-server の `Response` は、ネイティブ Response をまだ作らずに body を保持する軽量パス
（`cacheKey`）を持つ。body が Blob なら全部この軽量パスに乗っていた。軽量パスが headers を
返すときは `text/plain; charset=UTF-8` を既定値にするので、Blob の `type` は捨てられる。

```js
new Response(new Blob(['...'], { type: 'image/png' }))
// 修正前: content-type: text/plain; charset=UTF-8
```

ネイティブ Response は Blob の `type` を既定 Content-Type にする。つまり軽量パスだけが
プラットフォームの挙動から外れていた。

## 設計判断

| 判断 | 理由 |
| --- | --- |
| 軽量パスの対象を「type なし Blob」に限定 | type 付き Blob はネイティブ Response に渡せば既定 Content-Type が正しくなる。全 Blob をネイティブに回すと、無関係な type なし Blob の高速パスまで失う。 |
| ヘッダー生成側ではなくキャッシュ条件で直す | 問題は「Blob の type を見られない場所で body をキャッシュした」こと。content-type を推測して詰めるより、適用できるネイティブ側に 1 回渡すほうが分岐が増えない。 |
| 既存の高速パスは変更しない | string / Uint8Array / ReadableStream / type なし Blob の経路はそのまま。影響は type 付き Blob の応答だけに閉じる。 |

## 実装

- `src/response.ts` — 軽量パスの条件を `body instanceof Blob` から
  `body instanceof Blob && !body.type` に変更（+1 行とコメント）。
- `test/response.test.ts` — type 付き Blob は `cacheKey` を持たず content-type が `image/png` に
  なること、type なし Blob は軽量パスのままであることを検証。
- `test/listener.test.ts` — listener 経由で実際に送られる content-type と body を検証。

## 検証

| やったこと | 何を保証するか |
| --- | --- |
| `npx vitest run test/response.test.ts` | 30 passed。修正を外すと新しいテストが落ちることを確認済み。 |
| `npx vitest run` | 602 passed, 1 failed。失敗は `server.test.ts > should serve on ipv6` で、base commit でも落ちる sandbox 環境由来。この変更とは無関係。 |
| `npm run format` / `npm run lint` / `npm run typecheck` | クリーン。 |

## レビュー結果

- AI メンテナ（hono-kun）が原因・テスト・公開 API の観点でレビューし、問題なしと判断。
- @yusukebe が approve（"LGTM!"）してマージ。

## 補足

- v2.1.12（2026-12-14 リリース）に含まれる。
