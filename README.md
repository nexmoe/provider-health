# provider-health

Historical health records for [LMSpeed](https://lmspeed.net) providers.

Healthchecks older than 35 days are moved out of the live database and archived into this repo once a day by [`archive.yml`](.github/workflows/archive.yml).

## Status

**733 providers** — 314 🟢 operational · 40 🟡 degraded · 377 🔴 down · 2 ⚫ unknown

_Updated 2026-12-12 17:52 UTC. 7d/30d come from `provider_healthchecks`; 1y and all-time combine archived `history/` entries with unarchived rows in the live DB._

## Metrics

- **7d / 30d / 1y / All-time uptime** — rolling-window uptime = `ok checks ÷ total checks` over the window.
- **p95 (7d)** — 95th-percentile latency of successful checks in the last 7 days. More representative than avg for tail-sensitive workloads, where a few slow requests dominate user-perceived latency.
- **Trend** — `7d avg latency ÷ 30d avg latency`. `↑ 1.30x` means the last week is ~30% slower than the trailing month; `↓` means faster; `→` is within ±5%. Catches regressions that uptime hides.
- **Incidents (30d)** — consecutive fail runs over the last 30 days. Same 99% uptime can be "1 big outage" vs "50 flakes" — incident count tells you which.
- **MTTR** — mean time to recovery = average fail-run duration (first fail → last fail of a run). Complements incident count from a reliability-engineering angle: low count + long MTTR means rare but severe, high count + short MTTR means flaky.
- **Last incident** — timestamp of the most recent fail-run start. Quickly distinguishes "just broke" from "stable for a month".

<details open>
<summary><strong>🟢 Operational (314)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [180txt API](https://lmspeed.net/provider/180txt-cn) | 100.00% | 99.47% | 99.82% | 99.82% | — | ↓ 0.86x | 0 | — | — | 29m ago |
| [GPT Load (PP.UA)](https://lmspeed.net/provider/20230621-pp-ua) | 100.00% | 99.55% | 94.26% | 94.26% | — | ↑ 1.17x | 0 | — | — | 1m ago |
| [20230621 API](https://lmspeed.net/provider/20230621-xyz) | 100.00% | 99.64% | 63.31% | 63.31% | — | ↑ 1.22x | 0 | — | — | 21m ago |
| [API 额度共享平台](https://lmspeed.net/provider/2c2ch1u11-share-api-0-hf-space) | 100.00% | 99.50% | 74.11% | 74.11% | — | ↑ 1.16x | 0 | — | — | 2m ago |
| [3173721 API](https://lmspeed.net/provider/3173721-new-api) | 100.00% | 99.65% | 24.43% | 24.43% | — | → 0.99x | 0 | — | — | 3m ago |
| [共绩算力](https://lmspeed.net/provider/550c-cloud) | 100.00% | 85.89% | 68.13% | 68.13% | — | ↑ 1.19x | 0 | — | — | 21m ago |
| [Liunew API](https://lmspeed.net/provider/688-qzz-io) | 100.00% | 99.84% | 99.45% | 99.45% | — | ↑ 1.27x | 0 | — | — | 29m ago |
| [9527 API](https://lmspeed.net/provider/9527code-com) | 100.00% | 99.63% | 99.61% | 99.61% | — | ↑ 1.20x | 0 | — | — | 29m ago |
| [A3](https://lmspeed.net/provider/a3-awsl-app) | 100.00% | 99.75% | 98.73% | 98.73% | — | ↑ 1.22x | 0 | — | — | 2m ago |
| [MapleLeaf API](https://lmspeed.net/provider/ai-071129-xyz) | 100.00% | 99.74% | 95.85% | 95.85% | — | ↑ 1.36x | 0 | — | — | 32m ago |
| [331112 AI](https://lmspeed.net/provider/ai-331112-xyz) | 100.00% | 99.48% | 97.07% | 97.07% | — | ↑ 1.13x | 0 | — | — | 31m ago |
| [E-larex's AI Proxy](https://lmspeed.net/provider/ai-e-larex-com) | 100.00% | 99.85% | 98.81% | 98.81% | — | → 1.04x | 0 | — | — | 32m ago |
| [PawsAI](https://lmspeed.net/provider/ai-furry-edu-gr) | 100.00% | 94.52% | 99.34% | 99.34% | — | ↑ 1.07x | 0 | — | — | 28m ago |
| [Huainova 公益站](https://lmspeed.net/provider/ai-huaibao-top) | 100.00% | 99.79% | 99.08% | 99.08% | — | ↑ 1.08x | 0 | — | — | 30m ago |
| [Only AV](https://lmspeed.net/provider/ai-onlyav-cn) | 100.00% | 98.68% | 97.21% | 97.21% | — | → 1.04x | 0 | — | — | 1m ago |
| [QYES AI](https://lmspeed.net/provider/ai-qyes-top) | 100.00% | 87.43% | 66.05% | 66.05% | — | ↓ 0.85x | 0 | — | — | 32m ago |
| [Smart API](https://lmspeed.net/provider/ai-smartall-cloud) | 100.00% | 99.89% | 99.97% | 99.97% | — | → 1.03x | 0 | — | — | 29m ago |
| [哈基米公益站](https://lmspeed.net/provider/ai-td-ee) | 100.00% | 99.80% | 97.03% | 97.03% | — | ↑ 1.12x | 0 | — | — | 33s ago |
| [AI98](https://lmspeed.net/provider/ai98-vip) | 100.00% | 99.19% | 80.20% | 80.20% | — | ↑ 1.40x | 0 | — | — | 21m ago |
| [AI API](https://lmspeed.net/provider/aiapi-exe-xyz) | 100.00% | 99.58% | 99.67% | 99.67% | — | ↓ 0.93x | 0 | — | — | 31m ago |
| [Aiberm](https://lmspeed.net/provider/aiberm-com) | 100.00% | 99.74% | 99.95% | 99.95% | — | ↑ 1.10x | 0 | — | — | 29m ago |
| [爱次元API](https://lmspeed.net/provider/aicy-pro) | 100.00% | 99.24% | 97.90% | 97.90% | — | ↑ 1.14x | 0 | — | — | 52s ago |
| [AIGC Arthals](https://lmspeed.net/provider/aigc-arthals-ink) | 100.00% | 98.14% | 67.23% | 67.23% | — | ↓ 0.91x | 0 | — | — | 8m ago |
| [AIHubMix](https://lmspeed.net/provider/aihubmix-com) | 100.00% | 99.91% | 99.98% | 99.98% | — | ↑ 1.09x | 0 | — | — | 5m ago |
| [飞桨AI Studio](https://lmspeed.net/provider/aistudio-baidu) | 100.00% | 98.59% | 99.76% | 99.76% | — | → 0.99x | 0 | — | — | 5m ago |
| [AI新境](https://lmspeed.net/provider/aixj-vip) | 100.00% | 99.54% | 99.10% | 99.10% | — | ↓ 0.52x | 0 | — | — | 33s ago |
| [Aizex API](https://lmspeed.net/provider/aizex-top) | 100.00% | 99.70% | 99.02% | 99.02% | — | ↑ 1.22x | 0 | — | — | 5m ago |
| [Any Router](https://lmspeed.net/provider/anyrouter-top) | 100.00% | 98.73% | 99.64% | 99.64% | — | ↑ 1.11x | 0 | — | — | 29s ago |
| [0CHAT](https://lmspeed.net/provider/api-0chat-vip) | 100.00% | 99.75% | 96.69% | 96.69% | — | ↑ 1.23x | 0 | — | — | 29s ago |
| [Sub2API](https://lmspeed.net/provider/api-1475258-xyz) | 100.00% | 99.47% | 100.00% | 100.00% | — | ↑ 1.31x | 0 | — | — | 29m ago |
| [老魔公益站](https://lmspeed.net/provider/api-2020111-xyz) | 100.00% | 98.48% | 99.10% | 99.10% | — | ↑ 1.37x | 0 | — | — | 30m ago |
| [Sub2API](https://lmspeed.net/provider/api-243706-xyz) | 100.00% | 99.64% | 99.87% | 99.87% | — | ↑ 1.18x | 0 | — | — | 32m ago |
| [KJK API](https://lmspeed.net/provider/api-865199-xyz) | 100.00% | 99.84% | 31.33% | 31.33% | — | ↑ 1.25x | 0 | — | — | 31m ago |
| [AI派](https://lmspeed.net/provider/api-aipaibox-com) | 100.00% | 99.43% | 99.74% | 99.74% | — | ↑ 1.43x | 0 | — | — | 32m ago |
| [Astrdark](https://lmspeed.net/provider/api-astrdark-cyou) | 100.00% | 99.69% | 96.80% | 96.80% | — | ↑ 1.19x | 0 | — | — | 32m ago |
| [Cerebras](https://lmspeed.net/provider/api-cerebras-ai) | 100.00% | 99.65% | 77.28% | 77.28% | — | → 0.96x | 0 | — | — | 3m ago |
| [CHSH API](https://lmspeed.net/provider/api-chshapi-cn) | 100.00% | 99.42% | 24.52% | 24.52% | — | ↓ 0.91x | 0 | — | — | 29m ago |
| [CodeXE](https://lmspeed.net/provider/api-codexe-top) | 100.00% | 27.68% | 90.67% | 90.67% | — | → 1.03x | 0 | — | — | 28m ago |
| [ETOS API](https://lmspeed.net/provider/api-ericterminal-com) | 100.00% | 99.75% | 97.57% | 97.57% | — | ↑ 1.12x | 0 | — | — | 3m ago |
| [F2API](https://lmspeed.net/provider/api-f2api-com) | 100.00% | 99.64% | 97.00% | 97.00% | — | ↑ 1.16x | 0 | — | — | 1m ago |
| [Fireworks AI](https://lmspeed.net/provider/api-fireworks-ai) | 100.00% | 92.59% | 1.90% | 1.90% | — | ↓ 0.05x | 0 | — | — | 5m ago |
| [IKunCode](https://lmspeed.net/provider/api-ikuncode-cc) | 100.00% | 99.74% | 99.98% | 99.98% | — | ↑ 1.28x | 0 | — | — | 29m ago |
| [JuCode](https://lmspeed.net/provider/api-jucode-cn) | 100.00% | 99.27% | 87.87% | 87.87% | — | ↓ 0.87x | 0 | — | — | 30m ago |
| [S.A.](https://lmspeed.net/provider/api-komeiji-shiki-top) | 100.00% | 99.44% | 66.50% | 66.50% | — | ↑ 1.19x | 0 | — | — | 53s ago |
| [Kouri Ai](https://lmspeed.net/provider/api-kourichat-com) | 100.00% | 99.05% | 97.28% | 97.28% | — | ↑ 1.19x | 0 | — | — | 21m ago |
| [CaMeL AI](https://lmspeed.net/provider/api-kr777-top) | 100.00% | 99.37% | 99.09% | 99.09% | — | ↑ 1.06x | 0 | — | — | 29m ago |
| [Kriora](https://lmspeed.net/provider/api-kriora-com) | 100.00% | 99.59% | 99.18% | 99.18% | — | ↓ 0.92x | 0 | — | — | 1m ago |
| [乐天图书馆](https://lmspeed.net/provider/api-lotte-library-top) | 100.00% | 99.70% | 84.58% | 84.58% | — | → 0.99x | 0 | — | — | 2m ago |
| [MAMMOUTH API](https://lmspeed.net/provider/api-mammouth-ai) | 100.00% | 99.80% | 68.50% | 68.50% | — | ↑ 1.13x | 0 | — | — | 2m ago |
| [Mitchll-API](https://lmspeed.net/provider/api-mitchll-com) | 100.00% | 99.84% | 100.00% | 100.00% | — | → 1.04x | 0 | — | — | 30m ago |
| [MMKG](https://lmspeed.net/provider/api-mmkg-cloud) | 100.00% | 99.74% | 98.85% | 98.85% | — | ↑ 1.27x | 0 | — | — | 10s ago |
| [N1N](https://lmspeed.net/provider/api-n1n-ai) | 100.00% | 99.65% | 93.26% | 93.26% | — | ↓ 0.69x | 0 | — | — | 2m ago |
| [NUWA](https://lmspeed.net/provider/api-nuwaapi-com) | 100.00% | 99.95% | 98.83% | 98.83% | — | ↓ 0.84x | 0 | — | — | 32m ago |
| [OfoxAI](https://lmspeed.net/provider/api-ofox-ai) | 100.00% | 99.90% | 99.86% | 99.86% | — | ↓ 0.82x | 0 | — | — | 32s ago |
| [Omini Api](https://lmspeed.net/provider/api-ominiapi-top) | 100.00% | 99.74% | 99.51% | 99.51% | — | → 1.04x | 0 | — | — | 31m ago |
| [Piaochong](https://lmspeed.net/provider/api-piaochong-us-ci) | 100.00% | 99.85% | 43.99% | 43.99% | — | ↑ 1.42x | 0 | — | — | 32m ago |
| [Yunchu API](https://lmspeed.net/provider/api-qiulingyan-top) | 100.00% | 99.59% | 98.16% | 98.16% | — | ↑ 1.10x | 0 | — | — | 29s ago |
| [SCNET](https://lmspeed.net/provider/api-scnet-cn) | 100.00% | 98.79% | 22.07% | 22.07% | — | → 0.97x | 0 | — | — | 2m ago |
| [Sunskii](https://lmspeed.net/provider/api-sunskii-com) | 100.00% | 99.74% | 99.85% | 99.85% | — | → 1.04x | 0 | — | — | 29m ago |
| [SwifllyLLM](https://lmspeed.net/provider/api-swiflly-com) | 100.00% | 99.70% | 77.97% | 77.97% | — | → 0.95x | 0 | — | — | 2m ago |
| [TokenPony](https://lmspeed.net/provider/api-tokenpony-cn) | 100.00% | 99.12% | 56.98% | 56.98% | — | ↓ 0.87x | 0 | — | — | 5m ago |
| [我不是AI神](https://lmspeed.net/provider/api-udcode-cn) | 100.00% | 40.43% | 69.01% | 69.01% | — | → 1.02x | 0 | — | — | 2m ago |
| [Water255 API](https://lmspeed.net/provider/api-water255-top) | 100.00% | 99.63% | 100.00% | 100.00% | — | ↑ 1.08x | 0 | — | — | 28m ago |
| [R的API小站](https://lmspeed.net/provider/api-xiaor-online) | 100.00% | 98.49% | 83.46% | 83.46% | — | ↑ 1.33x | 0 | — | — | 2m ago |
| [Zhongzhuan Chat](https://lmspeed.net/provider/api-zhongzhuan-chat) | 100.00% | 99.68% | 99.34% | 99.34% | — | → 1.00x | 0 | — | — | 21m ago |
| [熊猫 API](https://lmspeed.net/provider/api520-pro) | 100.00% | 98.91% | 99.89% | 99.89% | — | ↑ 1.24x | 0 | — | — | 31m ago |
| [APIArc](https://lmspeed.net/provider/apiarc) | 100.00% | 99.52% | — | — | — | ↓ 0.72x | 0 | — | — | 26m ago |
| [数标标API-FS](https://lmspeed.net/provider/apifs-shubiaobiao-cn) | 100.00% | 99.60% | 90.95% | 90.95% | — | ↑ 1.06x | 0 | — | — | 1m ago |
| [APIMart](https://lmspeed.net/provider/apimart) | 100.00% | 99.95% | — | — | — | ↑ 1.10x | 0 | — | — | 28m ago |
| [APIPool](https://lmspeed.net/provider/apipool) | 100.00% | 99.49% | 99.83% | 99.83% | — | ↑ 1.12x | 0 | — | — | 29s ago |
| [ApolloHub](https://lmspeed.net/provider/apollohub) | 100.00% | 99.84% | — | — | — | ↑ 1.08x | 0 | — | — | 25m ago |
| [ASI1 API](https://lmspeed.net/provider/asi1-api) | 100.00% | 91.26% | 22.94% | 22.94% | — | ↓ 0.91x | 0 | — | — | 21m ago |
| [binaryYuki](https://lmspeed.net/provider/binaryyuki) | 100.00% | 99.71% | 99.49% | 99.49% | — | ↑ 1.08x | 0 | — | — | 8m ago |
| [BUZZ](https://lmspeed.net/provider/buzzai-cc) | 100.00% | 99.75% | 77.59% | 77.59% | — | → 0.96x | 0 | — | — | 53s ago |
| [BytesBoost](https://lmspeed.net/provider/bytesboost) | 100.00% | 99.53% | 75.23% | 75.23% | — | → 1.00x | 0 | — | — | 8m ago |
| [CCLL API](https://lmspeed.net/provider/ccll-xyz) | 100.00% | 99.22% | 99.70% | 99.70% | — | ↑ 1.15x | 0 | — | — | 31m ago |
| [ChatAnywhere](https://lmspeed.net/provider/chatanywhere) | 100.00% | 77.40% | 99.95% | 99.95% | — | ↑ 1.10x | 0 | — | — | 8m ago |
| [Chutes](https://lmspeed.net/provider/chutes) | 100.00% | 99.92% | 99.65% | 99.65% | — | → 0.99x | 0 | — | — | 23m ago |
| [CKey API](https://lmspeed.net/provider/ckey-vn) | 100.00% | 98.78% | 99.67% | 99.67% | — | ↑ 1.06x | 0 | — | — | 28m ago |
| [Zeabur](https://lmspeed.net/provider/cli-proxy-api-667-zeabur-app) | 100.00% | 99.54% | 28.39% | 28.39% | — | ↑ 1.41x | 0 | — | — | 53s ago |
| [Code0 AI](https://lmspeed.net/provider/code0-ai) | 100.00% | 99.26% | 100.00% | 100.00% | — | ↑ 1.11x | 0 | — | — | 29m ago |
| [Codely](https://lmspeed.net/provider/codely) | 100.00% | 100.00% | — | — | — | ↑ 1.08x | 0 | — | — | 26m ago |
| [Codex API](https://lmspeed.net/provider/codex-ai02-cn) | 100.00% | 99.28% | 100.00% | 100.00% | — | ↓ 0.58x | 0 | — | — | 32m ago |
| [SakuraCode](https://lmspeed.net/provider/codex-sakurapy-de) | 100.00% | 99.64% | 26.43% | 26.43% | — | → 1.04x | 0 | — | — | 29s ago |
| [Compute Token](https://lmspeed.net/provider/computetoken-ai) | 100.00% | 99.74% | 99.94% | 99.94% | — | → 1.04x | 0 | — | — | 30m ago |
| [AIsa](https://lmspeed.net/provider/console-aisa-one) | 100.00% | 99.47% | 99.95% | 99.95% | — | → 1.00x | 0 | — | — | 29m ago |
| [Altare](https://lmspeed.net/provider/console-altr-cc) | 100.00% | 86.38% | 48.81% | 48.81% | — | → 0.98x | 0 | — | — | 5m ago |
| [ClaudeAPI Relay](https://lmspeed.net/provider/console-claudeapi-com) | 100.00% | 98.68% | 100.00% | 100.00% | — | ↓ 0.36x | 0 | — | — | 29m ago |
| [霁风的小圈](https://lmspeed.net/provider/cpa-2006038-xyz) | 100.00% | 99.68% | 16.67% | 16.67% | — | ↑ 1.21x | 0 | — | — | 29m ago |
| [IllSky CPA](https://lmspeed.net/provider/cpa-illsky-com) | 100.00% | 99.64% | 74.74% | 74.74% | — | ↑ 1.20x | 0 | — | — | 31m ago |
| [CLIPROXYAPI](https://lmspeed.net/provider/cpa-tongxin-de) | 100.00% | 99.53% | 14.21% | 14.21% | — | ↑ 1.38x | 0 | — | — | 31m ago |
| [Zhetoo CPA API](https://lmspeed.net/provider/cpa-zhetoo-com) | 100.00% | 99.79% | 99.25% | 99.25% | — | ↑ 1.09x | 0 | — | — | 31m ago |
| [Dapicloud API](https://lmspeed.net/provider/dapicloud-com) | 100.00% | 99.74% | 99.85% | 99.85% | — | ↓ 0.91x | 0 | — | — | 29m ago |
| [DeepKey API](https://lmspeed.net/provider/deepkey-top) | 100.00% | 99.63% | 99.92% | 99.92% | — | ↑ 1.23x | 0 | — | — | 29m ago |
| [VoAPI公益站](https://lmspeed.net/provider/demo-voapi-top) | 100.00% | 99.80% | 98.81% | 98.81% | — | ↑ 1.11x | 0 | — | — | 10s ago |
| [Deno Deploy Proxy](https://lmspeed.net/provider/deno-deploy-proxy) | 100.00% | 99.13% | 99.94% | 99.94% | — | → 0.99x | 0 | — | — | 7m ago |
| [DuckDuck API](https://lmspeed.net/provider/duckduck-api) | 100.00% | 98.84% | 99.74% | 99.74% | — | ↑ 1.05x | 0 | — | — | 7m ago |
| [帆软](https://lmspeed.net/provider/fanruan) | 100.00% | 99.29% | 68.59% | 68.59% | — | ↑ 1.14x | 0 | — | — | 8m ago |
| [Feiyametta HF Space](https://lmspeed.net/provider/feiyametta-hf-space) | 100.00% | 99.68% | 99.77% | 99.77% | — | ↑ 1.08x | 0 | — | — | 21m ago |
| [FreeModel](https://lmspeed.net/provider/freemodel) | 100.00% | 99.84% | 100.00% | 100.00% | — | ↑ 1.23x | 0 | — | — | 28m ago |
| [Fusecode](https://lmspeed.net/provider/fusecode) | 100.00% | 100.00% | 99.48% | 99.48% | — | ↑ 1.33x | 0 | — | — | 28m ago |
| [GG公益站-云GCLI](https://lmspeed.net/provider/gcli-ggchan-dev) | 100.00% | 99.37% | 98.93% | 98.93% | — | ↑ 1.12x | 0 | — | — | 21m ago |
| [GitHub Models](https://lmspeed.net/provider/github-models) | 100.00% | 99.64% | 98.00% | 98.00% | — | ↓ 0.92x | 0 | — | — | 23m ago |
| [贵州大模型云算力 Token](https://lmspeed.net/provider/gpt-agent-cc) | 100.00% | 99.64% | 93.06% | 93.06% | — | → 0.99x | 0 | — | — | 32m ago |
| [Gpt API](https://lmspeed.net/provider/gpt-api) | 100.00% | 99.72% | 99.96% | 99.96% | — | ↓ 0.93x | 0 | — | — | 7m ago |
| [GPT Load (Shiho)](https://lmspeed.net/provider/gpt-load-shiho-top) | 100.00% | 99.82% | 99.48% | 99.48% | — | ↑ 1.05x | 0 | — | — | 21m ago |
| [GPT Proto](https://lmspeed.net/provider/gpt-proto) | 100.00% | 99.72% | 99.73% | 99.73% | — | ↑ 1.07x | 0 | — | — | 7m ago |
| [Fangyuan API](https://lmspeed.net/provider/gptpay-store) | 100.00% | 37.68% | 90.53% | 90.53% | — | → 0.99x | 0 | — | — | 21m ago |
| [GPTPlus5 API](https://lmspeed.net/provider/gptplus5-api) | 100.00% | 98.99% | 99.88% | 99.88% | — | ↑ 1.23x | 0 | — | — | 2m ago |
| [Groq](https://lmspeed.net/provider/groq) | 100.00% | 99.68% | 76.97% | 76.97% | — | ↑ 1.28x | 0 | — | — | 21m ago |
| [GRSAI API](https://lmspeed.net/provider/grsai-api) | 100.00% | 99.95% | 30.20% | 30.20% | — | ↑ 1.12x | 0 | — | — | 3m ago |
| [GuaiHub](https://lmspeed.net/provider/guaihub) | 100.00% | 99.84% | 99.71% | 99.71% | — | ↑ 1.23x | 0 | — | — | 31m ago |
| [Hajimi API](https://lmspeed.net/provider/hajimi) | 100.00% | 99.80% | 91.09% | 91.09% | — | ↑ 1.23x | 0 | — | — | 1m ago |
| [毫秒API](https://lmspeed.net/provider/haomiao-api) | 100.00% | 96.28% | 99.65% | 99.65% | — | ↓ 0.80x | 0 | — | — | 7m ago |
| [Huan666 API](https://lmspeed.net/provider/huan666-api) | 100.00% | 99.75% | 24.91% | 24.91% | — | ↑ 1.08x | 0 | — | — | 3m ago |
| [Huawei Cloud](https://lmspeed.net/provider/huawei-modelarts) | 100.00% | 99.39% | 17.47% | 17.47% | — | ↓ 0.84x | 0 | — | — | 7m ago |
| [DNSHE](https://lmspeed.net/provider/imsnake-dart-us-ci) | 100.00% | 98.98% | 58.17% | 58.17% | — | ↑ 1.10x | 0 | — | — | 1m ago |
| [Jeniya AI API](https://lmspeed.net/provider/jeniya-ai-api) | 100.00% | 78.48% | 24.54% | 24.54% | — | → 0.99x | 0 | — | — | 3m ago |
| [简易-API中转站](https://lmspeed.net/provider/jeniya-top) | 100.00% | 78.19% | 99.00% | 99.00% | — | ↑ 1.05x | 0 | — | — | 1m ago |
| [Joverna](https://lmspeed.net/provider/jiuuij-de5-net) | 100.00% | 98.80% | 89.89% | 89.89% | — | → 1.02x | 0 | — | — | 30m ago |
| [Lemon API](https://lmspeed.net/provider/justdoitme-me) | 100.00% | 99.79% | 0.00% | 0.00% | — | ↑ 1.23x | 0 | — | — | 30m ago |
| [KFCV50](https://lmspeed.net/provider/kfcv50) | 100.00% | 99.88% | 99.90% | 99.90% | — | ↑ 1.15x | 0 | — | — | 23m ago |
| [KKSJ-AI](https://lmspeed.net/provider/kksj-ai) | 100.00% | 99.81% | 99.92% | 99.92% | — | → 1.02x | 0 | — | — | 7m ago |
| [Koyeb Ollama Proxy](https://lmspeed.net/provider/koyeb-ollama-proxy) | 100.00% | 99.92% | 99.64% | 99.64% | — | ↑ 1.07x | 0 | — | — | 22m ago |
| [Lanyun](https://lmspeed.net/provider/lanyun) | 100.00% | 86.24% | 96.32% | 96.32% | — | → 1.01x | 0 | — | — | 23m ago |
| [老张API](https://lmspeed.net/provider/laozhang-api) | 100.00% | 99.32% | 99.62% | 99.62% | — | → 1.02x | 0 | — | — | 7m ago |
| [灵算](https://lmspeed.net/provider/lingsuan-top) | 100.00% | 99.74% | — | — | — | ↑ 1.20x | 0 | — | — | 28m ago |
| [LinkAi](https://lmspeed.net/provider/linkai-shop) | 100.00% | 99.73% | — | — | — | ↑ 1.15x | 0 | — | — | 28m ago |
| [llm-2-api](https://lmspeed.net/provider/llm-2-api-com) | 100.00% | 99.54% | 99.93% | 99.93% | — | ↑ 1.07x | 0 | — | — | 32m ago |
| [RenRen API](https://lmspeed.net/provider/llm-whitedream-top) | 100.00% | 100.00% | 96.94% | 96.94% | — | ↑ 1.37x | 0 | — | — | 32m ago |
| [Maolao API](https://lmspeed.net/provider/maolaoapi-com) | 100.00% | 99.89% | 100.00% | 100.00% | — | ↑ 1.07x | 0 | — | — | 29m ago |
| [MHOO API](https://lmspeed.net/provider/mhoo-api) | 100.00% | 99.57% | — | — | — | ↑ 1.28x | 0 | — | — | 26m ago |
| [MiniMax](https://lmspeed.net/provider/minimax) | 100.00% | 83.02% | 93.16% | 93.16% | — | → 1.02x | 0 | — | — | 1m ago |
| [My Claude Code](https://lmspeed.net/provider/my-claude-code) | 100.00% | 99.75% | 56.85% | 56.85% | — | ↓ 0.85x | 0 | — | — | 33s ago |
| [MyDamoxing](https://lmspeed.net/provider/mydamoxing-cn) | 100.00% | 99.29% | 91.87% | 91.87% | — | ↓ 0.54x | 0 | — | — | 33s ago |
| [Sealos](https://lmspeed.net/provider/new-api-imnlocrv-sealoshzh-site) | 100.00% | 87.04% | 48.46% | 48.46% | — | → 1.02x | 0 | — | — | 50s ago |
| [Koyeb AI Gateway](https://lmspeed.net/provider/new-api-koyeb-app) | 100.00% | 99.74% | 98.56% | 98.56% | — | ↑ 1.07x | 0 | — | — | 30m ago |
| [紫脑喵](https://lmspeed.net/provider/newapi-aisonnet-org) | 100.00% | 99.69% | 99.89% | 99.89% | — | ↑ 1.17x | 0 | — | — | 1m ago |
| [KZW API](https://lmspeed.net/provider/newapi-kzwbelieve-top) | 100.00% | 99.75% | 99.31% | 99.31% | — | → 1.01x | 0 | — | — | 1m ago |
| [Murycarry API](https://lmspeed.net/provider/newapi-murycarry-asia) | 100.00% | 99.84% | 0.00% | 0.00% | — | ↑ 1.45x | 0 | — | — | 30m ago |
| [Novita AI](https://lmspeed.net/provider/novita-ai) | 100.00% | 97.19% | 99.93% | 99.93% | — | ↓ 0.06x | 0 | — | — | 7m ago |
| [NowCoding AI](https://lmspeed.net/provider/nowcoding-ai) | 100.00% | 99.84% | 99.85% | 99.85% | — | ↑ 1.20x | 0 | — | — | 29m ago |
| [OAPI UK](https://lmspeed.net/provider/oapi-uk) | 100.00% | 99.55% | 99.95% | 99.95% | — | ↑ 1.11x | 0 | — | — | 21m ago |
| [OminiGen](https://lmspeed.net/provider/ominigen) | 100.00% | 99.85% | 28.78% | 28.78% | — | ↑ 1.14x | 0 | — | — | 32m ago |
| [OpenCode](https://lmspeed.net/provider/opencode-ai) | 100.00% | 99.60% | 5.16% | 5.16% | — | → 0.97x | 0 | — | — | 3m ago |
| [OpenRouter](https://lmspeed.net/provider/openrouter) | 100.00% | 99.88% | 99.97% | 99.97% | — | ↑ 1.06x | 0 | — | — | 22m ago |
| [AI Tools](https://lmspeed.net/provider/platform-aitools-cfd) | 100.00% | 99.75% | 76.88% | 76.88% | — | ↑ 1.99x | 0 | — | — | 22m ago |
| [Isley](https://lmspeed.net/provider/proxy-isley-org) | 100.00% | 99.85% | 63.68% | 63.68% | — | ↑ 1.08x | 0 | — | — | 2m ago |
| [Kauboo API](https://lmspeed.net/provider/proxy-kauboo-com) | 100.00% | 99.84% | 0.00% | 0.00% | — | → 1.00x | 0 | — | — | 30m ago |
| [七牛云](https://lmspeed.net/provider/qiniu-2) | 100.00% | 99.61% | 99.58% | 99.58% | — | ↑ 1.15x | 0 | — | — | 7m ago |
| [遂人API](https://lmspeed.net/provider/qkznpnwlumic-sealosgzg-site) | 100.00% | 91.61% | 83.85% | 83.85% | — | ↓ 0.24x | 0 | — | — | 1m ago |
| [9Router](https://lmspeed.net/provider/rb6k9jv-9router-com) | 100.00% | 99.54% | 93.73% | 93.73% | — | ↑ 1.39x | 0 | — | — | 32m ago |
| [Right Code](https://lmspeed.net/provider/right-codes) | 100.00% | 99.25% | 31.58% | 31.58% | — | ↑ 1.76x | 0 | — | — | 3m ago |
| [Embedding](https://lmspeed.net/provider/router-tumuer-me) | 100.00% | 99.95% | 100.00% | 100.00% | — | ↑ 1.15x | 0 | — | — | 30m ago |
| [Sub2API](https://lmspeed.net/provider/s2a-865199-xyz) | 100.00% | 100.00% | 99.97% | 99.97% | — | ↑ 1.25x | 0 | — | — | 31m ago |
| [SanShui API](https://lmspeed.net/provider/sanshui-api) | 100.00% | 99.71% | 95.68% | 95.68% | — | ↑ 1.13x | 0 | — | — | 8m ago |
| [Shiyucheng API](https://lmspeed.net/provider/shiyucheng-api) | 100.00% | 99.80% | 25.33% | 25.33% | — | ↑ 1.14x | 0 | — | — | 3m ago |
| [Sidrune AI Global](https://lmspeed.net/provider/sidrune-ai-global) | 100.00% | 99.93% | — | — | — | ↑ 1.24x | 0 | — | — | 25m ago |
| [Smz Ai](https://lmspeed.net/provider/smz6-com) | 100.00% | 99.80% | 98.47% | 98.47% | — | ↑ 1.33x | 0 | — | — | 10s ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-wtxlab-com) | 100.00% | 83.86% | 99.92% | 99.92% | — | → 0.96x | 0 | — | — | 30m ago |
| [Supabase AI Proxy](https://lmspeed.net/provider/supabase-ai-proxy) | 100.00% | 99.95% | 29.98% | 29.98% | — | ↓ 0.93x | 0 | — | — | 32m ago |
| [MKE AI](https://lmspeed.net/provider/tb-api-mkeai-com) | 100.00% | 99.79% | 99.49% | 99.49% | — | → 0.99x | 0 | — | — | 22m ago |
| [Tencent](https://lmspeed.net/provider/tencent) | 100.00% | 99.64% | 99.98% | 99.98% | — | ↓ 0.83x | 0 | — | — | 8m ago |
| [腾讯混元](https://lmspeed.net/provider/tencent-hunyuan) | 100.00% | 87.17% | 64.20% | 64.20% | — | ↓ 0.90x | 0 | — | — | 7m ago |
| [天絮 API](https://lmspeed.net/provider/tianxu-api) | 100.00% | 99.84% | 96.43% | 96.43% | — | ↑ 1.16x | 0 | — | — | 7m ago |
| [Tokeness.io](https://lmspeed.net/provider/tokeness-cn) | 100.00% | 99.89% | 99.66% | 99.66% | — | ↑ 1.13x | 0 | — | — | 28m ago |
| [词元流动](https://lmspeed.net/provider/tokenflux-dev) | 100.00% | 99.12% | 99.82% | 99.82% | — | ↑ 1.25x | 0 | — | — | 32m ago |
| [无限AI](https://lmspeed.net/provider/tokenwuxian-top) | 100.00% | 99.34% | 89.57% | 89.57% | — | → 1.05x | 0 | — | — | 1m ago |
| [中国科技云大模型 API 开放平台](https://lmspeed.net/provider/uni-api-cstcloud-cn) | 100.00% | 87.31% | 98.53% | 98.53% | — | → 1.01x | 0 | — | — | 29m ago |
| [UniAPI](https://lmspeed.net/provider/uniai) | 100.00% | 99.69% | 99.81% | 99.81% | — | ↓ 0.77x | 0 | — | — | 7m ago |
| [极速AI](https://lmspeed.net/provider/v2-aicodee-com) | 100.00% | 87.47% | 83.10% | 83.10% | — | ↓ 0.75x | 0 | — | — | 32m ago |
| [Vercel AI Gateway](https://lmspeed.net/provider/vercel-ai-gateway) | 100.00% | 99.85% | 76.90% | 76.90% | — | → 1.04x | 0 | — | — | 33s ago |
| [火山引擎 Ark](https://lmspeed.net/provider/volcengine-ark) | 100.00% | 99.07% | 36.33% | 36.33% | — | → 1.01x | 0 | — | — | 8m ago |
| [VVCode](https://lmspeed.net/provider/vvcode-top) | 100.00% | 99.69% | 98.37% | 98.37% | — | ↑ 1.33x | 0 | — | — | 32m ago |
| [一点通](https://lmspeed.net/provider/web-01yq888-com) | 100.00% | 99.53% | 99.94% | 99.94% | — | ↑ 1.20x | 0 | — | — | 29m ago |
| [APIKEY 公益站](https://lmspeed.net/provider/welfare-apikey-cc) | 100.00% | 99.48% | 25.49% | 25.49% | — | → 0.96x | 0 | — | — | 31m ago |
| [ArkAPI (Wind Hub)](https://lmspeed.net/provider/windhub-cc) | 100.00% | 99.79% | 97.35% | 97.35% | — | ↑ 1.11x | 0 | — | — | 31m ago |
| [ABC Relay](https://lmspeed.net/provider/www-abcrelay-com) | 100.00% | 99.74% | 99.86% | 99.86% | — | ↑ 1.15x | 0 | — | — | 29m ago |
| [Aitoke](https://lmspeed.net/provider/www-aitoke-top) | 100.00% | 98.24% | 98.04% | 98.04% | — | ↑ 1.47x | 0 | — | — | 31m ago |
| [北极星星](https://lmspeed.net/provider/www-beijixingxing-com) | 100.00% | 87.19% | 96.10% | 96.10% | — | ↓ 0.69x | 0 | — | — | 31m ago |
| [CatClaw API](https://lmspeed.net/provider/www-catclawai-top) | 100.00% | 99.60% | 98.88% | 98.88% | — | ↑ 1.21x | 0 | — | — | 2m ago |
| [Completions](https://lmspeed.net/provider/www-completions-me) | 100.00% | 99.90% | 0.69% | 0.69% | — | ↑ 1.11x | 0 | — | — | 31m ago |
| [DMXAPI](https://lmspeed.net/provider/www-dmxapi-cn) | 100.00% | 90.40% | 86.29% | 86.29% | — | ↓ 0.49x | 0 | — | — | 22m ago |
| [DuckCoding](https://lmspeed.net/provider/www-duckcoding-ai) | 100.00% | 99.63% | 99.67% | 99.67% | — | ↓ 0.77x | 0 | — | — | 30m ago |
| [FluAPI](https://lmspeed.net/provider/www-fluapi-com) | 100.00% | 99.84% | 99.97% | 99.97% | — | → 1.01x | 0 | — | — | 30m ago |
| [Fucheers](https://lmspeed.net/provider/www-fucheers-top) | 100.00% | 99.49% | 98.74% | 98.74% | — | → 0.96x | 0 | — | — | 53s ago |
| [小蓝AI服务站](https://lmspeed.net/provider/www-inroi-shop) | 100.00% | 99.58% | 99.77% | 99.77% | — | ↑ 1.23x | 0 | — | — | 29m ago |
| [ModelPool](https://lmspeed.net/provider/www-modelpool-cn) | 100.00% | 94.71% | 87.06% | 87.06% | — | → 1.04x | 0 | — | — | 52s ago |
| [MonkingAI](https://lmspeed.net/provider/www-monking-ai) | 100.00% | 94.15% | 99.82% | 99.82% | — | → 1.00x | 0 | — | — | 1m ago |
| [OhMyGPT](https://lmspeed.net/provider/www-ohmygpt-com) | 100.00% | 99.75% | 76.89% | 76.89% | — | ↑ 1.06x | 0 | — | — | 22m ago |
| [SophNet](https://lmspeed.net/provider/www-sophnet-com) | 100.00% | 99.41% | 99.92% | 99.92% | — | ↑ 1.10x | 0 | — | — | 22m ago |
| [X666 API](https://lmspeed.net/provider/x666-me) | 100.00% | 99.75% | 99.87% | 99.87% | — | ↑ 1.10x | 0 | — | — | 22m ago |
| [XiaMiAPI](https://lmspeed.net/provider/xiamiapi-xyz) | 100.00% | 99.48% | 97.48% | 97.48% | — | ↑ 1.57x | 0 | — | — | 32m ago |
| [小爱AI](https://lmspeed.net/provider/xiaoai-plus) | 100.00% | 99.12% | 99.85% | 99.85% | — | ↑ 1.30x | 0 | — | — | 22m ago |
| [性价比API](https://lmspeed.net/provider/xingjiabiapi-org) | 100.00% | 99.08% | 99.76% | 99.76% | — | ↑ 1.07x | 0 | — | — | 10s ago |
| [XShuLab Sub2API](https://lmspeed.net/provider/xshulab-sub2api) | 100.00% | 99.54% | 97.10% | 97.10% | — | → 1.00x | 0 | — | — | 32m ago |
| [Yuegle](https://lmspeed.net/provider/yuegle) | 100.00% | 99.77% | 99.90% | 99.90% | — | → 1.04x | 0 | — | — | 7m ago |
| [YueZh-AI](https://lmspeed.net/provider/yuezh-ai-cloud) | 100.00% | 48.87% | 99.92% | 99.92% | — | ↑ 1.07x | 0 | — | — | 29m ago |
| [小辣椒](https://lmspeed.net/provider/yyds-215-im) | 100.00% | 99.90% | 98.78% | 98.78% | — | ↑ 1.37x | 0 | — | — | 32m ago |
| [Zhipu Z.ai](https://lmspeed.net/provider/z-ai) | 100.00% | 98.74% | 99.79% | 99.79% | — | → 0.96x | 0 | — | — | 21m ago |
| [ZenMux](https://lmspeed.net/provider/zenmux-ai) | 100.00% | 99.75% | 99.67% | 99.67% | — | → 1.01x | 0 | — | — | 3m ago |
| [智谱 AI](https://lmspeed.net/provider/zhipu-ai) | 100.00% | 99.59% | 100.00% | 100.00% | — | ↓ 0.90x | 0 | — | — | 22m ago |
| [丸美小沐](https://lmspeed.net/provider/ai-api-xn-fiqs8s) | 99.86% | 99.54% | 93.57% | 93.57% | — | ↑ 1.15x | 0 | — | — | 8m ago |
| [丸美小沐写作](https://lmspeed.net/provider/wanmei-xiaomu-xiezuo) | 99.86% | 99.43% | 93.42% | 93.42% | — | ↑ 1.13x | 0 | — | — | 8m ago |
| [hzfox](https://lmspeed.net/provider/hzfox) | 99.86% | 93.31% | 66.07% | 66.07% | — | → 0.96x | 0 | — | — | 8m ago |
| [百度千帆](https://lmspeed.net/provider/baidu-qianfan) | 99.86% | 91.83% | 91.98% | 91.98% | — | → 0.96x | 0 | — | — | 8m ago |
| [AIStack](https://lmspeed.net/provider/aistack) | 99.85% | 97.92% | 94.11% | 94.11% | — | → 0.96x | 0 | — | — | 8m ago |
| [ePhone AI](https://lmspeed.net/provider/ephone-ai-2) | 99.85% | 99.41% | 99.75% | 99.75% | — | ↑ 1.12x | 0 | — | — | 8m ago |
| [GPTGod](https://lmspeed.net/provider/gptgod) | 99.85% | 99.30% | 99.28% | 99.28% | — | ↓ 0.52x | 0 | — | — | 8m ago |
| [SUFY](https://lmspeed.net/provider/sufy) | 99.84% | 99.59% | 99.60% | 99.60% | — | ↑ 1.13x | 0 | — | — | 8m ago |
| [AZ Rix](https://lmspeed.net/provider/az-rix) | 99.83% | 99.54% | 99.74% | 99.74% | — | ↓ 0.82x | 0 | — | — | 7m ago |
| [QWQ Chat API](https://lmspeed.net/provider/qwq-chat-api) | 99.83% | 99.57% | 44.95% | 44.95% | — | ↑ 1.40x | 0 | — | — | 7m ago |
| [百万API](https://lmspeed.net/provider/baiwan-api) | 99.83% | 88.16% | 99.09% | 99.09% | — | ↑ 1.11x | 0 | — | — | 7m ago |
| [free_chatgpt_api](https://lmspeed.net/provider/free-chatgpt-api) | 99.83% | 66.45% | 99.92% | 99.92% | — | ↑ 1.39x | 0 | — | — | 7m ago |
| [SiliconFlow](https://lmspeed.net/provider/siliconflow) | 99.83% | 83.09% | 93.77% | 93.77% | — | ↑ 1.05x | 0 | — | — | 7m ago |
| [小波 API](https://lmspeed.net/provider/xiaobo-api) | 99.82% | 99.56% | 99.92% | 99.92% | — | ↑ 1.92x | 0 | — | — | 23m ago |
| [352287 API](https://lmspeed.net/provider/352287-api) | 99.82% | 50.24% | 97.57% | 97.57% | — | → 0.97x | 0 | — | — | 23m ago |
| [TBAI API](https://lmspeed.net/provider/tbai-api) | 99.81% | 99.47% | 5.08% | 5.08% | — | ↑ 1.43x | 0 | — | — | 22m ago |
| [sur](https://lmspeed.net/provider/text-pollinations-ai) | 99.81% | 94.45% | 89.02% | 89.02% | — | ↓ 0.91x | 0 | — | — | 22m ago |
| [ZEN-AI VIP](https://lmspeed.net/provider/vip-zen-ai-top) | 99.80% | 99.71% | 99.84% | 99.84% | — | ↑ 1.06x | 0 | — | — | 22m ago |
| [YUNWU API](https://lmspeed.net/provider/yunwu-ai) | 99.80% | 99.45% | 99.77% | 99.77% | — | ↓ 0.86x | 0 | — | — | 22m ago |
| [Wahoo AI](https://lmspeed.net/provider/api-wahooai-com) | 99.78% | 99.16% | 38.65% | 38.65% | — | → 1.01x | 0 | — | — | 5m ago |
| [心流](https://lmspeed.net/provider/apis-iflow-cn) | 99.78% | 98.85% | 0.11% | 0.11% | — | ↓ 0.91x | 0 | — | — | 5m ago |
| [头顶冒火](https://lmspeed.net/provider/burn-hair) | 99.78% | 99.82% | 99.90% | 99.90% | — | ↑ 1.06x | 0 | — | — | 5m ago |
| [LongCat API](https://lmspeed.net/provider/longcat-api) | 99.78% | 81.55% | 54.78% | 54.78% | — | → 1.03x | 0 | — | — | 5m ago |
| [CharTyr](https://lmspeed.net/provider/api-char-icu) | 99.77% | 99.23% | 0.11% | 0.11% | — | ↓ 0.01x | 0 | — | — | 21m ago |
| [ModelScope](https://lmspeed.net/provider/api-inference-modelscope-cn) | 99.77% | 91.56% | 99.65% | 99.65% | — | ↑ 1.07x | 0 | — | — | 21m ago |
| [火山引擎](https://lmspeed.net/provider/volcengine) | 99.77% | 98.96% | 85.28% | 85.28% | — | → 1.01x | 0 | — | — | 21m ago |
| [Atlas Cloud](https://lmspeed.net/provider/api-atlascloud-ai) | 99.77% | 99.27% | 22.30% | 22.30% | — | ↓ 0.73x | 0 | — | — | 21m ago |
| [云AI](https://lmspeed.net/provider/new-yunai-link) | 99.77% | 99.64% | 99.26% | 99.26% | — | ↑ 1.31x | 0 | — | — | 21m ago |
| [Ngrok Proxy](https://lmspeed.net/provider/ngrok-proxy) | 99.77% | 99.82% | 88.17% | 88.17% | — | ↑ 1.22x | 0 | — | — | 21m ago |
| [阿里云百炼 DashScope](https://lmspeed.net/provider/dashscope) | 99.71% | 98.97% | 78.01% | 78.01% | — | ↓ 0.78x | 0 | — | — | 8m ago |
| [DeepSeek](https://lmspeed.net/provider/deepseek) | 99.71% | 99.22% | 99.98% | 99.98% | — | ↓ 0.79x | 0 | — | — | 8m ago |
| [共绩算力（算了么 API）](https://lmspeed.net/provider/api-suanli-cn) | 99.71% | 94.54% | 68.41% | 68.41% | — | ↑ 1.13x | 0 | — | — | 8m ago |
| [哈基米API站](https://lmspeed.net/provider/api-gemai-cc) | 99.71% | 99.70% | 57.00% | 57.00% | — | ↑ 1.31x | 0 | — | — | 3m ago |
| [向量引擎](https://lmspeed.net/provider/api-vectorengine-ai) | 99.71% | 99.65% | 54.70% | 54.70% | — | ↓ 0.86x | 0 | — | — | 3m ago |
| [CPAPI EU (2)](https://lmspeed.net/provider/cpapi-eu-2) | 99.71% | 99.40% | 99.03% | 99.03% | — | ↑ 1.10x | 0 | — | — | 3m ago |
| [Elysiver API](https://lmspeed.net/provider/elysiver-api) | 99.71% | 98.84% | 22.80% | 22.80% | — | ↑ 1.27x | 0 | — | — | 3m ago |
| [简小智API中转站](https://lmspeed.net/provider/newapi-jianxiaozhi-chat) | 99.71% | 86.23% | 86.83% | 86.83% | — | ↓ 0.70x | 0 | — | — | 3m ago |
| [云飞 AI](https://lmspeed.net/provider/ai-yunfei-best) | 99.71% | 99.69% | 98.56% | 98.56% | — | → 0.98x | 0 | — | — | 10s ago |
| [联通云](https://lmspeed.net/provider/aigw-jnzs5-cucloud-cn-8443) | 99.71% | 92.68% | 44.62% | 44.62% | — | ↓ 0.92x | 0 | — | — | 1m ago |
| [Immersive Translate](https://lmspeed.net/provider/aigw1-immersivetranslate-com) | 99.71% | 99.75% | 27.04% | 27.04% | — | ↑ 1.15x | 0 | — | — | 2m ago |
| [Yun API](https://lmspeed.net/provider/api-zyai-online) | 99.71% | 99.30% | 62.65% | 62.65% | — | ↑ 1.16x | 0 | — | — | 2m ago |
| [钱多多 API](https://lmspeed.net/provider/api2-aigcbest-top) | 99.71% | 99.75% | 65.57% | 65.57% | — | ↑ 1.20x | 0 | — | — | 2m ago |
| [新生智码工坊](https://lmspeed.net/provider/apiport-cc-cd) | 99.71% | 99.60% | 99.61% | 99.61% | — | ↑ 1.66x | 0 | — | — | 2m ago |
| [Good HIDNS](https://lmspeed.net/provider/good-hidns) | 99.71% | 99.34% | 98.66% | 98.66% | — | ↑ 1.07x | 0 | — | — | 52s ago |
| [Kilo](https://lmspeed.net/provider/kilo-ai) | 99.71% | 99.75% | 43.48% | 43.48% | — | ↓ 0.83x | 0 | — | — | 29s ago |
| [LMProxy](https://lmspeed.net/provider/lmproxy) | 99.71% | 99.55% | 71.79% | 71.79% | — | → 0.99x | 0 | — | — | 2m ago |
| [钠 API](https://lmspeed.net/provider/naapi-cc) | 99.71% | 99.65% | 99.35% | 99.35% | — | ↑ 1.25x | 0 | — | — | 2m ago |
| [NanoGPT](https://lmspeed.net/provider/nano-gpt-com) | 99.71% | 99.55% | 69.43% | 69.43% | — | ↑ 2.94x | 0 | — | — | 2m ago |
| [小天公益站](https://lmspeed.net/provider/new-api-xt-url-com) | 99.71% | 99.59% | 98.38% | 98.38% | — | → 1.05x | 0 | — | — | 1m ago |
| [CxyKevin API](https://lmspeed.net/provider/newapi-cxykevin-top) | 99.71% | 98.79% | 69.87% | 69.87% | — | → 0.97x | 0 | — | — | 2m ago |
| [Ollama](https://lmspeed.net/provider/ollama-com) | 99.71% | 99.69% | 92.20% | 92.20% | — | ↑ 1.12x | 0 | — | — | 29s ago |
| [PoloAPI](https://lmspeed.net/provider/poloai-top) | 99.71% | 99.49% | 99.95% | 99.95% | — | ↑ 1.19x | 0 | — | — | 29s ago |
| [QuicklyAPI](https://lmspeed.net/provider/sub-jlypx-de) | 99.71% | 99.85% | 99.30% | 99.30% | — | ↑ 1.11x | 0 | — | — | 33s ago |
| [VSLLM](https://lmspeed.net/provider/vsllm-com) | 99.71% | 99.44% | 98.90% | 98.90% | — | ↑ 1.53x | 0 | — | — | 1m ago |
| [Xiao Wan](https://lmspeed.net/provider/web-xiaowan-ggff-net) | 99.71% | 92.84% | 74.00% | 74.00% | — | ↑ 1.09x | 0 | — | — | 2m ago |
| [Zer0by](https://lmspeed.net/provider/ai-1seey-com) | 99.71% | 99.54% | 98.02% | 98.02% | — | ↑ 1.09x | 0 | — | — | 32m ago |
| [Codex Proxy](https://lmspeed.net/provider/codex-miaomiaocode-com) | 99.71% | 99.48% | 97.80% | 97.80% | — | ↑ 1.06x | 0 | — | — | 32m ago |
| [Moyanjdc API](https://lmspeed.net/provider/moyanjdc-api) | 99.71% | 75.21% | 25.44% | 25.44% | — | ↓ 0.86x | 0 | — | — | 32m ago |
| [PICO API](https://lmspeed.net/provider/pico-api) | 99.71% | 99.84% | 97.87% | 97.87% | — | ↑ 1.34x | 0 | — | — | 32m ago |
| [Kunkunout API](https://lmspeed.net/provider/api-kunkunout-cn) | 99.71% | 99.53% | 92.56% | 92.56% | — | ↑ 1.13x | 0 | — | — | 31m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-luckyx-cn) | 99.71% | 98.76% | 98.16% | 98.16% | — | ↑ 1.33x | 0 | — | — | 31m ago |
| [DreamChatBot](https://lmspeed.net/provider/dreamchatbot-top) | 99.71% | 99.74% | 98.43% | 98.43% | — | ↑ 1.05x | 0 | — | — | 31m ago |
| [YouYouMao API](https://lmspeed.net/provider/youyoumao-site) | 99.71% | 23.22% | 1.35% | 1.35% | — | ↓ 0.92x | 0 | — | — | 31m ago |
| [AI发财网](https://lmspeed.net/provider/ai-facai-cloudns-org) | 99.71% | 99.53% | 96.89% | 96.89% | — | ↑ 1.34x | 0 | — | — | 31m ago |
| [CM-API 公益站](https://lmspeed.net/provider/api-chengmo-cc-cd) | 99.71% | 98.12% | 93.61% | 93.61% | — | ↑ 1.13x | 0 | — | — | 31m ago |
| [6655 翻译小站](https://lmspeed.net/provider/translate-api-6655-pp-ua) | 99.71% | 99.58% | 100.00% | 100.00% | — | ↑ 1.26x | 0 | — | — | 31m ago |
| [AAAI](https://lmspeed.net/provider/aaai) | 99.71% | 97.49% | 98.89% | 98.89% | — | → 0.99x | 0 | — | — | 8m ago |
| [专盾Procdn](https://lmspeed.net/provider/procdn) | 99.71% | 99.34% | 0.00% | 0.00% | — | ↑ 1.15x | 0 | — | — | 8m ago |
| [wuer的api站](https://lmspeed.net/provider/api-minewuer-com) | 99.70% | 99.95% | 39.40% | 39.40% | — | ↑ 1.45x | 0 | — | — | 30m ago |
| [PPToken API](https://lmspeed.net/provider/api-pptoken-org) | 99.70% | 96.15% | 99.92% | 99.92% | — | ↑ 1.17x | 0 | — | — | 29m ago |
| [兔子API](https://lmspeed.net/provider/api-tu-zi-com) | 99.70% | 99.47% | 100.00% | 100.00% | — | ↑ 1.08x | 0 | — | — | 29m ago |
| [Wzjself API](https://lmspeed.net/provider/api-wzjself-org) | 99.70% | 99.68% | 0.00% | 0.00% | — | ↑ 1.07x | 0 | — | — | 29m ago |
| [Last API](https://lmspeed.net/provider/last-api-ai) | 99.70% | 99.16% | 99.98% | 99.98% | — | ↑ 1.28x | 0 | — | — | 29m ago |
| [6i2](https://lmspeed.net/provider/www-6i2-com) | 99.70% | 88.94% | 6.48% | 6.48% | — | ↓ 0.71x | 0 | — | — | 29m ago |
| [1024x AI](https://lmspeed.net/provider/api-1024x-ai) | 99.70% | 99.52% | 100.00% | 100.00% | — | ↑ 1.05x | 0 | — | — | 28m ago |
| [Real AI WAN](https://lmspeed.net/provider/token-realaiwan-com) | 99.70% | 38.47% | 82.00% | 82.00% | — | → 1.03x | 0 | — | — | 29m ago |
| [UU API](https://lmspeed.net/provider/uuapi-net) | 99.70% | 99.74% | — | — | — | ↑ 1.20x | 0 | — | — | 28m ago |
| [Mentoe API](https://lmspeed.net/provider/www-mentoe-com) | 99.70% | 98.10% | 76.63% | 76.63% | — | ↑ 1.20x | 0 | — | — | 29m ago |
| [Jectora](https://lmspeed.net/provider/jectora) | 99.70% | 99.46% | — | — | — | ↑ 1.64x | 0 | — | — | 26m ago |
| [NovAI](https://lmspeed.net/provider/novai) | 99.70% | 99.62% | — | — | — | → 0.98x | 0 | — | — | 25m ago |
| [GPTs API](https://lmspeed.net/provider/gptsapi) | 99.67% | 74.46% | 99.74% | 99.74% | — | ↑ 1.69x | 0 | — | — | 7m ago |
| [Moonshot](https://lmspeed.net/provider/moonshot) | 99.67% | 86.04% | 86.23% | 86.23% | — | ↓ 0.89x | 0 | — | — | 7m ago |
| [ocool AI](https://lmspeed.net/provider/ocool-ai) | 99.67% | 98.94% | 99.56% | 99.56% | — | → 0.99x | 0 | — | — | 7m ago |
| [AkashChat API](https://lmspeed.net/provider/akashchat-api) | 99.66% | 99.57% | 97.98% | 97.98% | — | ↑ 1.14x | 0 | — | — | 7m ago |
| [xAI](https://lmspeed.net/provider/xai) | 99.66% | 99.77% | 23.13% | 23.13% | — | ↑ 1.69x | 0 | — | — | 7m ago |
| [NVIDIA NIM](https://lmspeed.net/provider/nvidia-nim) | 99.64% | 99.60% | 99.91% | 99.91% | — | ↑ 1.19x | 0 | — | — | 23m ago |
| [Sisuo API](https://lmspeed.net/provider/sisuo-new-api) | 99.63% | 99.76% | 99.58% | 99.58% | — | → 1.01x | 0 | — | — | 23m ago |
| [Hornsun](https://lmspeed.net/provider/hornsun) | 99.57% | 94.40% | 75.11% | 75.11% | — | → 0.99x | 0 | — | — | 8m ago |
| [Gitee AI](https://lmspeed.net/provider/gitee-ai) | 99.56% | 80.99% | 63.15% | 63.15% | — | ↑ 1.07x | 0 | — | — | 5m ago |
| [AI Wave](https://lmspeed.net/provider/api-ai-wave-org) | 99.54% | 99.73% | 99.85% | 99.85% | — | ↑ 1.33x | 0 | — | — | 21m ago |
| [Mistral AI](https://lmspeed.net/provider/mistral-ai-api) | 99.54% | 99.77% | 99.87% | 99.87% | — | → 0.97x | 0 | — | — | 21m ago |
| [天宫造物](https://lmspeed.net/provider/cpa-tgzw-shop) | 99.42% | 99.49% | 98.96% | 98.96% | — | ↑ 1.09x | 0 | — | — | 29s ago |
| [Google Gemini API](https://lmspeed.net/provider/google-gemini-api) | 99.42% | 99.65% | 2.34% | 2.34% | — | → 1.04x | 0 | — | — | 2m ago |
| [中国教育和科研计算机网CERNET](https://lmspeed.net/provider/models-sjtu-edu-cn) | 99.42% | 94.00% | 10.72% | 10.72% | — | ↑ 1.13x | 0 | — | — | 50s ago |
| [Seamee API](https://lmspeed.net/provider/napi-seaya-link) | 99.42% | 99.19% | 96.88% | 96.88% | — | ↑ 1.21x | 0 | — | — | 2m ago |
| [无限智能](https://lmspeed.net/provider/ai-oneinfinityai-com) | 99.42% | 99.74% | 99.87% | 99.87% | — | ↓ 0.74x | 0 | — | — | 32m ago |
| [SoraApi](https://lmspeed.net/provider/api-67-si) | 99.41% | 99.69% | 99.33% | 99.33% | — | ↑ 1.21x | 0 | — | — | 30m ago |
| [Can API](https://lmspeed.net/provider/api-guantou-space) | 99.41% | 99.58% | 98.72% | 98.72% | — | → 1.01x | 0 | — | — | 29m ago |
| [Morse](https://lmspeed.net/provider/morse) | 99.39% | 95.29% | — | — | — | → 0.99x | 0 | — | — | 25m ago |
| [Undy API](https://lmspeed.net/provider/vip-undyingapi-com) | 99.34% | 20.07% | 99.87% | 99.87% | — | → 1.00x | 0 | — | — | 5m ago |
| [讯飞星火](https://lmspeed.net/provider/iflytek-spark) | 99.28% | 99.50% | 98.78% | 98.78% | — | ↑ 1.07x | 0 | — | — | 8m ago |
| [速创API](https://lmspeed.net/provider/suchuang) | 99.18% | 99.24% | 49.74% | 49.74% | — | ↑ 1.25x | 0 | — | — | 7m ago |
| [FineOneAPI](https://lmspeed.net/provider/fineoneapi) | 99.14% | 93.60% | 98.92% | 98.92% | — | ↑ 1.07x | 0 | — | — | 8m ago |
| [Chlink API](https://lmspeed.net/provider/api-chlink-de5-net) | 99.14% | 99.49% | 98.11% | 98.11% | — | ↑ 1.07x | 0 | — | — | 10s ago |
| [晴辰云](https://lmspeed.net/provider/gpt-qt-cool) | 99.14% | 87.49% | 99.83% | 99.83% | — | ↑ 1.17x | 0 | — | — | 50s ago |
| [91VIP API](https://lmspeed.net/provider/hcg-pippi-top) | 99.14% | 96.44% | 96.18% | 96.18% | — | ↑ 1.22x | 0 | — | — | 1m ago |
| [蜜音AI](https://lmspeed.net/provider/code-coolyeah-net) | 99.13% | 99.23% | 86.85% | 86.85% | — | ↑ 1.13x | 0 | — | — | 32m ago |
| [Dialagram](https://lmspeed.net/provider/www-dialagram-me) | 99.13% | 99.07% | 3.93% | 3.93% | — | ↑ 1.07x | 0 | — | — | 31m ago |
| [Ciallo 公益站](https://lmspeed.net/provider/ioll-pp-ua) | 99.12% | 99.43% | 98.88% | 98.88% | — | ↑ 2.21x | 0 | — | — | 31m ago |
| [A6api](https://lmspeed.net/provider/a6api-com) | 99.11% | 98.89% | — | — | — | ↑ 1.46x | 0 | — | — | 28m ago |
| [RinkoAI](https://lmspeed.net/provider/rinkoai-com) | 99.05% | 99.30% | 98.94% | 98.94% | — | ↑ 1.09x | 0 | — | — | 22m ago |
| [梦德 API](https://lmspeed.net/provider/new-api-5) | 99.00% | 98.85% | 99.77% | 99.77% | — | ↑ 2.30x | 0 | — | — | 7m ago |

</details>

<details open>
<summary><strong>🟡 Degraded (40)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [1984](https://lmspeed.net/provider/1984-hosting) | 98.99% | 69.04% | 76.22% | 76.22% | — | ↑ 1.17x | 0 | — | — | 7m ago |
| [PrismAI](https://lmspeed.net/provider/ai-prism-uno) | 98.95% | 99.44% | 98.92% | 98.92% | — | ↑ 1.34x | 0 | — | — | 5m ago |
| [EasyMore](https://lmspeed.net/provider/ai-easymoreapi-com) | 98.84% | 99.38% | 97.00% | 97.00% | — | ↑ 4.30x | 0 | — | — | 31m ago |
| [TokenFlux](https://lmspeed.net/provider/tokenflux-cloud) | 98.84% | 99.38% | 99.34% | 99.34% | — | ↑ 1.41x | 0 | — | — | 31m ago |
| [6345ywz API](https://lmspeed.net/provider/api-6345ywz-cn) | 98.81% | 99.26% | 99.88% | 99.88% | — | ↑ 1.10x | 0 | — | — | 28m ago |
| [V-API](https://lmspeed.net/provider/v-api) | 98.61% | 97.78% | 99.76% | 99.76% | — | ↓ 0.50x | 0 | — | — | 8m ago |
| [BestAI API](https://lmspeed.net/provider/api-bestai-cfd) | 98.56% | 80.17% | 0.00% | 0.00% | — | ↑ 1.12x | 0 | — | — | 3m ago |
| [天翼云](https://lmspeed.net/provider/ctyun) | 98.56% | 71.11% | 50.52% | 50.52% | — | ↑ 1.38x | 0 | — | — | 8m ago |
| [Nova AI](https://lmspeed.net/provider/once-novai-su) | 98.56% | 98.84% | 81.53% | 81.53% | — | ↑ 4.42x | 0 | — | — | 1m ago |
| [草丛GPT中转站](https://lmspeed.net/provider/ai-adbog-com) | 98.52% | 98.42% | 73.96% | 73.96% | — | ↑ 1.07x | 0 | — | — | 29m ago |
| [小水管 API](https://lmspeed.net/provider/edge-pieixan-icu) | 97.98% | 98.63% | 98.24% | 98.24% | — | ↑ 1.17x | 0 | — | — | 1m ago |
| [美团团 API](https://lmspeed.net/provider/max-openai365-top) | 97.98% | 95.21% | 82.26% | 82.26% | — | ↓ 0.76x | 0 | — | — | 2m ago |
| [DeepRouter](https://lmspeed.net/provider/deeprouter) | 97.70% | 97.54% | 26.84% | 26.84% | — | ↑ 1.26x | 0 | — | — | 2m ago |
| [Zhang19hao CLI Proxy](https://lmspeed.net/provider/zhang19hao-cli-proxy) | 97.69% | 96.67% | 55.08% | 55.08% | — | ↑ 1.14x | 0 | — | — | 18s ago |
| [NSCC 广州超算 DeepSeek](https://lmspeed.net/provider/nscc-gz-deepseek) | 97.51% | 97.17% | 69.98% | 69.98% | — | → 1.01x | 0 | — | — | 21m ago |
| [Lufei公益站](https://lmspeed.net/provider/xgent-me) | 97.05% | 90.23% | 99.85% | 99.85% | — | ↓ 0.91x | 0 | — | — | 30m ago |
| [hibestoic](https://lmspeed.net/provider/cpa-hibestoic-de) | 96.15% | 88.73% | 78.42% | 78.42% | — | ↓ 0.54x | 0 | — | — | 30m ago |
| [zeabur API](https://lmspeed.net/provider/new-api-abrdns-com) | 95.86% | 92.93% | 97.85% | 97.85% | — | ↓ 0.89x | 0 | — | — | 30m ago |
| [Stark GPT Load](https://lmspeed.net/provider/stark-gpt-load-onrender-com) | 95.56% | 94.46% | 39.41% | 39.41% | — | → 0.97x | 0 | — | — | 29m ago |
| [Lumi API](https://lmspeed.net/provider/api-heang-top) | 93.79% | 98.63% | 99.61% | 99.61% | — | ↓ 0.87x | 0 | — | — | 29m ago |
| [Joyue](https://lmspeed.net/provider/joyue) | 93.46% | 65.02% | 0.00% | 0.00% | — | ↓ 0.85x | 0 | — | — | 5m ago |
| [Xinference](https://lmspeed.net/provider/xinference) | 93.46% | 61.59% | 0.00% | 0.00% | — | ↑ 1.09x | 0 | — | — | 5m ago |
| [箴理科技](https://lmspeed.net/provider/provider) | 88.61% | 82.39% | 75.72% | 75.72% | — | ↑ 1.12x | 0 | — | — | 7m ago |
| [OpenRouter Fans](https://lmspeed.net/provider/openrouter-fans) | 85.88% | 57.65% | 98.73% | 98.73% | — | ↑ 1.22x | 0 | — | — | 33s ago |
| [星辰·AI](https://lmspeed.net/provider/ai-centos-hk) | 85.80% | 97.17% | 99.95% | 99.95% | — | → 1.04x | 0 | — | — | 30m ago |
| [LLMService](https://lmspeed.net/provider/llmservice) | 85.34% | 86.01% | 23.09% | 23.09% | — | ↓ 0.78x | 0 | — | — | 7m ago |
| [柠檬API](https://lmspeed.net/provider/new-lemonapi-site) | 84.15% | 93.29% | 44.99% | 44.99% | — | ↑ 1.65x | 0 | — | — | 1m ago |
| [Hi API](https://lmspeed.net/provider/hiapi-online) | 81.84% | 94.97% | 63.14% | 63.14% | — | ↑ 4.82x | 0 | — | — | 2m ago |
| [PPIO](https://lmspeed.net/provider/ppio) | 80.43% | 83.14% | 52.45% | 52.45% | — | ↓ 0.94x | 0 | — | — | 8m ago |
| [鲨鱼魔法](https://lmspeed.net/provider/openai-sharkmagic-top) | 80.17% | 93.07% | 96.32% | 96.32% | — | ↑ 3.47x | 0 | — | — | 2m ago |
| [SeoSycy API](https://lmspeed.net/provider/seosycy-api) | 79.86% | 91.74% | 54.05% | 54.05% | — | → 1.01x | 0 | — | — | 8m ago |
| [Fengsili API](https://lmspeed.net/provider/api-fengsili-online) | 77.51% | 62.20% | 98.37% | 98.37% | — | ↑ 1.45x | 0 | — | — | 29m ago |
| [Infini AI](https://lmspeed.net/provider/infini-ai) | 77.47% | 64.61% | 99.78% | 99.78% | — | → 1.03x | 0 | — | — | 7m ago |
| [TheoremHub API](https://lmspeed.net/provider/theoremhub-api) | 73.94% | 90.87% | 51.42% | 51.42% | — | ↓ 0.76x | 0 | — | — | 7m ago |
| [冰のCodex](https://lmspeed.net/provider/icoe-pp-ua) | 68.79% | 12.28% | 84.75% | 84.75% | — | → 1.00x | 0 | — | — | 32m ago |
| [零一万物](https://lmspeed.net/provider/lingyiwanwu) | 63.74% | 52.55% | 70.89% | 70.89% | — | ↓ 0.91x | 0 | — | — | 7m ago |
| [Cita777 CPA API](https://lmspeed.net/provider/cpa1-cita777-me) | 49.42% | 8.81% | 6.05% | 6.05% | — | → 1.00x | 0 | — | — | 31m ago |
| [MN API](https://lmspeed.net/provider/www-mnapi-com) | 32.22% | 6.65% | 32.96% | 32.96% | — | → 1.00x | 0 | — | — | 5m ago |
| [Zero API](https://lmspeed.net/provider/0api-qzz-io) | 17.73% | 3.16% | 98.47% | 98.47% | — | → 1.00x | 0 | — | — | 31m ago |
| [CookingAI](https://lmspeed.net/provider/oneapi-gemiaude-com) | 8.93% | 23.43% | 87.63% | 87.63% | — | ↑ 1.33x | 0 | — | — | 1m ago |

</details>

<details open>
<summary><strong>🔴 Down (377)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [AIWave](https://lmspeed.net/provider/aiwave-team) | 100.00% | 99.79% | — | — | — | ↑ 1.18x | 0 | — | — | 25m ago |
| [优质企业级中转API 始终坚持只做 Pro 号池、高品质 ,尊重安全隐私。](https://lmspeed.net/provider/api-17nas-com) | 100.00% | 99.52% | 99.75% | 99.75% | — | → 1.01x | 0 | — | — | 28m ago |
| [exosai](https://lmspeed.net/provider/exosai) | 100.00% | 99.79% | — | — | — | ↑ 1.28x | 0 | — | — | 25m ago |
| [Fuel API](https://lmspeed.net/provider/fuel-api) | 100.00% | 99.80% | — | — | — | ↓ 0.71x | 0 | — | — | 25m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-lm-studio) | 100.00% | 99.05% | 66.42% | 66.42% | — | ↑ 1.16x | 0 | — | — | 3m ago |
| [Jasper](https://lmspeed.net/provider/jasper) | 100.00% | 99.25% | — | — | — | ↓ 0.65x | 0 | — | — | 27m ago |
| [KiosAPI](https://lmspeed.net/provider/kiosapi) | 100.00% | 99.73% | — | — | — | ↑ 1.13x | 0 | — | — | 26m ago |
| [LGDfortAPI · 藜谷地区](https://lmspeed.net/provider/lgdfortapi) | 100.00% | 97.11% | — | — | — | ↑ 1.98x | 0 | — | — | 25m ago |
| [LinoRoute](https://lmspeed.net/provider/linoroute) | 100.00% | 99.30% | — | — | — | ↓ 0.91x | 0 | — | — | 26m ago |
| [Openference](https://lmspeed.net/provider/openference) | 100.00% | 99.30% | — | — | — | ↑ 1.11x | 0 | — | — | 26m ago |
| [PollyAI](https://lmspeed.net/provider/pollyai) | 100.00% | 99.25% | — | — | — | → 1.04x | 0 | — | — | 26m ago |
| [Profundo AI](https://lmspeed.net/provider/profundo-ai) | 100.00% | 99.46% | — | — | — | ↑ 1.25x | 0 | — | — | 26m ago |
| [QuartzRouter](https://lmspeed.net/provider/quartzrouter) | 100.00% | 99.46% | — | — | — | ↑ 1.11x | 0 | — | — | 26m ago |
| [TriwRouter](https://lmspeed.net/provider/triwrouter) | 100.00% | 100.00% | — | — | — | → 1.02x | 0 | — | — | 25m ago |
| [UoCode](https://lmspeed.net/provider/uocode) | 100.00% | 98.16% | 99.94% | 99.94% | — | ↑ 1.29x | 0 | — | — | 29m ago |
| [Vyce Ai](https://lmspeed.net/provider/vyce-ai) | 100.00% | 99.47% | — | — | — | ↓ 0.73x | 0 | — | — | 27m ago |
| [Yomi API](https://lmspeed.net/provider/yomi-api) | 100.00% | 99.41% | — | — | — | → 1.04x | 0 | — | — | 26m ago |
| [Yusr.ai](https://lmspeed.net/provider/yusr-ai) | 100.00% | 100.00% | — | — | — | → 1.01x | 0 | — | — | 25m ago |
| [N89医费](https://lmspeed.net/provider/zyf-12040414-xyz) | 100.00% | 99.84% | 100.00% | 100.00% | — | ↓ 0.84x | 0 | — | — | 28m ago |
| [IMIKUFANS-CyaniAgent](https://lmspeed.net/provider/mix-api) | 99.71% | 94.72% | 38.36% | 38.36% | — | ↓ 0.73x | 0 | — | — | 2m ago |
| [TokenGo](https://lmspeed.net/provider/thorbase) | 99.71% | 99.54% | 98.95% | 98.95% | — | → 0.98x | 0 | — | — | 32m ago |
| [MyWebUI API](https://lmspeed.net/provider/api-mywebui-com) | 99.70% | 98.31% | 93.54% | 93.54% | — | ↑ 1.59x | 0 | — | — | 29m ago |
| [Cuz AI](https://lmspeed.net/provider/ai-cuz-lab-space) | 99.70% | 99.52% | 100.00% | 100.00% | — | ↓ 0.94x | 0 | — | — | 28m ago |
| [AI Fujcloud](https://lmspeed.net/provider/ai-fujcloud) | 99.70% | 91.91% | — | — | — | ↓ 0.93x | 0 | — | — | 27m ago |
| [柚子的公益站](https://lmspeed.net/provider/provider-ai-bayunzi-shop) | 99.70% | 99.79% | — | — | — | ↑ 4.34x | 0 | — | — | 27m ago |
| [GrooRoute Pro](https://lmspeed.net/provider/grooroutepro) | 99.70% | 98.98% | — | — | — | → 0.98x | 0 | — | — | 26m ago |
| [绿API](https://lmspeed.net/provider/lvapi-vip) | 99.70% | 99.57% | — | — | — | → 1.03x | 0 | — | — | 26m ago |
| [NightRouter](https://lmspeed.net/provider/nightrouter) | 99.70% | 99.14% | — | — | — | → 0.99x | 0 | — | — | 26m ago |
| [Lutheos](https://lmspeed.net/provider/lutheos) | 99.70% | 98.94% | — | — | — | ↑ 1.08x | 0 | — | — | 25m ago |
| [Unlimited AI](https://lmspeed.net/provider/unlimited-ai) | 99.70% | 99.73% | — | — | — | ↑ 1.29x | 0 | — | — | 25m ago |
| [极速蹬](https://lmspeed.net/provider/jisudeng) | 99.41% | 99.73% | — | — | — | ↑ 1.17x | 0 | — | — | 27m ago |
| [S3AI API](https://lmspeed.net/provider/s3ai-api) | 99.41% | 97.29% | — | — | — | ↓ 0.71x | 0 | — | — | 27m ago |
| [DeadlySignal API](https://lmspeed.net/provider/deadlysignal) | 99.40% | 99.36% | — | — | — | ↑ 1.15x | 0 | — | — | 26m ago |
| [iTokens](https://lmspeed.net/provider/itokens) | 99.11% | 99.04% | — | — | — | → 1.00x | 0 | — | — | 27m ago |
| [ohmyapis.store](https://lmspeed.net/provider/ohmyapis-store) | 99.09% | 99.44% | — | — | — | → 1.04x | 0 | — | — | 25m ago |
| [NewCLI Code API](https://lmspeed.net/provider/code-newcli-com) | 98.28% | 75.49% | 0.00% | 0.00% | — | ↑ 1.09x | 0 | — | — | 3m ago |
| [zlkpro](https://lmspeed.net/provider/zlkpro) | 97.03% | 99.20% | — | — | — | → 1.03x | 0 | — | — | 27m ago |
| [全球AI](https://lmspeed.net/provider/globalai-vip) | 93.39% | 96.51% | 99.37% | 99.37% | — | ↑ 4.52x | 0 | — | — | 3m ago |
| [情酱的API站](https://lmspeed.net/provider/api-byebug-cn) | 87.57% | 15.60% | 72.40% | 72.40% | — | → 1.00x | 0 | — | — | 29m ago |
| [WAADRI](https://lmspeed.net/provider/new-waadri-top) | 86.05% | 34.65% | 7.76% | 7.76% | — | → 1.00x | 0 | — | — | 31m ago |
| [PackyCode](https://lmspeed.net/provider/codex-api-packycode-com) | 78.45% | 96.13% | 99.09% | 99.09% | — | → 1.04x | 0 | — | — | 3m ago |
| [TokenX24](https://lmspeed.net/provider/tokenx24-com) | 78.26% | 95.66% | 99.86% | 99.86% | — | ↑ 2.00x | 0 | — | — | 32m ago |
| [AIGCBAR](https://lmspeed.net/provider/api-aigc-bar) | 76.08% | 86.22% | 97.75% | 97.75% | — | ↑ 1.14x | 0 | — | — | 33s ago |
| [XIMI-API](https://lmspeed.net/provider/ximi-api) | 65.88% | 93.39% | — | — | — | → 1.04x | 0 | — | — | 27m ago |
| [慕鸢の公益站](https://lmspeed.net/provider/newapi-linuxdo-edu-rs) | 62.43% | 90.00% | 98.59% | 98.59% | — | ↑ 1.55x | 0 | — | — | 30m ago |
| [星见雅 API](https://lmspeed.net/provider/api-xinjianya-top) | 61.78% | 28.83% | 98.12% | 98.12% | — | ↓ 0.92x | 0 | — | — | 3m ago |
| [辉哥公益站](https://lmspeed.net/provider/ccwucc) | 61.13% | 92.87% | — | — | — | ↑ 1.37x | 0 | — | — | 28m ago |
| [LLM PM](https://lmspeed.net/provider/llm-pm) | 55.56% | 65.54% | 40.01% | 40.01% | — | ↑ 1.07x | 0 | — | — | 5m ago |
| [清风阁API](https://lmspeed.net/provider/qfg996) | 44.82% | 7.89% | — | — | — | → 1.00x | 0 | — | — | 25m ago |
| [Imerji LLM](https://lmspeed.net/provider/imerji-llm) | 11.49% | 5.54% | 0.10% | 0.10% | — | ↑ 1.10x | 0 | — | — | 21m ago |
| [Rnglg2 API](https://lmspeed.net/provider/rnglg2-api) | 8.65% | 69.33% | 96.79% | 96.79% | — | ↓ 0.47x | 0 | — | — | 2m ago |
| [Sealos AI Gateway](https://lmspeed.net/provider/new-api-fivvoakg-sealosbja-site) | 6.21% | 22.65% | 100.00% | 100.00% | — | ↓ 0.77x | 0 | — | — | 30m ago |
| [Old 公益站](https://lmspeed.net/provider/sakuradori-dpdns-org) | 2.06% | 0.37% | 100.00% | 100.00% | — | → 1.00x | 0 | — | — | 30m ago |
| [Dext API](https://lmspeed.net/provider/ai-dext-top) | 0.89% | 5.56% | — | — | — | ↑ 5.63x | 0 | — | — | 28m ago |
| [初叶🍂Furry API](https://lmspeed.net/provider/ai-chuyel-top) | 0.29% | 72.84% | 95.25% | 95.25% | — | ↑ 1.91x | 0 | — | — | 31m ago |
| [081007 API](https://lmspeed.net/provider/081007-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [429496 AI](https://lmspeed.net/provider/429496-ai) | 0.00% | 0.00% | 59.84% | 59.84% | — | — | 0 | — | — | 50s ago |
| [665 API](https://lmspeed.net/provider/665-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 22m ago |
| [一叶知秋API](https://lmspeed.net/provider/88996-cloud) | 0.00% | 0.00% | 97.94% | 97.94% | — | — | 0 | — | — | 21m ago |
| [91VIP](https://lmspeed.net/provider/91vip-futureppo-top) | 0.00% | 0.00% | 70.78% | 70.78% | — | — | 0 | — | — | 53s ago |
| [97公益站 AI API Gateway](https://lmspeed.net/provider/97gongyizhan-ai-api-gateway) | 0.00% | 0.00% | 52.44% | 52.44% | — | — | 0 | — | — | 33s ago |
| [theoldllm-api-pro](https://lmspeed.net/provider/a1-6661966-xyz) | 0.00% | 0.00% | 5.20% | 5.20% | — | — | 0 | — | — | 3m ago |
| [AASS API](https://lmspeed.net/provider/aass-api) | 0.00% | 0.00% | 99.61% | 99.61% | — | — | 0 | — | — | 8m ago |
| [Academic Sanctum](https://lmspeed.net/provider/academic-sanctum) | 0.00% | 0.00% | 10.24% | 10.24% | — | — | 0 | — | — | 8m ago |
| [Pspi API](https://lmspeed.net/provider/ah-pspi-ink) | 0.00% | 0.00% | 88.73% | 88.73% | — | — | 0 | — | — | 31m ago |
| [霸气公益平台](https://lmspeed.net/provider/ai-121628-xyz) | 0.00% | 57.49% | 99.82% | 99.82% | — | — | 0 | — | — | 30m ago |
| [AI中转站](https://lmspeed.net/provider/ai-192700-xyz) | 0.00% | 0.00% | 47.31% | 47.31% | — | — | 0 | — | — | 32m ago |
| [AiroeAI](https://lmspeed.net/provider/ai-airoe-cn) | 0.00% | 66.47% | 74.22% | 74.22% | — | — | 0 | — | — | 21m ago |
| [Amethyst AI](https://lmspeed.net/provider/ai-amethyst-ltd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [Freddy Greve](https://lmspeed.net/provider/ai-api-freddygreve-com) | 0.00% | 0.00% | 3.13% | 3.13% | — | — | 0 | — | — | 21m ago |
| [祥云互联](https://lmspeed.net/provider/ai-cloudcatc-cn-91) | 0.00% | 0.00% | 79.86% | 79.86% | — | — | 0 | — | — | 32m ago |
| [丰思理 AI](https://lmspeed.net/provider/ai-fengsili-online) | 0.00% | 0.00% | 64.61% | 64.61% | — | — | 0 | — | — | 32m ago |
| [黑与白公益站](https://lmspeed.net/provider/ai-hybgzs-com) | 0.00% | 0.00% | 40.15% | 40.15% | — | — | 0 | — | — | 21m ago |
| [JC AI API](https://lmspeed.net/provider/ai-jc-ai-co) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 28m ago |
| [Lumin AI](https://lmspeed.net/provider/ai-luminai-cc) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [AI Platform](https://lmspeed.net/provider/ai-platform-danke666-top) | 0.00% | 0.00% | 76.64% | 76.64% | — | — | 0 | — | — | 5m ago |
| [AI Proxy Service](https://lmspeed.net/provider/ai-proxy-4ba-cn-co) | 0.00% | 0.00% | 33.64% | 33.64% | — | — | 0 | — | — | 5m ago |
| [WSocket AI](https://lmspeed.net/provider/ai-wsocket-xyz) | 0.00% | 0.00% | 88.70% | 88.70% | — | — | 0 | — | — | 32m ago |
| [Nebula AI](https://lmspeed.net/provider/ai-xae-ccwu-cc) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 30m ago |
| [Xem8k5 AI](https://lmspeed.net/provider/ai-xem8k5-top) | 0.00% | 0.00% | 99.65% | 99.65% | — | — | 0 | — | — | 30m ago |
| [Neb 公益站](https://lmspeed.net/provider/ai-zzhdsgsss-xyz) | 0.00% | 0.00% | 90.14% | 90.14% | — | — | 0 | — | — | 31m ago |
| [Yanami](https://lmspeed.net/provider/aiapi-yanami-vip) | 0.00% | 0.00% | 85.33% | 85.33% | — | — | 0 | — | — | 32m ago |
| [艾可API](https://lmspeed.net/provider/aicanapi-com) | 0.00% | 0.00% | 83.18% | 83.18% | — | — | 0 | — | — | 2m ago |
| [AICNN](https://lmspeed.net/provider/aicnn) | 0.00% | 0.00% | 83.66% | 83.66% | — | — | 0 | — | — | 8m ago |
| [Aidaxianyi Endpoint](https://lmspeed.net/provider/aidaxianyi-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [AidRouter](https://lmspeed.net/provider/aidrouter-qzz-io) | 0.00% | 0.00% | 21.09% | 21.09% | — | — | 0 | — | — | 2m ago |
| [AIO通用智能服务平台](https://lmspeed.net/provider/aio-intelligence) | 0.00% | 0.00% | 84.65% | 84.65% | — | — | 0 | — | — | 7m ago |
| [Akass API](https://lmspeed.net/provider/akass-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 23m ago |
| [Akemidia MUA (HF Space)](https://lmspeed.net/provider/akemidia-mua-hf) | 0.00% | 0.00% | 75.27% | 75.27% | — | — | 0 | — | — | 8m ago |
| [阿里巴巴 IdeaLab](https://lmspeed.net/provider/alibaba-idealab) | 0.00% | 0.00% | 57.88% | 57.88% | — | — | 0 | — | — | 22m ago |
| [Alibaba PAI-EAS Endpoint](https://lmspeed.net/provider/alibaba-pai-eas-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [GPT Load (AllAI)](https://lmspeed.net/provider/allaiload-dpdns-org) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [ALMZBH API](https://lmspeed.net/provider/almzbh-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [Puzhehei](https://lmspeed.net/provider/api) | 0.00% | 0.00% | 70.96% | 70.96% | — | — | 0 | — | — | 7m ago |
| [FastRouter](https://lmspeed.net/provider/api-055ai-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [SkyAI](https://lmspeed.net/provider/api-071572-xyz) | 0.00% | 0.00% | 19.82% | 19.82% | — | — | 0 | — | — | 21m ago |
| [Spaceship](https://lmspeed.net/provider/api-102298-xyz) | 0.00% | 0.00% | 83.11% | 83.11% | — | — | 0 | — | — | 32m ago |
| [102417 API](https://lmspeed.net/provider/api-102417-xyz) | 0.00% | 0.00% | 13.15% | 13.15% | — | — | 0 | — | — | 1m ago |
| [10dian-API](https://lmspeed.net/provider/api-10dian-ai-top) | 0.00% | 0.00% | 44.49% | 44.49% | — | — | 0 | — | — | 2m ago |
| [哈基米API](https://lmspeed.net/provider/api-123chat-top) | 0.00% | 0.00% | 87.39% | 87.39% | — | — | 0 | — | — | 5m ago |
| [Sub2API](https://lmspeed.net/provider/api-123nhh-me) | 0.00% | 0.00% | 30.30% | 30.30% | — | — | 0 | — | — | 2m ago |
| [霁风のAPI站](https://lmspeed.net/provider/api-2006038-xyz) | 0.00% | 0.00% | 68.70% | 68.70% | — | — | 0 | — | — | 29m ago |
| [42公益站](https://lmspeed.net/provider/api-42w-shop) | 0.00% | 0.00% | 98.75% | 98.75% | — | — | 0 | — | — | 31m ago |
| [CHB API](https://lmspeed.net/provider/api-464888-xyz) | 0.00% | 0.00% | 78.14% | 78.14% | — | — | 0 | — | — | 3m ago |
| [包子铺](https://lmspeed.net/provider/api-5202030-xyz) | 0.00% | 0.00% | 98.15% | 98.15% | — | — | 0 | — | — | 5m ago |
| [AI Claw API](https://lmspeed.net/provider/api-ai-claw-cloud) | 0.00% | 0.00% | 91.90% | 91.90% | — | — | 0 | — | — | 28m ago |
| [AI5](https://lmspeed.net/provider/api-ai5-my) | 0.00% | 0.00% | 78.64% | 78.64% | — | — | 0 | — | — | 10s ago |
| [AiXiaobai API](https://lmspeed.net/provider/api-aixiaobai-pro) | 0.00% | 0.00% | 99.93% | 99.93% | — | — | 0 | — | — | 28m ago |
| [Amethyst AI](https://lmspeed.net/provider/api-amethyst-ltd) | 0.00% | 0.00% | 3.12% | 3.12% | — | — | 0 | — | — | 2m ago |
| [Anannas](https://lmspeed.net/provider/api-anannas-ai) | 0.00% | 0.00% | 32.40% | 32.40% | — | — | 0 | — | — | 5m ago |
| [Aoixx API](https://lmspeed.net/provider/api-aoixx-com) | 0.00% | 0.00% | 76.21% | 76.21% | — | — | 0 | — | — | 30m ago |
| [Chibanban](https://lmspeed.net/provider/api-chibanban-de) | 0.00% | 0.00% | 48.90% | 48.90% | — | — | 0 | — | — | 5m ago |
| [碳硅生命体](https://lmspeed.net/provider/api-csmindai-com) | 0.00% | 0.00% | 47.85% | 47.85% | — | — | 0 | — | — | 5m ago |
| [DEV88](https://lmspeed.net/provider/api-dev88-tech) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 30m ago |
| [YX 公益站](https://lmspeed.net/provider/api-dx001-ggff-net) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 30m ago |
| [EnenCloud API](https://lmspeed.net/provider/api-enencloud-top) | 0.00% | 0.00% | 31.88% | 31.88% | — | — | 0 | — | — | 2m ago |
| [ETC API](https://lmspeed.net/provider/api-etc-moe) | 0.00% | 0.00% | 99.73% | 99.73% | — | — | 0 | — | — | 30m ago |
| [Frontier Intelligence](https://lmspeed.net/provider/api-frontier-intelligence-tech) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [Future Hub](https://lmspeed.net/provider/api-futureppo-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 28m ago |
| [Gue API](https://lmspeed.net/provider/api-gueai-com) | 0.00% | 0.00% | 84.44% | 84.44% | — | — | 0 | — | — | 5m ago |
| [Hank Workspace API](https://lmspeed.net/provider/api-hankworkspace-cn) | 0.00% | 0.00% | 32.34% | 32.34% | — | — | 0 | — | — | 29m ago |
| [fffaa AI](https://lmspeed.net/provider/api-heabl-top) | 0.00% | 0.00% | 64.69% | 64.69% | — | — | 0 | — | — | 5s ago |
| [HotaruAPI](https://lmspeed.net/provider/api-hotaruapi-top) | 0.00% | 0.00% | 46.41% | 46.41% | — | — | 0 | — | — | 2m ago |
| [Only for Linux.DO](https://lmspeed.net/provider/api-ibs-gss-top) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [Kterna](https://lmspeed.net/provider/api-kterna-xyz) | 0.00% | 0.00% | 50.25% | 50.25% | — | — | 0 | — | — | 21m ago |
| [SWT-API](https://lmspeed.net/provider/api-lhyb-dpdns-org) | 0.00% | 0.00% | 96.06% | 96.06% | — | — | 0 | — | — | 21m ago |
| [LiteRouter](https://lmspeed.net/provider/api-literouter-com) | 0.00% | 0.00% | 69.29% | 69.29% | — | — | 0 | — | — | 31m ago |
| [MineWuer API](https://lmspeed.net/provider/api-minewuer-top) | 0.00% | 0.00% | 64.35% | 64.35% | — | — | 0 | — | — | 2m ago |
| [天云港模型开放平台](https://lmspeed.net/provider/api-model-yungnet-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 29m ago |
| [mol](https://lmspeed.net/provider/api-mol-us-ci) | 0.00% | 0.00% | 26.33% | 26.33% | — | — | 0 | — | — | 11s ago |
| [Navy API](https://lmspeed.net/provider/api-navy) | 0.00% | 0.00% | 98.70% | 98.70% | — | — | 0 | — | — | 29m ago |
| [OnprsCodexApi](https://lmspeed.net/provider/api-onprs-top) | 0.00% | 0.00% | 97.23% | 97.23% | — | — | 0 | — | — | 28m ago |
| [ORBIAI](https://lmspeed.net/provider/api-orbiai-cloud) | 0.00% | 0.00% | 50.43% | 50.43% | — | — | 0 | — | — | 5m ago |
| [Poixe API](https://lmspeed.net/provider/api-poixe-com) | 0.00% | 0.00% | 75.41% | 75.41% | — | — | 0 | — | — | 31m ago |
| [Sliam](https://lmspeed.net/provider/api-sliam-site) | 0.00% | 0.00% | 90.79% | 90.79% | — | — | 0 | — | — | 32m ago |
| [SMLC666 API](https://lmspeed.net/provider/api-smlc666-top) | 0.00% | 81.57% | 50.15% | 50.15% | — | — | 0 | — | — | 3m ago |
| [小老鼠的奶酪工坊-酒馆聊天api](https://lmspeed.net/provider/api-tniay-top) | 0.00% | 58.99% | 96.87% | 96.87% | — | — | 0 | — | — | 29m ago |
| [uglycat](https://lmspeed.net/provider/api-uglycat-cc) | 0.00% | 0.00% | 98.37% | 98.37% | — | — | 0 | — | — | 53s ago |
| [Venlacy](https://lmspeed.net/provider/api-venlacy-top) | 0.00% | 0.00% | 32.48% | 32.48% | — | — | 0 | — | — | 3m ago |
| [神马中转API](https://lmspeed.net/provider/api-whatai-cc) | 0.00% | 50.92% | 99.98% | 99.98% | — | — | 0 | — | — | 29m ago |
| [WxiAI API](https://lmspeed.net/provider/api-wxiai-com) | 0.00% | 58.05% | 99.85% | 99.85% | — | — | 0 | — | — | 28m ago |
| [Grok2API](https://lmspeed.net/provider/api-xiaowan-us-ci) | 0.00% | 0.00% | 64.92% | 64.92% | — | — | 0 | — | — | 2m ago |
| [巨量API](https://lmspeed.net/provider/api-yidvps-cn) | 0.00% | 0.00% | 97.74% | 97.74% | — | — | 0 | — | — | 32m ago |
| [ZhenHaoJi API](https://lmspeed.net/provider/api-zhenhaoji-qzz-io) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 30m ago |
| [智增增API](https://lmspeed.net/provider/api-zhizengzeng-com) | 0.00% | 0.00% | 98.45% | 98.45% | — | — | 0 | — | — | 21m ago |
| [素墨API](https://lmspeed.net/provider/apifree-rensumo-top) | 0.00% | 0.00% | 99.27% | 99.27% | — | — | 0 | — | — | 2m ago |
| [Dibin84 API Hub](https://lmspeed.net/provider/apihub-dibin84-eu-org) | 0.00% | 0.00% | 48.30% | 48.30% | — | — | 0 | — | — | 31m ago |
| [玄黄](https://lmspeed.net/provider/apis-soys-site) | 0.00% | 0.00% | 98.00% | 98.00% | — | — | 0 | — | — | 2m ago |
| [ApiToken Online](https://lmspeed.net/provider/apitoken-online) | 0.00% | 0.00% | 91.43% | 91.43% | — | — | 0 | — | — | 28m ago |
| [ASXS API](https://lmspeed.net/provider/asxs-api) | 0.00% | 0.00% | 46.73% | 46.73% | — | — | 0 | — | — | 8m ago |
| [AutoRouter](https://lmspeed.net/provider/autorouter-io) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [AWA1 API](https://lmspeed.net/provider/awa1-api) | 0.00% | 0.00% | 21.32% | 21.32% | — | — | 0 | — | — | 1m ago |
| [空悲切b2b API](https://lmspeed.net/provider/b2b-xn-lbr707ayot-cn) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 29m ago |
| [Baize 聚合 (HF Space)](https://lmspeed.net/provider/baize-juhe-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [BLJJ API](https://lmspeed.net/provider/bljj-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [柏拉图AI](https://lmspeed.net/provider/bltcy-cn) | 0.00% | 0.00% | 98.29% | 98.29% | — | — | 0 | — | — | 8m ago |
| [RRJ99 API](https://lmspeed.net/provider/bt-rrj99-com) | 0.00% | 0.00% | 4.63% | 4.63% | — | — | 0 | — | — | 53s ago |
| [BT6 API](https://lmspeed.net/provider/bt6-api) | 0.00% | 0.00% | 60.67% | 60.67% | — | — | 0 | — | — | 23m ago |
| [雪少公益站](https://lmspeed.net/provider/bwh-333491-xyz) | 0.00% | 0.00% | 99.92% | 99.92% | — | — | 0 | — | — | 30m ago |
| [C85 API](https://lmspeed.net/provider/c85-api) | 0.00% | 0.00% | 68.44% | 68.44% | — | — | 0 | — | — | 32m ago |
| [CatClaw API](https://lmspeed.net/provider/catclaw-moetu-vip) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 28m ago |
| [CCH-NP API](https://lmspeed.net/provider/cch-np-cat-beer) | 0.00% | 0.00% | 98.40% | 98.40% | — | — | 0 | — | — | 29m ago |
| [ChatST API](https://lmspeed.net/provider/chatst-api) | 0.00% | 0.00% | 99.74% | 99.74% | — | — | 0 | — | — | 8m ago |
| [Cheersgo API](https://lmspeed.net/provider/cheersgo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 33s ago |
| [Chiban API](https://lmspeed.net/provider/chiban-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [CIA](https://lmspeed.net/provider/cia-288878-xyz) | 0.00% | 0.00% | 5.52% | 5.52% | — | — | 0 | — | — | 8s ago |
| [MIXAPI-3.3](https://lmspeed.net/provider/ck67-top) | 0.00% | 29.98% | 90.32% | 90.32% | — | — | 0 | — | — | 1m ago |
| [Claw API](https://lmspeed.net/provider/claw-88888868-xyz) | 0.00% | 0.00% | 81.13% | 81.13% | — | — | 0 | — | — | 29s ago |
| [ClawCloud Proxy (akmf)](https://lmspeed.net/provider/clawcloud-akmf-3) | 0.00% | 0.00% | 73.53% | 73.53% | — | — | 0 | — | — | 20m ago |
| [ClawCloud Proxy (jhgpt)](https://lmspeed.net/provider/clawcloud-jhgpt) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [ClawCloud Proxy (rdao)](https://lmspeed.net/provider/clawcloud-rdao) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 22m ago |
| [ClawCloud Run](https://lmspeed.net/provider/clawcloud-run) | 0.00% | 0.00% | 74.18% | 74.18% | — | — | 0 | — | — | 8m ago |
| [CloseAI Asia Proxy](https://lmspeed.net/provider/closeai-asia-proxy) | 0.00% | 0.00% | 99.84% | 99.84% | — | — | 0 | — | — | 7m ago |
| [云端API](https://lmspeed.net/provider/cloudapi-wdyu-eu-cc) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 30m ago |
| [FindCG API](https://lmspeed.net/provider/cn-findcg-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [CNB Run Workspace Endpoint](https://lmspeed.net/provider/cnb-run-workspace-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 32m ago |
| [CCTQ](https://lmspeed.net/provider/code-b886-top) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 29m ago |
| [Codex For Me](https://lmspeed.net/provider/codex-for-me) | 0.00% | 0.00% | 83.98% | 83.98% | — | — | 0 | — | — | 1m ago |
| [Codex666](https://lmspeed.net/provider/codex666) | 0.00% | 0.00% | 20.14% | 20.14% | — | — | 0 | — | — | 10s ago |
| [Leonhard API](https://lmspeed.net/provider/codexe-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 28m ago |
| [Cotton API](https://lmspeed.net/provider/cotton-api) | 0.00% | 0.00% | 83.92% | 83.92% | — | — | 0 | — | — | 7m ago |
| [865199 CPA API](https://lmspeed.net/provider/cpa-865199-xyz) | 0.00% | 0.00% | 67.73% | 67.73% | — | — | 0 | — | — | 31m ago |
| [933999 CPA API](https://lmspeed.net/provider/cpa-933999-xyz) | 0.00% | 0.00% | 83.84% | 83.84% | — | — | 0 | — | — | 31m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-mn1-top) | 0.00% | 0.00% | 47.90% | 47.90% | — | — | 0 | — | — | 1m ago |
| [TokenClub API](https://lmspeed.net/provider/cpatp7eu3nc8-tokenclub-top) | 0.00% | 0.00% | 91.99% | 91.99% | — | — | 0 | — | — | 31m ago |
| [Crond](https://lmspeed.net/provider/crond) | 0.00% | 0.00% | 22.80% | 22.80% | — | — | 0 | — | — | 21m ago |
| [CRS 802011 API](https://lmspeed.net/provider/crs-802011-xyz) | 0.00% | 0.00% | 98.05% | 98.05% | — | — | 0 | — | — | 29m ago |
| [APDSM](https://lmspeed.net/provider/cto-ntbsd-eu-org) | 0.00% | 0.00% | 55.75% | 55.75% | — | — | 0 | — | — | 11s ago |
| [DasuApi](https://lmspeed.net/provider/dasuapi-com) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [DAW Claude Code](https://lmspeed.net/provider/dawclaudecode-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 29m ago |
| [DeepSeek R1 Shop](https://lmspeed.net/provider/deepseek-r1-shop) | 0.00% | 0.00% | 43.20% | 43.20% | — | — | 0 | — | — | 21m ago |
| [DeerAPI](https://lmspeed.net/provider/deerapi) | 0.00% | 42.33% | 99.85% | 99.85% | — | — | 0 | — | — | 7m ago |
| [Dev Tunnels Proxy](https://lmspeed.net/provider/dev-tunnels-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [DawnLoadAI DF2](https://lmspeed.net/provider/df-dawnloadai-com-8443) | 0.00% | 0.00% | 16.44% | 16.44% | — | — | 0 | — | — | 30m ago |
| [DOI9 Translate](https://lmspeed.net/provider/doi9-translate) | 0.00% | 1.27% | 39.16% | 39.16% | — | — | 0 | — | — | 22m ago |
| [Done Hub](https://lmspeed.net/provider/done-hub) | 0.00% | 0.00% | 74.31% | 74.31% | — | — | 0 | — | — | 8m ago |
| [Supersb API](https://lmspeed.net/provider/ds-supersb-me) | 0.00% | 14.68% | 20.55% | 20.55% | — | — | 0 | — | — | 29m ago |
| [EdgeFN API](https://lmspeed.net/provider/edgefn-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 1m ago |
| [Fanyi 963312](https://lmspeed.net/provider/fanyi-963312-xyz) | 0.00% | 0.00% | 54.39% | 54.39% | — | — | 0 | — | — | 21m ago |
| [枫叶](https://lmspeed.net/provider/fengyeai-chat) | 0.00% | 0.00% | 75.74% | 75.74% | — | — | 0 | — | — | 30m ago |
| [FFA API](https://lmspeed.net/provider/ffa-api) | 0.00% | 0.00% | 35.55% | 35.55% | — | — | 0 | — | — | 7m ago |
| [Fitue API](https://lmspeed.net/provider/fitue-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [Fo-API](https://lmspeed.net/provider/fo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 22m ago |
| [52公益站](https://lmspeed.net/provider/free-9e-nz) | 0.00% | 0.00% | 65.91% | 65.91% | — | — | 0 | — | — | 33s ago |
| [DGBMC Free API](https://lmspeed.net/provider/freeapi-dgbmc-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 30m ago |
| [FRP Proxy Endpoint](https://lmspeed.net/provider/frp-proxy-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [FuturePPO API](https://lmspeed.net/provider/futureppo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [Futureppo](https://lmspeed.net/provider/futureppo-fuck-me) | 0.00% | 0.00% | 70.74% | 70.74% | — | — | 0 | — | — | 53s ago |
| [Gemini Balance](https://lmspeed.net/provider/gemini-balance-clawcloud) | 0.00% | 0.00% | 34.00% | 34.00% | — | — | 0 | — | — | 5m ago |
| [Gemma](https://lmspeed.net/provider/gemma-san-baby) | 0.00% | 0.00% | 62.39% | 62.39% | — | — | 0 | — | — | 32m ago |
| [GitCode AI](https://lmspeed.net/provider/gitcode-ai) | 0.00% | 0.00% | 34.65% | 34.65% | — | — | 0 | — | — | 2m ago |
| [GLM BigModel Relay](https://lmspeed.net/provider/glm-bigmodel-relay) | 0.00% | 0.00% | 99.68% | 99.68% | — | — | 0 | — | — | 21m ago |
| [gmi-serving](https://lmspeed.net/provider/gmi-serving) | 0.00% | 0.00% | 45.59% | 45.59% | — | — | 0 | — | — | 8m ago |
| [GPT Load (0fee)](https://lmspeed.net/provider/gpt-load) | 0.00% | 0.00% | 76.99% | 76.99% | — | — | 0 | — | — | 23m ago |
| [GPT API US](https://lmspeed.net/provider/gptapi-us) | 0.00% | 0.00% | 38.64% | 38.64% | — | — | 0 | — | — | 3m ago |
| [GPTBest](https://lmspeed.net/provider/gptbest) | 0.00% | 0.00% | 22.32% | 22.32% | — | — | 0 | — | — | 7m ago |
| [TradingBase API](https://lmspeed.net/provider/gw-stg-tradingbase-ai) | 0.00% | 74.20% | 100.00% | 100.00% | — | — | 0 | — | — | 29m ago |
| [ThatAPI](https://lmspeed.net/provider/gyapi-zxiaoruan-cn) | 0.00% | 0.00% | 91.04% | 91.04% | — | — | 0 | — | — | 30m ago |
| [微雨API](https://lmspeed.net/provider/hu-weiyusc-top) | 0.00% | 0.00% | 42.69% | 42.69% | — | — | 0 | — | — | 32m ago |
| [猫羽霖API](https://lmspeed.net/provider/huashang-dpdns-org) | 0.00% | 0.00% | 88.31% | 88.31% | — | — | 0 | — | — | 29m ago |
| [HanYue_AI](https://lmspeed.net/provider/hyapi-hanyue-xyz) | 0.00% | 0.00% | 39.95% | 39.95% | — | — | 0 | — | — | 2m ago |
| [InstCopilot API](https://lmspeed.net/provider/instcopilot-api-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-kxcym-top-3001) | 0.00% | 0.00% | 99.29% | 99.29% | — | — | 0 | — | — | 29m ago |
| [IQGeAI API](https://lmspeed.net/provider/iqgeai-api) | 0.00% | 0.00% | 24.01% | 24.01% | — | — | 0 | — | — | 32m ago |
| [IXIOCCAPI](https://lmspeed.net/provider/ixioccapi) | 0.00% | 56.65% | 89.73% | 89.73% | — | — | 0 | — | — | 23m ago |
| [JD Cloud Model Service](https://lmspeed.net/provider/jd-cloud-model-service) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 32m ago |
| [Jianxiaoru US Endpoint](https://lmspeed.net/provider/jianxiaoru-us-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 20m ago |
| [酒馆无限制免费API](https://lmspeed.net/provider/jiuguan-wuxianzhi-mianfei-api) | 0.00% | 0.00% | 81.34% | 81.34% | — | — | 0 | — | — | 8m ago |
| [K2Think](https://lmspeed.net/provider/k2t-shiho-top) | 0.00% | 0.00% | 73.32% | 73.32% | — | — | 0 | — | — | 21m ago |
| [KFC API](https://lmspeed.net/provider/kfc-api-sxxe-net) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 31m ago |
| [Kiro](https://lmspeed.net/provider/kiro-nuiziyyds-com) | 0.00% | 0.00% | 2.87% | 2.87% | — | — | 0 | — | — | 2m ago |
| [KuaeCloud Coding Plan Endpoint](https://lmspeed.net/provider/kuaecloud-coding-plan-endpoint) | 0.00% | 0.00% | 49.45% | 49.45% | — | — | 0 | — | — | 49s ago |
| [【公益】莱斯超级API](https://lmspeed.net/provider/laisiapi) | 0.00% | 44.16% | — | — | — | — | 0 | — | — | 26m ago |
| [ZenScale AI](https://lmspeed.net/provider/lc-zenscaleai-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [联无所AI](https://lmspeed.net/provider/lianwusuoai) | 0.00% | 0.00% | 39.57% | 39.57% | — | — | 0 | — | — | 7m ago |
| [LLM API](https://lmspeed.net/provider/llm-api) | 0.00% | 0.00% | 98.87% | 98.87% | — | — | 0 | — | — | 23m ago |
| [GankInterview LLM](https://lmspeed.net/provider/llm-gankinterview-com) | 0.00% | 0.00% | 98.69% | 98.69% | — | — | 0 | — | — | 32m ago |
| [国产大模型 API](https://lmspeed.net/provider/llm-undefined-qzz-io) | 0.00% | 0.00% | 98.35% | 98.35% | — | — | 0 | — | — | 32m ago |
| [并行科技](https://lmspeed.net/provider/llmapi-paratera-com) | 0.00% | 0.00% | 20.82% | 20.82% | — | — | 0 | — | — | 21m ago |
| [MagicAI](https://lmspeed.net/provider/magic-ai-zeabur-app) | 0.00% | 0.00% | 20.58% | 20.58% | — | — | 0 | — | — | 30m ago |
| [OAI Open](https://lmspeed.net/provider/magic-api-oaiopen) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 22m ago |
| [猫羽雫API](https://lmspeed.net/provider/maoyulin-xyz) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 28m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-31328) | 0.00% | 0.00% | 33.55% | 33.55% | — | — | 0 | — | — | 31m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-38317) | 0.00% | 0.00% | 52.99% | 52.99% | — | — | 0 | — | — | 29s ago |
| [Marswjf API](https://lmspeed.net/provider/marswjf-api) | 0.00% | 0.00% | 82.46% | 82.46% | — | — | 0 | — | — | 5m ago |
| [Meta API](https://lmspeed.net/provider/meta-api) | 0.00% | 0.00% | 99.80% | 99.80% | — | — | 0 | — | — | 23m ago |
| [Midjourney API](https://lmspeed.net/provider/midjourney-api) | 0.00% | 0.00% | 92.62% | 92.62% | — | — | 0 | — | — | 7m ago |
| [MiluKey API](https://lmspeed.net/provider/milukey-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 30m ago |
| [Mine](https://lmspeed.net/provider/mine) | 0.00% | 0.00% | 23.25% | 23.25% | — | — | 0 | — | — | 8m ago |
| [ModCon](https://lmspeed.net/provider/modcon-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [ModelGate](https://lmspeed.net/provider/modelgate) | 0.00% | 0.00% | 32.93% | 32.93% | — | — | 0 | — | — | 31m ago |
| [ModelVerse API](https://lmspeed.net/provider/modelverse-api) | 0.00% | 0.00% | 27.77% | 27.77% | — | — | 0 | — | — | 2m ago |
| [跑路中转站](https://lmspeed.net/provider/mrcwoods) | 0.00% | 64.81% | — | — | — | — | 0 | — | — | 26m ago |
| [MrHua API](https://lmspeed.net/provider/mrhua-api) | 0.00% | 0.00% | 22.33% | 22.33% | — | — | 0 | — | — | 23m ago |
| [我的旅行日志](https://lmspeed.net/provider/my-travel-log) | 0.00% | 0.00% | 86.17% | 86.17% | — | — | 0 | — | — | 22m ago |
| [MyNav AI](https://lmspeed.net/provider/mynav-website) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [AIMZ](https://lmspeed.net/provider/mzlone-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [Nahcrof AI](https://lmspeed.net/provider/nahcrof-ai) | 0.00% | 0.00% | 98.93% | 98.93% | — | — | 0 | — | — | 8m ago |
| [GGBand API](https://lmspeed.net/provider/nbr-ggband-tech) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 29m ago |
| [Zeabur](https://lmspeed.net/provider/neapi-zeabur-app) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 23m ago |
| [Nebius AI Studio](https://lmspeed.net/provider/nebius-ai-studio) | 0.00% | 0.00% | 24.53% | 24.53% | — | — | 0 | — | — | 21m ago |
| [PlanetAber API](https://lmspeed.net/provider/neo-api-2) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 23m ago |
| [Netease Mom API](https://lmspeed.net/provider/netease-mom-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [123NHH API](https://lmspeed.net/provider/new-123nhh-xyz) | 0.00% | 0.00% | 49.10% | 49.10% | — | — | 0 | — | — | 5m ago |
| [华际 API](https://lmspeed.net/provider/new-api-4) | 0.00% | 0.00% | 86.30% | 86.30% | — | — | 0 | — | — | 7m ago |
| [Kingo API分享站](https://lmspeed.net/provider/new-api-bxhm-onrender-com) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 30m ago |
| [Koru API](https://lmspeed.net/provider/new-api-koru-ink) | 0.00% | 0.00% | 65.07% | 65.07% | — | — | 0 | — | — | 32m ago |
| [Lido LLM](https://lmspeed.net/provider/new-api-shiho-top) | 0.00% | 0.00% | 99.12% | 99.12% | — | — | 0 | — | — | 5m ago |
| [TommyLam API](https://lmspeed.net/provider/new-api-tommylam-me) | 0.00% | 0.00% | 60.60% | 60.60% | — | — | 0 | — | — | 2m ago |
| [Feng Love API](https://lmspeed.net/provider/new-feng-love) | 0.00% | 0.00% | 92.19% | 92.19% | — | — | 0 | — | — | 29s ago |
| [微B API](https://lmspeed.net/provider/new-wei-bi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 23m ago |
| [Xem8K5 API](https://lmspeed.net/provider/new-xem8k5-top-3000) | 0.00% | 0.00% | 96.14% | 96.14% | — | — | 0 | — | — | 29m ago |
| [拼好站](https://lmspeed.net/provider/new-xigua-wiki) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [Xinjianya API](https://lmspeed.net/provider/new-xinjianya-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 28m ago |
| [Newagiai](https://lmspeed.net/provider/newagiai) | 0.00% | 0.00% | 99.77% | 99.77% | — | — | 0 | — | — | 7m ago |
| [小智API](https://lmspeed.net/provider/newai-aichat-ink) | 0.00% | 0.00% | 16.23% | 16.23% | — | — | 0 | — | — | 21m ago |
| [DF-H API](https://lmspeed.net/provider/newapi-df-h-com) | 0.00% | 0.00% | 45.98% | 45.98% | — | — | 0 | — | — | 5m ago |
| [Synapse](https://lmspeed.net/provider/newapi-exynos-top-8443) | 0.00% | 0.00% | 92.63% | 92.63% | — | — | 0 | — | — | 30s ago |
| [Higobs API](https://lmspeed.net/provider/newapi-higobs-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 30m ago |
| [Hizui API](https://lmspeed.net/provider/newapi-hizui-cn) | 0.00% | 0.00% | 46.05% | 46.05% | — | — | 0 | — | — | 53s ago |
| [不知道叫啥](https://lmspeed.net/provider/newapi-kl-edu-kg) | 0.00% | 0.00% | 16.77% | 16.77% | — | — | 0 | — | — | 30m ago |
| [Medu Chat](https://lmspeed.net/provider/newapi-medu-chat) | 0.00% | 0.00% | 81.07% | 81.07% | — | — | 0 | — | — | 2m ago |
| [Netlib API](https://lmspeed.net/provider/newapi-netlib-re) | 0.00% | 0.00% | 51.26% | 51.26% | — | — | 0 | — | — | 21m ago |
| [NewAPI502](https://lmspeed.net/provider/newapi502) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [Nuizi API](https://lmspeed.net/provider/nuizi-api) | 0.00% | 0.00% | 35.56% | 35.56% | — | — | 0 | — | — | 2m ago |
| [OAI2API](https://lmspeed.net/provider/oai2api-com) | 0.00% | 27.99% | 99.97% | 99.97% | — | — | 0 | — | — | 30m ago |
| [Octopus API](https://lmspeed.net/provider/octopus-api) | 0.00% | 0.00% | 19.49% | 19.49% | — | — | 0 | — | — | 11s ago |
| [Ollama](https://lmspeed.net/provider/ollama-joyuerpa) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [933999 API](https://lmspeed.net/provider/openai-933999-xyz) | 0.00% | 0.00% | 99.81% | 99.81% | — | — | 0 | — | — | 30m ago |
| [XuYa公益站](https://lmspeed.net/provider/openai-xuya-dev) | 0.00% | 0.00% | 46.51% | 46.51% | — | — | 0 | — | — | 32m ago |
| [Jey-API](https://lmspeed.net/provider/openai-zidianidc-com) | 0.00% | 0.00% | 85.02% | 85.02% | — | — | 0 | — | — | 11s ago |
| [OpenOpen8 API](https://lmspeed.net/provider/openopen8-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 32m ago |
| [OpenApi](https://lmspeed.net/provider/openrealm) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 26m ago |
| [OptAI](https://lmspeed.net/provider/optai-cap-1ktower-com) | 0.00% | 0.00% | 72.39% | 72.39% | — | — | 0 | — | — | 1m ago |
| [Dream API](https://lmspeed.net/provider/opus-gptuu-com) | 0.00% | 0.00% | 83.68% | 83.68% | — | — | 0 | — | — | 22m ago |
| [Orange233 OneAPI](https://lmspeed.net/provider/orange233-oneapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 23m ago |
| [Perplexity AI](https://lmspeed.net/provider/perplexity-ai) | 0.00% | 0.00% | 26.68% | 26.68% | — | — | 0 | — | — | 3m ago |
| [Peterlyf HGB (HF Space)](https://lmspeed.net/provider/peterlyf-hgb-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 22m ago |
| [PICO AI](https://lmspeed.net/provider/picoai-top) | 0.00% | 0.00% | 46.80% | 46.80% | — | — | 0 | — | — | 29m ago |
| [Plumage API](https://lmspeed.net/provider/plumage-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [Yuen Sze Hong](https://lmspeed.net/provider/poe-yuen-network-top) | 0.00% | 0.00% | 75.88% | 75.88% | — | — | 0 | — | — | 22m ago |
| [Harui Edu API](https://lmspeed.net/provider/ppapi-harui-edu-kg) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [Pptoymit API](https://lmspeed.net/provider/pptoymit-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 22m ago |
| [Privnode](https://lmspeed.net/provider/privnode) | 0.00% | 0.00% | 22.72% | 22.72% | — | — | 0 | — | — | 3m ago |
| [Probe API](https://lmspeed.net/provider/probe-api) | 0.00% | 0.00% | 68.72% | 68.72% | — | — | 0 | — | — | 7m ago |
| [Punklorde17 API](https://lmspeed.net/provider/punklorde17-api) | 0.00% | 0.00% | 18.10% | 18.10% | — | — | 0 | — | — | 3m ago |
| [Qwen](https://lmspeed.net/provider/qwen-chat-aigpu-cn) | 0.00% | 0.00% | 54.28% | 54.28% | — | — | 0 | — | — | 8m ago |
| [QZZ CLI Proxy](https://lmspeed.net/provider/qzz-cli-proxy) | 0.00% | 0.00% | 35.49% | 35.49% | — | — | 0 | — | — | 6s ago |
| [Realpics](https://lmspeed.net/provider/realpics) | 0.00% | 0.00% | 3.84% | 3.84% | — | — | 0 | — | — | 5m ago |
| [Rix](https://lmspeed.net/provider/rix-chataiapi) | 0.00% | 0.00% | 63.55% | 63.55% | — | — | 0 | — | — | 23m ago |
| [Hugging Face](https://lmspeed.net/provider/router-huggingface-co) | 0.00% | 0.00% | 23.11% | 23.11% | — | — | 0 | — | — | 22m ago |
| [DDNSTO](https://lmspeed.net/provider/rpi-sl-api-kooldns-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 22m ago |
| [随时跑路公益站](https://lmspeed.net/provider/runanytime-hxi-me) | 0.00% | 0.00% | 99.60% | 99.60% | — | — | 0 | — | — | 30m ago |
| [RunAPI](https://lmspeed.net/provider/runapi-co) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [S1AI API](https://lmspeed.net/provider/s1ai-api) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 26m ago |
| [Saipubw API](https://lmspeed.net/provider/saipubw-api) | 0.00% | 0.00% | 22.23% | 22.23% | — | — | 0 | — | — | 33s ago |
| [San Baby AI](https://lmspeed.net/provider/san-baby-ai) | 0.00% | 0.00% | 6.70% | 6.70% | — | — | 0 | — | — | 1m ago |
| [南北红豆](https://lmspeed.net/provider/shinve-eu-cc) | 0.00% | 0.00% | 22.60% | 22.60% | — | — | 0 | — | — | 30m ago |
| [Catiecli](https://lmspeed.net/provider/skyag-xiamu-asia) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 1m ago |
| [SMNet Koyeb Proxy](https://lmspeed.net/provider/smnet-koyeb-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [SMNet Studio](https://lmspeed.net/provider/smnet-studio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [Square LLM Hub](https://lmspeed.net/provider/square-llm-hub) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [酸枝云](https://lmspeed.net/provider/suanzhi-cloud) | 0.00% | 0.00% | 62.64% | 62.64% | — | — | 0 | — | — | 7m ago |
| [Sub2API](https://lmspeed.net/provider/sub-adrenjc-cn) | 0.00% | 0.00% | 30.92% | 30.92% | — | — | 0 | — | — | 31m ago |
| [GPT0 Shop API](https://lmspeed.net/provider/sub-gpt0-shop) | 0.00% | 0.00% | 68.76% | 68.76% | — | — | 0 | — | — | 31m ago |
| [Cita777 Sub API](https://lmspeed.net/provider/sub1-cita777-me) | 0.00% | 0.00% | 3.80% | 3.80% | — | — | 0 | — | — | 31m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-fenglq-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 31m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-ttzqmel-cn) | 0.00% | 0.00% | 44.20% | 44.20% | — | — | 0 | — | — | 31m ago |
| [Soul 公益站](https://lmspeed.net/provider/sunlea-de) | 0.00% | 0.00% | 38.02% | 38.02% | — | — | 0 | — | — | 31m ago |
| [温云](https://lmspeed.net/provider/sxtuyxrxcgim-ap-northeast-1-clawcloudrun-com) | 0.00% | 0.00% | 17.16% | 17.16% | — | — | 0 | — | — | 31m ago |
| [TanAPI](https://lmspeed.net/provider/tanapi) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [TeamPlus](https://lmspeed.net/provider/teamplus) | 0.00% | 0.00% | 10.15% | 10.15% | — | — | 0 | — | — | 30s ago |
| [天枢](https://lmspeed.net/provider/tian-shu-org) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 28m ago |
| [天智大模型网关](https://lmspeed.net/provider/tianzhi-llm-gateway) | 0.00% | 0.00% | 23.40% | 23.40% | — | — | 0 | — | — | 2m ago |
| [Tokaify](https://lmspeed.net/provider/tokaify) | 0.00% | 0.00% | 99.06% | 99.06% | — | — | 0 | — | — | 28m ago |
| [UnifyLLM](https://lmspeed.net/provider/unifyllm) | 0.00% | 0.00% | 99.53% | 99.53% | — | — | 0 | — | — | 8m ago |
| [Cerebras Sandbox](https://lmspeed.net/provider/v-ag-api-eu-cc) | 0.00% | 0.00% | 16.69% | 16.69% | — | — | 0 | — | — | 21m ago |
| [Yixya API](https://lmspeed.net/provider/veloera) | 0.00% | 0.00% | 21.71% | 21.71% | — | — | 0 | — | — | 5m ago |
| [Veloera (HF Space)](https://lmspeed.net/provider/veloera-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 23m ago |
| [Wataruu CLI Proxy](https://lmspeed.net/provider/wataruu-cli-proxy) | 0.00% | 0.00% | 14.75% | 14.75% | — | — | 0 | — | — | 32m ago |
| [无限畅享版](https://lmspeed.net/provider/wuxian-changxiangban) | 0.00% | 0.00% | 8.99% | 8.99% | — | — | 0 | — | — | 2m ago |
| [ChatGTP](https://lmspeed.net/provider/www-chatgtp-cn) | 0.00% | 0.00% | 98.78% | 98.78% | — | — | 0 | — | — | 5m ago |
| [Codex Easy](https://lmspeed.net/provider/www-codexeasy-com) | 0.00% | 0.00% | 92.86% | 92.86% | — | — | 0 | — | — | 10s ago |
| [发现AI](https://lmspeed.net/provider/www-findcg-com) | 0.00% | 0.00% | 98.12% | 98.12% | — | — | 0 | — | — | 11s ago |
| [至强API](https://lmspeed.net/provider/www-go1c-cn) | 0.00% | 0.00% | 4.55% | 4.55% | — | — | 0 | — | — | 31m ago |
| [Harui](https://lmspeed.net/provider/www-harui-edu-kg) | 0.00% | 0.00% | 46.30% | 46.30% | — | — | 0 | — | — | 22m ago |
| [Liuwang API](https://lmspeed.net/provider/www-liuwang520-xyz) | 0.00% | 0.00% | 99.88% | 99.88% | — | — | 0 | — | — | 29m ago |
| [逆龙傲公益站](https://lmspeed.net/provider/www-nlacloud-shop) | 0.00% | 0.00% | 36.28% | 36.28% | — | — | 0 | — | — | 30m ago |
| [米醋API](https://lmspeed.net/provider/www-openclaudecode-cn) | 0.00% | 0.00% | 98.48% | 98.48% | — | — | 0 | — | — | 53s ago |
| [汪汪中转站](https://lmspeed.net/provider/www-qianweikeji-fun) | 0.00% | 46.46% | 60.72% | 60.72% | — | — | 0 | — | — | 29m ago |
| [QQ Code](https://lmspeed.net/provider/www-qqcode-cc) | 0.00% | 0.00% | 63.49% | 63.49% | — | — | 0 | — | — | 10s ago |
| [GOU API](https://lmspeed.net/provider/www-rc-yun-cn) | 0.00% | 0.00% | 40.17% | 40.17% | — | — | 0 | — | — | 29s ago |
| [UniAiX](https://lmspeed.net/provider/www-uniaix-com) | 0.00% | 0.00% | 89.40% | 89.40% | — | — | 0 | — | — | 2m ago |
| [WXKYW API](https://lmspeed.net/provider/wxkyw-dpdns-org) | 0.00% | 0.00% | 77.23% | 77.23% | — | — | 0 | — | — | 21m ago |
| [Wxstudio](https://lmspeed.net/provider/wxstudio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [wzjself中转站](https://lmspeed.net/provider/wzjself-org) | 0.00% | 0.00% | 43.61% | 43.61% | — | — | 0 | — | — | 32m ago |
| [WONG公益站](https://lmspeed.net/provider/wzw-pp-ua) | 0.00% | 28.20% | 96.73% | 96.73% | — | — | 0 | — | — | 3m ago |
| [线衣api](https://lmspeed.net/provider/xianyi-zeabur-app) | 0.00% | 0.00% | 0.01% | 0.01% | — | — | 0 | — | — | 21m ago |
| [小豆包API](https://lmspeed.net/provider/xiaodoubao-api) | 0.00% | 0.00% | 24.63% | 24.63% | — | — | 0 | — | — | 3m ago |
| [Xiaomimimo API](https://lmspeed.net/provider/xiaomimimo-api) | 0.00% | 0.00% | 22.68% | 22.68% | — | — | 0 | — | — | 3m ago |
| [Xiaomimimo Token Plan CN](https://lmspeed.net/provider/xiaomimimo-token-plan-cn) | 0.00% | 0.00% | 60.97% | 60.97% | — | — | 0 | — | — | 32m ago |
| [Xinapi](https://lmspeed.net/provider/xinapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [Xmdbd](https://lmspeed.net/provider/xmdbd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 21m ago |
| [羊羊羊的API](https://lmspeed.net/provider/yangyangyang-api) | 0.00% | 0.00% | 38.37% | 38.37% | — | — | 0 | — | — | 23m ago |
| [SmokeDivine AI](https://lmspeed.net/provider/yansd666-com) | 0.00% | 0.00% | 99.76% | 99.76% | — | — | 0 | — | — | 29m ago |
| [YearnstudioAI](https://lmspeed.net/provider/yearnstudio) | 0.00% | 47.24% | — | — | — | — | 0 | — | — | 26m ago |
| [YiAPI](https://lmspeed.net/provider/yiapi-ai) | 0.00% | 37.63% | — | — | — | — | 0 | — | — | 27m ago |
| [YSQD CLI Proxy](https://lmspeed.net/provider/ysqd-cli-proxy) | 0.00% | 0.00% | 17.59% | 17.59% | — | — | 0 | — | — | 2m ago |
| [Yuan API](https://lmspeed.net/provider/yuan-api) | 0.00% | 0.00% | 99.78% | 99.78% | — | — | 0 | — | — | 26s ago |
| [Your API](https://lmspeed.net/provider/yunrapi.cn) | 0.00% | 75.01% | 99.62% | 99.62% | — | — | 0 | — | — | 22m ago |
| [云智API](https://lmspeed.net/provider/yunzhiapi-cn) | 0.00% | 49.75% | 91.72% | 91.72% | — | — | 0 | — | — | 1m ago |
| [Sub2API](https://lmspeed.net/provider/yuzheng-me) | 0.00% | 0.00% | 99.77% | 99.77% | — | — | 0 | — | — | 29m ago |
| [ZetaTechs API](https://lmspeed.net/provider/zetatechs-api) | 0.00% | 0.00% | 99.17% | 99.17% | — | — | 0 | — | — | 7m ago |
| [中软 VO (HF Space)](https://lmspeed.net/provider/zhongruan-vo-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [Zone Veloera](https://lmspeed.net/provider/zone-veloera) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [左大臣](https://lmspeed.net/provider/zuodachen-zdc-mom) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 30m ago |
| [国信新网](https://lmspeed.net/provider/zygf-guoxincloud-cn-1025) | 0.00% | 0.00% | 75.15% | 75.15% | — | — | 0 | — | — | 20m ago |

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
