# provider-health

Historical health records for [LMSpeed](https://lmspeed.net) providers.

Healthchecks older than 35 days are moved out of the live database and archived into this repo once a day by [`archive.yml`](.github/workflows/archive.yml).

## Status

**738 providers** — 262 🟢 operational · 68 🟡 degraded · 406 🔴 down · 2 ⚫ unknown

_Updated 2027-01-02 10:02 UTC. 7d/30d come from `provider_healthchecks`; 1y and all-time combine archived `history/` entries with unarchived rows in the live DB._

## Metrics

- **7d / 30d / 1y / All-time uptime** — rolling-window uptime = `ok checks ÷ total checks` over the window.
- **p95 (7d)** — 95th-percentile latency of successful checks in the last 7 days. More representative than avg for tail-sensitive workloads, where a few slow requests dominate user-perceived latency.
- **Trend** — `7d avg latency ÷ 30d avg latency`. `↑ 1.30x` means the last week is ~30% slower than the trailing month; `↓` means faster; `→` is within ±5%. Catches regressions that uptime hides.
- **Incidents (30d)** — consecutive fail runs over the last 30 days. Same 99% uptime can be "1 big outage" vs "50 flakes" — incident count tells you which.
- **MTTR** — mean time to recovery = average fail-run duration (first fail → last fail of a run). Complements incident count from a reliability-engineering angle: low count + long MTTR means rare but severe, high count + short MTTR means flaky.
- **Last incident** — timestamp of the most recent fail-run start. Quickly distinguishes "just broke" from "stable for a month".

<details open>
<summary><strong>🟢 Operational (262)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Zero API](https://lmspeed.net/provider/0api-qzz-io) | 100.00% | 73.72% | 98.47% | 98.47% | — | ↑ 1.42x | 0 | — | — | 6m ago |
| [GPT Load (PP.UA)](https://lmspeed.net/provider/20230621-pp-ua) | 100.00% | 99.78% | 94.26% | 94.26% | — | ↑ 1.79x | 0 | — | — | 8m ago |
| [20230621 API](https://lmspeed.net/provider/20230621-xyz) | 100.00% | 99.94% | 61.64% | 63.31% | — | ↑ 2.79x | 0 | — | — | 28m ago |
| [API 额度共享平台](https://lmspeed.net/provider/2c2ch1u11-share-api-0-hf-space) | 100.00% | 99.93% | 74.11% | 74.11% | — | ↑ 1.97x | 0 | — | — | 9m ago |
| [Liunew API](https://lmspeed.net/provider/688-qzz-io) | 100.00% | 99.85% | 99.45% | 99.45% | — | ↑ 2.04x | 0 | — | — | 4m ago |
| [A3](https://lmspeed.net/provider/a3-awsl-app) | 100.00% | 99.93% | 98.73% | 98.73% | — | ↑ 2.09x | 0 | — | — | 9m ago |
| [MapleLeaf API](https://lmspeed.net/provider/ai-071129-xyz) | 100.00% | 99.85% | 95.85% | 95.85% | — | ↑ 2.40x | 0 | — | — | 7m ago |
| [331112 AI](https://lmspeed.net/provider/ai-331112-xyz) | 100.00% | 100.00% | 97.07% | 97.07% | — | ↑ 1.45x | 0 | — | — | 6m ago |
| [E-larex's AI Proxy](https://lmspeed.net/provider/ai-e-larex-com) | 100.00% | 100.00% | 98.81% | 98.81% | — | ↑ 1.74x | 0 | — | — | 7m ago |
| [Huainova 公益站](https://lmspeed.net/provider/ai-huaibao-top) | 100.00% | 99.93% | 99.08% | 99.08% | — | ↑ 1.30x | 0 | — | — | 5m ago |
| [无限智能](https://lmspeed.net/provider/ai-oneinfinityai-com) | 100.00% | 99.85% | 99.87% | 99.87% | — | ↑ 1.55x | 0 | — | — | 6m ago |
| [PrismAI](https://lmspeed.net/provider/ai-prism-uno) | 100.00% | 99.54% | 98.90% | 98.92% | — | ↑ 1.48x | 0 | — | — | 29m ago |
| [哈基米公益站](https://lmspeed.net/provider/ai-td-ee) | 100.00% | 100.00% | 97.03% | 97.03% | — | ↑ 1.85x | 0 | — | — | 8m ago |
| [AI API](https://lmspeed.net/provider/aiapi-exe-xyz) | 100.00% | 100.00% | 99.67% | 99.67% | — | ↑ 2.72x | 0 | — | — | 6m ago |
| [Aiberm](https://lmspeed.net/provider/aiberm-com) | 100.00% | 100.00% | 99.95% | 99.95% | — | ↑ 2.06x | 0 | — | — | 4m ago |
| [爱次元API](https://lmspeed.net/provider/aicy-pro) | 100.00% | 100.00% | 97.90% | 97.90% | — | ↑ 1.42x | 0 | — | — | 8m ago |
| [AIHubMix](https://lmspeed.net/provider/aihubmix-com) | 100.00% | 100.00% | 99.98% | 99.98% | — | ↑ 1.85x | 0 | — | — | 29m ago |
| [AI新境](https://lmspeed.net/provider/aixj-vip) | 100.00% | 100.00% | 99.10% | 99.10% | — | ↑ 2.65x | 0 | — | — | 8m ago |
| [Aizex API](https://lmspeed.net/provider/aizex-top) | 100.00% | 99.95% | 98.96% | 99.02% | — | ↑ 2.60x | 0 | — | — | 29m ago |
| [0CHAT](https://lmspeed.net/provider/api-0chat-vip) | 100.00% | 100.00% | 96.69% | 96.69% | — | ↑ 2.15x | 0 | — | — | 8m ago |
| [1024x AI](https://lmspeed.net/provider/api-1024x-ai) | 100.00% | 99.92% | 100.00% | 100.00% | — | ↑ 2.15x | 0 | — | — | 3m ago |
| [Sub2API](https://lmspeed.net/provider/api-1475258-xyz) | 100.00% | 100.00% | 100.00% | 100.00% | — | ↑ 2.47x | 0 | — | — | 4m ago |
| [老魔公益站](https://lmspeed.net/provider/api-2020111-xyz) | 100.00% | 99.92% | 99.10% | 99.10% | — | ↑ 1.39x | 0 | — | — | 5m ago |
| [Sub2API](https://lmspeed.net/provider/api-243706-xyz) | 100.00% | 100.00% | 99.87% | 99.87% | — | ↑ 1.68x | 0 | — | — | 6m ago |
| [SoraApi](https://lmspeed.net/provider/api-67-si) | 100.00% | 99.85% | 99.33% | 99.33% | — | ↑ 2.15x | 0 | — | — | 5m ago |
| [AI派](https://lmspeed.net/provider/api-aipaibox-com) | 100.00% | 99.93% | 99.74% | 99.74% | — | ↑ 1.21x | 0 | — | — | 7m ago |
| [Astrdark](https://lmspeed.net/provider/api-astrdark-cyou) | 100.00% | 100.00% | 96.80% | 96.80% | — | ↑ 2.37x | 0 | — | — | 6m ago |
| [BestAI API](https://lmspeed.net/provider/api-bestai-cfd) | 100.00% | 91.71% | 0.00% | 0.00% | — | ↑ 1.17x | 0 | — | — | 10m ago |
| [Cerebras](https://lmspeed.net/provider/api-cerebras-ai) | 100.00% | 99.57% | 76.08% | 77.28% | — | ↑ 1.87x | 0 | — | — | 10m ago |
| [Chlink API](https://lmspeed.net/provider/api-chlink-de5-net) | 100.00% | 99.56% | 98.11% | 98.11% | — | ↑ 2.06x | 0 | — | — | 7m ago |
| [ETOS API](https://lmspeed.net/provider/api-ericterminal-com) | 100.00% | 99.86% | 97.45% | 97.57% | — | ↑ 1.97x | 0 | — | — | 10m ago |
| [F2API](https://lmspeed.net/provider/api-f2api-com) | 100.00% | 100.00% | 97.00% | 97.00% | — | ↑ 2.14x | 0 | — | — | 8m ago |
| [哈基米API站](https://lmspeed.net/provider/api-gemai-cc) | 100.00% | 99.93% | 57.00% | 57.00% | — | ↑ 2.34x | 0 | — | — | 10m ago |
| [IKunCode](https://lmspeed.net/provider/api-ikuncode-cc) | 100.00% | 99.92% | 99.98% | 99.98% | — | ↑ 1.54x | 0 | — | — | 4m ago |
| [S.A.](https://lmspeed.net/provider/api-komeiji-shiki-top) | 100.00% | 100.00% | 66.50% | 66.50% | — | ↑ 1.90x | 0 | — | — | 8m ago |
| [CaMeL AI](https://lmspeed.net/provider/api-kr777-top) | 100.00% | 100.00% | 99.09% | 99.09% | — | ↑ 2.07x | 0 | — | — | 4m ago |
| [乐天图书馆](https://lmspeed.net/provider/api-lotte-library-top) | 100.00% | 99.93% | 84.58% | 84.58% | — | ↑ 1.86x | 0 | — | — | 9m ago |
| [MAMMOUTH API](https://lmspeed.net/provider/api-mammouth-ai) | 100.00% | 100.00% | 68.50% | 68.50% | — | ↑ 1.68x | 0 | — | — | 9m ago |
| [Mitchll-API](https://lmspeed.net/provider/api-mitchll-com) | 100.00% | 99.93% | 100.00% | 100.00% | — | ↑ 1.38x | 0 | — | — | 5m ago |
| [NUWA](https://lmspeed.net/provider/api-nuwaapi-com) | 100.00% | 100.00% | 98.83% | 98.83% | — | ↑ 2.48x | 0 | — | — | 7m ago |
| [OfoxAI](https://lmspeed.net/provider/api-ofox-ai) | 100.00% | 100.00% | 99.86% | 99.86% | — | ↑ 2.14x | 0 | — | — | 8m ago |
| [Omini Api](https://lmspeed.net/provider/api-ominiapi-top) | 100.00% | 100.00% | 99.51% | 99.51% | — | ↑ 2.34x | 0 | — | — | 6m ago |
| [Piaochong](https://lmspeed.net/provider/api-piaochong-us-ci) | 100.00% | 100.00% | 43.99% | 43.99% | — | ↑ 2.21x | 0 | — | — | 7m ago |
| [PPToken API](https://lmspeed.net/provider/api-pptoken-org) | 100.00% | 99.70% | 99.92% | 99.92% | — | ↑ 2.44x | 0 | — | — | 4m ago |
| [TokenPony](https://lmspeed.net/provider/api-tokenpony-cn) | 100.00% | 100.00% | 54.84% | 56.98% | — | ↑ 1.78x | 0 | — | — | 29m ago |
| [向量引擎](https://lmspeed.net/provider/api-vectorengine-ai) | 100.00% | 99.93% | 55.48% | 54.70% | — | ↑ 1.90x | 0 | — | — | 10m ago |
| [Wzjself API](https://lmspeed.net/provider/api-wzjself-org) | 100.00% | 99.85% | 0.00% | 0.00% | — | ↑ 2.72x | 0 | — | — | 4m ago |
| [Zhongzhuan Chat](https://lmspeed.net/provider/api-zhongzhuan-chat) | 100.00% | 99.88% | 99.33% | 99.34% | — | ↑ 2.19x | 0 | — | — | 28m ago |
| [Yun API](https://lmspeed.net/provider/api-zyai-online) | 100.00% | 99.93% | 62.65% | 62.65% | — | ↑ 1.57x | 0 | — | — | 9m ago |
| [熊猫 API](https://lmspeed.net/provider/api520-pro) | 100.00% | 99.93% | 99.89% | 99.89% | — | ↑ 1.12x | 0 | — | — | 6m ago |
| [APIArc](https://lmspeed.net/provider/apiarc) | 100.00% | 100.00% | — | — | — | ↓ 0.51x | 0 | — | — | 2m ago |
| [数标标API-FS](https://lmspeed.net/provider/apifs-shubiaobiao-cn) | 100.00% | 100.00% | 90.95% | 90.95% | — | ↑ 1.49x | 0 | — | — | 8m ago |
| [APIMart](https://lmspeed.net/provider/apimart) | 100.00% | 99.92% | — | — | — | ↑ 1.82x | 0 | — | — | 3m ago |
| [APIPool](https://lmspeed.net/provider/apipool) | 100.00% | 100.00% | 99.83% | 99.83% | — | ↑ 2.50x | 0 | — | — | 8m ago |
| [心流](https://lmspeed.net/provider/apis-iflow-cn) | 100.00% | 99.89% | 0.12% | 0.11% | — | ↑ 1.60x | 0 | — | — | 29m ago |
| [ASI1 API](https://lmspeed.net/provider/asi1-api) | 100.00% | 99.72% | 24.15% | 22.94% | — | ↑ 2.69x | 0 | — | — | 28m ago |
| [头顶冒火](https://lmspeed.net/provider/burn-hair) | 100.00% | 99.84% | 99.90% | 99.90% | — | ↑ 1.41x | 0 | — | — | 29m ago |
| [BUZZ](https://lmspeed.net/provider/buzzai-cc) | 100.00% | 100.00% | 77.59% | 77.59% | — | ↑ 1.72x | 0 | — | — | 8m ago |
| [CCLL API](https://lmspeed.net/provider/ccll-xyz) | 100.00% | 100.00% | 99.70% | 99.70% | — | ↑ 2.16x | 0 | — | — | 6m ago |
| [Chutes](https://lmspeed.net/provider/chutes) | 100.00% | 99.95% | 99.64% | 99.65% | — | ↑ 2.00x | 0 | — | — | 30m ago |
| [CKey API](https://lmspeed.net/provider/ckey-vn) | 100.00% | 99.85% | 99.67% | 99.67% | — | ↑ 1.79x | 0 | — | — | 3m ago |
| [蜜音AI](https://lmspeed.net/provider/code-coolyeah-net) | 100.00% | 99.71% | 86.85% | 86.85% | — | ↑ 1.47x | 0 | — | — | 7m ago |
| [NewCLI Code API](https://lmspeed.net/provider/code-newcli-com) | 100.00% | 97.62% | 0.00% | 0.00% | — | ↑ 1.80x | 0 | — | — | 10m ago |
| [Code0 AI](https://lmspeed.net/provider/code0-ai) | 100.00% | 99.92% | 100.00% | 100.00% | — | ↑ 1.92x | 0 | — | — | 4m ago |
| [SakuraCode](https://lmspeed.net/provider/codex-sakurapy-de) | 100.00% | 100.00% | 26.43% | 26.43% | — | ↑ 1.37x | 0 | — | — | 8m ago |
| [Compute Token](https://lmspeed.net/provider/computetoken-ai) | 100.00% | 99.62% | 99.94% | 99.94% | — | ↑ 1.80x | 0 | — | — | 5m ago |
| [AIsa](https://lmspeed.net/provider/console-aisa-one) | 100.00% | 99.77% | 99.95% | 99.95% | — | ↑ 1.81x | 0 | — | — | 4m ago |
| [霁风的小圈](https://lmspeed.net/provider/cpa-2006038-xyz) | 100.00% | 100.00% | 16.67% | 16.67% | — | ↑ 1.44x | 0 | — | — | 4m ago |
| [IllSky CPA](https://lmspeed.net/provider/cpa-illsky-com) | 100.00% | 99.93% | 74.74% | 74.74% | — | ↑ 1.64x | 0 | — | — | 6m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-luckyx-cn) | 100.00% | 99.93% | 98.16% | 98.16% | — | ↑ 1.20x | 0 | — | — | 6m ago |
| [Zhetoo CPA API](https://lmspeed.net/provider/cpa-zhetoo-com) | 100.00% | 100.00% | 99.25% | 99.25% | — | ↑ 1.39x | 0 | — | — | 6m ago |
| [Cita777 CPA API](https://lmspeed.net/provider/cpa1-cita777-me) | 100.00% | 81.70% | 6.05% | 6.05% | — | ↑ 1.73x | 0 | — | — | 6m ago |
| [CPAPI EU (2)](https://lmspeed.net/provider/cpapi-eu-2) | 100.00% | 99.71% | 99.00% | 99.03% | — | ↑ 1.21x | 0 | — | — | 10m ago |
| [VoAPI公益站](https://lmspeed.net/provider/demo-voapi-top) | 100.00% | 100.00% | 98.81% | 98.81% | — | ↑ 1.36x | 0 | — | — | 7m ago |
| [DreamChatBot](https://lmspeed.net/provider/dreamchatbot-top) | 100.00% | 99.85% | 98.43% | 98.43% | — | ↑ 2.55x | 0 | — | — | 6m ago |
| [Elysiver API](https://lmspeed.net/provider/elysiver-api) | 100.00% | 99.78% | 23.55% | 22.80% | — | ↑ 2.09x | 0 | — | — | 10m ago |
| [Feiyametta HF Space](https://lmspeed.net/provider/feiyametta-hf-space) | 100.00% | 100.00% | 99.77% | 99.77% | — | ↑ 1.64x | 0 | — | — | 27m ago |
| [FreeModel](https://lmspeed.net/provider/freemodel) | 100.00% | 100.00% | 100.00% | 100.00% | — | ↑ 1.80x | 0 | — | — | 3m ago |
| [Fusecode](https://lmspeed.net/provider/fusecode) | 100.00% | 99.85% | 99.48% | 99.48% | — | ↑ 2.51x | 0 | — | — | 3m ago |
| [GG公益站-云GCLI](https://lmspeed.net/provider/gcli-ggchan-dev) | 100.00% | 100.00% | 98.87% | 98.93% | — | ↑ 1.87x | 0 | — | — | 28m ago |
| [贵州大模型云算力 Token](https://lmspeed.net/provider/gpt-agent-cc) | 100.00% | 99.85% | 93.06% | 93.06% | — | ↑ 2.01x | 0 | — | — | 6m ago |
| [GPT Load (Shiho)](https://lmspeed.net/provider/gpt-load-shiho-top) | 100.00% | 99.94% | 99.45% | 99.48% | — | ↑ 1.63x | 0 | — | — | 27m ago |
| [GPTPlus5 API](https://lmspeed.net/provider/gptplus5-api) | 100.00% | 99.71% | 99.88% | 99.88% | — | ↑ 1.42x | 0 | — | — | 9m ago |
| [Groq](https://lmspeed.net/provider/groq) | 100.00% | 99.65% | 75.76% | 76.97% | — | ↑ 2.63x | 0 | — | — | 27m ago |
| [GRSAI API](https://lmspeed.net/provider/grsai-api) | 100.00% | 99.93% | 30.20% | 30.20% | — | ↑ 3.04x | 0 | — | — | 10m ago |
| [GuaiHub](https://lmspeed.net/provider/guaihub) | 100.00% | 100.00% | 99.71% | 99.71% | — | ↑ 2.16x | 0 | — | — | 6m ago |
| [Hajimi API](https://lmspeed.net/provider/hajimi) | 100.00% | 100.00% | 91.09% | 91.09% | — | ↑ 2.25x | 0 | — | — | 8m ago |
| [毫秒API](https://lmspeed.net/provider/haomiao-api) | 100.00% | 99.96% | 99.63% | 99.65% | — | ↑ 2.28x | 0 | — | — | 8s ago |
| [Huan666 API](https://lmspeed.net/provider/huan666-api) | 100.00% | 99.71% | 25.92% | 24.91% | — | ↑ 1.92x | 0 | — | — | 10m ago |
| [Huawei Cloud](https://lmspeed.net/provider/huawei-modelarts) | 100.00% | 100.00% | 17.47% | 17.47% | — | ↑ 2.83x | 0 | — | — | 6s ago |
| [冰のCodex](https://lmspeed.net/provider/icoe-pp-ua) | 100.00% | 86.70% | 84.75% | 84.75% | — | ↑ 1.57x | 0 | — | — | 7m ago |
| [Joverna](https://lmspeed.net/provider/jiuuij-de5-net) | 100.00% | 99.85% | 89.89% | 89.89% | — | ↑ 1.48x | 0 | — | — | 5m ago |
| [Kilo](https://lmspeed.net/provider/kilo-ai) | 100.00% | 99.49% | 43.48% | 43.48% | — | ↑ 1.64x | 0 | — | — | 8m ago |
| [Last API](https://lmspeed.net/provider/last-api-ai) | 100.00% | 99.85% | 99.98% | 99.98% | — | ↑ 1.60x | 0 | — | — | 4m ago |
| [LinkAi](https://lmspeed.net/provider/linkai-shop) | 100.00% | 99.92% | — | — | — | ↑ 2.11x | 0 | — | — | 3m ago |
| [RenRen API](https://lmspeed.net/provider/llm-whitedream-top) | 100.00% | 100.00% | 96.94% | 96.94% | — | ↑ 2.34x | 0 | — | — | 7m ago |
| [MHOO API](https://lmspeed.net/provider/mhoo-api) | 100.00% | 100.00% | — | — | — | ↑ 1.87x | 0 | — | — | 2m ago |
| [Mistral AI](https://lmspeed.net/provider/mistral-ai-api) | 100.00% | 99.88% | 99.87% | 99.87% | — | ↑ 2.07x | 0 | — | — | 27m ago |
| [Morse](https://lmspeed.net/provider/morse) | 100.00% | 99.77% | — | — | — | ↑ 2.05x | 0 | — | — | 1m ago |
| [My Claude Code](https://lmspeed.net/provider/my-claude-code) | 100.00% | 97.74% | 56.85% | 56.85% | — | ↑ 2.49x | 0 | — | — | 8m ago |
| [钠 API](https://lmspeed.net/provider/naapi-cc) | 100.00% | 99.78% | 99.35% | 99.35% | — | ↑ 2.51x | 0 | — | — | 9m ago |
| [NanoGPT](https://lmspeed.net/provider/nano-gpt-com) | 100.00% | 99.57% | 69.43% | 69.43% | — | ↑ 1.37x | 0 | — | — | 9m ago |
| [zeabur API](https://lmspeed.net/provider/new-api-abrdns-com) | 100.00% | 98.42% | 97.85% | 97.85% | — | ↑ 1.14x | 0 | — | — | 5m ago |
| [小天公益站](https://lmspeed.net/provider/new-api-xt-url-com) | 100.00% | 99.93% | 98.38% | 98.38% | — | ↑ 1.60x | 0 | — | — | 8m ago |
| [紫脑喵](https://lmspeed.net/provider/newapi-aisonnet-org) | 100.00% | 99.93% | 99.89% | 99.89% | — | ↑ 1.72x | 0 | — | — | 8m ago |
| [KZW API](https://lmspeed.net/provider/newapi-kzwbelieve-top) | 100.00% | 100.00% | 99.31% | 99.31% | — | ↑ 2.63x | 0 | — | — | 8m ago |
| [Ngrok Proxy](https://lmspeed.net/provider/ngrok-proxy) | 100.00% | 99.76% | 87.46% | 88.17% | — | ↑ 2.46x | 0 | — | — | 27m ago |
| [NowCoding AI](https://lmspeed.net/provider/nowcoding-ai) | 100.00% | 100.00% | 99.85% | 99.85% | — | ↑ 2.73x | 0 | — | — | 4m ago |
| [OAPI UK](https://lmspeed.net/provider/oapi-uk) | 100.00% | 100.00% | 99.95% | 99.95% | — | ↑ 1.84x | 0 | — | — | 28m ago |
| [Ollama](https://lmspeed.net/provider/ollama-com) | 100.00% | 99.85% | 92.20% | 92.20% | — | ↑ 1.82x | 0 | — | — | 8m ago |
| [OminiGen](https://lmspeed.net/provider/ominigen) | 100.00% | 100.00% | 28.78% | 28.78% | — | ↑ 2.02x | 0 | — | — | 7m ago |
| [鲨鱼魔法](https://lmspeed.net/provider/openai-sharkmagic-top) | 100.00% | 92.20% | 96.32% | 96.32% | — | ↓ 0.60x | 0 | — | — | 10m ago |
| [OpenCode](https://lmspeed.net/provider/opencode-ai) | 100.00% | 99.93% | 5.43% | 5.16% | — | ↑ 2.65x | 0 | — | — | 10m ago |
| [OpenRouter](https://lmspeed.net/provider/openrouter) | 100.00% | 99.76% | 99.97% | 99.97% | — | ↑ 2.25x | 0 | — | — | 30m ago |
| [OpenRouter Fans](https://lmspeed.net/provider/openrouter-fans) | 100.00% | 95.92% | 98.73% | 98.73% | — | ↑ 2.33x | 0 | — | — | 8m ago |
| [PoloAPI](https://lmspeed.net/provider/poloai-top) | 100.00% | 99.93% | 99.95% | 99.95% | — | ↑ 1.79x | 0 | — | — | 8m ago |
| [Isley](https://lmspeed.net/provider/proxy-isley-org) | 100.00% | 100.00% | 63.68% | 63.68% | — | ↑ 2.20x | 0 | — | — | 9m ago |
| [9Router](https://lmspeed.net/provider/rb6k9jv-9router-com) | 100.00% | 100.00% | 93.73% | 93.73% | — | ↑ 1.69x | 0 | — | — | 6m ago |
| [Embedding](https://lmspeed.net/provider/router-tumuer-me) | 100.00% | 100.00% | 100.00% | 100.00% | — | ↑ 1.94x | 0 | — | — | 5m ago |
| [Shiyucheng API](https://lmspeed.net/provider/shiyucheng-api) | 100.00% | 99.78% | 26.67% | 25.33% | — | ↑ 2.59x | 0 | — | — | 10m ago |
| [Sidrune AI Global](https://lmspeed.net/provider/sidrune-ai-global) | 100.00% | 100.00% | — | — | — | ↑ 2.19x | 0 | — | — | 1m ago |
| [QuicklyAPI](https://lmspeed.net/provider/sub-jlypx-de) | 100.00% | 99.85% | 99.30% | 99.30% | — | ↑ 1.49x | 0 | — | — | 8m ago |
| [Supabase AI Proxy](https://lmspeed.net/provider/supabase-ai-proxy) | 100.00% | 99.56% | 29.98% | 29.98% | — | ↑ 2.72x | 0 | — | — | 7m ago |
| [TheoremHub API](https://lmspeed.net/provider/theoremhub-api) | 100.00% | 93.37% | 51.42% | 51.42% | — | ↑ 1.42x | 0 | — | — | 31m ago |
| [Tokeness.io](https://lmspeed.net/provider/tokeness-cn) | 100.00% | 99.85% | 99.66% | 99.66% | — | ↑ 1.22x | 0 | — | — | 3m ago |
| [TokenFlux](https://lmspeed.net/provider/tokenflux-cloud) | 100.00% | 99.56% | 99.34% | 99.34% | — | ↑ 1.85x | 0 | — | — | 6m ago |
| [6655 翻译小站](https://lmspeed.net/provider/translate-api-6655-pp-ua) | 100.00% | 99.93% | 100.00% | 100.00% | — | ↑ 1.70x | 0 | — | — | 6m ago |
| [Vercel AI Gateway](https://lmspeed.net/provider/vercel-ai-gateway) | 100.00% | 99.93% | 76.90% | 76.90% | — | ↑ 1.77x | 0 | — | — | 8m ago |
| [火山引擎 Ark](https://lmspeed.net/provider/volcengine-ark) | 100.00% | 100.00% | 38.02% | 36.33% | — | ↑ 1.36x | 0 | — | — | 17m ago |
| [ArkAPI (Wind Hub)](https://lmspeed.net/provider/windhub-cc) | 100.00% | 100.00% | 97.35% | 97.35% | — | ↑ 2.24x | 0 | — | — | 6m ago |
| [ABC Relay](https://lmspeed.net/provider/www-abcrelay-com) | 100.00% | 99.92% | 99.86% | 99.86% | — | ↑ 1.77x | 0 | — | — | 4m ago |
| [Aitoke](https://lmspeed.net/provider/www-aitoke-top) | 100.00% | 99.93% | 98.04% | 98.04% | — | ↑ 2.04x | 0 | — | — | 6m ago |
| [北极星星](https://lmspeed.net/provider/www-beijixingxing-com) | 100.00% | 99.85% | 96.10% | 96.10% | — | ↑ 2.01x | 0 | — | — | 6m ago |
| [Dialagram](https://lmspeed.net/provider/www-dialagram-me) | 100.00% | 99.70% | 3.93% | 3.93% | — | ↑ 1.60x | 0 | — | — | 6m ago |
| [FluAPI](https://lmspeed.net/provider/www-fluapi-com) | 100.00% | 100.00% | 99.97% | 99.97% | — | ↑ 1.50x | 0 | — | — | 5m ago |
| [Fucheers](https://lmspeed.net/provider/www-fucheers-top) | 100.00% | 100.00% | 98.74% | 98.74% | — | ↑ 2.39x | 0 | — | — | 8m ago |
| [Mentoe API](https://lmspeed.net/provider/www-mentoe-com) | 100.00% | 99.85% | 76.63% | 76.63% | — | ↑ 2.22x | 0 | — | — | 3m ago |
| [MN API](https://lmspeed.net/provider/www-mnapi-com) | 100.00% | 77.73% | 29.45% | 32.96% | — | ↑ 1.82x | 0 | — | — | 29m ago |
| [MonkingAI](https://lmspeed.net/provider/www-monking-ai) | 100.00% | 100.00% | 99.82% | 99.82% | — | ↑ 1.45x | 0 | — | — | 8m ago |
| [SophNet](https://lmspeed.net/provider/www-sophnet-com) | 100.00% | 99.95% | 99.92% | 99.92% | — | ↑ 1.42x | 0 | — | — | 29m ago |
| [性价比API](https://lmspeed.net/provider/xingjiabiapi-org) | 100.00% | 100.00% | 99.76% | 99.76% | — | ↑ 1.74x | 0 | — | — | 7m ago |
| [XShuLab Sub2API](https://lmspeed.net/provider/xshulab-sub2api) | 100.00% | 100.00% | 97.10% | 97.10% | — | ↑ 1.61x | 0 | — | — | 6m ago |
| [Yuegle](https://lmspeed.net/provider/yuegle) | 100.00% | 100.00% | 99.90% | 99.90% | — | ↑ 1.66x | 0 | — | — | 31m ago |
| [YueZh-AI](https://lmspeed.net/provider/yuezh-ai-cloud) | 100.00% | 99.85% | 99.92% | 99.92% | — | ↑ 1.51x | 0 | — | — | 4m ago |
| [Zhipu Z.ai](https://lmspeed.net/provider/z-ai) | 100.00% | 100.00% | 99.78% | 99.79% | — | ↑ 1.49x | 0 | — | — | 28m ago |
| [ZenMux](https://lmspeed.net/provider/zenmux-ai) | 100.00% | 99.93% | 99.68% | 99.67% | — | ↑ 2.18x | 0 | — | — | 10m ago |
| [智谱 AI](https://lmspeed.net/provider/zhipu-ai) | 100.00% | 100.00% | 99.99% | 100.00% | — | ↑ 1.97x | 0 | — | — | 30m ago |
| [讯飞星火](https://lmspeed.net/provider/iflytek-spark) | 99.86% | 99.75% | 98.78% | 98.78% | — | ↑ 1.25x | 0 | — | — | 17m ago |
| [丸美小沐写作](https://lmspeed.net/provider/wanmei-xiaomu-xiezuo) | 99.86% | 99.89% | 93.15% | 93.42% | — | ↑ 1.55x | 0 | — | — | 17m ago |
| [binaryYuki](https://lmspeed.net/provider/binaryyuki) | 99.85% | 99.59% | 99.46% | 99.49% | — | ↑ 2.44x | 0 | — | — | 17m ago |
| [GPTGod](https://lmspeed.net/provider/gptgod) | 99.85% | 99.88% | 99.27% | 99.28% | — | ↓ 0.47x | 0 | — | — | 30s ago |
| [V-API](https://lmspeed.net/provider/v-api) | 99.85% | 98.99% | 99.74% | 99.76% | — | ↓ 0.52x | 0 | — | — | 30s ago |
| [SUFY](https://lmspeed.net/provider/sufy) | 99.85% | 99.84% | 99.63% | 99.60% | — | ↑ 1.16x | 0 | — | — | 29s ago |
| [GPTs API](https://lmspeed.net/provider/gptsapi) | 99.84% | 95.26% | 99.72% | 99.74% | — | ↑ 2.14x | 0 | — | — | 7s ago |
| [KKSJ-AI](https://lmspeed.net/provider/kksj-ai) | 99.84% | 99.96% | 99.92% | 99.92% | — | ↑ 1.87x | 0 | — | — | 7s ago |
| [ocool AI](https://lmspeed.net/provider/ocool-ai) | 99.84% | 99.72% | 99.54% | 99.56% | — | ↑ 1.46x | 0 | — | — | 5s ago |
| [速创API](https://lmspeed.net/provider/suchuang) | 99.84% | 99.72% | 49.74% | 49.74% | — | ↑ 1.52x | 0 | — | — | 7s ago |
| [QWQ Chat API](https://lmspeed.net/provider/qwq-chat-api) | 99.84% | 99.87% | 44.95% | 44.95% | — | ↑ 1.78x | 0 | — | — | 31m ago |
| [AkashChat API](https://lmspeed.net/provider/akashchat-api) | 99.83% | 99.79% | 97.88% | 97.98% | — | ↑ 2.16x | 0 | — | — | 31m ago |
| [UniAPI](https://lmspeed.net/provider/uniai) | 99.83% | 99.87% | 99.80% | 99.81% | — | ↑ 1.67x | 0 | — | — | 31m ago |
| [七牛云](https://lmspeed.net/provider/qiniu-2) | 99.83% | 99.92% | 99.58% | 99.58% | — | ↑ 1.50x | 0 | — | — | 31m ago |
| [Gpt API](https://lmspeed.net/provider/gpt-api) | 99.83% | 99.91% | 99.96% | 99.96% | — | ↑ 1.87x | 0 | — | — | 30m ago |
| [小波 API](https://lmspeed.net/provider/xiaobo-api) | 99.83% | 99.26% | 99.92% | 99.92% | — | ↓ 0.46x | 0 | — | — | 30m ago |
| [GitHub Models](https://lmspeed.net/provider/github-models) | 99.82% | 99.91% | 97.89% | 98.00% | — | ↑ 1.99x | 0 | — | — | 30m ago |
| [KFCV50](https://lmspeed.net/provider/kfcv50) | 99.82% | 99.95% | 99.90% | 99.90% | — | ↑ 2.61x | 0 | — | — | 30m ago |
| [Sisuo API](https://lmspeed.net/provider/sisuo-new-api) | 99.82% | 99.64% | 99.58% | 99.58% | — | ↑ 1.70x | 0 | — | — | 30m ago |
| [MKE AI](https://lmspeed.net/provider/tb-api-mkeai-com) | 99.81% | 99.86% | 99.50% | 99.49% | — | ↑ 2.18x | 0 | — | — | 30m ago |
| [RinkoAI](https://lmspeed.net/provider/rinkoai-com) | 99.81% | 99.62% | 98.88% | 98.94% | — | ↑ 1.88x | 0 | — | — | 30m ago |
| [ZEN-AI VIP](https://lmspeed.net/provider/vip-zen-ai-top) | 99.81% | 99.90% | 99.83% | 99.84% | — | ↑ 1.72x | 0 | — | — | 29m ago |
| [小爱AI](https://lmspeed.net/provider/xiaoai-plus) | 99.81% | 99.90% | 99.84% | 99.85% | — | ↑ 1.28x | 0 | — | — | 29m ago |
| [YUNWU API](https://lmspeed.net/provider/yunwu-ai) | 99.81% | 99.90% | 99.75% | 99.77% | — | ↑ 2.17x | 0 | — | — | 29m ago |
| [AI98](https://lmspeed.net/provider/ai98-vip) | 99.76% | 99.77% | 82.50% | 80.20% | — | ↑ 1.44x | 0 | — | — | 28m ago |
| [火山引擎](https://lmspeed.net/provider/volcengine) | 99.76% | 99.77% | 87.62% | 85.28% | — | ↑ 1.11x | 0 | — | — | 28m ago |
| [AI Wave](https://lmspeed.net/provider/api-ai-wave-org) | 99.75% | 99.71% | 99.84% | 99.85% | — | ↑ 2.01x | 0 | — | — | 27m ago |
| [Atlas Cloud](https://lmspeed.net/provider/api-atlascloud-ai) | 99.75% | 99.82% | 23.48% | 22.30% | — | ↑ 1.94x | 0 | — | — | 28m ago |
| [云AI](https://lmspeed.net/provider/new-yunai-link) | 99.75% | 99.82% | 99.23% | 99.26% | — | ↑ 2.61x | 0 | — | — | 28m ago |
| [3173721 API](https://lmspeed.net/provider/3173721-new-api) | 99.72% | 99.78% | 25.72% | 24.43% | — | ↑ 2.30x | 0 | — | — | 10m ago |
| [N1N](https://lmspeed.net/provider/api-n1n-ai) | 99.72% | 99.78% | 93.26% | 93.26% | — | ↑ 2.10x | 0 | — | — | 9m ago |
| [钱多多 API](https://lmspeed.net/provider/api2-aigcbest-top) | 99.72% | 99.64% | 65.57% | 65.57% | — | ↑ 2.47x | 0 | — | — | 9m ago |
| [DeepRouter](https://lmspeed.net/provider/deeprouter) | 99.72% | 98.92% | 26.84% | 26.84% | — | → 0.99x | 0 | — | — | 10m ago |
| [Google Gemini API](https://lmspeed.net/provider/google-gemini-api) | 99.72% | 99.71% | 2.34% | 2.34% | — | ↑ 2.07x | 0 | — | — | 9m ago |
| [Tencent](https://lmspeed.net/provider/tencent) | 99.72% | 99.93% | 99.98% | 99.98% | — | ↑ 1.61x | 0 | — | — | 17m ago |
| [Only AV](https://lmspeed.net/provider/ai-onlyav-cn) | 99.72% | 99.93% | 97.21% | 97.21% | — | ↑ 1.64x | 0 | — | — | 8m ago |
| [Kriora](https://lmspeed.net/provider/api-kriora-com) | 99.72% | 99.49% | 99.18% | 99.18% | — | ↑ 2.48x | 0 | — | — | 8m ago |
| [SwifllyLLM](https://lmspeed.net/provider/api-swiflly-com) | 99.72% | 99.85% | 77.97% | 77.97% | — | ↑ 2.23x | 0 | — | — | 9m ago |
| [新生智码工坊](https://lmspeed.net/provider/apiport-cc-cd) | 99.72% | 99.71% | 99.61% | 99.61% | — | ↑ 2.48x | 0 | — | — | 9m ago |
| [DNSHE](https://lmspeed.net/provider/imsnake-dart-us-ci) | 99.72% | 99.93% | 58.17% | 58.17% | — | ↑ 1.31x | 0 | — | — | 8m ago |
| [美团团 API](https://lmspeed.net/provider/max-openai365-top) | 99.72% | 97.82% | 82.26% | 82.26% | — | ↓ 0.72x | 0 | — | — | 9m ago |
| [Nova AI](https://lmspeed.net/provider/once-novai-su) | 99.72% | 98.48% | 81.53% | 81.53% | — | ↓ 0.40x | 0 | — | — | 9m ago |
| [VSLLM](https://lmspeed.net/provider/vsllm-com) | 99.72% | 99.78% | 98.90% | 98.90% | — | ↑ 2.03x | 0 | — | — | 8m ago |
| [CatClaw API](https://lmspeed.net/provider/www-catclawai-top) | 99.72% | 99.86% | 98.88% | 98.88% | — | ↑ 1.94x | 0 | — | — | 9m ago |
| [Yunchu API](https://lmspeed.net/provider/api-qiulingyan-top) | 99.72% | 99.93% | 98.16% | 98.16% | — | ↑ 2.41x | 0 | — | — | 8m ago |
| [Good HIDNS](https://lmspeed.net/provider/good-hidns) | 99.72% | 99.71% | 98.66% | 98.66% | — | ↑ 1.95x | 0 | — | — | 8m ago |
| [晴辰云](https://lmspeed.net/provider/gpt-qt-cool) | 99.72% | 99.42% | 99.83% | 99.83% | — | ↑ 1.30x | 0 | — | — | 8m ago |
| [简易-API中转站](https://lmspeed.net/provider/jeniya-top) | 99.72% | 99.78% | 99.00% | 99.00% | — | ↑ 1.56x | 0 | — | — | 8m ago |
| [MMKG](https://lmspeed.net/provider/api-mmkg-cloud) | 99.72% | 99.93% | 98.85% | 98.85% | — | ↑ 2.24x | 0 | — | — | 7m ago |
| [Smz Ai](https://lmspeed.net/provider/smz6-com) | 99.72% | 99.85% | 98.47% | 98.47% | — | ↑ 2.34x | 0 | — | — | 7m ago |
| [QYES AI](https://lmspeed.net/provider/ai-qyes-top) | 99.71% | 99.85% | 66.05% | 66.05% | — | ↑ 1.27x | 0 | — | — | 7m ago |
| [VVCode](https://lmspeed.net/provider/vvcode-top) | 99.71% | 99.85% | 98.37% | 98.37% | — | ↑ 2.60x | 0 | — | — | 7m ago |
| [XiaMiAPI](https://lmspeed.net/provider/xiamiapi-xyz) | 99.71% | 99.93% | 97.48% | 97.48% | — | ↑ 1.64x | 0 | — | — | 7m ago |
| [KJK API](https://lmspeed.net/provider/api-865199-xyz) | 99.71% | 99.78% | 31.33% | 31.33% | — | ↑ 2.42x | 0 | — | — | 6m ago |
| [CLIPROXYAPI](https://lmspeed.net/provider/cpa-tongxin-de) | 99.71% | 99.93% | 14.21% | 14.21% | — | ↑ 2.23x | 0 | — | — | 6m ago |
| [Sub2API](https://lmspeed.net/provider/s2a-865199-xyz) | 99.71% | 99.78% | 99.97% | 99.97% | — | ↑ 2.39x | 0 | — | — | 6m ago |
| [SanShui API](https://lmspeed.net/provider/sanshui-api) | 99.71% | 99.85% | 95.46% | 95.68% | — | ↑ 2.28x | 0 | — | — | 17m ago |
| [Completions](https://lmspeed.net/provider/www-completions-me) | 99.71% | 99.93% | 0.69% | 0.69% | — | ↑ 1.53x | 0 | — | — | 6m ago |
| [Ciallo 公益站](https://lmspeed.net/provider/ioll-pp-ua) | 99.71% | 99.55% | 98.88% | 98.88% | — | ↑ 1.92x | 0 | — | — | 6m ago |
| [Lemon API](https://lmspeed.net/provider/justdoitme-me) | 99.71% | 98.95% | 0.00% | 0.00% | — | ↑ 2.33x | 0 | — | — | 5m ago |
| [Koyeb AI Gateway](https://lmspeed.net/provider/new-api-koyeb-app) | 99.71% | 99.92% | 98.56% | 98.56% | — | ↑ 2.30x | 0 | — | — | 5m ago |
| [CHSH API](https://lmspeed.net/provider/api-chshapi-cn) | 99.70% | 99.85% | 24.52% | 24.52% | — | ↑ 2.09x | 0 | — | — | 4m ago |
| [wuer的api站](https://lmspeed.net/provider/api-minewuer-com) | 99.70% | 99.85% | 39.40% | 39.40% | — | ↑ 2.57x | 0 | — | — | 5m ago |
| [Sunskii](https://lmspeed.net/provider/api-sunskii-com) | 99.70% | 99.85% | 99.85% | 99.85% | — | ↑ 2.64x | 0 | — | — | 4m ago |
| [ClaudeAPI Relay](https://lmspeed.net/provider/console-claudeapi-com) | 99.70% | 99.92% | 100.00% | 100.00% | — | ↑ 2.00x | 0 | — | — | 4m ago |
| [Murycarry API](https://lmspeed.net/provider/newapi-murycarry-asia) | 99.70% | 99.40% | 0.00% | 0.00% | — | ↑ 2.07x | 0 | — | — | 5m ago |
| [Kauboo API](https://lmspeed.net/provider/proxy-kauboo-com) | 99.70% | 99.92% | 0.00% | 0.00% | — | ↑ 1.48x | 0 | — | — | 5m ago |
| [DeepKey API](https://lmspeed.net/provider/deepkey-top) | 99.70% | 99.70% | 99.92% | 99.92% | — | ↑ 2.37x | 0 | — | — | 4m ago |
| [一点通](https://lmspeed.net/provider/web-01yq888-com) | 99.70% | 99.92% | 99.94% | 99.94% | — | ↑ 1.41x | 0 | — | — | 4m ago |
| [小蓝AI服务站](https://lmspeed.net/provider/www-inroi-shop) | 99.70% | 99.92% | 99.77% | 99.77% | — | ↑ 2.37x | 0 | — | — | 4m ago |
| [9527 API](https://lmspeed.net/provider/9527code-com) | 99.70% | 99.85% | 99.61% | 99.61% | — | ↑ 2.41x | 0 | — | — | 3m ago |
| [灵算](https://lmspeed.net/provider/lingsuan-top) | 99.70% | 99.85% | — | — | — | ↑ 2.28x | 0 | — | — | 3m ago |
| [Maolao API](https://lmspeed.net/provider/maolaoapi-com) | 99.70% | 99.92% | 100.00% | 100.00% | — | ↑ 2.16x | 0 | — | — | 3m ago |
| [UU API](https://lmspeed.net/provider/uuapi-net) | 99.70% | 99.70% | — | — | — | ↑ 2.02x | 0 | — | — | 3m ago |
| [ePhone AI](https://lmspeed.net/provider/ephone-ai-2) | 99.70% | 99.84% | 99.75% | 99.75% | — | ↑ 2.57x | 0 | — | — | 30s ago |
| [Jectora](https://lmspeed.net/provider/jectora) | 99.69% | 99.84% | — | — | — | ↑ 2.06x | 0 | — | — | 2m ago |
| [DuckDuck API](https://lmspeed.net/provider/duckduck-api) | 99.67% | 99.87% | 99.72% | 99.74% | — | ↑ 2.00x | 0 | — | — | 31m ago |
| [天絮 API](https://lmspeed.net/provider/tianxu-api) | 99.67% | 97.09% | 96.90% | 96.43% | — | ↑ 1.87x | 0 | — | — | 31m ago |
| [xAI](https://lmspeed.net/provider/xai) | 99.67% | 99.71% | 24.34% | 23.13% | — | ↑ 2.15x | 0 | — | — | 31m ago |
| [Koyeb Ollama Proxy](https://lmspeed.net/provider/koyeb-ollama-proxy) | 99.63% | 99.91% | 99.64% | 99.64% | — | ↑ 1.95x | 0 | — | — | 30m ago |
| [sur](https://lmspeed.net/provider/text-pollinations-ai) | 99.63% | 99.76% | 88.63% | 89.02% | — | ↑ 2.24x | 0 | — | — | 30m ago |
| [TBAI API](https://lmspeed.net/provider/tbai-api) | 99.62% | 96.69% | 5.35% | 5.08% | — | ↑ 2.25x | 0 | — | — | 30m ago |
| [OhMyGPT](https://lmspeed.net/provider/www-ohmygpt-com) | 99.61% | 99.80% | 75.68% | 76.89% | — | ↑ 2.30x | 0 | — | — | 29m ago |
| [X666 API](https://lmspeed.net/provider/x666-me) | 99.61% | 99.90% | 99.86% | 99.87% | — | ↑ 1.91x | 0 | — | — | 29m ago |
| [DeepSeek](https://lmspeed.net/provider/deepseek) | 99.58% | 99.82% | 99.98% | 99.98% | — | ↑ 2.65x | 0 | — | — | 17m ago |
| [丸美小沐](https://lmspeed.net/provider/ai-api-xn-fiqs8s) | 99.58% | 99.82% | 93.31% | 93.57% | — | ↑ 1.34x | 0 | — | — | 17m ago |
| [帆软](https://lmspeed.net/provider/fanruan) | 99.58% | 99.78% | 67.13% | 68.59% | — | ↑ 1.28x | 0 | — | — | 17m ago |
| [Undy API](https://lmspeed.net/provider/vip-undyingapi-com) | 99.57% | 94.11% | 99.87% | 99.87% | — | ↑ 2.07x | 0 | — | — | 29m ago |
| [BytesBoost](https://lmspeed.net/provider/bytesboost) | 99.56% | 99.55% | 73.96% | 75.23% | — | ↑ 2.78x | 0 | — | — | 17m ago |
| [专盾Procdn](https://lmspeed.net/provider/procdn) | 99.56% | 99.74% | 0.00% | 0.00% | — | ↑ 1.87x | 0 | — | — | 32s ago |
| [老张API](https://lmspeed.net/provider/laozhang-api) | 99.53% | 99.55% | 99.63% | 99.62% | — | ↑ 2.50x | 0 | — | — | 6s ago |
| [Kouri Ai](https://lmspeed.net/provider/api-kourichat-com) | 99.52% | 99.83% | 97.38% | 97.28% | — | ↑ 1.47x | 0 | — | — | 28m ago |
| [Deno Deploy Proxy](https://lmspeed.net/provider/deno-deploy-proxy) | 99.49% | 99.82% | 99.94% | 99.94% | — | ↑ 1.80x | 0 | — | — | 30m ago |
| [阿里云百炼 DashScope](https://lmspeed.net/provider/dashscope) | 99.44% | 99.75% | 76.99% | 78.01% | — | ↑ 1.81x | 0 | — | — | 17m ago |
| [Jeniya AI API](https://lmspeed.net/provider/jeniya-ai-api) | 99.44% | 99.57% | 25.84% | 24.54% | — | ↑ 1.41x | 0 | — | — | 10m ago |
| [Immersive Translate](https://lmspeed.net/provider/aigw1-immersivetranslate-com) | 99.44% | 99.57% | 27.04% | 27.04% | — | ↑ 1.97x | 0 | — | — | 9m ago |
| [LMProxy](https://lmspeed.net/provider/lmproxy) | 99.44% | 99.78% | 71.79% | 71.79% | — | ↑ 2.16x | 0 | — | — | 9m ago |
| [无限AI](https://lmspeed.net/provider/tokenwuxian-top) | 99.44% | 99.78% | 89.57% | 89.57% | — | ↑ 2.04x | 0 | — | — | 8m ago |
| [Zeabur](https://lmspeed.net/provider/cli-proxy-api-667-zeabur-app) | 99.43% | 99.85% | 28.39% | 28.39% | — | ↑ 2.60x | 0 | — | — | 8m ago |
| [Codex Proxy](https://lmspeed.net/provider/codex-miaomiaocode-com) | 99.42% | 99.78% | 97.80% | 97.80% | — | ↑ 1.44x | 0 | — | — | 7m ago |
| [PICO API](https://lmspeed.net/provider/pico-api) | 99.42% | 99.78% | 97.87% | 97.87% | — | ↑ 2.67x | 0 | — | — | 6m ago |
| [llm-2-api](https://lmspeed.net/provider/llm-2-api-com) | 99.42% | 99.71% | 99.93% | 99.93% | — | ↑ 2.27x | 0 | — | — | 6m ago |
| [YouYouMao API](https://lmspeed.net/provider/youyoumao-site) | 99.42% | 99.33% | 1.35% | 1.35% | — | ↑ 2.28x | 0 | — | — | 6m ago |
| [DuckCoding](https://lmspeed.net/provider/www-duckcoding-ai) | 99.41% | 99.85% | 99.67% | 99.67% | — | ↑ 1.34x | 0 | — | — | 5m ago |
| [ApolloHub](https://lmspeed.net/provider/apollohub) | 99.38% | 99.84% | — | — | — | ↑ 1.45x | 0 | — | — | 1m ago |
| [蜂鸟 API](https://lmspeed.net/provider/hummingbird-api) | 99.38% | 99.58% | — | — | — | ↑ 1.19x | 0 | — | — | 1m ago |
| [Wahoo AI](https://lmspeed.net/provider/api-wahooai-com) | 99.36% | 99.78% | 40.69% | 38.65% | — | ↑ 2.46x | 0 | — | — | 29m ago |
| [GPT Proto](https://lmspeed.net/provider/gpt-proto) | 99.32% | 99.82% | 99.73% | 99.73% | — | ↑ 1.48x | 0 | — | — | 30m ago |
| [NVIDIA NIM](https://lmspeed.net/provider/nvidia-nim) | 99.28% | 99.59% | 99.91% | 99.91% | — | ↑ 2.41x | 0 | — | — | 30m ago |
| [1984](https://lmspeed.net/provider/1984-hosting) | 99.17% | 99.16% | 75.18% | 76.22% | — | ↑ 1.36x | 0 | — | — | 31m ago |
| [小水管 API](https://lmspeed.net/provider/edge-pieixan-icu) | 99.15% | 97.39% | 98.24% | 98.24% | — | ↑ 1.12x | 0 | — | — | 8m ago |
| [Codex API](https://lmspeed.net/provider/codex-ai02-cn) | 99.13% | 99.49% | 100.00% | 100.00% | — | ↓ 0.65x | 0 | — | — | 7m ago |
| [EasyMore](https://lmspeed.net/provider/ai-easymoreapi-com) | 99.13% | 99.33% | 97.00% | 97.00% | — | ↓ 0.39x | 0 | — | — | 6m ago |
| [词元流动](https://lmspeed.net/provider/tokenflux-dev) | 99.13% | 99.63% | 99.82% | 99.82% | — | ↑ 1.63x | 0 | — | — | 6m ago |
| [CM-API 公益站](https://lmspeed.net/provider/api-chengmo-cc-cd) | 99.12% | 97.31% | 93.61% | 93.61% | — | ↑ 1.81x | 0 | — | — | 6m ago |

</details>

<details open>
<summary><strong>🟡 Degraded (68)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [飞桨AI Studio](https://lmspeed.net/provider/aistudio-baidu) | 98.93% | 99.46% | 99.75% | 99.76% | — | ↑ 1.20x | 0 | — | — | 29m ago |
| [SCNET](https://lmspeed.net/provider/api-scnet-cn) | 98.59% | 99.49% | 22.07% | 22.07% | — | ↑ 1.37x | 0 | — | — | 9m ago |
| [CxyKevin API](https://lmspeed.net/provider/newapi-cxykevin-top) | 98.59% | 99.49% | 69.87% | 69.87% | — | ↑ 1.50x | 0 | — | — | 9m ago |
| [hibestoic](https://lmspeed.net/provider/cpa-hibestoic-de) | 98.22% | 98.42% | 78.42% | 78.42% | — | ↑ 1.14x | 0 | — | — | 5m ago |
| [6345ywz API](https://lmspeed.net/provider/api-6345ywz-cn) | 98.20% | 99.24% | 99.88% | 99.88% | — | ↑ 1.46x | 0 | — | — | 3m ago |
| [全球AI](https://lmspeed.net/provider/globalai-vip) | 98.03% | 94.87% | 99.34% | 99.37% | — | ↓ 0.40x | 0 | — | — | 10m ago |
| [Xiao Wan](https://lmspeed.net/provider/web-xiaowan-ggff-net) | 98.02% | 99.35% | 74.00% | 74.00% | — | ↑ 1.70x | 0 | — | — | 9m ago |
| [兔子API](https://lmspeed.net/provider/api-tu-zi-com) | 97.63% | 99.02% | 100.00% | 100.00% | — | ↓ 0.42x | 0 | — | — | 4m ago |
| [NSCC 广州超算 DeepSeek](https://lmspeed.net/provider/nscc-gz-deepseek) | 97.47% | 96.53% | 71.06% | 69.98% | — | ↑ 1.22x | 0 | — | — | 28m ago |
| [A6api](https://lmspeed.net/provider/a6api-com) | 97.28% | 95.73% | — | — | — | ↑ 1.31x | 0 | — | — | 3m ago |
| [梦德 API](https://lmspeed.net/provider/new-api-5) | 97.28% | 98.34% | 99.77% | 99.77% | — | ↓ 0.48x | 0 | — | — | 7s ago |
| [DeerAPI](https://lmspeed.net/provider/deerapi) | 97.12% | 63.12% | 99.84% | 99.85% | — | ↑ 1.98x | 0 | — | — | 28s ago |
| [ChatAnywhere](https://lmspeed.net/provider/chatanywhere) | 96.76% | 93.07% | 99.95% | 99.95% | — | ↑ 1.87x | 0 | — | — | 32s ago |
| [Any Router](https://lmspeed.net/provider/anyrouter-top) | 96.60% | 99.05% | 99.64% | 99.64% | — | ↑ 1.35x | 0 | — | — | 8m ago |
| [Zhang19hao CLI Proxy](https://lmspeed.net/provider/zhang19hao-cli-proxy) | 96.03% | 95.85% | 55.08% | 55.08% | — | → 0.96x | 0 | — | — | 8m ago |
| [Kunkunout API](https://lmspeed.net/provider/api-kunkunout-cn) | 95.91% | 98.74% | 92.56% | 92.56% | — | ↑ 1.94x | 0 | — | — | 6m ago |
| [180txt API](https://lmspeed.net/provider/180txt-cn) | 95.81% | 98.94% | 99.82% | 99.82% | — | ↑ 2.06x | 0 | — | — | 3m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-wtxlab-com) | 95.27% | 92.53% | 99.92% | 99.92% | — | ↑ 1.81x | 0 | — | — | 5m ago |
| [Lufei公益站](https://lmspeed.net/provider/xgent-me) | 95.00% | 97.23% | 99.85% | 99.85% | — | ↑ 1.34x | 0 | — | — | 5m ago |
| [星辰·AI](https://lmspeed.net/provider/ai-centos-hk) | 94.71% | 94.96% | 99.95% | 99.95% | — | ↑ 1.75x | 0 | — | — | 5m ago |
| [Hi API](https://lmspeed.net/provider/hiapi-online) | 94.65% | 85.18% | 63.14% | 63.14% | — | ↓ 0.36x | 0 | — | — | 9m ago |
| [Altare](https://lmspeed.net/provider/console-altr-cc) | 94.09% | 96.85% | 46.47% | 48.81% | — | ↑ 1.82x | 0 | — | — | 29m ago |
| [MyWebUI API](https://lmspeed.net/provider/api-mywebui-com) | 90.80% | 97.51% | 93.54% | 93.54% | — | ↑ 2.32x | 0 | — | — | 4m ago |
| [Fengsili API](https://lmspeed.net/provider/api-fengsili-online) | 81.85% | 86.84% | 98.37% | 98.37% | — | ↑ 1.20x | 0 | — | — | 4m ago |
| [free_chatgpt_api](https://lmspeed.net/provider/free-chatgpt-api) | 81.35% | 89.64% | 99.92% | 99.92% | — | ↑ 1.88x | 0 | — | — | 31m ago |
| [CharTyr](https://lmspeed.net/provider/api-char-icu) | 79.76% | 94.88% | 0.12% | 0.11% | — | ↑ 2.49x | 0 | — | — | 28m ago |
| [Fireworks AI](https://lmspeed.net/provider/api-fireworks-ai) | 76.08% | 93.43% | 2.00% | 1.90% | — | ↑ 2.29x | 0 | — | — | 29m ago |
| [AAAI](https://lmspeed.net/provider/aaai) | 74.78% | 93.53% | 98.84% | 98.89% | — | ↑ 1.50x | 0 | — | — | 32s ago |
| [AIStack](https://lmspeed.net/provider/aistack) | 72.66% | 93.04% | 93.93% | 94.11% | — | ↑ 1.18x | 0 | — | — | 33s ago |
| [艾可API](https://lmspeed.net/provider/aicanapi-com) | 72.60% | 18.64% | 83.18% | 83.18% | — | → 1.00x | 0 | — | — | 9m ago |
| [AIGC Arthals](https://lmspeed.net/provider/aigc-arthals-ink) | 72.51% | 93.05% | 65.56% | 67.23% | — | ↑ 1.27x | 0 | — | — | 33s ago |
| [Novita AI](https://lmspeed.net/provider/novita-ai) | 70.93% | 90.47% | 99.93% | 99.93% | — | ↑ 1.93x | 0 | — | — | 7s ago |
| [星见雅 API](https://lmspeed.net/provider/api-xinjianya-top) | 70.14% | 38.86% | 98.07% | 98.12% | — | ↑ 1.31x | 0 | — | — | 10m ago |
| [霸气公益平台](https://lmspeed.net/provider/ai-121628-xyz) | 70.00% | 17.89% | 99.82% | 99.82% | — | → 1.00x | 0 | — | — | 5m ago |
| [小老鼠的奶酪工坊-酒馆聊天api](https://lmspeed.net/provider/api-tniay-top) | 69.44% | 17.69% | 96.87% | 96.87% | — | → 1.00x | 0 | — | — | 4m ago |
| [初叶🍂Furry API](https://lmspeed.net/provider/ai-chuyel-top) | 69.39% | 17.91% | 95.25% | 95.25% | — | → 1.00x | 0 | — | — | 6m ago |
| [AIGCBAR](https://lmspeed.net/provider/api-aigc-bar) | 68.84% | 70.76% | 97.75% | 97.75% | — | ↑ 1.39x | 0 | — | — | 8m ago |
| [SeoSycy API](https://lmspeed.net/provider/seosycy-api) | 66.43% | 85.06% | 52.06% | 54.05% | — | ↑ 1.95x | 0 | — | — | 17m ago |
| [中国教育和科研计算机网CERNET](https://lmspeed.net/provider/models-sjtu-edu-cn) | 66.01% | 90.70% | 10.72% | 10.72% | — | → 1.05x | 0 | — | — | 8m ago |
| [FineOneAPI](https://lmspeed.net/provider/fineoneapi) | 65.85% | 91.00% | 98.97% | 98.92% | — | ↑ 1.26x | 0 | — | — | 17m ago |
| [Moonshot](https://lmspeed.net/provider/moonshot) | 64.10% | 90.52% | 85.63% | 86.23% | — | ↑ 1.53x | 0 | — | — | 6s ago |
| [ModelPool](https://lmspeed.net/provider/www-modelpool-cn) | 64.02% | 90.77% | 87.06% | 87.06% | — | ↑ 1.30x | 0 | — | — | 8m ago |
| [联通云](https://lmspeed.net/provider/aigw-jnzs5-cucloud-cn-8443) | 63.17% | 90.33% | 44.62% | 44.62% | — | ↑ 1.54x | 0 | — | — | 8m ago |
| [腾讯混元](https://lmspeed.net/provider/tencent-hunyuan) | 60.96% | 90.07% | 62.50% | 64.20% | — | ↑ 1.20x | 0 | — | — | 7s ago |
| [遂人API](https://lmspeed.net/provider/qkznpnwlumic-sealosgzg-site) | 60.62% | 89.53% | 83.85% | 83.85% | — | ↑ 2.56x | 0 | — | — | 8m ago |
| [中国科技云大模型 API 开放平台](https://lmspeed.net/provider/uni-api-cstcloud-cn) | 60.36% | 89.73% | 98.53% | 98.53% | — | ↑ 1.19x | 0 | — | — | 4m ago |
| [LongCat API](https://lmspeed.net/provider/longcat-api) | 60.31% | 89.92% | 52.41% | 54.78% | — | ↑ 1.17x | 0 | — | — | 29m ago |
| [百万API](https://lmspeed.net/provider/baiwan-api) | 60.07% | 89.77% | 99.32% | 99.09% | — | ↑ 1.11x | 0 | — | — | 31m ago |
| [6i2](https://lmspeed.net/provider/www-6i2-com) | 60.06% | 89.27% | 6.48% | 6.48% | — | ↑ 1.52x | 0 | — | — | 4m ago |
| [AI Tools](https://lmspeed.net/provider/platform-aitools-cfd) | 59.51% | 88.61% | 75.67% | 76.88% | — | ↑ 1.85x | 0 | — | — | 30m ago |
| [极速AI](https://lmspeed.net/provider/v2-aicodee-com) | 59.48% | 89.67% | 83.10% | 83.10% | — | ↑ 1.18x | 0 | — | — | 7m ago |
| [Lanyun](https://lmspeed.net/provider/lanyun) | 59.38% | 89.81% | 96.15% | 96.32% | — | ↑ 1.19x | 0 | — | — | 30m ago |
| [LLMService](https://lmspeed.net/provider/llmservice) | 58.96% | 85.88% | 24.25% | 23.09% | — | ↑ 1.28x | 0 | — | — | 30m ago |
| [简小智API中转站](https://lmspeed.net/provider/newapi-jianxiaozhi-chat) | 58.31% | 89.23% | 86.94% | 86.83% | — | ↑ 1.16x | 0 | — | — | 10m ago |
| [Sealos AI Gateway](https://lmspeed.net/provider/new-api-fivvoakg-sealosbja-site) | 57.10% | 29.64% | 100.00% | 100.00% | — | ↑ 1.15x | 0 | — | — | 5m ago |
| [352287 API](https://lmspeed.net/provider/352287-api) | 56.09% | 88.71% | 97.44% | 97.57% | — | ↑ 1.25x | 0 | — | — | 30m ago |
| [柠檬API](https://lmspeed.net/provider/new-lemonapi-site) | 53.39% | 71.12% | 44.99% | 44.99% | — | ↑ 1.29x | 0 | — | — | 9m ago |
| [我不是AI神](https://lmspeed.net/provider/api-udcode-cn) | 53.11% | 87.96% | 69.01% | 69.01% | — | ↑ 1.09x | 0 | — | — | 9m ago |
| [Sealos](https://lmspeed.net/provider/new-api-imnlocrv-sealoshzh-site) | 52.97% | 87.79% | 48.46% | 48.46% | — | ↑ 1.34x | 0 | — | — | 8m ago |
| [ApiToken Online](https://lmspeed.net/provider/apitoken-online) | 51.05% | 13.31% | 91.43% | 91.43% | — | → 1.01x | 0 | — | — | 3m ago |
| [Gitee AI](https://lmspeed.net/provider/gitee-ai) | 50.78% | 86.62% | 61.33% | 63.15% | — | → 0.99x | 0 | — | — | 28m ago |
| [MiniMax](https://lmspeed.net/provider/minimax) | 49.86% | 86.99% | 93.16% | 93.16% | — | ↑ 1.18x | 0 | — | — | 8m ago |
| [WAADRI](https://lmspeed.net/provider/new-waadri-top) | 48.98% | 76.61% | 7.76% | 7.76% | — | ↓ 0.90x | 0 | — | — | 6m ago |
| [91VIP API](https://lmspeed.net/provider/hcg-pippi-top) | 48.73% | 64.17% | 96.18% | 96.18% | — | ↑ 1.37x | 0 | — | — | 8m ago |
| [Xinference](https://lmspeed.net/provider/xinference) | 44.35% | 82.51% | 0.00% | 0.00% | — | ↑ 1.10x | 0 | — | — | 29m ago |
| [AI发财网](https://lmspeed.net/provider/ai-facai-cloudns-org) | 40.88% | 81.55% | 96.89% | 96.89% | — | ↑ 2.19x | 0 | — | — | 6m ago |
| [慕鸢の公益站](https://lmspeed.net/provider/newapi-linuxdo-edu-rs) | 38.24% | 31.23% | 98.59% | 98.59% | — | ↑ 1.92x | 0 | — | — | 5m ago |
| [零一万物](https://lmspeed.net/provider/lingyiwanwu) | 29.24% | 52.00% | 69.41% | 70.89% | — | ↑ 1.16x | 0 | — | — | 5s ago |

</details>

<details open>
<summary><strong>🔴 Down (406)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [优质企业级中转API 始终坚持只做 Pro 号池、高品质 ,尊重安全隐私。](https://lmspeed.net/provider/api-17nas-com) | 100.00% | 99.85% | 99.75% | 99.75% | — | ↑ 1.63x | 0 | — | — | 3m ago |
| [CDKAPI](https://lmspeed.net/provider/cdkapi) | 100.00% | 100.00% | — | — | — | ↑ 1.21x | 0 | — | — | 1m ago |
| [Codely](https://lmspeed.net/provider/codely) | 100.00% | 99.92% | — | — | — | ↑ 1.23x | 0 | — | — | 2m ago |
| [GrooRoute Pro](https://lmspeed.net/provider/grooroutepro) | 100.00% | 99.84% | — | — | — | ↑ 1.81x | 0 | — | — | 2m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-lm-studio) | 100.00% | 99.93% | 66.42% | 66.42% | — | ↑ 1.39x | 0 | — | — | 10m ago |
| [Jasper](https://lmspeed.net/provider/jasper) | 100.00% | 100.00% | — | — | — | ↑ 1.46x | 0 | — | — | 2m ago |
| [LinoRoute](https://lmspeed.net/provider/linoroute) | 100.00% | 99.77% | — | — | — | ↑ 2.24x | 0 | — | — | 2m ago |
| [Lutheos](https://lmspeed.net/provider/lutheos) | 100.00% | 99.69% | — | — | — | ↑ 1.41x | 0 | — | — | 1m ago |
| [绿API](https://lmspeed.net/provider/lvapi-vip) | 100.00% | 99.92% | — | — | — | ↑ 1.46x | 0 | — | — | 2m ago |
| [NovAI](https://lmspeed.net/provider/novai) | 100.00% | 99.92% | — | — | — | ↑ 1.36x | 0 | — | — | 1m ago |
| [Openference](https://lmspeed.net/provider/openference) | 100.00% | 99.92% | — | — | — | ↑ 2.13x | 0 | — | — | 2m ago |
| [柚子的公益站](https://lmspeed.net/provider/provider-ai-bayunzi-shop) | 100.00% | 99.24% | — | — | — | ↓ 0.40x | 0 | — | — | 3m ago |
| [Yudin AI](https://lmspeed.net/provider/yudin) | 100.00% | 99.79% | — | — | — | ↑ 1.11x | 0 | — | — | 1m ago |
| [Yusr.ai](https://lmspeed.net/provider/yusr-ai) | 100.00% | 99.92% | — | — | — | ↑ 2.29x | 0 | — | — | 1m ago |
| [zlkpro](https://lmspeed.net/provider/zlkpro) | 100.00% | 99.24% | — | — | — | ↑ 1.47x | 0 | — | — | 2m ago |
| [TokenGo](https://lmspeed.net/provider/thorbase) | 99.71% | 99.78% | 98.95% | 98.95% | — | ↑ 1.86x | 0 | — | — | 6m ago |
| [UoCode](https://lmspeed.net/provider/uocode) | 99.70% | 99.92% | 99.94% | 99.94% | — | ↑ 2.18x | 0 | — | — | 4m ago |
| [N89医费](https://lmspeed.net/provider/zyf-12040414-xyz) | 99.70% | 99.92% | 100.00% | 100.00% | — | ↑ 1.31x | 0 | — | — | 3m ago |
| [iTokens](https://lmspeed.net/provider/itokens) | 99.70% | 99.62% | — | — | — | ↑ 1.37x | 0 | — | — | 2m ago |
| [Vyce Ai](https://lmspeed.net/provider/vyce-ai) | 99.70% | 66.49% | — | — | — | ↑ 1.47x | 0 | — | — | 2m ago |
| [DeadlySignal API](https://lmspeed.net/provider/deadlysignal) | 99.69% | 99.77% | — | — | — | ↑ 1.60x | 0 | — | — | 2m ago |
| [KiosAPI](https://lmspeed.net/provider/kiosapi) | 99.69% | 99.92% | — | — | — | ↑ 1.34x | 0 | — | — | 2m ago |
| [NightRouter](https://lmspeed.net/provider/nightrouter) | 99.69% | 99.77% | — | — | — | ↑ 1.53x | 0 | — | — | 2m ago |
| [PollyAI](https://lmspeed.net/provider/pollyai) | 99.69% | 99.92% | — | — | — | ↑ 1.15x | 0 | — | — | 2m ago |
| [Profundo AI](https://lmspeed.net/provider/profundo-ai) | 99.69% | 99.53% | — | — | — | ↑ 1.38x | 0 | — | — | 2m ago |
| [QuartzRouter](https://lmspeed.net/provider/quartzrouter) | 99.69% | 99.84% | — | — | — | ↑ 1.70x | 0 | — | — | 2m ago |
| [88API](https://lmspeed.net/provider/88api) | 99.69% | 99.82% | — | — | — | ↑ 1.47x | 0 | — | — | 1m ago |
| [AIWave](https://lmspeed.net/provider/aiwave-team) | 99.69% | 99.84% | — | — | — | ↑ 1.29x | 0 | — | — | 1m ago |
| [Fuel API](https://lmspeed.net/provider/fuel-api) | 99.69% | 99.92% | — | — | — | ↑ 2.42x | 0 | — | — | 1m ago |
| [ohmyapis.store](https://lmspeed.net/provider/ohmyapis-store) | 99.69% | 99.53% | — | — | — | ↑ 1.47x | 0 | — | — | 1m ago |
| [IMIKUFANS-CyaniAgent](https://lmspeed.net/provider/mix-api) | 99.44% | 99.78% | 38.36% | 38.36% | — | ↑ 2.41x | 0 | — | — | 9m ago |
| [极速蹬](https://lmspeed.net/provider/jisudeng) | 99.39% | 99.69% | — | — | — | ↑ 1.51x | 0 | — | — | 2m ago |
| [LGDfortAPI · 藜谷地区](https://lmspeed.net/provider/lgdfortapi) | 99.38% | 99.22% | — | — | — | ↑ 1.20x | 0 | — | — | 1m ago |
| [Unlimited AI](https://lmspeed.net/provider/unlimited-ai) | 99.38% | 99.61% | — | — | — | ↓ 0.88x | 0 | — | — | 1m ago |
| [Right Code](https://lmspeed.net/provider/right-codes) | 98.87% | 99.57% | 31.58% | 31.58% | — | ↑ 1.43x | 0 | — | — | 10m ago |
| [helstera](https://lmspeed.net/provider/helstera) | 98.77% | 98.74% | — | — | — | ↑ 1.30x | 0 | — | — | 1m ago |
| [Cuz AI](https://lmspeed.net/provider/ai-cuz-lab-space) | 98.50% | 89.36% | 100.00% | 100.00% | — | ↑ 1.29x | 0 | — | — | 3m ago |
| [S3AI API](https://lmspeed.net/provider/s3ai-api) | 97.57% | 94.95% | — | — | — | ↑ 1.28x | 0 | — | — | 2m ago |
| [AI Fujcloud](https://lmspeed.net/provider/ai-fujcloud) | 96.36% | 93.74% | — | — | — | ↑ 1.41x | 0 | — | — | 2m ago |
| [PawsAI](https://lmspeed.net/provider/ai-furry-edu-gr) | 95.17% | 98.71% | 99.34% | 99.34% | — | ↑ 1.98x | 0 | — | — | 2m ago |
| [Yomi API](https://lmspeed.net/provider/yomi-api) | 95.11% | 98.76% | — | — | — | ↑ 1.70x | 0 | — | — | 2m ago |
| [清风阁API](https://lmspeed.net/provider/qfg996) | 87.42% | 58.81% | — | — | — | ↓ 0.38x | 0 | — | — | 2m ago |
| [小辣椒](https://lmspeed.net/provider/yyds-215-im) | 81.21% | 95.22% | 98.78% | 98.78% | — | ↑ 1.86x | 0 | — | — | 7m ago |
| [R的API小站](https://lmspeed.net/provider/api-xiaor-online) | 69.77% | 92.17% | 83.46% | 83.46% | — | ↑ 1.14x | 0 | — | — | 9m ago |
| [Lumi API](https://lmspeed.net/provider/api-heang-top) | 69.53% | 90.56% | 99.61% | 99.61% | — | ↑ 1.30x | 0 | — | — | 4m ago |
| [共绩算力（算了么 API）](https://lmspeed.net/provider/api-suanli-cn) | 66.14% | 91.32% | 66.95% | 68.41% | — | ↑ 1.29x | 0 | — | — | 17m ago |
| [hzfox](https://lmspeed.net/provider/hzfox) | 66.09% | 89.97% | 64.71% | 66.07% | — | → 1.00x | 0 | — | — | 17m ago |
| [共绩算力](https://lmspeed.net/provider/550c-cloud) | 65.15% | 91.74% | 66.56% | 68.13% | — | ↑ 1.21x | 0 | — | — | 27m ago |
| [Hornsun](https://lmspeed.net/provider/hornsun) | 64.61% | 90.86% | 73.84% | 75.11% | — | ↑ 1.36x | 0 | — | — | 17m ago |
| [Real AI WAN](https://lmspeed.net/provider/token-realaiwan-com) | 61.38% | 87.09% | 82.00% | 82.00% | — | → 1.04x | 0 | — | — | 3m ago |
| [ModelScope](https://lmspeed.net/provider/api-inference-modelscope-cn) | 61.03% | 90.56% | 99.63% | 99.65% | — | ↑ 1.19x | 0 | — | — | 28m ago |
| [Joyue](https://lmspeed.net/provider/joyue) | 59.83% | 86.32% | 0.00% | 0.00% | — | ↑ 1.07x | 0 | — | — | 29m ago |
| [箴理科技](https://lmspeed.net/provider/provider) | 59.23% | 85.35% | 74.58% | 75.72% | — | ↑ 1.09x | 0 | — | — | 30m ago |
| [天翼云](https://lmspeed.net/provider/ctyun) | 58.15% | 82.10% | 48.26% | 50.52% | — | → 0.96x | 0 | — | — | 17m ago |
| [DMXAPI](https://lmspeed.net/provider/www-dmxapi-cn) | 57.73% | 89.15% | 85.64% | 86.29% | — | ↑ 1.37x | 0 | — | — | 29m ago |
| [MyDamoxing](https://lmspeed.net/provider/mydamoxing-cn) | 54.39% | 88.27% | 91.87% | 91.87% | — | ↑ 2.30x | 0 | — | — | 8m ago |
| [LLM PM](https://lmspeed.net/provider/llm-pm) | 53.35% | 48.46% | 42.12% | 40.01% | — | ↑ 1.54x | 0 | — | — | 29m ago |
| [OpenApi](https://lmspeed.net/provider/openrealm) | 52.89% | 13.44% | — | — | — | → 1.00x | 0 | — | — | 2m ago |
| [PPIO](https://lmspeed.net/provider/ppio) | 47.70% | 78.76% | 50.36% | 52.45% | — | ↑ 1.19x | 0 | — | — | 17m ago |
| [百度千帆](https://lmspeed.net/provider/baidu-qianfan) | 46.83% | 84.73% | 91.98% | 91.98% | — | ↑ 1.10x | 0 | — | — | 17m ago |
| [SiliconFlow](https://lmspeed.net/provider/siliconflow) | 44.33% | 85.24% | 93.62% | 93.77% | — | ↑ 1.18x | 0 | — | — | 30m ago |
| [AiroeAI](https://lmspeed.net/provider/ai-airoe-cn) | 43.47% | 44.23% | 78.04% | 74.22% | — | → 1.04x | 0 | — | — | 28m ago |
| [Water255 API](https://lmspeed.net/provider/api-water255-top) | 42.17% | 85.24% | 100.00% | 100.00% | — | → 1.01x | 0 | — | — | 3m ago |
| [云智API](https://lmspeed.net/provider/yunzhiapi-cn) | 37.29% | 9.59% | 91.72% | 91.72% | — | → 1.00x | 0 | — | — | 8m ago |
| [Infini AI](https://lmspeed.net/provider/infini-ai) | 35.73% | 66.77% | 99.77% | 99.78% | — | ↑ 1.05x | 0 | — | — | 30m ago |
| [JuCode](https://lmspeed.net/provider/api-jucode-cn) | 31.95% | 82.65% | 87.87% | 87.87% | — | ↑ 1.19x | 0 | — | — | 4m ago |
| [OAI2API](https://lmspeed.net/provider/oai2api-com) | 30.18% | 7.69% | 99.97% | 99.97% | — | → 1.00x | 0 | — | — | 5m ago |
| [天宫造物](https://lmspeed.net/provider/cpa-tgzw-shop) | 28.90% | 81.56% | 98.96% | 98.96% | — | ↑ 1.36x | 0 | — | — | 8m ago |
| [草丛GPT中转站](https://lmspeed.net/provider/ai-adbog-com) | 24.85% | 79.23% | 73.96% | 73.96% | — | ↑ 1.55x | 0 | — | — | 4m ago |
| [WxiAI API](https://lmspeed.net/provider/api-wxiai-com) | 23.65% | 12.54% | 99.85% | 99.85% | — | ↑ 1.32x | 0 | — | — | 3m ago |
| [YearnstudioAI](https://lmspeed.net/provider/yearnstudio) | 20.49% | 8.07% | — | — | — | ↑ 1.11x | 0 | — | — | 1m ago |
| [exosai](https://lmspeed.net/provider/exosai) | 8.92% | 50.43% | — | — | — | ↓ 0.92x | 0 | — | — | 1m ago |
| [Imerji LLM](https://lmspeed.net/provider/imerji-llm) | 6.87% | 10.58% | 0.11% | 0.10% | — | ↑ 1.67x | 0 | — | — | 27m ago |
| [情酱的API站](https://lmspeed.net/provider/api-byebug-cn) | 1.19% | 22.68% | 72.40% | 72.40% | — | ↑ 2.27x | 0 | — | — | 4m ago |
| [081007 API](https://lmspeed.net/provider/081007-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [429496 AI](https://lmspeed.net/provider/429496-ai) | 0.00% | 0.00% | 59.84% | 59.84% | — | — | 0 | — | — | 8m ago |
| [665 API](https://lmspeed.net/provider/665-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [一叶知秋API](https://lmspeed.net/provider/88996-cloud) | 0.00% | 0.00% | 97.84% | 97.94% | — | — | 0 | — | — | 28m ago |
| [91VIP](https://lmspeed.net/provider/91vip-futureppo-top) | 0.00% | 0.00% | 70.78% | 70.78% | — | — | 0 | — | — | 8m ago |
| [97公益站 AI API Gateway](https://lmspeed.net/provider/97gongyizhan-ai-api-gateway) | 0.00% | 0.00% | 52.44% | 52.44% | — | — | 0 | — | — | 8m ago |
| [theoldllm-api-pro](https://lmspeed.net/provider/a1-6661966-xyz) | 0.00% | 0.00% | 5.20% | 5.20% | — | — | 0 | — | — | 10m ago |
| [AASS API](https://lmspeed.net/provider/aass-api) | 0.00% | 0.00% | 99.61% | 99.61% | — | — | 0 | — | — | 32s ago |
| [Academic Sanctum](https://lmspeed.net/provider/academic-sanctum) | 0.00% | 0.00% | 10.68% | 10.24% | — | — | 0 | — | — | 17m ago |
| [Pspi API](https://lmspeed.net/provider/ah-pspi-ink) | 0.00% | 0.00% | 88.73% | 88.73% | — | — | 0 | — | — | 6m ago |
| [AI中转站](https://lmspeed.net/provider/ai-192700-xyz) | 0.00% | 0.00% | 47.31% | 47.31% | — | — | 0 | — | — | 7m ago |
| [Zer0by](https://lmspeed.net/provider/ai-1seey-com) | 0.00% | 67.52% | 98.02% | 98.02% | — | — | 0 | — | — | 7m ago |
| [Amethyst AI](https://lmspeed.net/provider/ai-amethyst-ltd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [Freddy Greve](https://lmspeed.net/provider/ai-api-freddygreve-com) | 0.00% | 0.00% | 3.30% | 3.13% | — | — | 0 | — | — | 28m ago |
| [祥云互联](https://lmspeed.net/provider/ai-cloudcatc-cn-91) | 0.00% | 0.00% | 79.86% | 79.86% | — | — | 0 | — | — | 6m ago |
| [Dext API](https://lmspeed.net/provider/ai-dext-top) | 0.00% | 0.53% | — | — | — | — | 0 | — | — | 3m ago |
| [丰思理 AI](https://lmspeed.net/provider/ai-fengsili-online) | 0.00% | 0.00% | 64.61% | 64.61% | — | — | 0 | — | — | 7m ago |
| [黑与白公益站](https://lmspeed.net/provider/ai-hybgzs-com) | 0.00% | 0.00% | 37.34% | 40.15% | — | — | 0 | — | — | 28m ago |
| [JC AI API](https://lmspeed.net/provider/ai-jc-ai-co) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 3m ago |
| [Lumin AI](https://lmspeed.net/provider/ai-luminai-cc) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [AI Platform](https://lmspeed.net/provider/ai-platform-danke666-top) | 0.00% | 0.00% | 75.41% | 76.64% | — | — | 0 | — | — | 29m ago |
| [AI Proxy Service](https://lmspeed.net/provider/ai-proxy-4ba-cn-co) | 0.00% | 0.00% | 30.15% | 33.64% | — | — | 0 | — | — | 29m ago |
| [Smart API](https://lmspeed.net/provider/ai-smartall-cloud) | 0.00% | 50.38% | 99.97% | 99.97% | — | — | 0 | — | — | 4m ago |
| [WSocket AI](https://lmspeed.net/provider/ai-wsocket-xyz) | 0.00% | 0.00% | 88.70% | 88.70% | — | — | 0 | — | — | 7m ago |
| [Nebula AI](https://lmspeed.net/provider/ai-xae-ccwu-cc) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 5m ago |
| [Xem8k5 AI](https://lmspeed.net/provider/ai-xem8k5-top) | 0.00% | 0.00% | 99.65% | 99.65% | — | — | 0 | — | — | 5m ago |
| [云飞 AI](https://lmspeed.net/provider/ai-yunfei-best) | 0.00% | 31.90% | 98.56% | 98.56% | — | — | 0 | — | — | 7m ago |
| [Neb 公益站](https://lmspeed.net/provider/ai-zzhdsgsss-xyz) | 0.00% | 0.00% | 90.14% | 90.14% | — | — | 0 | — | — | 6m ago |
| [Yanami](https://lmspeed.net/provider/aiapi-yanami-vip) | 0.00% | 0.00% | 85.33% | 85.33% | — | — | 0 | — | — | 7m ago |
| [AICNN](https://lmspeed.net/provider/aicnn) | 0.00% | 0.00% | 82.82% | 83.66% | — | — | 0 | — | — | 17m ago |
| [Aidaxianyi Endpoint](https://lmspeed.net/provider/aidaxianyi-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [AidRouter](https://lmspeed.net/provider/aidrouter-qzz-io) | 0.00% | 0.00% | 21.09% | 21.09% | — | — | 0 | — | — | 9m ago |
| [AIO通用智能服务平台](https://lmspeed.net/provider/aio-intelligence) | 0.00% | 0.00% | 83.86% | 84.65% | — | — | 0 | — | — | 30m ago |
| [Akass API](https://lmspeed.net/provider/akass-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [Akemidia MUA (HF Space)](https://lmspeed.net/provider/akemidia-mua-hf) | 0.00% | 0.00% | 74.00% | 75.27% | — | — | 0 | — | — | 17m ago |
| [阿里巴巴 IdeaLab](https://lmspeed.net/provider/alibaba-idealab) | 0.00% | 0.00% | 55.79% | 57.88% | — | — | 0 | — | — | 30m ago |
| [Alibaba PAI-EAS Endpoint](https://lmspeed.net/provider/alibaba-pai-eas-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6s ago |
| [GPT Load (AllAI)](https://lmspeed.net/provider/allaiload-dpdns-org) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [ALMZBH API](https://lmspeed.net/provider/almzbh-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 17m ago |
| [Puzhehei](https://lmspeed.net/provider/api) | 0.00% | 0.00% | 69.43% | 70.96% | — | — | 0 | — | — | 31m ago |
| [FastRouter](https://lmspeed.net/provider/api-055ai-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 17m ago |
| [SkyAI](https://lmspeed.net/provider/api-071572-xyz) | 0.00% | 0.00% | 19.60% | 19.82% | — | — | 0 | — | — | 28m ago |
| [Spaceship](https://lmspeed.net/provider/api-102298-xyz) | 0.00% | 0.00% | 83.11% | 83.11% | — | — | 0 | — | — | 6m ago |
| [102417 API](https://lmspeed.net/provider/api-102417-xyz) | 0.00% | 0.00% | 13.15% | 13.15% | — | — | 0 | — | — | 8m ago |
| [10dian-API](https://lmspeed.net/provider/api-10dian-ai-top) | 0.00% | 0.00% | 44.49% | 44.49% | — | — | 0 | — | — | 9m ago |
| [哈基米API](https://lmspeed.net/provider/api-123chat-top) | 0.00% | 0.00% | 86.73% | 87.39% | — | — | 0 | — | — | 29m ago |
| [Sub2API](https://lmspeed.net/provider/api-123nhh-me) | 0.00% | 0.00% | 30.30% | 30.30% | — | — | 0 | — | — | 9m ago |
| [霁风のAPI站](https://lmspeed.net/provider/api-2006038-xyz) | 0.00% | 0.00% | 68.70% | 68.70% | — | — | 0 | — | — | 4m ago |
| [42公益站](https://lmspeed.net/provider/api-42w-shop) | 0.00% | 0.00% | 98.75% | 98.75% | — | — | 0 | — | — | 6m ago |
| [CHB API](https://lmspeed.net/provider/api-464888-xyz) | 0.00% | 0.00% | 77.00% | 78.14% | — | — | 0 | — | — | 10m ago |
| [包子铺](https://lmspeed.net/provider/api-5202030-xyz) | 0.00% | 0.00% | 98.05% | 98.15% | — | — | 0 | — | — | 29m ago |
| [AI Claw API](https://lmspeed.net/provider/api-ai-claw-cloud) | 0.00% | 0.00% | 91.90% | 91.90% | — | — | 0 | — | — | 3m ago |
| [AI5](https://lmspeed.net/provider/api-ai5-my) | 0.00% | 0.00% | 78.64% | 78.64% | — | — | 0 | — | — | 7m ago |
| [AiXiaobai API](https://lmspeed.net/provider/api-aixiaobai-pro) | 0.00% | 0.00% | 99.93% | 99.93% | — | — | 0 | — | — | 3m ago |
| [Amethyst AI](https://lmspeed.net/provider/api-amethyst-ltd) | 0.00% | 0.00% | 3.12% | 3.12% | — | — | 0 | — | — | 9m ago |
| [Anannas](https://lmspeed.net/provider/api-anannas-ai) | 0.00% | 0.00% | 34.10% | 32.40% | — | — | 0 | — | — | 29m ago |
| [Aoixx API](https://lmspeed.net/provider/api-aoixx-com) | 0.00% | 0.00% | 76.21% | 76.21% | — | — | 0 | — | — | 5m ago |
| [Chibanban](https://lmspeed.net/provider/api-chibanban-de) | 0.00% | 0.00% | 51.47% | 48.90% | — | — | 0 | — | — | 29m ago |
| [CodeXE](https://lmspeed.net/provider/api-codexe-top) | 0.00% | 61.77% | 90.67% | 90.67% | — | — | 0 | — | — | 3m ago |
| [碳硅生命体](https://lmspeed.net/provider/api-csmindai-com) | 0.00% | 0.00% | 45.11% | 47.85% | — | — | 0 | — | — | 29m ago |
| [DEV88](https://lmspeed.net/provider/api-dev88-tech) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 5m ago |
| [YX 公益站](https://lmspeed.net/provider/api-dx001-ggff-net) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 5m ago |
| [EnenCloud API](https://lmspeed.net/provider/api-enencloud-top) | 0.00% | 0.00% | 31.88% | 31.88% | — | — | 0 | — | — | 9m ago |
| [ETC API](https://lmspeed.net/provider/api-etc-moe) | 0.00% | 0.00% | 99.73% | 99.73% | — | — | 0 | — | — | 5m ago |
| [Frontier Intelligence](https://lmspeed.net/provider/api-frontier-intelligence-tech) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [Future Hub](https://lmspeed.net/provider/api-futureppo-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 3m ago |
| [Can API](https://lmspeed.net/provider/api-guantou-space) | 0.00% | 67.88% | 98.72% | 98.72% | — | — | 0 | — | — | 3m ago |
| [Gue API](https://lmspeed.net/provider/api-gueai-com) | 0.00% | 0.00% | 83.72% | 84.44% | — | — | 0 | — | — | 29m ago |
| [Hank Workspace API](https://lmspeed.net/provider/api-hankworkspace-cn) | 0.00% | 0.00% | 32.34% | 32.34% | — | — | 0 | — | — | 4m ago |
| [fffaa AI](https://lmspeed.net/provider/api-heabl-top) | 0.00% | 0.00% | 64.69% | 64.69% | — | — | 0 | — | — | 7m ago |
| [HotaruAPI](https://lmspeed.net/provider/api-hotaruapi-top) | 0.00% | 0.00% | 46.41% | 46.41% | — | — | 0 | — | — | 9m ago |
| [Only for Linux.DO](https://lmspeed.net/provider/api-ibs-gss-top) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [Kterna](https://lmspeed.net/provider/api-kterna-xyz) | 0.00% | 0.00% | 47.55% | 50.25% | — | — | 0 | — | — | 28m ago |
| [SWT-API](https://lmspeed.net/provider/api-lhyb-dpdns-org) | 0.00% | 0.00% | 96.04% | 96.06% | — | — | 0 | — | — | 28m ago |
| [LiteRouter](https://lmspeed.net/provider/api-literouter-com) | 0.00% | 0.00% | 69.29% | 69.29% | — | — | 0 | — | — | 6m ago |
| [MineWuer API](https://lmspeed.net/provider/api-minewuer-top) | 0.00% | 0.00% | 64.35% | 64.35% | — | — | 0 | — | — | 9m ago |
| [天云港模型开放平台](https://lmspeed.net/provider/api-model-yungnet-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 4m ago |
| [mol](https://lmspeed.net/provider/api-mol-us-ci) | 0.00% | 0.00% | 26.33% | 26.33% | — | — | 0 | — | — | 8m ago |
| [Navy API](https://lmspeed.net/provider/api-navy) | 0.00% | 0.00% | 98.70% | 98.70% | — | — | 0 | — | — | 4m ago |
| [OnprsCodexApi](https://lmspeed.net/provider/api-onprs-top) | 0.00% | 0.00% | 97.23% | 97.23% | — | — | 0 | — | — | 3m ago |
| [ORBIAI](https://lmspeed.net/provider/api-orbiai-cloud) | 0.00% | 0.00% | 47.90% | 50.43% | — | — | 0 | — | — | 29m ago |
| [Poixe API](https://lmspeed.net/provider/api-poixe-com) | 0.00% | 0.00% | 75.41% | 75.41% | — | — | 0 | — | — | 6m ago |
| [Sliam](https://lmspeed.net/provider/api-sliam-site) | 0.00% | 0.00% | 90.79% | 90.79% | — | — | 0 | — | — | 7m ago |
| [SMLC666 API](https://lmspeed.net/provider/api-smlc666-top) | 0.00% | 4.34% | 50.15% | 50.15% | — | — | 0 | — | — | 10m ago |
| [uglycat](https://lmspeed.net/provider/api-uglycat-cc) | 0.00% | 0.00% | 98.37% | 98.37% | — | — | 0 | — | — | 8m ago |
| [Venlacy](https://lmspeed.net/provider/api-venlacy-top) | 0.00% | 0.00% | 32.48% | 32.48% | — | — | 0 | — | — | 10m ago |
| [神马中转API](https://lmspeed.net/provider/api-whatai-cc) | 0.00% | 0.00% | 99.98% | 99.98% | — | — | 0 | — | — | 4m ago |
| [Grok2API](https://lmspeed.net/provider/api-xiaowan-us-ci) | 0.00% | 0.00% | 64.92% | 64.92% | — | — | 0 | — | — | 9m ago |
| [巨量API](https://lmspeed.net/provider/api-yidvps-cn) | 0.00% | 0.00% | 97.74% | 97.74% | — | — | 0 | — | — | 7m ago |
| [ZhenHaoJi API](https://lmspeed.net/provider/api-zhenhaoji-qzz-io) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 5m ago |
| [智增增API](https://lmspeed.net/provider/api-zhizengzeng-com) | 0.00% | 0.00% | 98.38% | 98.45% | — | — | 0 | — | — | 28m ago |
| [素墨API](https://lmspeed.net/provider/apifree-rensumo-top) | 0.00% | 0.00% | 99.27% | 99.27% | — | — | 0 | — | — | 9m ago |
| [Dibin84 API Hub](https://lmspeed.net/provider/apihub-dibin84-eu-org) | 0.00% | 0.00% | 48.30% | 48.30% | — | — | 0 | — | — | 6m ago |
| [玄黄](https://lmspeed.net/provider/apis-soys-site) | 0.00% | 0.00% | 98.00% | 98.00% | — | — | 0 | — | — | 9m ago |
| [ASXS API](https://lmspeed.net/provider/asxs-api) | 0.00% | 0.00% | 44.30% | 46.73% | — | — | 0 | — | — | 17m ago |
| [AutoRouter](https://lmspeed.net/provider/autorouter-io) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [AWA1 API](https://lmspeed.net/provider/awa1-api) | 0.00% | 0.00% | 21.32% | 21.32% | — | — | 0 | — | — | 8m ago |
| [AZ Rix](https://lmspeed.net/provider/az-rix) | 0.00% | 48.23% | 99.72% | 99.74% | — | — | 0 | — | — | 31m ago |
| [空悲切b2b API](https://lmspeed.net/provider/b2b-xn-lbr707ayot-cn) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 4m ago |
| [Baize 聚合 (HF Space)](https://lmspeed.net/provider/baize-juhe-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [BLJJ API](https://lmspeed.net/provider/bljj-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 31m ago |
| [柏拉图AI](https://lmspeed.net/provider/bltcy-cn) | 0.00% | 0.00% | 98.20% | 98.29% | — | — | 0 | — | — | 32s ago |
| [RRJ99 API](https://lmspeed.net/provider/bt-rrj99-com) | 0.00% | 0.00% | 4.63% | 4.63% | — | — | 0 | — | — | 8m ago |
| [BT6 API](https://lmspeed.net/provider/bt6-api) | 0.00% | 0.00% | 58.60% | 60.67% | — | — | 0 | — | — | 30m ago |
| [雪少公益站](https://lmspeed.net/provider/bwh-333491-xyz) | 0.00% | 0.00% | 99.92% | 99.92% | — | — | 0 | — | — | 5m ago |
| [C85 API](https://lmspeed.net/provider/c85-api) | 0.00% | 0.00% | 68.44% | 68.44% | — | — | 0 | — | — | 6m ago |
| [CatClaw API](https://lmspeed.net/provider/catclaw-moetu-vip) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 3m ago |
| [CCH-NP API](https://lmspeed.net/provider/cch-np-cat-beer) | 0.00% | 0.00% | 98.40% | 98.40% | — | — | 0 | — | — | 4m ago |
| [辉哥公益站](https://lmspeed.net/provider/ccwucc) | 0.00% | 20.87% | — | — | — | — | 0 | — | — | 3m ago |
| [ChatST API](https://lmspeed.net/provider/chatst-api) | 0.00% | 0.00% | 99.73% | 99.74% | — | — | 0 | — | — | 31s ago |
| [Cheersgo API](https://lmspeed.net/provider/cheersgo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [Chiban API](https://lmspeed.net/provider/chiban-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 12s ago |
| [CIA](https://lmspeed.net/provider/cia-288878-xyz) | 0.00% | 0.00% | 5.52% | 5.52% | — | — | 0 | — | — | 7m ago |
| [MIXAPI-3.3](https://lmspeed.net/provider/ck67-top) | 0.00% | 0.00% | 90.32% | 90.32% | — | — | 0 | — | — | 8m ago |
| [Claw API](https://lmspeed.net/provider/claw-88888868-xyz) | 0.00% | 0.00% | 81.13% | 81.13% | — | — | 0 | — | — | 8m ago |
| [ClawCloud Proxy (akmf)](https://lmspeed.net/provider/clawcloud-akmf-3) | 0.00% | 0.00% | 72.14% | 73.53% | — | — | 0 | — | — | 11m ago |
| [ClawCloud Proxy (jhgpt)](https://lmspeed.net/provider/clawcloud-jhgpt) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [ClawCloud Proxy (rdao)](https://lmspeed.net/provider/clawcloud-rdao) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [ClawCloud Run](https://lmspeed.net/provider/clawcloud-run) | 0.00% | 0.00% | 72.94% | 74.18% | — | — | 0 | — | — | 17m ago |
| [CloseAI Asia Proxy](https://lmspeed.net/provider/closeai-asia-proxy) | 0.00% | 0.00% | 99.84% | 99.84% | — | — | 0 | — | — | 7s ago |
| [云端API](https://lmspeed.net/provider/cloudapi-wdyu-eu-cc) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 5m ago |
| [FindCG API](https://lmspeed.net/provider/cn-findcg-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [CNB Run Workspace Endpoint](https://lmspeed.net/provider/cnb-run-workspace-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [CCTQ](https://lmspeed.net/provider/code-b886-top) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 4m ago |
| [PackyCode](https://lmspeed.net/provider/codex-api-packycode-com) | 0.00% | 25.07% | 99.09% | 99.09% | — | — | 0 | — | — | 10m ago |
| [Codex For Me](https://lmspeed.net/provider/codex-for-me) | 0.00% | 0.00% | 83.98% | 83.98% | — | — | 0 | — | — | 8m ago |
| [Codex666](https://lmspeed.net/provider/codex666) | 0.00% | 0.00% | 20.14% | 20.14% | — | — | 0 | — | — | 7m ago |
| [Leonhard API](https://lmspeed.net/provider/codexe-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 3m ago |
| [Cotton API](https://lmspeed.net/provider/cotton-api) | 0.00% | 0.00% | 83.08% | 83.92% | — | — | 0 | — | — | 30m ago |
| [865199 CPA API](https://lmspeed.net/provider/cpa-865199-xyz) | 0.00% | 0.00% | 67.73% | 67.73% | — | — | 0 | — | — | 6m ago |
| [933999 CPA API](https://lmspeed.net/provider/cpa-933999-xyz) | 0.00% | 0.00% | 83.84% | 83.84% | — | — | 0 | — | — | 6m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-mn1-top) | 0.00% | 0.00% | 47.90% | 47.90% | — | — | 0 | — | — | 8m ago |
| [TokenClub API](https://lmspeed.net/provider/cpatp7eu3nc8-tokenclub-top) | 0.00% | 0.00% | 91.99% | 91.99% | — | — | 0 | — | — | 6m ago |
| [Crond](https://lmspeed.net/provider/crond) | 0.00% | 0.00% | 24.00% | 22.80% | — | — | 0 | — | — | 28m ago |
| [CRS 802011 API](https://lmspeed.net/provider/crs-802011-xyz) | 0.00% | 0.00% | 98.05% | 98.05% | — | — | 0 | — | — | 4m ago |
| [APDSM](https://lmspeed.net/provider/cto-ntbsd-eu-org) | 0.00% | 0.00% | 55.75% | 55.75% | — | — | 0 | — | — | 7m ago |
| [Dapicloud API](https://lmspeed.net/provider/dapicloud-com) | 0.00% | 54.06% | 99.85% | 99.85% | — | — | 0 | — | — | 3m ago |
| [DasuApi](https://lmspeed.net/provider/dasuapi-com) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [DAW Claude Code](https://lmspeed.net/provider/dawclaudecode-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 4m ago |
| [DeepSeek R1 Shop](https://lmspeed.net/provider/deepseek-r1-shop) | 0.00% | 0.00% | 40.21% | 43.20% | — | — | 0 | — | — | 27m ago |
| [Dev Tunnels Proxy](https://lmspeed.net/provider/dev-tunnels-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 17m ago |
| [DawnLoadAI DF2](https://lmspeed.net/provider/df-dawnloadai-com-8443) | 0.00% | 0.00% | 16.44% | 16.44% | — | — | 0 | — | — | 5m ago |
| [DOI9 Translate](https://lmspeed.net/provider/doi9-translate) | 0.00% | 0.00% | 35.97% | 39.16% | — | — | 0 | — | — | 30m ago |
| [Done Hub](https://lmspeed.net/provider/done-hub) | 0.00% | 0.00% | 73.00% | 74.31% | — | — | 0 | — | — | 17m ago |
| [Supersb API](https://lmspeed.net/provider/ds-supersb-me) | 0.00% | 0.00% | 20.55% | 20.55% | — | — | 0 | — | — | 4m ago |
| [EdgeFN API](https://lmspeed.net/provider/edgefn-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [Fanyi 963312](https://lmspeed.net/provider/fanyi-963312-xyz) | 0.00% | 0.00% | 52.63% | 54.39% | — | — | 0 | — | — | 28m ago |
| [枫叶](https://lmspeed.net/provider/fengyeai-chat) | 0.00% | 0.00% | 75.74% | 75.74% | — | — | 0 | — | — | 5m ago |
| [FFA API](https://lmspeed.net/provider/ffa-api) | 0.00% | 0.00% | 32.22% | 35.55% | — | — | 0 | — | — | 12s ago |
| [Fitue API](https://lmspeed.net/provider/fitue-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [Fo-API](https://lmspeed.net/provider/fo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [52公益站](https://lmspeed.net/provider/free-9e-nz) | 0.00% | 0.00% | 65.91% | 65.91% | — | — | 0 | — | — | 8m ago |
| [DGBMC Free API](https://lmspeed.net/provider/freeapi-dgbmc-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 5m ago |
| [FRP Proxy Endpoint](https://lmspeed.net/provider/frp-proxy-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 27m ago |
| [FuturePPO API](https://lmspeed.net/provider/futureppo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [Futureppo](https://lmspeed.net/provider/futureppo-fuck-me) | 0.00% | 0.00% | 70.74% | 70.74% | — | — | 0 | — | — | 8m ago |
| [Gemini Balance](https://lmspeed.net/provider/gemini-balance-clawcloud) | 0.00% | 0.00% | 30.53% | 34.00% | — | — | 0 | — | — | 29m ago |
| [Gemma](https://lmspeed.net/provider/gemma-san-baby) | 0.00% | 0.00% | 62.39% | 62.39% | — | — | 0 | — | — | 7m ago |
| [GitCode AI](https://lmspeed.net/provider/gitcode-ai) | 0.00% | 0.00% | 34.65% | 34.65% | — | — | 0 | — | — | 9m ago |
| [GLM BigModel Relay](https://lmspeed.net/provider/glm-bigmodel-relay) | 0.00% | 0.00% | 99.67% | 99.68% | — | — | 0 | — | — | 28m ago |
| [gmi-serving](https://lmspeed.net/provider/gmi-serving) | 0.00% | 0.00% | 43.22% | 45.59% | — | — | 0 | — | — | 30s ago |
| [GPT Load (0fee)](https://lmspeed.net/provider/gpt-load) | 0.00% | 0.00% | 81.03% | 76.99% | — | — | 0 | — | — | 30m ago |
| [GPT API US](https://lmspeed.net/provider/gptapi-us) | 0.00% | 0.00% | 35.52% | 38.64% | — | — | 0 | — | — | 10m ago |
| [GPTBest](https://lmspeed.net/provider/gptbest) | 0.00% | 0.00% | 23.48% | 22.32% | — | — | 0 | — | — | 30m ago |
| [Fangyuan API](https://lmspeed.net/provider/gptpay-store) | 0.00% | 36.61% | 90.03% | 90.53% | — | — | 0 | — | — | 28m ago |
| [TradingBase API](https://lmspeed.net/provider/gw-stg-tradingbase-ai) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 3m ago |
| [ThatAPI](https://lmspeed.net/provider/gyapi-zxiaoruan-cn) | 0.00% | 0.00% | 91.04% | 91.04% | — | — | 0 | — | — | 5m ago |
| [微雨API](https://lmspeed.net/provider/hu-weiyusc-top) | 0.00% | 0.00% | 42.69% | 42.69% | — | — | 0 | — | — | 6m ago |
| [猫羽霖API](https://lmspeed.net/provider/huashang-dpdns-org) | 0.00% | 0.00% | 88.31% | 88.31% | — | — | 0 | — | — | 4m ago |
| [HanYue_AI](https://lmspeed.net/provider/hyapi-hanyue-xyz) | 0.00% | 0.00% | 39.95% | 39.95% | — | — | 0 | — | — | 9m ago |
| [InstCopilot API](https://lmspeed.net/provider/instcopilot-api-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-kxcym-top-3001) | 0.00% | 0.00% | 99.29% | 99.29% | — | — | 0 | — | — | 3m ago |
| [IQGeAI API](https://lmspeed.net/provider/iqgeai-api) | 0.00% | 0.00% | 24.01% | 24.01% | — | — | 0 | — | — | 6m ago |
| [IXIOCCAPI](https://lmspeed.net/provider/ixioccapi) | 0.00% | 0.00% | 89.20% | 89.73% | — | — | 0 | — | — | 30m ago |
| [JD Cloud Model Service](https://lmspeed.net/provider/jd-cloud-model-service) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [Jianxiaoru US Endpoint](https://lmspeed.net/provider/jianxiaoru-us-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 11m ago |
| [酒馆无限制免费API](https://lmspeed.net/provider/jiuguan-wuxianzhi-mianfei-api) | 0.00% | 0.00% | 80.50% | 81.34% | — | — | 0 | — | — | 33s ago |
| [K2Think](https://lmspeed.net/provider/k2t-shiho-top) | 0.00% | 0.00% | 71.92% | 73.32% | — | — | 0 | — | — | 27m ago |
| [KFC API](https://lmspeed.net/provider/kfc-api-sxxe-net) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [Kiro](https://lmspeed.net/provider/kiro-nuiziyyds-com) | 0.00% | 0.00% | 2.87% | 2.87% | — | — | 0 | — | — | 9m ago |
| [KuaeCloud Coding Plan Endpoint](https://lmspeed.net/provider/kuaecloud-coding-plan-endpoint) | 0.00% | 0.00% | 49.45% | 49.45% | — | — | 0 | — | — | 8m ago |
| [【公益】莱斯超级API](https://lmspeed.net/provider/laisiapi) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 2m ago |
| [ZenScale AI](https://lmspeed.net/provider/lc-zenscaleai-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [联无所AI](https://lmspeed.net/provider/lianwusuoai) | 0.00% | 0.00% | 36.44% | 39.57% | — | — | 0 | — | — | 7s ago |
| [LLM API](https://lmspeed.net/provider/llm-api) | 0.00% | 0.00% | 98.89% | 98.87% | — | — | 0 | — | — | 30m ago |
| [GankInterview LLM](https://lmspeed.net/provider/llm-gankinterview-com) | 0.00% | 0.00% | 98.69% | 98.69% | — | — | 0 | — | — | 7m ago |
| [国产大模型 API](https://lmspeed.net/provider/llm-undefined-qzz-io) | 0.00% | 0.00% | 98.35% | 98.35% | — | — | 0 | — | — | 7m ago |
| [并行科技](https://lmspeed.net/provider/llmapi-paratera-com) | 0.00% | 0.00% | 21.89% | 20.82% | — | — | 0 | — | — | 28m ago |
| [MagicAI](https://lmspeed.net/provider/magic-ai-zeabur-app) | 0.00% | 0.00% | 20.58% | 20.58% | — | — | 0 | — | — | 5m ago |
| [OAI Open](https://lmspeed.net/provider/magic-api-oaiopen) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [猫羽雫API](https://lmspeed.net/provider/maoyulin-xyz) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 3m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-31328) | 0.00% | 0.00% | 33.55% | 33.55% | — | — | 0 | — | — | 6m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-38317) | 0.00% | 0.00% | 52.99% | 52.99% | — | — | 0 | — | — | 8m ago |
| [Marswjf API](https://lmspeed.net/provider/marswjf-api) | 0.00% | 0.00% | 81.60% | 82.46% | — | — | 0 | — | — | 29m ago |
| [Meta API](https://lmspeed.net/provider/meta-api) | 0.00% | 0.00% | 99.82% | 99.80% | — | — | 0 | — | — | 30m ago |
| [Midjourney API](https://lmspeed.net/provider/midjourney-api) | 0.00% | 0.00% | 92.24% | 92.62% | — | — | 0 | — | — | 7s ago |
| [MiluKey API](https://lmspeed.net/provider/milukey-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 5m ago |
| [Mine](https://lmspeed.net/provider/mine) | 0.00% | 0.00% | 19.93% | 23.25% | — | — | 0 | — | — | 17m ago |
| [ModCon](https://lmspeed.net/provider/modcon-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [ModelGate](https://lmspeed.net/provider/modelgate) | 0.00% | 0.00% | 32.93% | 32.93% | — | — | 0 | — | — | 6m ago |
| [ModelVerse API](https://lmspeed.net/provider/modelverse-api) | 0.00% | 0.00% | 27.77% | 27.77% | — | — | 0 | — | — | 8m ago |
| [Moyanjdc API](https://lmspeed.net/provider/moyanjdc-api) | 0.00% | 45.98% | 25.44% | 25.44% | — | — | 0 | — | — | 6m ago |
| [跑路中转站](https://lmspeed.net/provider/mrcwoods) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 2m ago |
| [MrHua API](https://lmspeed.net/provider/mrhua-api) | 0.00% | 0.00% | 18.25% | 22.33% | — | — | 0 | — | — | 30m ago |
| [我的旅行日志](https://lmspeed.net/provider/my-travel-log) | 0.00% | 0.00% | 85.54% | 86.17% | — | — | 0 | — | — | 29m ago |
| [MyNav AI](https://lmspeed.net/provider/mynav-website) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [AIMZ](https://lmspeed.net/provider/mzlone-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [Nahcrof AI](https://lmspeed.net/provider/nahcrof-ai) | 0.00% | 0.00% | 98.89% | 98.93% | — | — | 0 | — | — | 17m ago |
| [Seamee API](https://lmspeed.net/provider/napi-seaya-link) | 0.00% | 42.80% | 96.88% | 96.88% | — | — | 0 | — | — | 9m ago |
| [GGBand API](https://lmspeed.net/provider/nbr-ggband-tech) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 4m ago |
| [Zeabur](https://lmspeed.net/provider/neapi-zeabur-app) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [Nebius AI Studio](https://lmspeed.net/provider/nebius-ai-studio) | 0.00% | 0.00% | 25.83% | 24.53% | — | — | 0 | — | — | 28m ago |
| [PlanetAber API](https://lmspeed.net/provider/neo-api-2) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [Netease Mom API](https://lmspeed.net/provider/netease-mom-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [123NHH API](https://lmspeed.net/provider/new-123nhh-xyz) | 0.00% | 0.00% | 46.54% | 49.10% | — | — | 0 | — | — | 29m ago |
| [华际 API](https://lmspeed.net/provider/new-api-4) | 0.00% | 0.00% | 85.58% | 86.30% | — | — | 0 | — | — | 8s ago |
| [Kingo API分享站](https://lmspeed.net/provider/new-api-bxhm-onrender-com) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 5m ago |
| [Koru API](https://lmspeed.net/provider/new-api-koru-ink) | 0.00% | 0.00% | 65.07% | 65.07% | — | — | 0 | — | — | 7m ago |
| [Lido LLM](https://lmspeed.net/provider/new-api-shiho-top) | 0.00% | 0.00% | 99.07% | 99.12% | — | — | 0 | — | — | 29m ago |
| [TommyLam API](https://lmspeed.net/provider/new-api-tommylam-me) | 0.00% | 0.00% | 60.60% | 60.60% | — | — | 0 | — | — | 9m ago |
| [Feng Love API](https://lmspeed.net/provider/new-feng-love) | 0.00% | 0.00% | 92.19% | 92.19% | — | — | 0 | — | — | 8m ago |
| [微B API](https://lmspeed.net/provider/new-wei-bi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [Xem8K5 API](https://lmspeed.net/provider/new-xem8k5-top-3000) | 0.00% | 0.00% | 96.14% | 96.14% | — | — | 0 | — | — | 4m ago |
| [拼好站](https://lmspeed.net/provider/new-xigua-wiki) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [Xinjianya API](https://lmspeed.net/provider/new-xinjianya-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 3m ago |
| [Newagiai](https://lmspeed.net/provider/newagiai) | 0.00% | 0.00% | 99.76% | 99.77% | — | — | 0 | — | — | 7s ago |
| [小智API](https://lmspeed.net/provider/newai-aichat-ink) | 0.00% | 0.00% | 12.16% | 16.23% | — | — | 0 | — | — | 28m ago |
| [DF-H API](https://lmspeed.net/provider/newapi-df-h-com) | 0.00% | 0.00% | 43.15% | 45.98% | — | — | 0 | — | — | 29m ago |
| [Synapse](https://lmspeed.net/provider/newapi-exynos-top-8443) | 0.00% | 0.00% | 92.63% | 92.63% | — | — | 0 | — | — | 8m ago |
| [Higobs API](https://lmspeed.net/provider/newapi-higobs-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 5m ago |
| [Hizui API](https://lmspeed.net/provider/newapi-hizui-cn) | 0.00% | 0.00% | 46.05% | 46.05% | — | — | 0 | — | — | 8m ago |
| [不知道叫啥](https://lmspeed.net/provider/newapi-kl-edu-kg) | 0.00% | 0.00% | 16.77% | 16.77% | — | — | 0 | — | — | 5m ago |
| [Medu Chat](https://lmspeed.net/provider/newapi-medu-chat) | 0.00% | 0.00% | 81.07% | 81.07% | — | — | 0 | — | — | 9m ago |
| [Netlib API](https://lmspeed.net/provider/newapi-netlib-re) | 0.00% | 0.00% | 49.03% | 51.26% | — | — | 0 | — | — | 28m ago |
| [NewAPI502](https://lmspeed.net/provider/newapi502) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [Nuizi API](https://lmspeed.net/provider/nuizi-api) | 0.00% | 0.00% | 35.56% | 35.56% | — | — | 0 | — | — | 9m ago |
| [Octopus API](https://lmspeed.net/provider/octopus-api) | 0.00% | 0.00% | 19.49% | 19.49% | — | — | 0 | — | — | 8m ago |
| [Ollama](https://lmspeed.net/provider/ollama-joyuerpa) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [CookingAI](https://lmspeed.net/provider/oneapi-gemiaude-com) | 0.00% | 6.31% | 87.63% | 87.63% | — | — | 0 | — | — | 8m ago |
| [933999 API](https://lmspeed.net/provider/openai-933999-xyz) | 0.00% | 0.00% | 99.81% | 99.81% | — | — | 0 | — | — | 5m ago |
| [XuYa公益站](https://lmspeed.net/provider/openai-xuya-dev) | 0.00% | 0.00% | 46.51% | 46.51% | — | — | 0 | — | — | 7m ago |
| [Jey-API](https://lmspeed.net/provider/openai-zidianidc-com) | 0.00% | 0.00% | 85.02% | 85.02% | — | — | 0 | — | — | 8m ago |
| [OpenOpen8 API](https://lmspeed.net/provider/openopen8-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [OptAI](https://lmspeed.net/provider/optai-cap-1ktower-com) | 0.00% | 0.00% | 72.39% | 72.39% | — | — | 0 | — | — | 8m ago |
| [Dream API](https://lmspeed.net/provider/opus-gptuu-com) | 0.00% | 0.00% | 82.87% | 83.68% | — | — | 0 | — | — | 30m ago |
| [Orange233 OneAPI](https://lmspeed.net/provider/orange233-oneapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [Perplexity AI](https://lmspeed.net/provider/perplexity-ai) | 0.00% | 0.00% | 26.68% | 26.68% | — | — | 0 | — | — | 10m ago |
| [Peterlyf HGB (HF Space)](https://lmspeed.net/provider/peterlyf-hgb-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [PICO AI](https://lmspeed.net/provider/picoai-top) | 0.00% | 0.00% | 46.80% | 46.80% | — | — | 0 | — | — | 4m ago |
| [Plumage API](https://lmspeed.net/provider/plumage-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 17m ago |
| [Yuen Sze Hong](https://lmspeed.net/provider/poe-yuen-network-top) | 0.00% | 0.00% | 74.61% | 75.88% | — | — | 0 | — | — | 30m ago |
| [Harui Edu API](https://lmspeed.net/provider/ppapi-harui-edu-kg) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [Pptoymit API](https://lmspeed.net/provider/pptoymit-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [Privnode](https://lmspeed.net/provider/privnode) | 0.00% | 0.00% | 22.72% | 22.72% | — | — | 0 | — | — | 10m ago |
| [Probe API](https://lmspeed.net/provider/probe-api) | 0.00% | 0.00% | 67.27% | 68.72% | — | — | 0 | — | — | 3s ago |
| [Punklorde17 API](https://lmspeed.net/provider/punklorde17-api) | 0.00% | 0.00% | 18.10% | 18.10% | — | — | 0 | — | — | 10m ago |
| [Qwen](https://lmspeed.net/provider/qwen-chat-aigpu-cn) | 0.00% | 0.00% | 51.92% | 54.28% | — | — | 0 | — | — | 17m ago |
| [QZZ CLI Proxy](https://lmspeed.net/provider/qzz-cli-proxy) | 0.00% | 0.00% | 35.49% | 35.49% | — | — | 0 | — | — | 7m ago |
| [Realpics](https://lmspeed.net/provider/realpics) | 0.00% | 0.00% | 4.00% | 3.84% | — | — | 0 | — | — | 29m ago |
| [Rix](https://lmspeed.net/provider/rix-chataiapi) | 0.00% | 0.00% | 61.64% | 63.55% | — | — | 0 | — | — | 30m ago |
| [Rnglg2 API](https://lmspeed.net/provider/rnglg2-api) | 0.00% | 7.52% | 96.79% | 96.79% | — | — | 0 | — | — | 10m ago |
| [Hugging Face](https://lmspeed.net/provider/router-huggingface-co) | 0.00% | 0.00% | 24.32% | 23.11% | — | — | 0 | — | — | 30m ago |
| [DDNSTO](https://lmspeed.net/provider/rpi-sl-api-kooldns-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [随时跑路公益站](https://lmspeed.net/provider/runanytime-hxi-me) | 0.00% | 0.00% | 99.60% | 99.60% | — | — | 0 | — | — | 5m ago |
| [RunAPI](https://lmspeed.net/provider/runapi-co) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [S1AI API](https://lmspeed.net/provider/s1ai-api) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 2m ago |
| [Saipubw API](https://lmspeed.net/provider/saipubw-api) | 0.00% | 0.00% | 22.23% | 22.23% | — | — | 0 | — | — | 8m ago |
| [Old 公益站](https://lmspeed.net/provider/sakuradori-dpdns-org) | 0.00% | 0.53% | 100.00% | 100.00% | — | — | 0 | — | — | 5m ago |
| [San Baby AI](https://lmspeed.net/provider/san-baby-ai) | 0.00% | 0.00% | 6.70% | 6.70% | — | — | 0 | — | — | 8m ago |
| [南北红豆](https://lmspeed.net/provider/shinve-eu-cc) | 0.00% | 0.00% | 22.60% | 22.60% | — | — | 0 | — | — | 5m ago |
| [Catiecli](https://lmspeed.net/provider/skyag-xiamu-asia) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 8m ago |
| [SMNet Koyeb Proxy](https://lmspeed.net/provider/smnet-koyeb-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [SMNet Studio](https://lmspeed.net/provider/smnet-studio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [Square LLM Hub](https://lmspeed.net/provider/square-llm-hub) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [Stark GPT Load](https://lmspeed.net/provider/stark-gpt-load-onrender-com) | 0.00% | 54.66% | 39.41% | 39.41% | — | — | 0 | — | — | 3m ago |
| [酸枝云](https://lmspeed.net/provider/suanzhi-cloud) | 0.00% | 0.00% | 60.70% | 62.64% | — | — | 0 | — | — | 31m ago |
| [Sub2API](https://lmspeed.net/provider/sub-adrenjc-cn) | 0.00% | 0.00% | 30.92% | 30.92% | — | — | 0 | — | — | 6m ago |
| [GPT0 Shop API](https://lmspeed.net/provider/sub-gpt0-shop) | 0.00% | 0.00% | 68.76% | 68.76% | — | — | 0 | — | — | 6m ago |
| [Cita777 Sub API](https://lmspeed.net/provider/sub1-cita777-me) | 0.00% | 0.00% | 3.80% | 3.80% | — | — | 0 | — | — | 6m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-fenglq-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-ttzqmel-cn) | 0.00% | 0.00% | 44.20% | 44.20% | — | — | 0 | — | — | 6m ago |
| [Soul 公益站](https://lmspeed.net/provider/sunlea-de) | 0.00% | 0.00% | 38.02% | 38.02% | — | — | 0 | — | — | 6m ago |
| [温云](https://lmspeed.net/provider/sxtuyxrxcgim-ap-northeast-1-clawcloudrun-com) | 0.00% | 0.00% | 17.16% | 17.16% | — | — | 0 | — | — | 6m ago |
| [TanAPI](https://lmspeed.net/provider/tanapi) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [TeamPlus](https://lmspeed.net/provider/teamplus) | 0.00% | 0.00% | 10.15% | 10.15% | — | — | 0 | — | — | 8m ago |
| [天枢](https://lmspeed.net/provider/tian-shu-org) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 3m ago |
| [天智大模型网关](https://lmspeed.net/provider/tianzhi-llm-gateway) | 0.00% | 0.00% | 23.40% | 23.40% | — | — | 0 | — | — | 10m ago |
| [Tokaify](https://lmspeed.net/provider/tokaify) | 0.00% | 0.00% | 99.06% | 99.06% | — | — | 0 | — | — | 3m ago |
| [TokenX24](https://lmspeed.net/provider/tokenx24-com) | 0.00% | 25.20% | 99.86% | 99.86% | — | — | 0 | — | — | 6m ago |
| [TriwRouter](https://lmspeed.net/provider/triwrouter) | 0.00% | 32.75% | — | — | — | — | 0 | — | — | 1m ago |
| [UnifyLLM](https://lmspeed.net/provider/unifyllm) | 0.00% | 0.00% | 99.51% | 99.53% | — | — | 0 | — | — | 31s ago |
| [Cerebras Sandbox](https://lmspeed.net/provider/v-ag-api-eu-cc) | 0.00% | 0.00% | 12.32% | 16.69% | — | — | 0 | — | — | 28m ago |
| [Yixya API](https://lmspeed.net/provider/veloera) | 0.00% | 0.00% | 22.85% | 21.71% | — | — | 0 | — | — | 29m ago |
| [Veloera (HF Space)](https://lmspeed.net/provider/veloera-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [Wataruu CLI Proxy](https://lmspeed.net/provider/wataruu-cli-proxy) | 0.00% | 0.00% | 14.75% | 14.75% | — | — | 0 | — | — | 7m ago |
| [APIKEY 公益站](https://lmspeed.net/provider/welfare-apikey-cc) | 0.00% | 41.45% | 25.49% | 25.49% | — | — | 0 | — | — | 6m ago |
| [无限畅享版](https://lmspeed.net/provider/wuxian-changxiangban) | 0.00% | 0.00% | 8.99% | 8.99% | — | — | 0 | — | — | 9m ago |
| [ChatGTP](https://lmspeed.net/provider/www-chatgtp-cn) | 0.00% | 0.00% | 98.72% | 98.78% | — | — | 0 | — | — | 29m ago |
| [Codex Easy](https://lmspeed.net/provider/www-codexeasy-com) | 0.00% | 0.00% | 92.86% | 92.86% | — | — | 0 | — | — | 7m ago |
| [发现AI](https://lmspeed.net/provider/www-findcg-com) | 0.00% | 0.00% | 98.12% | 98.12% | — | — | 0 | — | — | 7m ago |
| [至强API](https://lmspeed.net/provider/www-go1c-cn) | 0.00% | 0.00% | 4.55% | 4.55% | — | — | 0 | — | — | 6m ago |
| [Harui](https://lmspeed.net/provider/www-harui-edu-kg) | 0.00% | 0.00% | 48.52% | 46.30% | — | — | 0 | — | — | 29m ago |
| [Liuwang API](https://lmspeed.net/provider/www-liuwang520-xyz) | 0.00% | 0.00% | 99.88% | 99.88% | — | — | 0 | — | — | 4m ago |
| [逆龙傲公益站](https://lmspeed.net/provider/www-nlacloud-shop) | 0.00% | 0.00% | 36.28% | 36.28% | — | — | 0 | — | — | 5m ago |
| [米醋API](https://lmspeed.net/provider/www-openclaudecode-cn) | 0.00% | 0.00% | 98.48% | 98.48% | — | — | 0 | — | — | 8m ago |
| [汪汪中转站](https://lmspeed.net/provider/www-qianweikeji-fun) | 0.00% | 0.00% | 60.72% | 60.72% | — | — | 0 | — | — | 3m ago |
| [QQ Code](https://lmspeed.net/provider/www-qqcode-cc) | 0.00% | 0.00% | 63.49% | 63.49% | — | — | 0 | — | — | 7m ago |
| [GOU API](https://lmspeed.net/provider/www-rc-yun-cn) | 0.00% | 0.00% | 40.17% | 40.17% | — | — | 0 | — | — | 8m ago |
| [UniAiX](https://lmspeed.net/provider/www-uniaix-com) | 0.00% | 0.00% | 89.40% | 89.40% | — | — | 0 | — | — | 9m ago |
| [WXKYW API](https://lmspeed.net/provider/wxkyw-dpdns-org) | 0.00% | 0.00% | 76.48% | 77.23% | — | — | 0 | — | — | 28m ago |
| [Wxstudio](https://lmspeed.net/provider/wxstudio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [wzjself中转站](https://lmspeed.net/provider/wzjself-org) | 0.00% | 0.00% | 43.61% | 43.61% | — | — | 0 | — | — | 6m ago |
| [WONG公益站](https://lmspeed.net/provider/wzw-pp-ua) | 0.00% | 0.00% | 97.88% | 96.73% | — | — | 0 | — | — | 10m ago |
| [线衣api](https://lmspeed.net/provider/xianyi-zeabur-app) | 0.00% | 0.00% | 0.01% | 0.01% | — | — | 0 | — | — | 28m ago |
| [小豆包API](https://lmspeed.net/provider/xiaodoubao-api) | 0.00% | 0.00% | 25.77% | 24.63% | — | — | 0 | — | — | 10m ago |
| [Xiaomimimo API](https://lmspeed.net/provider/xiaomimimo-api) | 0.00% | 0.00% | 23.88% | 22.68% | — | — | 0 | — | — | 10m ago |
| [Xiaomimimo Token Plan CN](https://lmspeed.net/provider/xiaomimimo-token-plan-cn) | 0.00% | 0.00% | 60.97% | 60.97% | — | — | 0 | — | — | 7m ago |
| [XIMI-API](https://lmspeed.net/provider/ximi-api) | 0.00% | 22.14% | — | — | — | — | 0 | — | — | 2m ago |
| [Xinapi](https://lmspeed.net/provider/xinapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [Xmdbd](https://lmspeed.net/provider/xmdbd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [羊羊羊的API](https://lmspeed.net/provider/yangyangyang-api) | 0.00% | 0.00% | 35.14% | 38.37% | — | — | 0 | — | — | 30m ago |
| [SmokeDivine AI](https://lmspeed.net/provider/yansd666-com) | 0.00% | 0.00% | 99.76% | 99.76% | — | — | 0 | — | — | 4m ago |
| [YiAPI](https://lmspeed.net/provider/yiapi-ai) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 2m ago |
| [YSQD CLI Proxy](https://lmspeed.net/provider/ysqd-cli-proxy) | 0.00% | 0.00% | 17.59% | 17.59% | — | — | 0 | — | — | 9m ago |
| [Yuan API](https://lmspeed.net/provider/yuan-api) | 0.00% | 0.00% | 99.78% | 99.78% | — | — | 0 | — | — | 8m ago |
| [Your API](https://lmspeed.net/provider/yunrapi.cn) | 0.00% | 1.22% | 99.60% | 99.62% | — | — | 0 | — | — | 29m ago |
| [Sub2API](https://lmspeed.net/provider/yuzheng-me) | 0.00% | 0.00% | 99.77% | 99.77% | — | — | 0 | — | — | 4m ago |
| [ZetaTechs API](https://lmspeed.net/provider/zetatechs-api) | 0.00% | 0.00% | 99.13% | 99.17% | — | — | 0 | — | — | 31m ago |
| [中软 VO (HF Space)](https://lmspeed.net/provider/zhongruan-vo-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [Zone Veloera](https://lmspeed.net/provider/zone-veloera) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [左大臣](https://lmspeed.net/provider/zuodachen-zdc-mom) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [国信新网](https://lmspeed.net/provider/zygf-guoxincloud-cn-1025) | 0.00% | 5.87% | 73.93% | 75.15% | — | — | 0 | — | — | 11m ago |

</details>

<details>
<summary><strong>⚫ Unknown (2)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Gala ChataiAPI](https://lmspeed.net/provider/gala-chataiapi-com) | — | 81.82% | 0.00% | 0.00% | — | — | 0 | — | — | — |
| [SJ FRP API](https://lmspeed.net/provider/sj-frp-one-43069) | — | 81.82% | 0.00% | 0.00% | — | — | 0 | — | — | — |

</details>


## Archive layout

    history/<slug>/<YYYY-MM>.jsonl
    state.json        # archive cursor: {last_archived_id, last_archived_at, last_archived_day}

### Entry formats

**URL header** — if every entry in a file shares one URL, the first line is a header and entries omit their `url` field:

    {"url":"https://..."}

Files with mixed URLs (rare) have no header and every entry carries its own `url`.

**Success run** — consecutive successful checks for one provider on one day with the same URL, aggregated into a single entry:

    {"type":"ok","from":"2026-02-14T00:03:12Z","to":"2026-02-14T23:53:22Z","count":144,"avg":118,"min":95,"max":512,"p95":180}

**Failure run** — consecutive failed checks for one provider on one day with the same URL, status code, and error message, aggregated into a single entry:

    {"type":"fail","from":"2026-02-14T10:13:22Z","to":"2026-02-14T11:03:15Z","count":6,"status":503,"error":"HTTP 503","avg_latency":4810}

Runs break on: day boundary, status flip (ok ↔ fail), URL change, status code change (fails only), or error message change (fails only).
