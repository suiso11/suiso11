# pixiv/three-vrm #1914 — 未登録 expression の unregister で別の expression が消えるバグ

- PR: https://github.com/pixiv/three-vrm/pull/1914 （merged 2026-12-10, `dev`）
- 差分: 2 files, +42 / -0（本体 +1 行、テスト +41 行）

## 背景

`VRMExpressionManager.unregisterExpression()` は未登録の expression を渡されると警告だけ出して
処理を続けていた。`indexOf` は `-1` を返すので `splice(-1, 1)` が**最後に登録された expression** を
黙って消し、続く `delete this._expressionMap[...]` は同名の別インスタンスを名前マップから外していた。

```js
manager.registerExpression(aa);
manager.unregisterExpression(new VRMExpression('aa'));
// 修正前: expressions.length === 0, getExpression('aa') === null
```

## 設計判断

| 判断 | 理由 |
| --- | --- |
| 警告の直後に `return` | バグの実体は「警告したのに続行した」こと。`index` が `-1` なら後続の `splice` / `delete` の両方が誤動作するので、単一の検査点で両方を止める。 |
| 警告そのものは残す | 既存の「未登録なら警告する」という契約を変えない。挙動変更は fall-through の削除だけに限定。 |
| 未登録時のテストは `console.warn` を spy | 警告が出ること自体も契約なので、`expressions` と名前マップの不変だけでは不十分。 |

## 実装

- `packages/three-vrm-core/src/expressions/VRMExpressionManager.ts` — `index === -1` のブロックに `return;` を 1 行追加。
- `packages/three-vrm-core/src/expressions/tests/VRMExpressionManager.test.ts` — 新規。登録済みの削除が従来どおり動くこと、未登録なら警告 1 回・配列と名前マップが無変更であることを検証。

## 検証

| やったこと | 何を保証するか |
| --- | --- |
| `npx vitest run packages/three-vrm-core/src/expressions/tests/VRMExpressionManager.test.ts` | 2 passed。修正を外すと 2 件目が落ちることを確認済み（テストが fall-through そのものを見ている）。 |
| `npx vitest run packages/three-vrm-core` | 42 passed。 |
| eslint / prettier（対象ファイル） | クリーン。 |

## レビュー結果

- メンテナ（@0b5vr）が最小再現コードで不具合を確認したうえで approve。
- マージコミット: `a0e5cf3`。`dev` の HEAD はこのマージコミット。

## 補足

- 最新リリースは v3.6.1（2026-12-01）なので、この修正がユーザーに届くのは次回リリース以降。
- 旧挙動（未登録時に最後の 1 件が消える）に依存した正当なコードは存在しないため、patch 扱いで問題ない。
