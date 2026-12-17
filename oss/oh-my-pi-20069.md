# can1357/oh-my-pi #20069 — TTSR ルール保存後に /omfg パネルが閉じない問題

- PR: https://github.com/can1357/oh-my-pi/pull/20069 （merged 2026-11-22）
- 差分: 5 files, +82 / -37

## 背景

`/omfg` パネルは TTSR ルールの保存に成功しても閉じず、Esc で手動で閉じるまで composer の上に残っていた。
保存自体は完了してルール登録・保存先パスも分かっているのに、`saved` 状態のフッターが残る状態だった。

## 変更

- 保存成功後にパネルを自動で閉じ、ステータス行に `Saved TTSR rule to <path>` を表示
- バリデーション/書き込みエラー時はパネルを開いたままにして内容を読めるように維持
- 保存前のキャンセル挙動は不変
- 不要になったパネル側の `saved` 状態とフッターを削除
- 保存パス表示はタブ展開と幅制限を適用

## 検証

- `bun test omfg`: controller / rule / slash-command の 20 テストが通過
- 保存後パネルを閉じる新規テストが親コミットで失敗し、修正後に通過
- `bun run check` が `packages/coding-agent` / `packages/tui` で通過
