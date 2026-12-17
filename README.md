# suiso11 / mol

ローカル LLM のハーネス、AI エージェント、記憶・検索・評価を TypeScript / Python で実装しています。

## 30 秒でわかること

- **LLM / AI の構成要素をゼロから実装** — BPE トークナイザー、Transformer、GPT-2、RLHF / DPO / LoRA、推論エンジン、エージェント、RAG、評価、マルチモーダルまで 58 プロジェクト・307 テスト。
- **ローカル LLM の実運用ハーネス** — 会話・ツール実行・参照・引用・実行状態を durable な状態として管理し、モデルを差し替えても挙動と記録を保つ TypeScript 実装。
- **依存を増やさず正本を一つに** — 自律連想記憶 CLI は `node:sqlite` のみで単一 SQLite を正本にし、Markdown はそこから生成する投影として扱う。
- **OSS へテスト付きで貢献** — oh-my-posh / three-vrm / honojs/node-server に、再現テスト付きの bug fix・機能追加をマージ済み。

## Projects

| リポジトリ | 内容 | 技術 | 根拠 |
| --- | --- | --- | --- |
| [build-your-own-ai](https://github.com/suiso11/build-your-own-ai) | LLM / AI の 58 構成要素をゼロから実装したポートフォリオ。トークナイザー、Transformer、GPT-2、学習手法、推論、エージェント、RAG、評価、VLM、画像生成まで。 | Python（大半は標準ライブラリ、一部 PyTorch CPU） | 実装 58 / 58、テスト 307 件 pass |
| [companion_harness](https://github.com/suiso11/companion_harness) | ローカル LLM の会話・ツール実行・参照・引用・実行状態を durable に管理するハーネス。モデルは交換可能に保つ。 | TypeScript, Node.js, Hono, SQLite, Svelte | ローカル専用 Web UI + サーバー |
| [remind](https://github.com/suiso11/remind) | ローカル専用の自律連想記憶 CLI。単一 SQLite が正本、Markdown Vault は派生投影。 | TypeScript, `node:sqlite` | DB の追加依存なし |
| [pi-codex-opencode-orchestrator](https://github.com/suiso11/pi-codex-opencode-orchestrator) | Codex をオーケストレーター、OpenCode を並列ワーカーとして使う Pi 拡張。ファイルスコープの競合管理とフェーズ実行。 | TypeScript | Pi 拡張として動作 |

## 得意なこと

- **状態設計**: 会話・実行・参照・記憶を、プロセスやモデルをまたいで復元できる形で設計する。
- **境界を決める**: モデルに権限を持たせず、モデルの出力を信頼境界の外としてハーネス側で検証・記録する。
- **テストで示す**: 再現テストを先に書き、修正前後で挙動が変わることを確認してから変更を出す。
- **標準機能で解く**: 依存を増やさず、プラットフォームや既存コードの流儀に合わせて最小の変更にする。

## OSS

| コントリビューション | 内容 | 記録 |
| --- | --- | --- |
| [oh-my-posh #7992](https://github.com/JanDeDobbeleer/oh-my-posh/pull/7992) | bundled theme（`pure` など）を複製せず `POSH_STREAMING` で streaming を有効化。merged 2026-11-21。 | [詳細](oss/oh-my-posh-7992.md) |
| [pixiv/three-vrm #1914](https://github.com/pixiv/three-vrm/pull/1914) | 未登録の expression を unregister すると最後の 1 件が消えるバグを 1 行で修正。merged 2026-12-10。 | [詳細](oss/three-vrm-1914.md) |
| [honojs/node-server #432](https://github.com/honojs/node-server/pull/432) | 型付き Blob を body にすると Blob の Content-Type が落ちるバグを修正。v2.1.12 に同梱、merged 2026-12-14。 | [詳細](oss/honojs-node-server-432.md) |

## 動かして確かめる

```bash
# ゼロから実装した AI 構成要素（一例）
git clone https://github.com/suiso11/build-your-own-ai
cd build-your-own-ai/01-foundations/01-bpe-tokenizer
python3 -m unittest discover -v

# 自律連想記憶 CLI
git clone https://github.com/suiso11/remind
cd remind && npm install && npm test
```

## リンク

- GitHub: [@suiso11](https://github.com/suiso11)
