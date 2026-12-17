# syntax-tree/mdast-util-from-markdown #58 — block quote 内のリスト終端位置

- PR: https://github.com/syntax-tree/mdast-util-from-markdown/pull/58 （2026-12-04 close）
- 取り込みコミット: https://github.com/micromark/micromark/commit/69916a4b37ad5324ed863e40a887ed97488820ca
- 扱い: PR 自体は merge されず、メンテナ（wooorm）が下位の micromark 側で修正してコミットから close。

## 背景

`> - a\n>\n> b` のように block quote 内のリストの後に空行が続くと、リストの終端位置が末尾の空行まで伸びていた。

## 変更

- 元 PR では mdast コンパイラ側でリスト終端を最後のリスト項目の末尾に合わせる修正とテストを提案
- 上流では `micromark/micromark` の `Fix trailing blank lines in containers in block quotes`（`69916a4b`）として、コンテナ内の末尾空行の処理を修正。commit message に `Closes syntax-tree/mdast-util-from-markdown#58` の記載あり
- テスト `test/io/document/list-item.js` を追加
