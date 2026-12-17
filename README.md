# suiso11/mol

## About
ローカル LLM のハーネス、AI エージェント、記憶・検索・評価を TypeScript / Python で実装しています。

## 技術スタック

[![Skills](https://skillicons.dev/icons?i=ts,python,nodejs,pnpm,npm,svelte,vite,threejs,electron,sqlite,docker,git,githubactions,pytorch,vitest,bash&theme=dark)](https://skillicons.dev)

![Hono](https://img.shields.io/badge/Hono-E36002?style=for-the-badge&logo=hono&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=for-the-badge&logo=biome&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Hydra](https://img.shields.io/badge/Hydra-89B8CD?style=for-the-badge&logo=hydra&logoColor=white)

AI / LLM: PyTorch, Transformer / GPT-2, LoRA / DPO / RLHF, RAG, MCP, AI エージェント, JSON-RPC

## Projects

| リポジトリ | 内容 |
| --- | --- |
| [build-your-own-ai](https://github.com/suiso11/build-your-own-ai) | LLM / AI の58構成要素（BPE トークナイザー、Transformer、GPT-2、エージェント、MCP、RAG、評価、VLM、DDPM など）をゼロから実装したポートフォリオ。307 テスト。 |
| [companion_harness](https://github.com/suiso11/companion_harness) | ローカル LLM の会話・ツール実行・参照・引用を durable な状態として管理するハーネス。モデルは交換可能に保つ。 |
| [remind](https://github.com/suiso11/remind) | ローカル専用の自律連想記憶 CLI。正本は単一 SQLite、Markdown はそこから生成する投影。依存なし（`node:sqlite`）。 |
| [pi-codex-opencode-orchestrator](https://github.com/suiso11/pi-codex-opencode-orchestrator) | Codex をオーケストレーター、OpenCode を並列ワーカーとして使う Pi 拡張。ファイルスコープの競合管理とフェーズ実行を提供。 |

## OSS

| コントリビューション | 内容 | 記録 |
| --- | --- | --- |
| [oh-my-posh #7992](https://github.com/JanDeDobbeleer/oh-my-posh/pull/7992) | bundled theme（`pure` など）を複製・改造せずに `POSH_STREAMING` で streaming を有効化。merged 2026-11-21。 | [詳細](oss/oh-my-posh-7992.md) |
| [pixiv/three-vrm #1914](https://github.com/pixiv/three-vrm/pull/1914) | 未登録の expression を unregister すると最後の 1 件が消えるバグを 1 行で修正。merged 2026-12-10。 | [詳細](oss/three-vrm-1914.md) |
| [honojs/node-server #432](https://github.com/honojs/node-server/pull/432) | 型付き Blob を body にすると Blob の Content-Type が落ちるバグを修正。merged 2026-12-14。 | [詳細](oss/honojs-node-server-432.md) |
| [mdast-util-from-markdown #58](https://github.com/syntax-tree/mdast-util-from-markdown/pull/58) | block quote 内のリスト終端位置のずれを再現テスト付き PR で報告し、メンテナが `micromark` 側で修正（`69916a4b`、Closes #58）。2026-12-04。 | [詳細](oss/mdast-util-from-markdown-58.md) |
| [oh-my-pi #20069](https://github.com/can1357/oh-my-pi/pull/20069) | TTSR ルール保存後に `/omfg` パネルが閉じず残る問題を修正し、保存パスをステータスに表示。merged 2026-11-22。 | [詳細](oss/oh-my-pi-20069.md) |

[![suiso11's GitHub stats](https://github-readme-stats.vercel.app/api?username=suiso11&show_icons=true&theme=github_dark&count_private=true)](https://github.com/suiso11)

[![Top languages](https://github-readme-stats.vercel.app/api/top-langs?username=suiso11&layout=compact&theme=github_dark&langs_count=8&count_private=true)](https://github.com/suiso11)
