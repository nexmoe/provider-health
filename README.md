# provider-health

Historical health records for [LMSpeed](https://lmspeed.net) providers.

Healthchecks older than 35 days are moved out of the live database and archived into this repo once a day by [`archive.yml`](.github/workflows/archive.yml).

## Status

**733 providers** — 311 🟢 operational · 40 🟡 degraded · 380 🔴 down · 2 ⚫ unknown

_Updated 2026-12-18 09:17 UTC. 7d/30d come from `provider_healthchecks`; 1y and all-time combine archived `history/` entries with unarchived rows in the live DB._

## Metrics

- **7d / 30d / 1y / All-time uptime** — rolling-window uptime = `ok checks ÷ total checks` over the window.
- **p95 (7d)** — 95th-percentile latency of successful checks in the last 7 days. More representative than avg for tail-sensitive workloads, where a few slow requests dominate user-perceived latency.
- **Trend** — `7d avg latency ÷ 30d avg latency`. `↑ 1.30x` means the last week is ~30% slower than the trailing month; `↓` means faster; `→` is within ±5%. Catches regressions that uptime hides.
- **Incidents (30d)** — consecutive fail runs over the last 30 days. Same 99% uptime can be "1 big outage" vs "50 flakes" — incident count tells you which.
- **MTTR** — mean time to recovery = average fail-run duration (first fail → last fail of a run). Complements incident count from a reliability-engineering angle: low count + long MTTR means rare but severe, high count + short MTTR means flaky.
- **Last incident** — timestamp of the most recent fail-run start. Quickly distinguishes "just broke" from "stable for a month".

<details open>
<summary><strong>🟢 Operational (311)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [180txt API](https://lmspeed.net/provider/180txt-cn) | 100.00% | 99.56% | 99.82% | 99.82% | — | ↓ 0.87x | 0 | — | — | 14m ago |
| [API 额度共享平台](https://lmspeed.net/provider/2c2ch1u11-share-api-0-hf-space) | 100.00% | 99.58% | 74.11% | 74.11% | — | ↑ 1.09x | 0 | — | — | 20m ago |
| [3173721 API](https://lmspeed.net/provider/3173721-new-api) | 100.00% | 99.70% | 24.43% | 24.43% | — | ↓ 0.94x | 0 | — | — | 5m ago |
| [共绩算力](https://lmspeed.net/provider/550c-cloud) | 100.00% | 90.77% | 68.13% | 68.13% | — | ↑ 1.09x | 0 | — | — | 6m ago |
| [Liunew API](https://lmspeed.net/provider/688-qzz-io) | 100.00% | 99.87% | 99.45% | 99.45% | — | ↑ 1.15x | 0 | — | — | 15m ago |
| [9527 API](https://lmspeed.net/provider/9527code-com) | 100.00% | 99.68% | 99.61% | 99.61% | — | ↑ 1.12x | 0 | — | — | 14m ago |
| [A6api](https://lmspeed.net/provider/a6api-com) | 100.00% | 99.05% | — | — | — | ↑ 1.08x | 0 | — | — | 14m ago |
| [AAAI](https://lmspeed.net/provider/aaai) | 100.00% | 98.46% | 98.89% | 98.89% | — | → 1.02x | 0 | — | — | 11m ago |
| [Zer0by](https://lmspeed.net/provider/ai-1seey-com) | 100.00% | 99.75% | 98.02% | 98.02% | — | ↑ 1.19x | 0 | — | — | 18m ago |
| [331112 AI](https://lmspeed.net/provider/ai-331112-xyz) | 100.00% | 99.56% | 97.07% | 97.07% | — | ↓ 0.91x | 0 | — | — | 17m ago |
| [E-larex's AI Proxy](https://lmspeed.net/provider/ai-e-larex-com) | 100.00% | 99.82% | 98.81% | 98.81% | — | ↑ 1.08x | 0 | — | — | 18m ago |
| [Huainova 公益站](https://lmspeed.net/provider/ai-huaibao-top) | 100.00% | 99.94% | 99.08% | 99.08% | — | ↑ 1.13x | 0 | — | — | 16m ago |
| [无限智能](https://lmspeed.net/provider/ai-oneinfinityai-com) | 100.00% | 99.75% | 99.87% | 99.87% | — | ↓ 0.82x | 0 | — | — | 18m ago |
| [Only AV](https://lmspeed.net/provider/ai-onlyav-cn) | 100.00% | 99.45% | 97.21% | 97.21% | — | ↑ 1.08x | 0 | — | — | 20m ago |
| [Smart API](https://lmspeed.net/provider/ai-smartall-cloud) | 100.00% | 99.87% | 99.97% | 99.97% | — | → 0.98x | 0 | — | — | 15m ago |
| [哈基米公益站](https://lmspeed.net/provider/ai-td-ee) | 100.00% | 99.88% | 97.03% | 97.03% | — | ↑ 1.10x | 0 | — | — | 19m ago |
| [AI98](https://lmspeed.net/provider/ai98-vip) | 100.00% | 99.38% | 80.20% | 80.20% | — | ↑ 1.15x | 0 | — | — | 6m ago |
| [AI API](https://lmspeed.net/provider/aiapi-exe-xyz) | 100.00% | 99.69% | 99.67% | 99.67% | — | ↓ 0.85x | 0 | — | — | 17m ago |
| [Aiberm](https://lmspeed.net/provider/aiberm-com) | 100.00% | 99.87% | 99.95% | 99.95% | — | ↑ 1.08x | 0 | — | — | 15m ago |
| [爱次元API](https://lmspeed.net/provider/aicy-pro) | 100.00% | 99.45% | 97.90% | 97.90% | — | ↑ 1.07x | 0 | — | — | 19m ago |
| [AIHubMix](https://lmspeed.net/provider/aihubmix-com) | 100.00% | 99.95% | 99.98% | 99.98% | — | → 0.99x | 0 | — | — | 7m ago |
| [AIStack](https://lmspeed.net/provider/aistack) | 100.00% | 98.69% | 94.11% | 94.11% | — | → 0.99x | 0 | — | — | 11m ago |
| [飞桨AI Studio](https://lmspeed.net/provider/aistudio-baidu) | 100.00% | 99.00% | 99.76% | 99.76% | — | → 0.98x | 0 | — | — | 7m ago |
| [AI新境](https://lmspeed.net/provider/aixj-vip) | 100.00% | 99.51% | 99.10% | 99.10% | — | ↓ 0.71x | 0 | — | — | 19m ago |
| [0CHAT](https://lmspeed.net/provider/api-0chat-vip) | 100.00% | 99.88% | 96.69% | 96.69% | — | ↑ 1.21x | 0 | — | — | 19m ago |
| [1024x AI](https://lmspeed.net/provider/api-1024x-ai) | 100.00% | 99.75% | 100.00% | 100.00% | — | ↓ 0.95x | 0 | — | — | 14m ago |
| [Sub2API](https://lmspeed.net/provider/api-1475258-xyz) | 100.00% | 99.75% | 100.00% | 100.00% | — | ↑ 1.18x | 0 | — | — | 15m ago |
| [老魔公益站](https://lmspeed.net/provider/api-2020111-xyz) | 100.00% | 98.43% | 99.10% | 99.10% | — | ↑ 1.26x | 0 | — | — | 16m ago |
| [Sub2API](https://lmspeed.net/provider/api-243706-xyz) | 100.00% | 99.69% | 99.87% | 99.87% | — | ↑ 1.09x | 0 | — | — | 18m ago |
| [KJK API](https://lmspeed.net/provider/api-865199-xyz) | 100.00% | 99.94% | 31.33% | 31.33% | — | ↑ 1.17x | 0 | — | — | 17m ago |
| [AI Wave](https://lmspeed.net/provider/api-ai-wave-org) | 100.00% | 99.79% | 99.85% | 99.85% | — | ↑ 1.13x | 0 | — | — | 6m ago |
| [AI派](https://lmspeed.net/provider/api-aipaibox-com) | 100.00% | 99.75% | 99.74% | 99.74% | — | ↑ 1.31x | 0 | — | — | 18m ago |
| [Astrdark](https://lmspeed.net/provider/api-astrdark-cyou) | 100.00% | 99.75% | 96.80% | 96.80% | — | ↑ 1.13x | 0 | — | — | 18m ago |
| [Cerebras](https://lmspeed.net/provider/api-cerebras-ai) | 100.00% | 99.82% | 77.28% | 77.28% | — | → 0.97x | 0 | — | — | 5m ago |
| [CM-API 公益站](https://lmspeed.net/provider/api-chengmo-cc-cd) | 100.00% | 99.19% | 93.61% | 93.61% | — | → 1.05x | 0 | — | — | 17m ago |
| [CHSH API](https://lmspeed.net/provider/api-chshapi-cn) | 100.00% | 99.68% | 24.52% | 24.52% | — | ↓ 0.93x | 0 | — | — | 15m ago |
| [CodeXE](https://lmspeed.net/provider/api-codexe-top) | 100.00% | 45.81% | 90.67% | 90.67% | — | → 1.01x | 0 | — | — | 14m ago |
| [ETOS API](https://lmspeed.net/provider/api-ericterminal-com) | 100.00% | 99.94% | 97.57% | 97.57% | — | ↑ 1.08x | 0 | — | — | 5m ago |
| [F2API](https://lmspeed.net/provider/api-f2api-com) | 100.00% | 99.76% | 97.00% | 97.00% | — | ↑ 1.10x | 0 | — | — | 20m ago |
| [Fireworks AI](https://lmspeed.net/provider/api-fireworks-ai) | 100.00% | 95.79% | 1.90% | 1.90% | — | ↓ 0.08x | 0 | — | — | 7m ago |
| [哈基米API站](https://lmspeed.net/provider/api-gemai-cc) | 100.00% | 99.82% | 57.00% | 57.00% | — | ↑ 1.18x | 0 | — | — | 5m ago |
| [Lumi API](https://lmspeed.net/provider/api-heang-top) | 100.00% | 98.49% | 99.61% | 99.61% | — | ↓ 0.89x | 0 | — | — | 15m ago |
| [JuCode](https://lmspeed.net/provider/api-jucode-cn) | 100.00% | 99.62% | 87.87% | 87.87% | — | → 0.97x | 0 | — | — | 15m ago |
| [S.A.](https://lmspeed.net/provider/api-komeiji-shiki-top) | 100.00% | 99.58% | 66.50% | 66.50% | — | → 1.03x | 0 | — | — | 19m ago |
| [CaMeL AI](https://lmspeed.net/provider/api-kr777-top) | 100.00% | 99.37% | 99.09% | 99.09% | — | ↑ 1.05x | 0 | — | — | 15m ago |
| [Kriora](https://lmspeed.net/provider/api-kriora-com) | 100.00% | 99.64% | 99.18% | 99.18% | — | ↓ 0.93x | 0 | — | — | 20m ago |
| [乐天图书馆](https://lmspeed.net/provider/api-lotte-library-top) | 100.00% | 99.88% | 84.58% | 84.58% | — | → 1.01x | 0 | — | — | 20m ago |
| [MAMMOUTH API](https://lmspeed.net/provider/api-mammouth-ai) | 100.00% | 99.82% | 68.50% | 68.50% | — | ↑ 1.05x | 0 | — | — | 20m ago |
| [wuer的api站](https://lmspeed.net/provider/api-minewuer-com) | 100.00% | 99.94% | 39.40% | 39.40% | — | ↑ 1.18x | 0 | — | — | 15m ago |
| [MMKG](https://lmspeed.net/provider/api-mmkg-cloud) | 100.00% | 99.82% | 98.85% | 98.85% | — | ↑ 1.22x | 0 | — | — | 19m ago |
| [NUWA](https://lmspeed.net/provider/api-nuwaapi-com) | 100.00% | 100.00% | 98.83% | 98.83% | — | ↓ 0.88x | 0 | — | — | 18m ago |
| [OfoxAI](https://lmspeed.net/provider/api-ofox-ai) | 100.00% | 100.00% | 99.86% | 99.86% | — | ↓ 0.82x | 0 | — | — | 19m ago |
| [Omini Api](https://lmspeed.net/provider/api-ominiapi-top) | 100.00% | 99.94% | 99.51% | 99.51% | — | → 0.97x | 0 | — | — | 17m ago |
| [Piaochong](https://lmspeed.net/provider/api-piaochong-us-ci) | 100.00% | 99.82% | 43.99% | 43.99% | — | ↑ 1.16x | 0 | — | — | 18m ago |
| [Yunchu API](https://lmspeed.net/provider/api-qiulingyan-top) | 100.00% | 99.88% | 98.16% | 98.16% | — | → 1.05x | 0 | — | — | 19m ago |
| [SCNET](https://lmspeed.net/provider/api-scnet-cn) | 100.00% | 98.86% | 22.07% | 22.07% | — | → 0.97x | 0 | — | — | 20m ago |
| [共绩算力（算了么 API）](https://lmspeed.net/provider/api-suanli-cn) | 100.00% | 96.50% | 68.41% | 68.41% | — | ↑ 1.13x | 0 | — | — | 11m ago |
| [SwifllyLLM](https://lmspeed.net/provider/api-swiflly-com) | 100.00% | 99.94% | 77.97% | 77.97% | — | → 0.98x | 0 | — | — | 20m ago |
| [TokenPony](https://lmspeed.net/provider/api-tokenpony-cn) | 100.00% | 99.45% | 56.98% | 56.98% | — | ↓ 0.87x | 0 | — | — | 7m ago |
| [我不是AI神](https://lmspeed.net/provider/api-udcode-cn) | 100.00% | 59.99% | 69.01% | 69.01% | — | → 1.01x | 0 | — | — | 20m ago |
| [向量引擎](https://lmspeed.net/provider/api-vectorengine-ai) | 100.00% | 99.76% | 54.70% | 54.70% | — | → 0.96x | 0 | — | — | 5m ago |
| [Wahoo AI](https://lmspeed.net/provider/api-wahooai-com) | 100.00% | 99.50% | 38.65% | 38.65% | — | → 1.01x | 0 | — | — | 7m ago |
| [Yun API](https://lmspeed.net/provider/api-zyai-online) | 100.00% | 99.46% | 62.65% | 62.65% | — | ↑ 1.13x | 0 | — | — | 4m ago |
| [钱多多 API](https://lmspeed.net/provider/api2-aigcbest-top) | 100.00% | 99.76% | 65.57% | 65.57% | — | ↑ 1.08x | 0 | — | — | 4m ago |
| [熊猫 API](https://lmspeed.net/provider/api520-pro) | 100.00% | 99.38% | 99.89% | 99.89% | — | ↑ 1.15x | 0 | — | — | 16m ago |
| [APIArc](https://lmspeed.net/provider/apiarc) | 100.00% | 99.48% | — | — | — | ↓ 0.20x | 0 | — | — | 12m ago |
| [数标标API-FS](https://lmspeed.net/provider/apifs-shubiaobiao-cn) | 100.00% | 99.64% | 90.95% | 90.95% | — | → 1.02x | 0 | — | — | 20m ago |
| [APIPool](https://lmspeed.net/provider/apipool) | 100.00% | 99.64% | 99.83% | 99.83% | — | ↑ 1.09x | 0 | — | — | 19m ago |
| [新生智码工坊](https://lmspeed.net/provider/apiport-cc-cd) | 100.00% | 99.76% | 99.61% | 99.61% | — | ↑ 1.36x | 0 | — | — | 20m ago |
| [ApolloHub](https://lmspeed.net/provider/apollohub) | 100.00% | 99.94% | — | — | — | ↑ 1.11x | 0 | — | — | 27m ago |
| [ASI1 API](https://lmspeed.net/provider/asi1-api) | 100.00% | 90.01% | 22.94% | 22.94% | — | ↓ 0.93x | 0 | — | — | 7m ago |
| [AZ Rix](https://lmspeed.net/provider/az-rix) | 100.00% | 99.75% | 99.74% | 99.74% | — | ↓ 0.86x | 0 | — | — | 10m ago |
| [头顶冒火](https://lmspeed.net/provider/burn-hair) | 100.00% | 99.85% | 99.90% | 99.90% | — | ↑ 1.06x | 0 | — | — | 7m ago |
| [BUZZ](https://lmspeed.net/provider/buzzai-cc) | 100.00% | 99.70% | 77.59% | 77.59% | — | → 1.03x | 0 | — | — | 19m ago |
| [CCLL API](https://lmspeed.net/provider/ccll-xyz) | 100.00% | 99.19% | 99.70% | 99.70% | — | ↑ 1.08x | 0 | — | — | 17m ago |
| [Chutes](https://lmspeed.net/provider/chutes) | 100.00% | 100.00% | 99.65% | 99.65% | — | ↓ 0.64x | 0 | — | — | 9m ago |
| [CKey API](https://lmspeed.net/provider/ckey-vn) | 100.00% | 99.36% | 99.67% | 99.67% | — | → 0.98x | 0 | — | — | 14m ago |
| [Zeabur](https://lmspeed.net/provider/cli-proxy-api-667-zeabur-app) | 100.00% | 99.58% | 28.39% | 28.39% | — | ↓ 0.79x | 0 | — | — | 19m ago |
| [Code0 AI](https://lmspeed.net/provider/code0-ai) | 100.00% | 99.49% | 100.00% | 100.00% | — | ↑ 1.05x | 0 | — | — | 15m ago |
| [Codex API](https://lmspeed.net/provider/codex-ai02-cn) | 100.00% | 99.45% | 100.00% | 100.00% | — | ↓ 0.19x | 0 | — | — | 18m ago |
| [SakuraCode](https://lmspeed.net/provider/codex-sakurapy-de) | 100.00% | 99.76% | 26.43% | 26.43% | — | → 1.04x | 0 | — | — | 19m ago |
| [Compute Token](https://lmspeed.net/provider/computetoken-ai) | 100.00% | 99.69% | 99.94% | 99.94% | — | ↑ 1.09x | 0 | — | — | 15m ago |
| [AIsa](https://lmspeed.net/provider/console-aisa-one) | 100.00% | 99.75% | 99.95% | 99.95% | — | → 0.98x | 0 | — | — | 15m ago |
| [ClaudeAPI Relay](https://lmspeed.net/provider/console-claudeapi-com) | 100.00% | 99.12% | 100.00% | 100.00% | — | ↓ 0.39x | 0 | — | — | 15m ago |
| [霁风的小圈](https://lmspeed.net/provider/cpa-2006038-xyz) | 100.00% | 99.81% | 16.67% | 16.67% | — | ↑ 1.19x | 0 | — | — | 15m ago |
| [hibestoic](https://lmspeed.net/provider/cpa-hibestoic-de) | 100.00% | 94.15% | 78.42% | 78.42% | — | ↓ 0.35x | 0 | — | — | 15m ago |
| [IllSky CPA](https://lmspeed.net/provider/cpa-illsky-com) | 100.00% | 99.81% | 74.74% | 74.74% | — | ↑ 1.13x | 0 | — | — | 17m ago |
| [天宫造物](https://lmspeed.net/provider/cpa-tgzw-shop) | 100.00% | 99.64% | 98.96% | 98.96% | — | ↑ 1.09x | 0 | — | — | 19m ago |
| [CLIPROXYAPI](https://lmspeed.net/provider/cpa-tongxin-de) | 100.00% | 99.75% | 14.21% | 14.21% | — | ↑ 1.18x | 0 | — | — | 17m ago |
| [Zhetoo CPA API](https://lmspeed.net/provider/cpa-zhetoo-com) | 100.00% | 100.00% | 99.25% | 99.25% | — | → 1.05x | 0 | — | — | 16m ago |
| [Cita777 CPA API](https://lmspeed.net/provider/cpa1-cita777-me) | 100.00% | 23.11% | 6.05% | 6.05% | — | → 0.98x | 0 | — | — | 17m ago |
| [CPAPI EU (2)](https://lmspeed.net/provider/cpapi-eu-2) | 100.00% | 99.58% | 99.03% | 99.03% | — | → 0.99x | 0 | — | — | 5m ago |
| [Dapicloud API](https://lmspeed.net/provider/dapicloud-com) | 100.00% | 99.75% | 99.85% | 99.85% | — | → 0.95x | 0 | — | — | 14m ago |
| [DeepKey API](https://lmspeed.net/provider/deepkey-top) | 100.00% | 99.68% | 99.92% | 99.92% | — | ↑ 1.13x | 0 | — | — | 15m ago |
| [VoAPI公益站](https://lmspeed.net/provider/demo-voapi-top) | 100.00% | 99.88% | 98.81% | 98.81% | — | → 1.02x | 0 | — | — | 19m ago |
| [DuckDuck API](https://lmspeed.net/provider/duckduck-api) | 100.00% | 99.87% | 99.74% | 99.74% | — | → 1.01x | 0 | — | — | 9m ago |
| [Feiyametta HF Space](https://lmspeed.net/provider/feiyametta-hf-space) | 100.00% | 99.79% | 99.77% | 99.77% | — | ↑ 1.08x | 0 | — | — | 6m ago |
| [FineOneAPI](https://lmspeed.net/provider/fineoneapi) | 100.00% | 96.05% | 98.92% | 98.92% | — | → 1.05x | 0 | — | — | 11m ago |
| [FreeModel](https://lmspeed.net/provider/freemodel) | 100.00% | 99.94% | 100.00% | 100.00% | — | ↑ 1.16x | 0 | — | — | 14m ago |
| [GG公益站-云GCLI](https://lmspeed.net/provider/gcli-ggchan-dev) | 100.00% | 99.38% | 98.93% | 98.93% | — | → 1.02x | 0 | — | — | 7m ago |
| [GitHub Models](https://lmspeed.net/provider/github-models) | 100.00% | 99.78% | 98.00% | 98.00% | — | ↑ 1.08x | 0 | — | — | 9m ago |
| [Gpt API](https://lmspeed.net/provider/gpt-api) | 100.00% | 99.78% | 99.96% | 99.96% | — | → 0.95x | 0 | — | — | 9m ago |
| [GPT Load (Shiho)](https://lmspeed.net/provider/gpt-load-shiho-top) | 100.00% | 99.79% | 99.48% | 99.48% | — | → 1.01x | 0 | — | — | 6m ago |
| [GPT Proto](https://lmspeed.net/provider/gpt-proto) | 100.00% | 99.83% | 99.73% | 99.73% | — | ↑ 1.08x | 0 | — | — | 9m ago |
| [GRSAI API](https://lmspeed.net/provider/grsai-api) | 100.00% | 99.94% | 30.20% | 30.20% | — | ↑ 1.18x | 0 | — | — | 5m ago |
| [GuaiHub](https://lmspeed.net/provider/guaihub) | 100.00% | 99.81% | 99.71% | 99.71% | — | ↑ 1.15x | 0 | — | — | 17m ago |
| [Hajimi API](https://lmspeed.net/provider/hajimi) | 100.00% | 99.88% | 91.09% | 91.09% | — | ↑ 1.28x | 0 | — | — | 20m ago |
| [Huan666 API](https://lmspeed.net/provider/huan666-api) | 100.00% | 99.82% | 24.91% | 24.91% | — | ↑ 1.06x | 0 | — | — | 5m ago |
| [Huawei Cloud](https://lmspeed.net/provider/huawei-modelarts) | 100.00% | 99.59% | 17.47% | 17.47% | — | ↓ 0.87x | 0 | — | — | 10m ago |
| [hzfox](https://lmspeed.net/provider/hzfox) | 100.00% | 95.36% | 66.07% | 66.07% | — | ↑ 1.07x | 0 | — | — | 11m ago |
| [冰のCodex](https://lmspeed.net/provider/icoe-pp-ua) | 100.00% | 27.17% | 84.75% | 84.75% | — | → 0.98x | 0 | — | — | 18m ago |
| [DNSHE](https://lmspeed.net/provider/imsnake-dart-us-ci) | 100.00% | 99.03% | 58.17% | 58.17% | — | → 0.97x | 0 | — | — | 20m ago |
| [Jectora](https://lmspeed.net/provider/jectora) | 100.00% | 99.49% | — | — | — | ↑ 2.11x | 0 | — | — | 12m ago |
| [KFCV50](https://lmspeed.net/provider/kfcv50) | 100.00% | 99.96% | 99.90% | 99.90% | — | ↑ 1.10x | 0 | — | — | 9m ago |
| [Kilo](https://lmspeed.net/provider/kilo-ai) | 100.00% | 99.82% | 43.48% | 43.48% | — | ↓ 0.94x | 0 | — | — | 19m ago |
| [KKSJ-AI](https://lmspeed.net/provider/kksj-ai) | 100.00% | 99.84% | 99.92% | 99.92% | — | → 0.99x | 0 | — | — | 10m ago |
| [Koyeb Ollama Proxy](https://lmspeed.net/provider/koyeb-ollama-proxy) | 100.00% | 99.91% | 99.64% | 99.64% | — | ↑ 1.05x | 0 | — | — | 8m ago |
| [Lanyun](https://lmspeed.net/provider/lanyun) | 100.00% | 91.41% | 96.32% | 96.32% | — | → 1.00x | 0 | — | — | 9m ago |
| [灵算](https://lmspeed.net/provider/lingsuan-top) | 100.00% | 99.87% | — | — | — | ↑ 1.05x | 0 | — | — | 14m ago |
| [llm-2-api](https://lmspeed.net/provider/llm-2-api-com) | 100.00% | 99.51% | 99.93% | 99.93% | — | → 1.00x | 0 | — | — | 18m ago |
| [RenRen API](https://lmspeed.net/provider/llm-whitedream-top) | 100.00% | 100.00% | 96.94% | 96.94% | — | ↑ 1.26x | 0 | — | — | 18m ago |
| [LMProxy](https://lmspeed.net/provider/lmproxy) | 100.00% | 99.64% | 71.79% | 71.79% | — | ↓ 0.93x | 0 | — | — | 20m ago |
| [LongCat API](https://lmspeed.net/provider/longcat-api) | 100.00% | 87.47% | 54.78% | 54.78% | — | → 0.95x | 0 | — | — | 7m ago |
| [Maolao API](https://lmspeed.net/provider/maolaoapi-com) | 100.00% | 99.87% | 100.00% | 100.00% | — | ↑ 1.08x | 0 | — | — | 14m ago |
| [MHOO API](https://lmspeed.net/provider/mhoo-api) | 100.00% | 99.55% | — | — | — | ↑ 1.13x | 0 | — | — | 12m ago |
| [Mistral AI](https://lmspeed.net/provider/mistral-ai-api) | 100.00% | 99.79% | 99.87% | 99.87% | — | ↓ 0.71x | 0 | — | — | 6m ago |
| [Morse](https://lmspeed.net/provider/morse) | 100.00% | 96.59% | — | — | — | → 1.03x | 0 | — | — | 27m ago |
| [MyDamoxing](https://lmspeed.net/provider/mydamoxing-cn) | 100.00% | 99.45% | 91.87% | 91.87% | — | ↓ 0.63x | 0 | — | — | 19m ago |
| [NanoGPT](https://lmspeed.net/provider/nano-gpt-com) | 100.00% | 99.52% | 69.43% | 69.43% | — | ↑ 2.07x | 0 | — | — | 20m ago |
| [Sealos](https://lmspeed.net/provider/new-api-imnlocrv-sealoshzh-site) | 100.00% | 92.07% | 48.46% | 48.46% | — | ↑ 1.08x | 0 | — | — | 19m ago |
| [Koyeb AI Gateway](https://lmspeed.net/provider/new-api-koyeb-app) | 100.00% | 99.75% | 98.56% | 98.56% | — | ↑ 1.08x | 0 | — | — | 16m ago |
| [小天公益站](https://lmspeed.net/provider/new-api-xt-url-com) | 100.00% | 99.70% | 98.38% | 98.38% | — | → 1.00x | 0 | — | — | 20m ago |
| [简小智API中转站](https://lmspeed.net/provider/newapi-jianxiaozhi-chat) | 100.00% | 91.27% | 86.83% | 86.83% | — | ↓ 0.84x | 0 | — | — | 5m ago |
| [KZW API](https://lmspeed.net/provider/newapi-kzwbelieve-top) | 100.00% | 99.94% | 99.31% | 99.31% | — | → 0.99x | 0 | — | — | 20m ago |
| [NovAI](https://lmspeed.net/provider/novai) | 100.00% | 99.55% | — | — | — | ↓ 0.95x | 0 | — | — | 27m ago |
| [NowCoding AI](https://lmspeed.net/provider/nowcoding-ai) | 100.00% | 99.87% | 99.85% | 99.85% | — | ↑ 1.14x | 0 | — | — | 15m ago |
| [OAPI UK](https://lmspeed.net/provider/oapi-uk) | 100.00% | 99.48% | 99.95% | 99.95% | — | → 1.02x | 0 | — | — | 6m ago |
| [OminiGen](https://lmspeed.net/provider/ominigen) | 100.00% | 100.00% | 28.78% | 28.78% | — | → 0.99x | 0 | — | — | 18m ago |
| [OpenCode](https://lmspeed.net/provider/opencode-ai) | 100.00% | 99.82% | 5.16% | 5.16% | — | → 1.05x | 0 | — | — | 5m ago |
| [OpenRouter](https://lmspeed.net/provider/openrouter) | 100.00% | 99.95% | 99.97% | 99.97% | — | → 1.00x | 0 | — | — | 8m ago |
| [PICO API](https://lmspeed.net/provider/pico-api) | 100.00% | 99.81% | 97.87% | 97.87% | — | ↑ 1.13x | 0 | — | — | 18m ago |
| [PoloAPI](https://lmspeed.net/provider/poloai-top) | 100.00% | 99.45% | 99.95% | 99.95% | — | ↑ 1.21x | 0 | — | — | 19m ago |
| [Isley](https://lmspeed.net/provider/proxy-isley-org) | 100.00% | 99.88% | 63.68% | 63.68% | — | → 1.01x | 0 | — | — | 4m ago |
| [Kauboo API](https://lmspeed.net/provider/proxy-kauboo-com) | 100.00% | 99.94% | 0.00% | 0.00% | — | → 0.98x | 0 | — | — | 15m ago |
| [QWQ Chat API](https://lmspeed.net/provider/qwq-chat-api) | 100.00% | 99.62% | 44.95% | 44.95% | — | ↑ 1.15x | 0 | — | — | 10m ago |
| [9Router](https://lmspeed.net/provider/rb6k9jv-9router-com) | 100.00% | 99.63% | 93.73% | 93.73% | — | ↑ 1.14x | 0 | — | — | 18m ago |
| [Embedding](https://lmspeed.net/provider/router-tumuer-me) | 100.00% | 100.00% | 100.00% | 100.00% | — | ↑ 1.08x | 0 | — | — | 16m ago |
| [Sub2API](https://lmspeed.net/provider/s2a-865199-xyz) | 100.00% | 100.00% | 99.97% | 99.97% | — | ↑ 1.20x | 0 | — | — | 17m ago |
| [Shiyucheng API](https://lmspeed.net/provider/shiyucheng-api) | 100.00% | 99.76% | 25.33% | 25.33% | — | ↓ 0.95x | 0 | — | — | 5m ago |
| [Sidrune AI Global](https://lmspeed.net/provider/sidrune-ai-global) | 100.00% | 99.94% | — | — | — | ↑ 1.23x | 0 | — | — | 27m ago |
| [Smz Ai](https://lmspeed.net/provider/smz6-com) | 100.00% | 99.88% | 98.47% | 98.47% | — | ↑ 1.25x | 0 | — | — | 19m ago |
| [Supabase AI Proxy](https://lmspeed.net/provider/supabase-ai-proxy) | 100.00% | 99.94% | 29.98% | 29.98% | — | ↓ 0.86x | 0 | — | — | 18m ago |
| [Tencent](https://lmspeed.net/provider/tencent) | 100.00% | 99.89% | 99.98% | 99.98% | — | ↓ 0.89x | 0 | — | — | 11m ago |
| [腾讯混元](https://lmspeed.net/provider/tencent-hunyuan) | 100.00% | 91.88% | 64.20% | 64.20% | — | ↓ 0.94x | 0 | — | — | 10m ago |
| [sur](https://lmspeed.net/provider/text-pollinations-ai) | 100.00% | 94.65% | 89.02% | 89.02% | — | ↓ 0.46x | 0 | — | — | 8m ago |
| [Tokeness.io](https://lmspeed.net/provider/tokeness-cn) | 100.00% | 99.94% | 99.66% | 99.66% | — | ↑ 1.09x | 0 | — | — | 14m ago |
| [无限AI](https://lmspeed.net/provider/tokenwuxian-top) | 100.00% | 99.33% | 89.57% | 89.57% | — | → 0.96x | 0 | — | — | 20m ago |
| [中国科技云大模型 API 开放平台](https://lmspeed.net/provider/uni-api-cstcloud-cn) | 100.00% | 92.42% | 98.53% | 98.53% | — | → 1.03x | 0 | — | — | 15m ago |
| [极速AI](https://lmspeed.net/provider/v2-aicodee-com) | 100.00% | 91.56% | 83.10% | 83.10% | — | ↓ 0.81x | 0 | — | — | 18m ago |
| [Undy API](https://lmspeed.net/provider/vip-undyingapi-com) | 100.00% | 36.49% | 99.87% | 99.87% | — | → 0.95x | 0 | — | — | 7m ago |
| [火山引擎](https://lmspeed.net/provider/volcengine) | 100.00% | 99.28% | 85.28% | 85.28% | — | ↑ 1.09x | 0 | — | — | 6m ago |
| [火山引擎 Ark](https://lmspeed.net/provider/volcengine-ark) | 100.00% | 99.32% | 36.33% | 36.33% | — | ↑ 1.10x | 0 | — | — | 11m ago |
| [VVCode](https://lmspeed.net/provider/vvcode-top) | 100.00% | 99.82% | 98.37% | 98.37% | — | ↑ 1.15x | 0 | — | — | 18m ago |
| [一点通](https://lmspeed.net/provider/web-01yq888-com) | 100.00% | 99.62% | 99.94% | 99.94% | — | ↑ 1.12x | 0 | — | — | 15m ago |
| [Xiao Wan](https://lmspeed.net/provider/web-xiaowan-ggff-net) | 100.00% | 94.87% | 74.00% | 74.00% | — | ↓ 0.92x | 0 | — | — | 20m ago |
| [ArkAPI (Wind Hub)](https://lmspeed.net/provider/windhub-cc) | 100.00% | 99.88% | 97.35% | 97.35% | — | → 1.03x | 0 | — | — | 17m ago |
| [ABC Relay](https://lmspeed.net/provider/www-abcrelay-com) | 100.00% | 99.81% | 99.86% | 99.86% | — | ↑ 1.13x | 0 | — | — | 15m ago |
| [Aitoke](https://lmspeed.net/provider/www-aitoke-top) | 100.00% | 99.81% | 98.04% | 98.04% | — | ↑ 1.26x | 0 | — | — | 17m ago |
| [CatClaw API](https://lmspeed.net/provider/www-catclawai-top) | 100.00% | 99.64% | 98.88% | 98.88% | — | ↑ 1.12x | 0 | — | — | 20m ago |
| [Completions](https://lmspeed.net/provider/www-completions-me) | 100.00% | 99.94% | 0.69% | 0.69% | — | ↑ 1.13x | 0 | — | — | 17m ago |
| [DuckCoding](https://lmspeed.net/provider/www-duckcoding-ai) | 100.00% | 99.56% | 99.67% | 99.67% | — | ↓ 0.63x | 0 | — | — | 15m ago |
| [FluAPI](https://lmspeed.net/provider/www-fluapi-com) | 100.00% | 99.87% | 99.97% | 99.97% | — | → 0.99x | 0 | — | — | 15m ago |
| [Fucheers](https://lmspeed.net/provider/www-fucheers-top) | 100.00% | 99.52% | 98.74% | 98.74% | — | → 0.97x | 0 | — | — | 19m ago |
| [小蓝AI服务站](https://lmspeed.net/provider/www-inroi-shop) | 100.00% | 99.68% | 99.77% | 99.77% | — | ↑ 1.11x | 0 | — | — | 15m ago |
| [ModelPool](https://lmspeed.net/provider/www-modelpool-cn) | 100.00% | 95.82% | 87.06% | 87.06% | — | → 1.01x | 0 | — | — | 19m ago |
| [MonkingAI](https://lmspeed.net/provider/www-monking-ai) | 100.00% | 97.09% | 99.82% | 99.82% | — | → 0.97x | 0 | — | — | 20m ago |
| [X666 API](https://lmspeed.net/provider/x666-me) | 100.00% | 99.86% | 99.87% | 99.87% | — | ↑ 1.07x | 0 | — | — | 8m ago |
| [XiaMiAPI](https://lmspeed.net/provider/xiamiapi-xyz) | 100.00% | 99.75% | 97.48% | 97.48% | — | ↑ 1.35x | 0 | — | — | 18m ago |
| [小爱AI](https://lmspeed.net/provider/xiaoai-plus) | 100.00% | 99.30% | 99.85% | 99.85% | — | ↑ 1.21x | 0 | — | — | 8m ago |
| [Xinference](https://lmspeed.net/provider/xinference) | 100.00% | 70.09% | 0.00% | 0.00% | — | → 1.01x | 0 | — | — | 8m ago |
| [性价比API](https://lmspeed.net/provider/xingjiabiapi-org) | 100.00% | 99.57% | 99.76% | 99.76% | — | ↑ 1.09x | 0 | — | — | 19m ago |
| [XShuLab Sub2API](https://lmspeed.net/provider/xshulab-sub2api) | 100.00% | 99.51% | 97.10% | 97.10% | — | → 0.98x | 0 | — | — | 18m ago |
| [Yuegle](https://lmspeed.net/provider/yuegle) | 100.00% | 99.79% | 99.90% | 99.90% | — | ↑ 1.08x | 0 | — | — | 9m ago |
| [YueZh-AI](https://lmspeed.net/provider/yuezh-ai-cloud) | 100.00% | 71.19% | 99.92% | 99.92% | — | ↑ 1.12x | 0 | — | — | 15m ago |
| [YUNWU API](https://lmspeed.net/provider/yunwu-ai) | 100.00% | 99.67% | 99.77% | 99.77% | — | ↓ 0.93x | 0 | — | — | 8m ago |
| [小辣椒](https://lmspeed.net/provider/yyds-215-im) | 100.00% | 99.94% | 98.78% | 98.78% | — | ↑ 1.22x | 0 | — | — | 18m ago |
| [Zhipu Z.ai](https://lmspeed.net/provider/z-ai) | 100.00% | 98.86% | 99.79% | 99.79% | — | → 0.99x | 0 | — | — | 6m ago |
| [ZenMux](https://lmspeed.net/provider/zenmux-ai) | 100.00% | 99.88% | 99.67% | 99.67% | — | → 1.01x | 0 | — | — | 5m ago |
| [智谱 AI](https://lmspeed.net/provider/zhipu-ai) | 100.00% | 99.73% | 100.00% | 100.00% | — | ↓ 0.94x | 0 | — | — | 8m ago |
| [阿里云百炼 DashScope](https://lmspeed.net/provider/dashscope) | 99.82% | 99.25% | 78.01% | 78.01% | — | ↓ 0.84x | 0 | — | — | 11m ago |
| [DeepSeek](https://lmspeed.net/provider/deepseek) | 99.82% | 99.66% | 99.98% | 99.98% | — | ↓ 0.80x | 0 | — | — | 11m ago |
| [丸美小沐](https://lmspeed.net/provider/ai-api-xn-fiqs8s) | 99.82% | 99.70% | 93.57% | 93.57% | — | ↑ 1.07x | 0 | — | — | 11m ago |
| [帆软](https://lmspeed.net/provider/fanruan) | 99.82% | 99.47% | 68.59% | 68.59% | — | ↑ 1.15x | 0 | — | — | 11m ago |
| [丸美小沐写作](https://lmspeed.net/provider/wanmei-xiaomu-xiezuo) | 99.81% | 99.77% | 93.42% | 93.42% | — | ↑ 1.05x | 0 | — | — | 11m ago |
| [binaryYuki](https://lmspeed.net/provider/binaryyuki) | 99.81% | 99.85% | 99.49% | 99.49% | — | → 1.04x | 0 | — | — | 11m ago |
| [BytesBoost](https://lmspeed.net/provider/bytesboost) | 99.81% | 99.69% | 75.23% | 75.23% | — | ↑ 1.09x | 0 | — | — | 11m ago |
| [专盾Procdn](https://lmspeed.net/provider/procdn) | 99.81% | 99.54% | 0.00% | 0.00% | — | ↑ 1.08x | 0 | — | — | 11m ago |
| [AIGC Arthals](https://lmspeed.net/provider/aigc-arthals-ink) | 99.81% | 98.54% | 67.23% | 67.23% | — | ↓ 0.94x | 0 | — | — | 11m ago |
| [ePhone AI](https://lmspeed.net/provider/ephone-ai-2) | 99.80% | 99.57% | 99.75% | 99.75% | — | ↑ 1.09x | 0 | — | — | 10m ago |
| [GPTGod](https://lmspeed.net/provider/gptgod) | 99.80% | 99.33% | 99.28% | 99.28% | — | ↓ 0.16x | 0 | — | — | 10m ago |
| [V-API](https://lmspeed.net/provider/v-api) | 99.80% | 97.66% | 99.76% | 99.76% | — | ↓ 0.19x | 0 | — | — | 10m ago |
| [毫秒API](https://lmspeed.net/provider/haomiao-api) | 99.79% | 98.90% | 99.65% | 99.65% | — | ↓ 0.83x | 0 | — | — | 10m ago |
| [老张API](https://lmspeed.net/provider/laozhang-api) | 99.79% | 99.51% | 99.62% | 99.62% | — | ↓ 0.95x | 0 | — | — | 10m ago |
| [速创API](https://lmspeed.net/provider/suchuang) | 99.79% | 99.39% | 49.74% | 49.74% | — | ↑ 1.14x | 0 | — | — | 10m ago |
| [ocool AI](https://lmspeed.net/provider/ocool-ai) | 99.79% | 99.18% | 99.56% | 99.56% | — | ↑ 1.06x | 0 | — | — | 10m ago |
| [AkashChat API](https://lmspeed.net/provider/akashchat-api) | 99.78% | 99.71% | 97.98% | 97.98% | — | → 1.02x | 0 | — | — | 9m ago |
| [七牛云](https://lmspeed.net/provider/qiniu-2) | 99.78% | 99.66% | 99.58% | 99.58% | — | ↑ 1.08x | 0 | — | — | 9m ago |
| [TheoremHub API](https://lmspeed.net/provider/theoremhub-api) | 99.78% | 92.17% | 51.42% | 51.42% | — | ↓ 0.73x | 0 | — | — | 9m ago |
| [UniAPI](https://lmspeed.net/provider/uniai) | 99.78% | 99.83% | 99.81% | 99.81% | — | ↓ 0.82x | 0 | — | — | 9m ago |
| [xAI](https://lmspeed.net/provider/xai) | 99.78% | 99.75% | 23.13% | 23.13% | — | ↑ 1.34x | 0 | — | — | 10m ago |
| [1984](https://lmspeed.net/provider/1984-hosting) | 99.78% | 66.67% | 76.22% | 76.22% | — | ↑ 1.28x | 0 | — | — | 9m ago |
| [百万API](https://lmspeed.net/provider/baiwan-api) | 99.78% | 92.43% | 99.09% | 99.09% | — | ↑ 1.11x | 0 | — | — | 9m ago |
| [Deno Deploy Proxy](https://lmspeed.net/provider/deno-deploy-proxy) | 99.77% | 99.35% | 99.94% | 99.94% | — | ↓ 0.93x | 0 | — | — | 9m ago |
| [NVIDIA NIM](https://lmspeed.net/provider/nvidia-nim) | 99.77% | 99.60% | 99.91% | 99.91% | — | → 1.04x | 0 | — | — | 9m ago |
| [Sisuo API](https://lmspeed.net/provider/sisuo-new-api) | 99.77% | 99.78% | 99.58% | 99.58% | — | → 1.01x | 0 | — | — | 9m ago |
| [AI Tools](https://lmspeed.net/provider/platform-aitools-cfd) | 99.76% | 99.82% | 76.88% | 76.88% | — | ↑ 1.36x | 0 | — | — | 8m ago |
| [RinkoAI](https://lmspeed.net/provider/rinkoai-com) | 99.76% | 99.36% | 98.94% | 98.94% | — | → 1.04x | 0 | — | — | 8m ago |
| [ZEN-AI VIP](https://lmspeed.net/provider/vip-zen-ai-top) | 99.75% | 99.86% | 99.84% | 99.84% | — | → 0.99x | 0 | — | — | 8m ago |
| [DMXAPI](https://lmspeed.net/provider/www-dmxapi-cn) | 99.75% | 93.49% | 86.29% | 86.29% | — | ↓ 0.63x | 0 | — | — | 8m ago |
| [SophNet](https://lmspeed.net/provider/www-sophnet-com) | 99.75% | 99.48% | 99.92% | 99.92% | — | ↑ 1.11x | 0 | — | — | 8m ago |
| [Aizex API](https://lmspeed.net/provider/aizex-top) | 99.74% | 99.71% | 99.02% | 99.02% | — | ↑ 1.09x | 0 | — | — | 8m ago |
| [Altare](https://lmspeed.net/provider/console-altr-cc) | 99.74% | 84.73% | 48.81% | 48.81% | — | ↑ 1.13x | 0 | — | — | 8m ago |
| [Joyue](https://lmspeed.net/provider/joyue) | 99.74% | 71.71% | 0.00% | 0.00% | — | → 1.01x | 0 | — | — | 8m ago |
| [MN API](https://lmspeed.net/provider/www-mnapi-com) | 99.74% | 21.59% | 32.96% | 32.96% | — | → 0.98x | 0 | — | — | 8m ago |
| [心流](https://lmspeed.net/provider/apis-iflow-cn) | 99.72% | 99.25% | 0.11% | 0.11% | — | ↓ 0.95x | 0 | — | — | 7m ago |
| [20230621 API](https://lmspeed.net/provider/20230621-xyz) | 99.70% | 99.64% | 63.31% | 63.31% | — | → 1.05x | 0 | — | — | 7m ago |
| [CharTyr](https://lmspeed.net/provider/api-char-icu) | 99.70% | 99.32% | 0.11% | 0.11% | — | ↓ 0.03x | 0 | — | — | 7m ago |
| [Kouri Ai](https://lmspeed.net/provider/api-kourichat-com) | 99.70% | 99.12% | 97.28% | 97.28% | — | ↑ 1.07x | 0 | — | — | 6m ago |
| [Zhongzhuan Chat](https://lmspeed.net/provider/api-zhongzhuan-chat) | 99.70% | 99.79% | 99.34% | 99.34% | — | → 0.96x | 0 | — | — | 6m ago |
| [Groq](https://lmspeed.net/provider/groq) | 99.70% | 99.64% | 76.97% | 76.97% | — | ↑ 1.18x | 0 | — | — | 6m ago |
| [云AI](https://lmspeed.net/provider/new-yunai-link) | 99.70% | 99.58% | 99.26% | 99.26% | — | ↑ 1.11x | 0 | — | — | 6m ago |
| [A3](https://lmspeed.net/provider/a3-awsl-app) | 99.63% | 99.76% | 98.73% | 98.73% | — | ↑ 1.10x | 0 | — | — | 20m ago |
| [Immersive Translate](https://lmspeed.net/provider/aigw1-immersivetranslate-com) | 99.63% | 99.76% | 27.04% | 27.04% | — | ↑ 1.08x | 0 | — | — | 20m ago |
| [Elysiver API](https://lmspeed.net/provider/elysiver-api) | 99.63% | 99.94% | 22.80% | 22.80% | — | ↑ 1.11x | 0 | — | — | 5m ago |
| [CxyKevin API](https://lmspeed.net/provider/newapi-cxykevin-top) | 99.63% | 98.86% | 69.87% | 69.87% | — | → 0.96x | 0 | — | — | 20m ago |
| [鲨鱼魔法](https://lmspeed.net/provider/openai-sharkmagic-top) | 99.63% | 91.63% | 96.32% | 96.32% | — | ↑ 3.19x | 0 | — | — | 5m ago |
| [Right Code](https://lmspeed.net/provider/right-codes) | 99.63% | 99.28% | 31.58% | 31.58% | — | ↑ 1.41x | 0 | — | — | 5m ago |
| [GPT Load (PP.UA)](https://lmspeed.net/provider/20230621-pp-ua) | 99.63% | 99.64% | 94.26% | 94.26% | — | ↑ 1.12x | 0 | — | — | 20m ago |
| [R的API小站](https://lmspeed.net/provider/api-xiaor-online) | 99.63% | 99.28% | 83.46% | 83.46% | — | ↑ 1.21x | 0 | — | — | 20m ago |
| [Good HIDNS](https://lmspeed.net/provider/good-hidns) | 99.63% | 99.33% | 98.66% | 98.66% | — | ↑ 1.08x | 0 | — | — | 19m ago |
| [简易-API中转站](https://lmspeed.net/provider/jeniya-top) | 99.63% | 98.85% | 99.00% | 99.00% | — | ↑ 1.08x | 0 | — | — | 20m ago |
| [中国教育和科研计算机网CERNET](https://lmspeed.net/provider/models-sjtu-edu-cn) | 99.63% | 95.40% | 10.72% | 10.72% | — | → 1.03x | 0 | — | — | 19m ago |
| [紫脑喵](https://lmspeed.net/provider/newapi-aisonnet-org) | 99.63% | 99.64% | 99.89% | 99.89% | — | ↑ 1.07x | 0 | — | — | 20m ago |
| [遂人API](https://lmspeed.net/provider/qkznpnwlumic-sealosgzg-site) | 99.63% | 93.22% | 83.85% | 83.85% | — | ↓ 0.35x | 0 | — | — | 20m ago |
| [VSLLM](https://lmspeed.net/provider/vsllm-com) | 99.63% | 99.58% | 98.90% | 98.90% | — | ↑ 1.28x | 0 | — | — | 20m ago |
| [Any Router](https://lmspeed.net/provider/anyrouter-top) | 99.63% | 99.03% | 99.64% | 99.64% | — | ↑ 1.10x | 0 | — | — | 19m ago |
| [My Claude Code](https://lmspeed.net/provider/my-claude-code) | 99.63% | 99.70% | 56.85% | 56.85% | — | → 0.97x | 0 | — | — | 19m ago |
| [Ollama](https://lmspeed.net/provider/ollama-com) | 99.63% | 99.70% | 92.20% | 92.20% | — | ↑ 1.12x | 0 | — | — | 19m ago |
| [QuicklyAPI](https://lmspeed.net/provider/sub-jlypx-de) | 99.63% | 99.82% | 99.30% | 99.30% | — | → 1.05x | 0 | — | — | 19m ago |
| [Vercel AI Gateway](https://lmspeed.net/provider/vercel-ai-gateway) | 99.63% | 99.76% | 76.90% | 76.90% | — | → 1.02x | 0 | — | — | 19m ago |
| [Hornsun](https://lmspeed.net/provider/hornsun) | 99.63% | 96.61% | 75.11% | 75.11% | — | → 1.01x | 0 | — | — | 11m ago |
| [讯飞星火](https://lmspeed.net/provider/iflytek-spark) | 99.63% | 99.62% | 98.78% | 98.78% | — | ↑ 1.06x | 0 | — | — | 11m ago |
| [MapleLeaf API](https://lmspeed.net/provider/ai-071129-xyz) | 99.63% | 99.75% | 95.85% | 95.85% | — | ↑ 1.25x | 0 | — | — | 18m ago |
| [QYES AI](https://lmspeed.net/provider/ai-qyes-top) | 99.63% | 99.33% | 66.05% | 66.05% | — | ↓ 0.86x | 0 | — | — | 18m ago |
| [Codex Proxy](https://lmspeed.net/provider/codex-miaomiaocode-com) | 99.63% | 99.51% | 97.80% | 97.80% | — | → 0.98x | 0 | — | — | 18m ago |
| [贵州大模型云算力 Token](https://lmspeed.net/provider/gpt-agent-cc) | 99.63% | 99.63% | 93.06% | 93.06% | — | → 0.97x | 0 | — | — | 18m ago |
| [词元流动](https://lmspeed.net/provider/tokenflux-dev) | 99.63% | 99.20% | 99.82% | 99.82% | — | ↑ 1.18x | 0 | — | — | 18m ago |
| [EasyMore](https://lmspeed.net/provider/ai-easymoreapi-com) | 99.62% | 99.38% | 97.00% | 97.00% | — | ↑ 2.50x | 0 | — | — | 17m ago |
| [AI发财网](https://lmspeed.net/provider/ai-facai-cloudns-org) | 99.62% | 99.63% | 96.89% | 96.89% | — | ↑ 1.24x | 0 | — | — | 16m ago |
| [Kunkunout API](https://lmspeed.net/provider/api-kunkunout-cn) | 99.62% | 99.57% | 92.56% | 92.56% | — | ↑ 1.18x | 0 | — | — | 17m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-luckyx-cn) | 99.62% | 99.44% | 98.16% | 98.16% | — | ↑ 1.20x | 0 | — | — | 17m ago |
| [DreamChatBot](https://lmspeed.net/provider/dreamchatbot-top) | 99.62% | 99.75% | 98.43% | 98.43% | — | → 1.05x | 0 | — | — | 17m ago |
| [北极星星](https://lmspeed.net/provider/www-beijixingxing-com) | 99.62% | 98.82% | 96.10% | 96.10% | — | ↓ 0.85x | 0 | — | — | 17m ago |
| [YouYouMao API](https://lmspeed.net/provider/youyoumao-site) | 99.62% | 40.27% | 1.35% | 1.35% | — | → 1.02x | 0 | — | — | 17m ago |
| [6655 翻译小站](https://lmspeed.net/provider/translate-api-6655-pp-ua) | 99.62% | 99.69% | 100.00% | 100.00% | — | ↑ 1.12x | 0 | — | — | 16m ago |
| [SoraApi](https://lmspeed.net/provider/api-67-si) | 99.62% | 99.81% | 99.33% | 99.33% | — | ↑ 1.13x | 0 | — | — | 16m ago |
| [Mitchll-API](https://lmspeed.net/provider/api-mitchll-com) | 99.62% | 99.87% | 100.00% | 100.00% | — | ↑ 1.05x | 0 | — | — | 16m ago |
| [Joverna](https://lmspeed.net/provider/jiuuij-de5-net) | 99.62% | 98.69% | 89.89% | 89.89% | — | → 1.00x | 0 | — | — | 16m ago |
| [SanShui API](https://lmspeed.net/provider/sanshui-api) | 99.62% | 99.81% | 95.68% | 95.68% | — | ↑ 1.05x | 0 | — | — | 11m ago |
| [IKunCode](https://lmspeed.net/provider/api-ikuncode-cc) | 99.62% | 99.81% | 99.98% | 99.98% | — | ↑ 1.08x | 0 | — | — | 15m ago |
| [PPToken API](https://lmspeed.net/provider/api-pptoken-org) | 99.62% | 97.54% | 99.92% | 99.92% | — | ↑ 1.06x | 0 | — | — | 15m ago |
| [Sunskii](https://lmspeed.net/provider/api-sunskii-com) | 99.62% | 99.75% | 99.85% | 99.85% | — | ↓ 0.90x | 0 | — | — | 15m ago |
| [Wzjself API](https://lmspeed.net/provider/api-wzjself-org) | 99.62% | 99.75% | 0.00% | 0.00% | — | → 1.01x | 0 | — | — | 15m ago |
| [Last API](https://lmspeed.net/provider/last-api-ai) | 99.62% | 99.24% | 99.98% | 99.98% | — | ↑ 1.07x | 0 | — | — | 15m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-wtxlab-com) | 99.62% | 80.63% | 99.92% | 99.92% | — | → 0.98x | 0 | — | — | 15m ago |
| [PawsAI](https://lmspeed.net/provider/ai-furry-edu-gr) | 99.62% | 93.88% | 99.34% | 99.34% | — | ↑ 1.06x | 0 | — | — | 14m ago |
| [6345ywz API](https://lmspeed.net/provider/api-6345ywz-cn) | 99.62% | 99.49% | 99.88% | 99.88% | — | → 1.02x | 0 | — | — | 14m ago |
| [Water255 API](https://lmspeed.net/provider/api-water255-top) | 99.62% | 99.68% | 100.00% | 100.00% | — | ↑ 1.08x | 0 | — | — | 14m ago |
| [APIMart](https://lmspeed.net/provider/apimart) | 99.62% | 99.87% | — | — | — | ↑ 1.08x | 0 | — | — | 14m ago |
| [LinkAi](https://lmspeed.net/provider/linkai-shop) | 99.62% | 99.75% | — | — | — | ↑ 1.09x | 0 | — | — | 14m ago |
| [UU API](https://lmspeed.net/provider/uuapi-net) | 99.62% | 99.68% | — | — | — | ↑ 1.06x | 0 | — | — | 14m ago |
| [Mentoe API](https://lmspeed.net/provider/www-mentoe-com) | 99.62% | 99.75% | 76.63% | 76.63% | — | ↑ 1.19x | 0 | — | — | 14m ago |
| [SUFY](https://lmspeed.net/provider/sufy) | 99.60% | 99.64% | 99.60% | 99.60% | — | ↑ 1.08x | 0 | — | — | 10m ago |
| [Moonshot](https://lmspeed.net/provider/moonshot) | 99.58% | 91.11% | 86.23% | 86.23% | — | ↓ 0.88x | 0 | — | — | 10m ago |
| [Novita AI](https://lmspeed.net/provider/novita-ai) | 99.58% | 98.53% | 99.93% | 99.93% | — | ↓ 0.14x | 0 | — | — | 10m ago |
| [MKE AI](https://lmspeed.net/provider/tb-api-mkeai-com) | 99.52% | 99.91% | 99.49% | 99.49% | — | → 0.98x | 0 | — | — | 8m ago |
| [TBAI API](https://lmspeed.net/provider/tbai-api) | 99.52% | 99.50% | 5.08% | 5.08% | — | ↑ 1.18x | 0 | — | — | 8m ago |
| [OhMyGPT](https://lmspeed.net/provider/www-ohmygpt-com) | 99.49% | 99.72% | 76.89% | 76.89% | — | → 0.99x | 0 | — | — | 8m ago |
| [ChatAnywhere](https://lmspeed.net/provider/chatanywhere) | 99.43% | 76.15% | 99.95% | 99.95% | — | → 1.03x | 0 | — | — | 11m ago |
| [Atlas Cloud](https://lmspeed.net/provider/api-atlascloud-ai) | 99.40% | 99.32% | 22.30% | 22.30% | — | ↓ 0.69x | 0 | — | — | 6m ago |
| [ModelScope](https://lmspeed.net/provider/api-inference-modelscope-cn) | 99.40% | 93.95% | 99.65% | 99.65% | — | ↑ 1.07x | 0 | — | — | 6m ago |
| [Ngrok Proxy](https://lmspeed.net/provider/ngrok-proxy) | 99.40% | 99.74% | 88.17% | 88.17% | — | ↑ 1.18x | 0 | — | — | 6m ago |
| [352287 API](https://lmspeed.net/provider/352287-api) | 99.29% | 69.50% | 97.57% | 97.57% | — | → 1.04x | 0 | — | — | 9m ago |
| [GPTPlus5 API](https://lmspeed.net/provider/gptplus5-api) | 99.27% | 99.16% | 99.88% | 99.88% | — | ↑ 1.08x | 0 | — | — | 20m ago |
| [Jeniya AI API](https://lmspeed.net/provider/jeniya-ai-api) | 99.27% | 99.28% | 24.54% | 24.54% | — | → 1.01x | 0 | — | — | 5m ago |
| [钠 API](https://lmspeed.net/provider/naapi-cc) | 99.27% | 99.64% | 99.35% | 99.35% | — | ↑ 1.31x | 0 | — | — | 20m ago |
| [联通云](https://lmspeed.net/provider/aigw-jnzs5-cucloud-cn-8443) | 99.26% | 93.70% | 44.62% | 44.62% | — | → 0.95x | 0 | — | — | 20m ago |
| [N1N](https://lmspeed.net/provider/api-n1n-ai) | 99.26% | 99.70% | 93.26% | 93.26% | — | ↓ 0.83x | 0 | — | — | 4m ago |
| [Google Gemini API](https://lmspeed.net/provider/google-gemini-api) | 99.26% | 99.70% | 2.34% | 2.34% | — | ↑ 1.07x | 0 | — | — | 4m ago |
| [晴辰云](https://lmspeed.net/provider/gpt-qt-cool) | 99.26% | 99.09% | 99.83% | 99.83% | — | → 1.05x | 0 | — | — | 19m ago |
| [美团团 API](https://lmspeed.net/provider/max-openai365-top) | 99.26% | 94.69% | 82.26% | 82.26% | — | ↓ 0.41x | 0 | — | — | 20m ago |
| [MiniMax](https://lmspeed.net/provider/minimax) | 99.26% | 88.61% | 93.16% | 93.16% | — | → 1.02x | 0 | — | — | 20m ago |
| [蜜音AI](https://lmspeed.net/provider/code-coolyeah-net) | 99.26% | 99.45% | 86.85% | 86.85% | — | ↑ 1.08x | 0 | — | — | 18m ago |
| [百度千帆](https://lmspeed.net/provider/baidu-qianfan) | 99.25% | 94.96% | 91.98% | 91.98% | — | ↓ 0.92x | 0 | — | — | 11m ago |
| [Zero API](https://lmspeed.net/provider/0api-qzz-io) | 99.25% | 16.33% | 98.47% | 98.47% | — | → 1.00x | 0 | — | — | 17m ago |
| [Ciallo 公益站](https://lmspeed.net/provider/ioll-pp-ua) | 99.25% | 99.44% | 98.88% | 98.88% | — | ↑ 1.30x | 0 | — | — | 17m ago |
| [TokenFlux](https://lmspeed.net/provider/tokenflux-cloud) | 99.25% | 99.57% | 99.34% | 99.34% | — | ↑ 1.20x | 0 | — | — | 17m ago |
| [Dialagram](https://lmspeed.net/provider/www-dialagram-me) | 99.25% | 99.20% | 3.93% | 3.93% | — | ↓ 0.77x | 0 | — | — | 17m ago |
| [MyWebUI API](https://lmspeed.net/provider/api-mywebui-com) | 99.24% | 99.62% | 93.54% | 93.54% | — | → 1.04x | 0 | — | — | 15m ago |
| [Fusecode](https://lmspeed.net/provider/fusecode) | 99.23% | 99.87% | 99.48% | 99.48% | — | ↑ 1.17x | 0 | — | — | 14m ago |
| [GPTs API](https://lmspeed.net/provider/gptsapi) | 99.17% | 72.47% | 99.74% | 99.74% | — | ↑ 1.21x | 0 | — | — | 10m ago |

</details>

<details open>
<summary><strong>🟡 Degraded (40)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [PrismAI](https://lmspeed.net/provider/ai-prism-uno) | 98.94% | 99.37% | 98.92% | 98.92% | — | ↑ 1.21x | 0 | — | — | 8m ago |
| [小水管 API](https://lmspeed.net/provider/edge-pieixan-icu) | 98.90% | 98.43% | 98.24% | 98.24% | — | ↓ 0.56x | 0 | — | — | 20m ago |
| [Chlink API](https://lmspeed.net/provider/api-chlink-de5-net) | 98.89% | 99.45% | 98.11% | 98.11% | — | → 0.95x | 0 | — | — | 19m ago |
| [草丛GPT中转站](https://lmspeed.net/provider/ai-adbog-com) | 98.85% | 98.17% | 73.96% | 73.96% | — | → 1.01x | 0 | — | — | 15m ago |
| [兔子API](https://lmspeed.net/provider/api-tu-zi-com) | 98.85% | 99.56% | 100.00% | 100.00% | — | ↑ 1.08x | 0 | — | — | 15m ago |
| [Can API](https://lmspeed.net/provider/api-guantou-space) | 98.85% | 99.37% | 98.72% | 98.72% | — | → 0.97x | 0 | — | — | 14m ago |
| [DeepRouter](https://lmspeed.net/provider/deeprouter) | 98.53% | 97.83% | 26.84% | 26.84% | — | ↑ 1.09x | 0 | — | — | 5m ago |
| [Moyanjdc API](https://lmspeed.net/provider/moyanjdc-api) | 98.50% | 87.48% | 25.44% | 25.44% | — | ↓ 0.77x | 0 | — | — | 18m ago |
| [Lufei公益站](https://lmspeed.net/provider/xgent-me) | 98.48% | 89.29% | 99.85% | 99.85% | — | ↓ 0.81x | 0 | — | — | 16m ago |
| [6i2](https://lmspeed.net/provider/www-6i2-com) | 98.47% | 93.12% | 6.48% | 6.48% | — | ↓ 0.81x | 0 | — | — | 15m ago |
| [SiliconFlow](https://lmspeed.net/provider/siliconflow) | 97.81% | 90.13% | 93.77% | 93.77% | — | ↑ 1.09x | 0 | — | — | 9m ago |
| [天翼云](https://lmspeed.net/provider/ctyun) | 97.77% | 71.93% | 50.52% | 50.52% | — | ↑ 1.15x | 0 | — | — | 11m ago |
| [Gitee AI](https://lmspeed.net/provider/gitee-ai) | 97.73% | 86.98% | 63.15% | 63.15% | — | → 1.04x | 0 | — | — | 7m ago |
| [Murycarry API](https://lmspeed.net/provider/newapi-murycarry-asia) | 97.71% | 99.56% | 0.00% | 0.00% | — | ↑ 1.36x | 0 | — | — | 15m ago |
| [Stark GPT Load](https://lmspeed.net/provider/stark-gpt-load-onrender-com) | 97.33% | 94.69% | 39.41% | 39.41% | — | ↓ 0.73x | 0 | — | — | 15m ago |
| [梦德 API](https://lmspeed.net/provider/new-api-5) | 97.21% | 98.59% | 99.77% | 99.77% | — | ↑ 1.88x | 0 | — | — | 10m ago |
| [小波 API](https://lmspeed.net/provider/xiaobo-api) | 97.05% | 99.27% | 99.92% | 99.92% | — | ↑ 2.31x | 0 | — | — | 9m ago |
| [Nova AI](https://lmspeed.net/provider/once-novai-su) | 96.69% | 98.79% | 81.53% | 81.53% | — | ↑ 2.55x | 0 | — | — | 20m ago |
| [zeabur API](https://lmspeed.net/provider/new-api-abrdns-com) | 96.58% | 93.09% | 97.85% | 97.85% | — | → 0.97x | 0 | — | — | 16m ago |
| [Zhang19hao CLI Proxy](https://lmspeed.net/provider/zhang19hao-cli-proxy) | 96.31% | 98.05% | 55.08% | 55.08% | — | → 0.97x | 0 | — | — | 19m ago |
| [NSCC 广州超算 DeepSeek](https://lmspeed.net/provider/nscc-gz-deepseek) | 96.19% | 97.18% | 69.98% | 69.98% | — | → 1.02x | 0 | — | — | 7m ago |
| [Fengsili API](https://lmspeed.net/provider/api-fengsili-online) | 95.42% | 70.75% | 98.37% | 98.37% | — | ↓ 0.38x | 0 | — | — | 15m ago |
| [Lemon API](https://lmspeed.net/provider/justdoitme-me) | 95.06% | 99.12% | 0.00% | 0.00% | — | ↑ 1.12x | 0 | — | — | 16m ago |
| [PPIO](https://lmspeed.net/provider/ppio) | 94.77% | 86.13% | 52.45% | 52.45% | — | ↓ 0.95x | 0 | — | — | 11m ago |
| [LLMService](https://lmspeed.net/provider/llmservice) | 94.57% | 89.05% | 23.09% | 23.09% | — | ↓ 0.83x | 0 | — | — | 9m ago |
| [全球AI](https://lmspeed.net/provider/globalai-vip) | 94.51% | 95.39% | 99.37% | 99.37% | — | ↑ 2.57x | 0 | — | — | 5m ago |
| [OpenRouter Fans](https://lmspeed.net/provider/openrouter-fans) | 94.46% | 53.95% | 98.73% | 98.73% | — | ↑ 1.17x | 0 | — | — | 19m ago |
| [箴理科技](https://lmspeed.net/provider/provider) | 92.16% | 84.88% | 75.72% | 75.72% | — | ↑ 1.07x | 0 | — | — | 9m ago |
| [天絮 API](https://lmspeed.net/provider/tianxu-api) | 91.97% | 98.28% | 96.43% | 96.43% | — | → 1.00x | 0 | — | — | 10m ago |
| [NewCLI Code API](https://lmspeed.net/provider/code-newcli-com) | 88.64% | 97.91% | 0.00% | 0.00% | — | ↑ 1.17x | 0 | — | — | 5m ago |
| [BestAI API](https://lmspeed.net/provider/api-bestai-cfd) | 85.35% | 97.25% | 0.00% | 0.00% | — | ↑ 1.73x | 0 | — | — | 5m ago |
| [Real AI WAN](https://lmspeed.net/provider/token-realaiwan-com) | 84.67% | 56.15% | 82.00% | 82.00% | — | → 1.05x | 0 | — | — | 14m ago |
| [WAADRI](https://lmspeed.net/provider/new-waadri-top) | 84.21% | 51.36% | 7.76% | 7.76% | — | → 0.98x | 0 | — | — | 17m ago |
| [星辰·AI](https://lmspeed.net/provider/ai-centos-hk) | 81.37% | 96.61% | 99.95% | 99.95% | — | ↑ 1.15x | 0 | — | — | 16m ago |
| [SeoSycy API](https://lmspeed.net/provider/seosycy-api) | 78.36% | 91.74% | 54.05% | 54.05% | — | ↓ 0.66x | 0 | — | — | 11m ago |
| [Hi API](https://lmspeed.net/provider/hiapi-online) | 76.47% | 91.26% | 63.14% | 63.14% | — | ↑ 2.80x | 0 | — | — | 4m ago |
| [柠檬API](https://lmspeed.net/provider/new-lemonapi-site) | 69.85% | 91.01% | 44.99% | 44.99% | — | ↑ 2.80x | 0 | — | — | 20m ago |
| [零一万物](https://lmspeed.net/provider/lingyiwanwu) | 61.86% | 56.04% | 70.89% | 70.89% | — | ↓ 0.84x | 0 | — | — | 10m ago |
| [AIGCBAR](https://lmspeed.net/provider/api-aigc-bar) | 56.62% | 86.61% | 97.75% | 97.75% | — | ↑ 1.29x | 0 | — | — | 19m ago |
| [DeerAPI](https://lmspeed.net/provider/deerapi) | 47.33% | 32.90% | 99.85% | 99.85% | — | → 0.97x | 0 | — | — | 10m ago |

</details>

<details open>
<summary><strong>🔴 Down (380)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [AI Fujcloud](https://lmspeed.net/provider/ai-fujcloud) | 100.00% | 90.36% | — | — | — | ↓ 0.90x | 0 | — | — | 13m ago |
| [DeadlySignal API](https://lmspeed.net/provider/deadlysignal) | 100.00% | 99.42% | — | — | — | ↑ 1.15x | 0 | — | — | 12m ago |
| [exosai](https://lmspeed.net/provider/exosai) | 100.00% | 99.94% | — | — | — | ↑ 1.12x | 0 | — | — | 27m ago |
| [Fuel API](https://lmspeed.net/provider/fuel-api) | 100.00% | 99.86% | — | — | — | ↓ 0.78x | 0 | — | — | 27m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-lm-studio) | 100.00% | 99.46% | 66.42% | 66.42% | — | ↑ 1.08x | 0 | — | — | 5m ago |
| [Jasper](https://lmspeed.net/provider/jasper) | 100.00% | 99.11% | — | — | — | ↓ 0.72x | 0 | — | — | 13m ago |
| [KiosAPI](https://lmspeed.net/provider/kiosapi) | 100.00% | 99.68% | — | — | — | ↑ 1.48x | 0 | — | — | 12m ago |
| [LGDfortAPI · 藜谷地区](https://lmspeed.net/provider/lgdfortapi) | 100.00% | 99.03% | — | — | — | ↓ 0.27x | 0 | — | — | 27m ago |
| [绿API](https://lmspeed.net/provider/lvapi-vip) | 100.00% | 99.49% | — | — | — | → 1.03x | 0 | — | — | 12m ago |
| [IMIKUFANS-CyaniAgent](https://lmspeed.net/provider/mix-api) | 100.00% | 99.28% | 38.36% | 38.36% | — | ↓ 0.82x | 0 | — | — | 4m ago |
| [NightRouter](https://lmspeed.net/provider/nightrouter) | 100.00% | 99.04% | — | — | — | → 0.97x | 0 | — | — | 28m ago |
| [PollyAI](https://lmspeed.net/provider/pollyai) | 100.00% | 99.23% | — | — | — | ↑ 1.06x | 0 | — | — | 28m ago |
| [TokenGo](https://lmspeed.net/provider/thorbase) | 100.00% | 99.57% | 98.95% | 98.95% | — | ↓ 0.94x | 0 | — | — | 59s ago |
| [UoCode](https://lmspeed.net/provider/uocode) | 100.00% | 99.81% | 99.94% | 99.94% | — | ↑ 1.37x | 0 | — | — | 15m ago |
| [Yomi API](https://lmspeed.net/provider/yomi-api) | 100.00% | 99.55% | — | — | — | → 1.02x | 0 | — | — | 12m ago |
| [Yusr.ai](https://lmspeed.net/provider/yusr-ai) | 100.00% | 100.00% | — | — | — | → 1.03x | 0 | — | — | 27m ago |
| [zlkpro](https://lmspeed.net/provider/zlkpro) | 100.00% | 99.17% | — | — | — | ↑ 1.05x | 0 | — | — | 13m ago |
| [N89医费](https://lmspeed.net/provider/zyf-12040414-xyz) | 100.00% | 99.87% | 100.00% | 100.00% | — | → 1.05x | 0 | — | — | 14m ago |
| [free_chatgpt_api](https://lmspeed.net/provider/free-chatgpt-api) | 99.78% | 68.84% | 99.92% | 99.92% | — | ↑ 1.24x | 0 | — | — | 10m ago |
| [优质企业级中转API 始终坚持只做 Pro 号池、高品质 ,尊重安全隐私。](https://lmspeed.net/provider/api-17nas-com) | 99.62% | 99.62% | 99.75% | 99.75% | — | → 0.99x | 0 | — | — | 14m ago |
| [柚子的公益站](https://lmspeed.net/provider/provider-ai-bayunzi-shop) | 99.62% | 99.68% | — | — | — | ↑ 2.49x | 0 | — | — | 13m ago |
| [AIWave](https://lmspeed.net/provider/aiwave-team) | 99.61% | 99.74% | — | — | — | ↑ 1.14x | 0 | — | — | 27m ago |
| [Codely](https://lmspeed.net/provider/codely) | 99.61% | 99.86% | — | — | — | ↑ 1.21x | 0 | — | — | 28m ago |
| [ohmyapis.store](https://lmspeed.net/provider/ohmyapis-store) | 99.61% | 99.45% | — | — | — | → 0.99x | 0 | — | — | 27m ago |
| [Openference](https://lmspeed.net/provider/openference) | 99.61% | 99.29% | — | — | — | ↑ 1.10x | 0 | — | — | 28m ago |
| [Profundo AI](https://lmspeed.net/provider/profundo-ai) | 99.61% | 99.36% | — | — | — | ↑ 1.12x | 0 | — | — | 28m ago |
| [Unlimited AI](https://lmspeed.net/provider/unlimited-ai) | 99.61% | 99.74% | — | — | — | ↑ 1.07x | 0 | — | — | 27m ago |
| [QuartzRouter](https://lmspeed.net/provider/quartzrouter) | 99.61% | 99.42% | — | — | — | ↑ 1.06x | 0 | — | — | 12m ago |
| [极速蹬](https://lmspeed.net/provider/jisudeng) | 99.23% | 99.74% | — | — | — | ↑ 1.62x | 0 | — | — | 13m ago |
| [GrooRoute Pro](https://lmspeed.net/provider/grooroutepro) | 99.22% | 98.84% | — | — | — | ↓ 0.70x | 0 | — | — | 12m ago |
| [Lutheos](https://lmspeed.net/provider/lutheos) | 98.84% | 98.83% | — | — | — | ↑ 1.07x | 0 | — | — | 27m ago |
| [LinoRoute](https://lmspeed.net/provider/linoroute) | 98.83% | 99.42% | — | — | — | → 1.01x | 0 | — | — | 12m ago |
| [iTokens](https://lmspeed.net/provider/itokens) | 98.46% | 98.85% | — | — | — | → 1.02x | 0 | — | — | 13m ago |
| [S3AI API](https://lmspeed.net/provider/s3ai-api) | 98.08% | 98.85% | — | — | — | ↓ 0.66x | 0 | — | — | 13m ago |
| [Seamee API](https://lmspeed.net/provider/napi-seaya-link) | 87.55% | 97.29% | 96.88% | 96.88% | — | ↑ 1.06x | 0 | — | — | 20m ago |
| [Infini AI](https://lmspeed.net/provider/infini-ai) | 82.64% | 70.87% | 99.78% | 99.78% | — | → 1.00x | 0 | — | — | 9m ago |
| [APIKEY 公益站](https://lmspeed.net/provider/welfare-apikey-cc) | 77.82% | 95.95% | 25.49% | 25.49% | — | ↓ 0.82x | 0 | — | — | 17m ago |
| [91VIP API](https://lmspeed.net/provider/hcg-pippi-top) | 64.71% | 92.61% | 96.18% | 96.18% | — | ↑ 1.67x | 0 | — | — | 19m ago |
| [清风阁API](https://lmspeed.net/provider/qfg996) | 62.40% | 17.79% | — | — | — | → 0.95x | 0 | — | — | 27m ago |
| [Cuz AI](https://lmspeed.net/provider/ai-cuz-lab-space) | 53.26% | 91.94% | 100.00% | 100.00% | — | ↓ 0.81x | 0 | — | — | 14m ago |
| [LLM PM](https://lmspeed.net/provider/llm-pm) | 53.17% | 59.17% | 40.01% | 40.01% | — | ↑ 1.12x | 0 | — | — | 8m ago |
| [Fangyuan API](https://lmspeed.net/provider/gptpay-store) | 51.19% | 48.22% | 90.53% | 90.53% | — | ↑ 1.29x | 0 | — | — | 7m ago |
| [Vyce Ai](https://lmspeed.net/provider/vyce-ai) | 43.41% | 90.61% | — | — | — | → 1.03x | 0 | — | — | 13m ago |
| [TriwRouter](https://lmspeed.net/provider/triwrouter) | 41.09% | 73.00% | — | — | — | ↑ 1.24x | 0 | — | — | 27m ago |
| [云飞 AI](https://lmspeed.net/provider/ai-yunfei-best) | 31.48% | 88.49% | 98.56% | 98.56% | — | ↓ 0.89x | 0 | — | — | 19m ago |
| [CookingAI](https://lmspeed.net/provider/oneapi-gemiaude-com) | 20.96% | 16.73% | 87.63% | 87.63% | — | → 1.02x | 0 | — | — | 20m ago |
| [情酱的API站](https://lmspeed.net/provider/api-byebug-cn) | 14.12% | 18.70% | 72.40% | 72.40% | — | → 1.01x | 0 | — | — | 15m ago |
| [Imerji LLM](https://lmspeed.net/provider/imerji-llm) | 10.71% | 7.81% | 0.10% | 0.10% | — | ↓ 0.87x | 0 | — | — | 6m ago |
| [Sealos AI Gateway](https://lmspeed.net/provider/new-api-fivvoakg-sealosbja-site) | 9.92% | 3.78% | 100.00% | 100.00% | — | ↓ 0.91x | 0 | — | — | 15m ago |
| [Dext API](https://lmspeed.net/provider/ai-dext-top) | 2.30% | 6.85% | — | — | — | ↑ 5.80x | 0 | — | — | 14m ago |
| [慕鸢の公益站](https://lmspeed.net/provider/newapi-linuxdo-edu-rs) | 1.52% | 79.54% | 98.59% | 98.59% | — | ↑ 1.56x | 0 | — | — | 16m ago |
| [Old 公益站](https://lmspeed.net/provider/sakuradori-dpdns-org) | 1.14% | 0.44% | 100.00% | 100.00% | — | ↓ 0.60x | 0 | — | — | 16m ago |
| [YearnstudioAI](https://lmspeed.net/provider/yearnstudio) | 0.39% | 33.68% | — | — | — | ↓ 0.70x | 0 | — | — | 28m ago |
| [WxiAI API](https://lmspeed.net/provider/api-wxiai-com) | 0.38% | 44.67% | 99.85% | 99.85% | — | → 1.02x | 0 | — | — | 14m ago |
| [081007 API](https://lmspeed.net/provider/081007-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [429496 AI](https://lmspeed.net/provider/429496-ai) | 0.00% | 0.00% | 59.84% | 59.84% | — | — | 0 | — | — | 19m ago |
| [665 API](https://lmspeed.net/provider/665-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [一叶知秋API](https://lmspeed.net/provider/88996-cloud) | 0.00% | 0.00% | 97.94% | 97.94% | — | — | 0 | — | — | 6m ago |
| [91VIP](https://lmspeed.net/provider/91vip-futureppo-top) | 0.00% | 0.00% | 70.78% | 70.78% | — | — | 0 | — | — | 19m ago |
| [97公益站 AI API Gateway](https://lmspeed.net/provider/97gongyizhan-ai-api-gateway) | 0.00% | 0.00% | 52.44% | 52.44% | — | — | 0 | — | — | 19m ago |
| [theoldllm-api-pro](https://lmspeed.net/provider/a1-6661966-xyz) | 0.00% | 0.00% | 5.20% | 5.20% | — | — | 0 | — | — | 5m ago |
| [AASS API](https://lmspeed.net/provider/aass-api) | 0.00% | 0.00% | 99.61% | 99.61% | — | — | 0 | — | — | 11m ago |
| [Academic Sanctum](https://lmspeed.net/provider/academic-sanctum) | 0.00% | 0.00% | 10.24% | 10.24% | — | — | 0 | — | — | 11m ago |
| [Pspi API](https://lmspeed.net/provider/ah-pspi-ink) | 0.00% | 0.00% | 88.73% | 88.73% | — | — | 0 | — | — | 17m ago |
| [霸气公益平台](https://lmspeed.net/provider/ai-121628-xyz) | 0.00% | 40.99% | 99.82% | 99.82% | — | — | 0 | — | — | 16m ago |
| [AI中转站](https://lmspeed.net/provider/ai-192700-xyz) | 0.00% | 0.00% | 47.31% | 47.31% | — | — | 0 | — | — | 18m ago |
| [AiroeAI](https://lmspeed.net/provider/ai-airoe-cn) | 0.00% | 54.80% | 74.22% | 74.22% | — | — | 0 | — | — | 7m ago |
| [Amethyst AI](https://lmspeed.net/provider/ai-amethyst-ltd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [Freddy Greve](https://lmspeed.net/provider/ai-api-freddygreve-com) | 0.00% | 0.00% | 3.13% | 3.13% | — | — | 0 | — | — | 7m ago |
| [初叶🍂Furry API](https://lmspeed.net/provider/ai-chuyel-top) | 0.00% | 55.32% | 95.25% | 95.25% | — | — | 0 | — | — | 17m ago |
| [祥云互联](https://lmspeed.net/provider/ai-cloudcatc-cn-91) | 0.00% | 0.00% | 79.86% | 79.86% | — | — | 0 | — | — | 18m ago |
| [丰思理 AI](https://lmspeed.net/provider/ai-fengsili-online) | 0.00% | 0.00% | 64.61% | 64.61% | — | — | 0 | — | — | 18m ago |
| [黑与白公益站](https://lmspeed.net/provider/ai-hybgzs-com) | 0.00% | 0.00% | 40.15% | 40.15% | — | — | 0 | — | — | 7m ago |
| [JC AI API](https://lmspeed.net/provider/ai-jc-ai-co) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 14m ago |
| [Lumin AI](https://lmspeed.net/provider/ai-luminai-cc) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [AI Platform](https://lmspeed.net/provider/ai-platform-danke666-top) | 0.00% | 0.00% | 76.64% | 76.64% | — | — | 0 | — | — | 7m ago |
| [AI Proxy Service](https://lmspeed.net/provider/ai-proxy-4ba-cn-co) | 0.00% | 0.00% | 33.64% | 33.64% | — | — | 0 | — | — | 7m ago |
| [WSocket AI](https://lmspeed.net/provider/ai-wsocket-xyz) | 0.00% | 0.00% | 88.70% | 88.70% | — | — | 0 | — | — | 18m ago |
| [Nebula AI](https://lmspeed.net/provider/ai-xae-ccwu-cc) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 15m ago |
| [Xem8k5 AI](https://lmspeed.net/provider/ai-xem8k5-top) | 0.00% | 0.00% | 99.65% | 99.65% | — | — | 0 | — | — | 15m ago |
| [Neb 公益站](https://lmspeed.net/provider/ai-zzhdsgsss-xyz) | 0.00% | 0.00% | 90.14% | 90.14% | — | — | 0 | — | — | 17m ago |
| [Yanami](https://lmspeed.net/provider/aiapi-yanami-vip) | 0.00% | 0.00% | 85.33% | 85.33% | — | — | 0 | — | — | 18m ago |
| [艾可API](https://lmspeed.net/provider/aicanapi-com) | 0.00% | 0.00% | 83.18% | 83.18% | — | — | 0 | — | — | 20m ago |
| [AICNN](https://lmspeed.net/provider/aicnn) | 0.00% | 0.00% | 83.66% | 83.66% | — | — | 0 | — | — | 11m ago |
| [Aidaxianyi Endpoint](https://lmspeed.net/provider/aidaxianyi-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [AidRouter](https://lmspeed.net/provider/aidrouter-qzz-io) | 0.00% | 0.00% | 21.09% | 21.09% | — | — | 0 | — | — | 20m ago |
| [AIO通用智能服务平台](https://lmspeed.net/provider/aio-intelligence) | 0.00% | 0.00% | 84.65% | 84.65% | — | — | 0 | — | — | 9m ago |
| [Akass API](https://lmspeed.net/provider/akass-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 9m ago |
| [Akemidia MUA (HF Space)](https://lmspeed.net/provider/akemidia-mua-hf) | 0.00% | 0.00% | 75.27% | 75.27% | — | — | 0 | — | — | 11m ago |
| [阿里巴巴 IdeaLab](https://lmspeed.net/provider/alibaba-idealab) | 0.00% | 0.00% | 57.88% | 57.88% | — | — | 0 | — | — | 8m ago |
| [Alibaba PAI-EAS Endpoint](https://lmspeed.net/provider/alibaba-pai-eas-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [GPT Load (AllAI)](https://lmspeed.net/provider/allaiload-dpdns-org) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [ALMZBH API](https://lmspeed.net/provider/almzbh-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 11m ago |
| [Puzhehei](https://lmspeed.net/provider/api) | 0.00% | 0.00% | 70.96% | 70.96% | — | — | 0 | — | — | 10m ago |
| [FastRouter](https://lmspeed.net/provider/api-055ai-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 11m ago |
| [SkyAI](https://lmspeed.net/provider/api-071572-xyz) | 0.00% | 0.00% | 19.82% | 19.82% | — | — | 0 | — | — | 6m ago |
| [Spaceship](https://lmspeed.net/provider/api-102298-xyz) | 0.00% | 0.00% | 83.11% | 83.11% | — | — | 0 | — | — | 18m ago |
| [102417 API](https://lmspeed.net/provider/api-102417-xyz) | 0.00% | 0.00% | 13.15% | 13.15% | — | — | 0 | — | — | 20m ago |
| [10dian-API](https://lmspeed.net/provider/api-10dian-ai-top) | 0.00% | 0.00% | 44.49% | 44.49% | — | — | 0 | — | — | 20m ago |
| [哈基米API](https://lmspeed.net/provider/api-123chat-top) | 0.00% | 0.00% | 87.39% | 87.39% | — | — | 0 | — | — | 7m ago |
| [Sub2API](https://lmspeed.net/provider/api-123nhh-me) | 0.00% | 0.00% | 30.30% | 30.30% | — | — | 0 | — | — | 20m ago |
| [霁风のAPI站](https://lmspeed.net/provider/api-2006038-xyz) | 0.00% | 0.00% | 68.70% | 68.70% | — | — | 0 | — | — | 15m ago |
| [42公益站](https://lmspeed.net/provider/api-42w-shop) | 0.00% | 0.00% | 98.75% | 98.75% | — | — | 0 | — | — | 16m ago |
| [CHB API](https://lmspeed.net/provider/api-464888-xyz) | 0.00% | 0.00% | 78.14% | 78.14% | — | — | 0 | — | — | 5m ago |
| [包子铺](https://lmspeed.net/provider/api-5202030-xyz) | 0.00% | 0.00% | 98.15% | 98.15% | — | — | 0 | — | — | 7m ago |
| [AI Claw API](https://lmspeed.net/provider/api-ai-claw-cloud) | 0.00% | 0.00% | 91.90% | 91.90% | — | — | 0 | — | — | 14m ago |
| [AI5](https://lmspeed.net/provider/api-ai5-my) | 0.00% | 0.00% | 78.64% | 78.64% | — | — | 0 | — | — | 19m ago |
| [AiXiaobai API](https://lmspeed.net/provider/api-aixiaobai-pro) | 0.00% | 0.00% | 99.93% | 99.93% | — | — | 0 | — | — | 14m ago |
| [Amethyst AI](https://lmspeed.net/provider/api-amethyst-ltd) | 0.00% | 0.00% | 3.12% | 3.12% | — | — | 0 | — | — | 20m ago |
| [Anannas](https://lmspeed.net/provider/api-anannas-ai) | 0.00% | 0.00% | 32.40% | 32.40% | — | — | 0 | — | — | 7m ago |
| [Aoixx API](https://lmspeed.net/provider/api-aoixx-com) | 0.00% | 0.00% | 76.21% | 76.21% | — | — | 0 | — | — | 15m ago |
| [Chibanban](https://lmspeed.net/provider/api-chibanban-de) | 0.00% | 0.00% | 48.90% | 48.90% | — | — | 0 | — | — | 7m ago |
| [碳硅生命体](https://lmspeed.net/provider/api-csmindai-com) | 0.00% | 0.00% | 47.85% | 47.85% | — | — | 0 | — | — | 8m ago |
| [DEV88](https://lmspeed.net/provider/api-dev88-tech) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 16m ago |
| [YX 公益站](https://lmspeed.net/provider/api-dx001-ggff-net) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 16m ago |
| [EnenCloud API](https://lmspeed.net/provider/api-enencloud-top) | 0.00% | 0.00% | 31.88% | 31.88% | — | — | 0 | — | — | 20m ago |
| [ETC API](https://lmspeed.net/provider/api-etc-moe) | 0.00% | 0.00% | 99.73% | 99.73% | — | — | 0 | — | — | 16m ago |
| [Frontier Intelligence](https://lmspeed.net/provider/api-frontier-intelligence-tech) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [Future Hub](https://lmspeed.net/provider/api-futureppo-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 14m ago |
| [Gue API](https://lmspeed.net/provider/api-gueai-com) | 0.00% | 0.00% | 84.44% | 84.44% | — | — | 0 | — | — | 8m ago |
| [Hank Workspace API](https://lmspeed.net/provider/api-hankworkspace-cn) | 0.00% | 0.00% | 32.34% | 32.34% | — | — | 0 | — | — | 15m ago |
| [fffaa AI](https://lmspeed.net/provider/api-heabl-top) | 0.00% | 0.00% | 64.69% | 64.69% | — | — | 0 | — | — | 18m ago |
| [HotaruAPI](https://lmspeed.net/provider/api-hotaruapi-top) | 0.00% | 0.00% | 46.41% | 46.41% | — | — | 0 | — | — | 4m ago |
| [Only for Linux.DO](https://lmspeed.net/provider/api-ibs-gss-top) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [Kterna](https://lmspeed.net/provider/api-kterna-xyz) | 0.00% | 0.00% | 50.25% | 50.25% | — | — | 0 | — | — | 7m ago |
| [SWT-API](https://lmspeed.net/provider/api-lhyb-dpdns-org) | 0.00% | 0.00% | 96.06% | 96.06% | — | — | 0 | — | — | 7m ago |
| [LiteRouter](https://lmspeed.net/provider/api-literouter-com) | 0.00% | 0.00% | 69.29% | 69.29% | — | — | 0 | — | — | 17m ago |
| [MineWuer API](https://lmspeed.net/provider/api-minewuer-top) | 0.00% | 0.00% | 64.35% | 64.35% | — | — | 0 | — | — | 20m ago |
| [天云港模型开放平台](https://lmspeed.net/provider/api-model-yungnet-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 15m ago |
| [mol](https://lmspeed.net/provider/api-mol-us-ci) | 0.00% | 0.00% | 26.33% | 26.33% | — | — | 0 | — | — | 19m ago |
| [Navy API](https://lmspeed.net/provider/api-navy) | 0.00% | 0.00% | 98.70% | 98.70% | — | — | 0 | — | — | 15m ago |
| [OnprsCodexApi](https://lmspeed.net/provider/api-onprs-top) | 0.00% | 0.00% | 97.23% | 97.23% | — | — | 0 | — | — | 14m ago |
| [ORBIAI](https://lmspeed.net/provider/api-orbiai-cloud) | 0.00% | 0.00% | 50.43% | 50.43% | — | — | 0 | — | — | 7m ago |
| [Poixe API](https://lmspeed.net/provider/api-poixe-com) | 0.00% | 0.00% | 75.41% | 75.41% | — | — | 0 | — | — | 17m ago |
| [Sliam](https://lmspeed.net/provider/api-sliam-site) | 0.00% | 0.00% | 90.79% | 90.79% | — | — | 0 | — | — | 18m ago |
| [SMLC666 API](https://lmspeed.net/provider/api-smlc666-top) | 0.00% | 65.50% | 50.15% | 50.15% | — | — | 0 | — | — | 5m ago |
| [小老鼠的奶酪工坊-酒馆聊天api](https://lmspeed.net/provider/api-tniay-top) | 0.00% | 41.12% | 96.87% | 96.87% | — | — | 0 | — | — | 15m ago |
| [uglycat](https://lmspeed.net/provider/api-uglycat-cc) | 0.00% | 0.00% | 98.37% | 98.37% | — | — | 0 | — | — | 19m ago |
| [Venlacy](https://lmspeed.net/provider/api-venlacy-top) | 0.00% | 0.00% | 32.48% | 32.48% | — | — | 0 | — | — | 5m ago |
| [神马中转API](https://lmspeed.net/provider/api-whatai-cc) | 0.00% | 28.60% | 99.98% | 99.98% | — | — | 0 | — | — | 15m ago |
| [Grok2API](https://lmspeed.net/provider/api-xiaowan-us-ci) | 0.00% | 0.00% | 64.92% | 64.92% | — | — | 0 | — | — | 20m ago |
| [星见雅 API](https://lmspeed.net/provider/api-xinjianya-top) | 0.00% | 34.57% | 98.12% | 98.12% | — | — | 0 | — | — | 5m ago |
| [巨量API](https://lmspeed.net/provider/api-yidvps-cn) | 0.00% | 0.00% | 97.74% | 97.74% | — | — | 0 | — | — | 18m ago |
| [ZhenHaoJi API](https://lmspeed.net/provider/api-zhenhaoji-qzz-io) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 15m ago |
| [智增增API](https://lmspeed.net/provider/api-zhizengzeng-com) | 0.00% | 0.00% | 98.45% | 98.45% | — | — | 0 | — | — | 6m ago |
| [素墨API](https://lmspeed.net/provider/apifree-rensumo-top) | 0.00% | 0.00% | 99.27% | 99.27% | — | — | 0 | — | — | 20m ago |
| [Dibin84 API Hub](https://lmspeed.net/provider/apihub-dibin84-eu-org) | 0.00% | 0.00% | 48.30% | 48.30% | — | — | 0 | — | — | 17m ago |
| [玄黄](https://lmspeed.net/provider/apis-soys-site) | 0.00% | 0.00% | 98.00% | 98.00% | — | — | 0 | — | — | 20m ago |
| [ApiToken Online](https://lmspeed.net/provider/apitoken-online) | 0.00% | 0.00% | 91.43% | 91.43% | — | — | 0 | — | — | 14m ago |
| [ASXS API](https://lmspeed.net/provider/asxs-api) | 0.00% | 0.00% | 46.73% | 46.73% | — | — | 0 | — | — | 11m ago |
| [AutoRouter](https://lmspeed.net/provider/autorouter-io) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [AWA1 API](https://lmspeed.net/provider/awa1-api) | 0.00% | 0.00% | 21.32% | 21.32% | — | — | 0 | — | — | 20m ago |
| [空悲切b2b API](https://lmspeed.net/provider/b2b-xn-lbr707ayot-cn) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 15m ago |
| [Baize 聚合 (HF Space)](https://lmspeed.net/provider/baize-juhe-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [BLJJ API](https://lmspeed.net/provider/bljj-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [柏拉图AI](https://lmspeed.net/provider/bltcy-cn) | 0.00% | 0.00% | 98.29% | 98.29% | — | — | 0 | — | — | 11m ago |
| [RRJ99 API](https://lmspeed.net/provider/bt-rrj99-com) | 0.00% | 0.00% | 4.63% | 4.63% | — | — | 0 | — | — | 19m ago |
| [BT6 API](https://lmspeed.net/provider/bt6-api) | 0.00% | 0.00% | 60.67% | 60.67% | — | — | 0 | — | — | 9m ago |
| [雪少公益站](https://lmspeed.net/provider/bwh-333491-xyz) | 0.00% | 0.00% | 99.92% | 99.92% | — | — | 0 | — | — | 15m ago |
| [C85 API](https://lmspeed.net/provider/c85-api) | 0.00% | 0.00% | 68.44% | 68.44% | — | — | 0 | — | — | 18m ago |
| [CatClaw API](https://lmspeed.net/provider/catclaw-moetu-vip) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 14m ago |
| [CCH-NP API](https://lmspeed.net/provider/cch-np-cat-beer) | 0.00% | 0.00% | 98.40% | 98.40% | — | — | 0 | — | — | 15m ago |
| [辉哥公益站](https://lmspeed.net/provider/ccwucc) | 0.00% | 78.89% | — | — | — | — | 0 | — | — | 14m ago |
| [ChatST API](https://lmspeed.net/provider/chatst-api) | 0.00% | 0.00% | 99.74% | 99.74% | — | — | 0 | — | — | 10m ago |
| [Cheersgo API](https://lmspeed.net/provider/cheersgo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 19m ago |
| [Chiban API](https://lmspeed.net/provider/chiban-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 10m ago |
| [CIA](https://lmspeed.net/provider/cia-288878-xyz) | 0.00% | 0.00% | 5.52% | 5.52% | — | — | 0 | — | — | 19m ago |
| [MIXAPI-3.3](https://lmspeed.net/provider/ck67-top) | 0.00% | 3.93% | 90.32% | 90.32% | — | — | 0 | — | — | 20m ago |
| [Claw API](https://lmspeed.net/provider/claw-88888868-xyz) | 0.00% | 0.00% | 81.13% | 81.13% | — | — | 0 | — | — | 19m ago |
| [ClawCloud Proxy (akmf)](https://lmspeed.net/provider/clawcloud-akmf-3) | 0.00% | 0.00% | 73.53% | 73.53% | — | — | 0 | — | — | 6m ago |
| [ClawCloud Proxy (jhgpt)](https://lmspeed.net/provider/clawcloud-jhgpt) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [ClawCloud Proxy (rdao)](https://lmspeed.net/provider/clawcloud-rdao) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [ClawCloud Run](https://lmspeed.net/provider/clawcloud-run) | 0.00% | 0.00% | 74.18% | 74.18% | — | — | 0 | — | — | 11m ago |
| [CloseAI Asia Proxy](https://lmspeed.net/provider/closeai-asia-proxy) | 0.00% | 0.00% | 99.84% | 99.84% | — | — | 0 | — | — | 10m ago |
| [云端API](https://lmspeed.net/provider/cloudapi-wdyu-eu-cc) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 15m ago |
| [FindCG API](https://lmspeed.net/provider/cn-findcg-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [CNB Run Workspace Endpoint](https://lmspeed.net/provider/cnb-run-workspace-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 18m ago |
| [CCTQ](https://lmspeed.net/provider/code-b886-top) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 15m ago |
| [PackyCode](https://lmspeed.net/provider/codex-api-packycode-com) | 0.00% | 82.90% | 99.09% | 99.09% | — | — | 0 | — | — | 5m ago |
| [Codex For Me](https://lmspeed.net/provider/codex-for-me) | 0.00% | 0.00% | 83.98% | 83.98% | — | — | 0 | — | — | 20m ago |
| [Codex666](https://lmspeed.net/provider/codex666) | 0.00% | 0.00% | 20.14% | 20.14% | — | — | 0 | — | — | 19m ago |
| [Leonhard API](https://lmspeed.net/provider/codexe-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 14m ago |
| [Cotton API](https://lmspeed.net/provider/cotton-api) | 0.00% | 0.00% | 83.92% | 83.92% | — | — | 0 | — | — | 9m ago |
| [865199 CPA API](https://lmspeed.net/provider/cpa-865199-xyz) | 0.00% | 0.00% | 67.73% | 67.73% | — | — | 0 | — | — | 17m ago |
| [933999 CPA API](https://lmspeed.net/provider/cpa-933999-xyz) | 0.00% | 0.00% | 83.84% | 83.84% | — | — | 0 | — | — | 17m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-mn1-top) | 0.00% | 0.00% | 47.90% | 47.90% | — | — | 0 | — | — | 20m ago |
| [TokenClub API](https://lmspeed.net/provider/cpatp7eu3nc8-tokenclub-top) | 0.00% | 0.00% | 91.99% | 91.99% | — | — | 0 | — | — | 17m ago |
| [Crond](https://lmspeed.net/provider/crond) | 0.00% | 0.00% | 22.80% | 22.80% | — | — | 0 | — | — | 6m ago |
| [CRS 802011 API](https://lmspeed.net/provider/crs-802011-xyz) | 0.00% | 0.00% | 98.05% | 98.05% | — | — | 0 | — | — | 15m ago |
| [APDSM](https://lmspeed.net/provider/cto-ntbsd-eu-org) | 0.00% | 0.00% | 55.75% | 55.75% | — | — | 0 | — | — | 19m ago |
| [DasuApi](https://lmspeed.net/provider/dasuapi-com) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [DAW Claude Code](https://lmspeed.net/provider/dawclaudecode-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 14m ago |
| [DeepSeek R1 Shop](https://lmspeed.net/provider/deepseek-r1-shop) | 0.00% | 0.00% | 43.20% | 43.20% | — | — | 0 | — | — | 6m ago |
| [Dev Tunnels Proxy](https://lmspeed.net/provider/dev-tunnels-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 11m ago |
| [DawnLoadAI DF2](https://lmspeed.net/provider/df-dawnloadai-com-8443) | 0.00% | 0.00% | 16.44% | 16.44% | — | — | 0 | — | — | 16m ago |
| [DOI9 Translate](https://lmspeed.net/provider/doi9-translate) | 0.00% | 0.00% | 39.16% | 39.16% | — | — | 0 | — | — | 8m ago |
| [Done Hub](https://lmspeed.net/provider/done-hub) | 0.00% | 0.00% | 74.31% | 74.31% | — | — | 0 | — | — | 11m ago |
| [Supersb API](https://lmspeed.net/provider/ds-supersb-me) | 0.00% | 11.23% | 20.55% | 20.55% | — | — | 0 | — | — | 15m ago |
| [EdgeFN API](https://lmspeed.net/provider/edgefn-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 20m ago |
| [Fanyi 963312](https://lmspeed.net/provider/fanyi-963312-xyz) | 0.00% | 0.00% | 54.39% | 54.39% | — | — | 0 | — | — | 7m ago |
| [枫叶](https://lmspeed.net/provider/fengyeai-chat) | 0.00% | 0.00% | 75.74% | 75.74% | — | — | 0 | — | — | 16m ago |
| [FFA API](https://lmspeed.net/provider/ffa-api) | 0.00% | 0.00% | 35.55% | 35.55% | — | — | 0 | — | — | 10m ago |
| [Fitue API](https://lmspeed.net/provider/fitue-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 9m ago |
| [Fo-API](https://lmspeed.net/provider/fo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [52公益站](https://lmspeed.net/provider/free-9e-nz) | 0.00% | 0.00% | 65.91% | 65.91% | — | — | 0 | — | — | 19m ago |
| [DGBMC Free API](https://lmspeed.net/provider/freeapi-dgbmc-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 16m ago |
| [FRP Proxy Endpoint](https://lmspeed.net/provider/frp-proxy-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [FuturePPO API](https://lmspeed.net/provider/futureppo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [Futureppo](https://lmspeed.net/provider/futureppo-fuck-me) | 0.00% | 0.00% | 70.74% | 70.74% | — | — | 0 | — | — | 19m ago |
| [Gemini Balance](https://lmspeed.net/provider/gemini-balance-clawcloud) | 0.00% | 0.00% | 34.00% | 34.00% | — | — | 0 | — | — | 7m ago |
| [Gemma](https://lmspeed.net/provider/gemma-san-baby) | 0.00% | 0.00% | 62.39% | 62.39% | — | — | 0 | — | — | 18m ago |
| [GitCode AI](https://lmspeed.net/provider/gitcode-ai) | 0.00% | 0.00% | 34.65% | 34.65% | — | — | 0 | — | — | 20m ago |
| [GLM BigModel Relay](https://lmspeed.net/provider/glm-bigmodel-relay) | 0.00% | 0.00% | 99.68% | 99.68% | — | — | 0 | — | — | 7m ago |
| [gmi-serving](https://lmspeed.net/provider/gmi-serving) | 0.00% | 0.00% | 45.59% | 45.59% | — | — | 0 | — | — | 10m ago |
| [GPT Load (0fee)](https://lmspeed.net/provider/gpt-load) | 0.00% | 0.00% | 76.99% | 76.99% | — | — | 0 | — | — | 9m ago |
| [GPT API US](https://lmspeed.net/provider/gptapi-us) | 0.00% | 0.00% | 38.64% | 38.64% | — | — | 0 | — | — | 5m ago |
| [GPTBest](https://lmspeed.net/provider/gptbest) | 0.00% | 0.00% | 22.32% | 22.32% | — | — | 0 | — | — | 9m ago |
| [TradingBase API](https://lmspeed.net/provider/gw-stg-tradingbase-ai) | 0.00% | 56.52% | 100.00% | 100.00% | — | — | 0 | — | — | 14m ago |
| [ThatAPI](https://lmspeed.net/provider/gyapi-zxiaoruan-cn) | 0.00% | 0.00% | 91.04% | 91.04% | — | — | 0 | — | — | 16m ago |
| [微雨API](https://lmspeed.net/provider/hu-weiyusc-top) | 0.00% | 0.00% | 42.69% | 42.69% | — | — | 0 | — | — | 18m ago |
| [猫羽霖API](https://lmspeed.net/provider/huashang-dpdns-org) | 0.00% | 0.00% | 88.31% | 88.31% | — | — | 0 | — | — | 15m ago |
| [HanYue_AI](https://lmspeed.net/provider/hyapi-hanyue-xyz) | 0.00% | 0.00% | 39.95% | 39.95% | — | — | 0 | — | — | 20m ago |
| [InstCopilot API](https://lmspeed.net/provider/instcopilot-api-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-kxcym-top-3001) | 0.00% | 0.00% | 99.29% | 99.29% | — | — | 0 | — | — | 14m ago |
| [IQGeAI API](https://lmspeed.net/provider/iqgeai-api) | 0.00% | 0.00% | 24.01% | 24.01% | — | — | 0 | — | — | 18m ago |
| [IXIOCCAPI](https://lmspeed.net/provider/ixioccapi) | 0.00% | 38.04% | 89.73% | 89.73% | — | — | 0 | — | — | 9m ago |
| [JD Cloud Model Service](https://lmspeed.net/provider/jd-cloud-model-service) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 18m ago |
| [Jianxiaoru US Endpoint](https://lmspeed.net/provider/jianxiaoru-us-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [酒馆无限制免费API](https://lmspeed.net/provider/jiuguan-wuxianzhi-mianfei-api) | 0.00% | 0.00% | 81.34% | 81.34% | — | — | 0 | — | — | 10m ago |
| [K2Think](https://lmspeed.net/provider/k2t-shiho-top) | 0.00% | 0.00% | 73.32% | 73.32% | — | — | 0 | — | — | 6m ago |
| [KFC API](https://lmspeed.net/provider/kfc-api-sxxe-net) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 17m ago |
| [Kiro](https://lmspeed.net/provider/kiro-nuiziyyds-com) | 0.00% | 0.00% | 2.87% | 2.87% | — | — | 0 | — | — | 20m ago |
| [KuaeCloud Coding Plan Endpoint](https://lmspeed.net/provider/kuaecloud-coding-plan-endpoint) | 0.00% | 0.00% | 49.45% | 49.45% | — | — | 0 | — | — | 19m ago |
| [【公益】莱斯超级API](https://lmspeed.net/provider/laisiapi) | 0.00% | 20.41% | — | — | — | — | 0 | — | — | 12m ago |
| [ZenScale AI](https://lmspeed.net/provider/lc-zenscaleai-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 16m ago |
| [联无所AI](https://lmspeed.net/provider/lianwusuoai) | 0.00% | 0.00% | 39.57% | 39.57% | — | — | 0 | — | — | 10m ago |
| [LLM API](https://lmspeed.net/provider/llm-api) | 0.00% | 0.00% | 98.87% | 98.87% | — | — | 0 | — | — | 9m ago |
| [GankInterview LLM](https://lmspeed.net/provider/llm-gankinterview-com) | 0.00% | 0.00% | 98.69% | 98.69% | — | — | 0 | — | — | 18m ago |
| [国产大模型 API](https://lmspeed.net/provider/llm-undefined-qzz-io) | 0.00% | 0.00% | 98.35% | 98.35% | — | — | 0 | — | — | 18m ago |
| [并行科技](https://lmspeed.net/provider/llmapi-paratera-com) | 0.00% | 0.00% | 20.82% | 20.82% | — | — | 0 | — | — | 7m ago |
| [MagicAI](https://lmspeed.net/provider/magic-ai-zeabur-app) | 0.00% | 0.00% | 20.58% | 20.58% | — | — | 0 | — | — | 16m ago |
| [OAI Open](https://lmspeed.net/provider/magic-api-oaiopen) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [猫羽雫API](https://lmspeed.net/provider/maoyulin-xyz) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 14m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-31328) | 0.00% | 0.00% | 33.55% | 33.55% | — | — | 0 | — | — | 17m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-38317) | 0.00% | 0.00% | 52.99% | 52.99% | — | — | 0 | — | — | 19m ago |
| [Marswjf API](https://lmspeed.net/provider/marswjf-api) | 0.00% | 0.00% | 82.46% | 82.46% | — | — | 0 | — | — | 7m ago |
| [Meta API](https://lmspeed.net/provider/meta-api) | 0.00% | 0.00% | 99.80% | 99.80% | — | — | 0 | — | — | 9m ago |
| [Midjourney API](https://lmspeed.net/provider/midjourney-api) | 0.00% | 0.00% | 92.62% | 92.62% | — | — | 0 | — | — | 10m ago |
| [MiluKey API](https://lmspeed.net/provider/milukey-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 15m ago |
| [Mine](https://lmspeed.net/provider/mine) | 0.00% | 0.00% | 23.25% | 23.25% | — | — | 0 | — | — | 11m ago |
| [ModCon](https://lmspeed.net/provider/modcon-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [ModelGate](https://lmspeed.net/provider/modelgate) | 0.00% | 0.00% | 32.93% | 32.93% | — | — | 0 | — | — | 17m ago |
| [ModelVerse API](https://lmspeed.net/provider/modelverse-api) | 0.00% | 0.00% | 27.77% | 27.77% | — | — | 0 | — | — | 20m ago |
| [跑路中转站](https://lmspeed.net/provider/mrcwoods) | 0.00% | 45.17% | — | — | — | — | 0 | — | — | 12m ago |
| [MrHua API](https://lmspeed.net/provider/mrhua-api) | 0.00% | 0.00% | 22.33% | 22.33% | — | — | 0 | — | — | 9m ago |
| [我的旅行日志](https://lmspeed.net/provider/my-travel-log) | 0.00% | 0.00% | 86.17% | 86.17% | — | — | 0 | — | — | 8m ago |
| [MyNav AI](https://lmspeed.net/provider/mynav-website) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 16m ago |
| [AIMZ](https://lmspeed.net/provider/mzlone-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [Nahcrof AI](https://lmspeed.net/provider/nahcrof-ai) | 0.00% | 0.00% | 98.93% | 98.93% | — | — | 0 | — | — | 11m ago |
| [GGBand API](https://lmspeed.net/provider/nbr-ggband-tech) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 15m ago |
| [Zeabur](https://lmspeed.net/provider/neapi-zeabur-app) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 9m ago |
| [Nebius AI Studio](https://lmspeed.net/provider/nebius-ai-studio) | 0.00% | 0.00% | 24.53% | 24.53% | — | — | 0 | — | — | 7m ago |
| [PlanetAber API](https://lmspeed.net/provider/neo-api-2) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 9m ago |
| [Netease Mom API](https://lmspeed.net/provider/netease-mom-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 4m ago |
| [123NHH API](https://lmspeed.net/provider/new-123nhh-xyz) | 0.00% | 0.00% | 49.10% | 49.10% | — | — | 0 | — | — | 8m ago |
| [华际 API](https://lmspeed.net/provider/new-api-4) | 0.00% | 0.00% | 86.30% | 86.30% | — | — | 0 | — | — | 10m ago |
| [Kingo API分享站](https://lmspeed.net/provider/new-api-bxhm-onrender-com) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 17m ago |
| [Koru API](https://lmspeed.net/provider/new-api-koru-ink) | 0.00% | 0.00% | 65.07% | 65.07% | — | — | 0 | — | — | 18m ago |
| [Lido LLM](https://lmspeed.net/provider/new-api-shiho-top) | 0.00% | 0.00% | 99.12% | 99.12% | — | — | 0 | — | — | 7m ago |
| [TommyLam API](https://lmspeed.net/provider/new-api-tommylam-me) | 0.00% | 0.00% | 60.60% | 60.60% | — | — | 0 | — | — | 4m ago |
| [Feng Love API](https://lmspeed.net/provider/new-feng-love) | 0.00% | 0.00% | 92.19% | 92.19% | — | — | 0 | — | — | 19m ago |
| [微B API](https://lmspeed.net/provider/new-wei-bi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 9m ago |
| [Xem8K5 API](https://lmspeed.net/provider/new-xem8k5-top-3000) | 0.00% | 0.00% | 96.14% | 96.14% | — | — | 0 | — | — | 15m ago |
| [拼好站](https://lmspeed.net/provider/new-xigua-wiki) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [Xinjianya API](https://lmspeed.net/provider/new-xinjianya-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 14m ago |
| [Newagiai](https://lmspeed.net/provider/newagiai) | 0.00% | 0.00% | 99.77% | 99.77% | — | — | 0 | — | — | 10m ago |
| [小智API](https://lmspeed.net/provider/newai-aichat-ink) | 0.00% | 0.00% | 16.23% | 16.23% | — | — | 0 | — | — | 6m ago |
| [DF-H API](https://lmspeed.net/provider/newapi-df-h-com) | 0.00% | 0.00% | 45.98% | 45.98% | — | — | 0 | — | — | 7m ago |
| [Synapse](https://lmspeed.net/provider/newapi-exynos-top-8443) | 0.00% | 0.00% | 92.63% | 92.63% | — | — | 0 | — | — | 19m ago |
| [Higobs API](https://lmspeed.net/provider/newapi-higobs-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 16m ago |
| [Hizui API](https://lmspeed.net/provider/newapi-hizui-cn) | 0.00% | 0.00% | 46.05% | 46.05% | — | — | 0 | — | — | 19m ago |
| [不知道叫啥](https://lmspeed.net/provider/newapi-kl-edu-kg) | 0.00% | 0.00% | 16.77% | 16.77% | — | — | 0 | — | — | 16m ago |
| [Medu Chat](https://lmspeed.net/provider/newapi-medu-chat) | 0.00% | 0.00% | 81.07% | 81.07% | — | — | 0 | — | — | 20m ago |
| [Netlib API](https://lmspeed.net/provider/newapi-netlib-re) | 0.00% | 0.00% | 51.26% | 51.26% | — | — | 0 | — | — | 6m ago |
| [NewAPI502](https://lmspeed.net/provider/newapi502) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [Nuizi API](https://lmspeed.net/provider/nuizi-api) | 0.00% | 0.00% | 35.56% | 35.56% | — | — | 0 | — | — | 4m ago |
| [OAI2API](https://lmspeed.net/provider/oai2api-com) | 0.00% | 1.32% | 99.97% | 99.97% | — | — | 0 | — | — | 15m ago |
| [Octopus API](https://lmspeed.net/provider/octopus-api) | 0.00% | 0.00% | 19.49% | 19.49% | — | — | 0 | — | — | 19m ago |
| [Ollama](https://lmspeed.net/provider/ollama-joyuerpa) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [933999 API](https://lmspeed.net/provider/openai-933999-xyz) | 0.00% | 0.00% | 99.81% | 99.81% | — | — | 0 | — | — | 15m ago |
| [XuYa公益站](https://lmspeed.net/provider/openai-xuya-dev) | 0.00% | 0.00% | 46.51% | 46.51% | — | — | 0 | — | — | 18m ago |
| [Jey-API](https://lmspeed.net/provider/openai-zidianidc-com) | 0.00% | 0.00% | 85.02% | 85.02% | — | — | 0 | — | — | 19m ago |
| [OpenOpen8 API](https://lmspeed.net/provider/openopen8-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 18m ago |
| [OpenApi](https://lmspeed.net/provider/openrealm) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 12m ago |
| [OptAI](https://lmspeed.net/provider/optai-cap-1ktower-com) | 0.00% | 0.00% | 72.39% | 72.39% | — | — | 0 | — | — | 20m ago |
| [Dream API](https://lmspeed.net/provider/opus-gptuu-com) | 0.00% | 0.00% | 83.68% | 83.68% | — | — | 0 | — | — | 8m ago |
| [Orange233 OneAPI](https://lmspeed.net/provider/orange233-oneapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 9m ago |
| [Perplexity AI](https://lmspeed.net/provider/perplexity-ai) | 0.00% | 0.00% | 26.68% | 26.68% | — | — | 0 | — | — | 5m ago |
| [Peterlyf HGB (HF Space)](https://lmspeed.net/provider/peterlyf-hgb-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [PICO AI](https://lmspeed.net/provider/picoai-top) | 0.00% | 0.00% | 46.80% | 46.80% | — | — | 0 | — | — | 15m ago |
| [Plumage API](https://lmspeed.net/provider/plumage-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 11m ago |
| [Yuen Sze Hong](https://lmspeed.net/provider/poe-yuen-network-top) | 0.00% | 0.00% | 75.88% | 75.88% | — | — | 0 | — | — | 8m ago |
| [Harui Edu API](https://lmspeed.net/provider/ppapi-harui-edu-kg) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [Pptoymit API](https://lmspeed.net/provider/pptoymit-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [Privnode](https://lmspeed.net/provider/privnode) | 0.00% | 0.00% | 22.72% | 22.72% | — | — | 0 | — | — | 5m ago |
| [Probe API](https://lmspeed.net/provider/probe-api) | 0.00% | 0.00% | 68.72% | 68.72% | — | — | 0 | — | — | 10m ago |
| [Punklorde17 API](https://lmspeed.net/provider/punklorde17-api) | 0.00% | 0.00% | 18.10% | 18.10% | — | — | 0 | — | — | 5m ago |
| [Qwen](https://lmspeed.net/provider/qwen-chat-aigpu-cn) | 0.00% | 0.00% | 54.28% | 54.28% | — | — | 0 | — | — | 11m ago |
| [QZZ CLI Proxy](https://lmspeed.net/provider/qzz-cli-proxy) | 0.00% | 0.00% | 35.49% | 35.49% | — | — | 0 | — | — | 18m ago |
| [Realpics](https://lmspeed.net/provider/realpics) | 0.00% | 0.00% | 3.84% | 3.84% | — | — | 0 | — | — | 7m ago |
| [Rix](https://lmspeed.net/provider/rix-chataiapi) | 0.00% | 0.00% | 63.55% | 63.55% | — | — | 0 | — | — | 9m ago |
| [Rnglg2 API](https://lmspeed.net/provider/rnglg2-api) | 0.00% | 58.61% | 96.79% | 96.79% | — | — | 0 | — | — | 4m ago |
| [Hugging Face](https://lmspeed.net/provider/router-huggingface-co) | 0.00% | 0.00% | 23.11% | 23.11% | — | — | 0 | — | — | 8m ago |
| [DDNSTO](https://lmspeed.net/provider/rpi-sl-api-kooldns-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [随时跑路公益站](https://lmspeed.net/provider/runanytime-hxi-me) | 0.00% | 0.00% | 99.60% | 99.60% | — | — | 0 | — | — | 16m ago |
| [RunAPI](https://lmspeed.net/provider/runapi-co) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [S1AI API](https://lmspeed.net/provider/s1ai-api) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 12m ago |
| [Saipubw API](https://lmspeed.net/provider/saipubw-api) | 0.00% | 0.00% | 22.23% | 22.23% | — | — | 0 | — | — | 19m ago |
| [San Baby AI](https://lmspeed.net/provider/san-baby-ai) | 0.00% | 0.00% | 6.70% | 6.70% | — | — | 0 | — | — | 20m ago |
| [南北红豆](https://lmspeed.net/provider/shinve-eu-cc) | 0.00% | 0.00% | 22.60% | 22.60% | — | — | 0 | — | — | 16m ago |
| [Catiecli](https://lmspeed.net/provider/skyag-xiamu-asia) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 20m ago |
| [SMNet Koyeb Proxy](https://lmspeed.net/provider/smnet-koyeb-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [SMNet Studio](https://lmspeed.net/provider/smnet-studio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [Square LLM Hub](https://lmspeed.net/provider/square-llm-hub) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 5m ago |
| [酸枝云](https://lmspeed.net/provider/suanzhi-cloud) | 0.00% | 0.00% | 62.64% | 62.64% | — | — | 0 | — | — | 10m ago |
| [Sub2API](https://lmspeed.net/provider/sub-adrenjc-cn) | 0.00% | 0.00% | 30.92% | 30.92% | — | — | 0 | — | — | 17m ago |
| [GPT0 Shop API](https://lmspeed.net/provider/sub-gpt0-shop) | 0.00% | 0.00% | 68.76% | 68.76% | — | — | 0 | — | — | 17m ago |
| [Cita777 Sub API](https://lmspeed.net/provider/sub1-cita777-me) | 0.00% | 0.00% | 3.80% | 3.80% | — | — | 0 | — | — | 17m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-fenglq-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 17m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-ttzqmel-cn) | 0.00% | 0.00% | 44.20% | 44.20% | — | — | 0 | — | — | 17m ago |
| [Soul 公益站](https://lmspeed.net/provider/sunlea-de) | 0.00% | 0.00% | 38.02% | 38.02% | — | — | 0 | — | — | 17m ago |
| [温云](https://lmspeed.net/provider/sxtuyxrxcgim-ap-northeast-1-clawcloudrun-com) | 0.00% | 0.00% | 17.16% | 17.16% | — | — | 0 | — | — | 17m ago |
| [TanAPI](https://lmspeed.net/provider/tanapi) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [TeamPlus](https://lmspeed.net/provider/teamplus) | 0.00% | 0.00% | 10.15% | 10.15% | — | — | 0 | — | — | 19m ago |
| [天枢](https://lmspeed.net/provider/tian-shu-org) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 14m ago |
| [天智大模型网关](https://lmspeed.net/provider/tianzhi-llm-gateway) | 0.00% | 0.00% | 23.40% | 23.40% | — | — | 0 | — | — | 4m ago |
| [Tokaify](https://lmspeed.net/provider/tokaify) | 0.00% | 0.00% | 99.06% | 99.06% | — | — | 0 | — | — | 14m ago |
| [TokenX24](https://lmspeed.net/provider/tokenx24-com) | 0.00% | 82.36% | 99.86% | 99.86% | — | — | 0 | — | — | 18m ago |
| [UnifyLLM](https://lmspeed.net/provider/unifyllm) | 0.00% | 0.00% | 99.53% | 99.53% | — | — | 0 | — | — | 10m ago |
| [Cerebras Sandbox](https://lmspeed.net/provider/v-ag-api-eu-cc) | 0.00% | 0.00% | 16.69% | 16.69% | — | — | 0 | — | — | 6m ago |
| [Yixya API](https://lmspeed.net/provider/veloera) | 0.00% | 0.00% | 21.71% | 21.71% | — | — | 0 | — | — | 8m ago |
| [Veloera (HF Space)](https://lmspeed.net/provider/veloera-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 9m ago |
| [Wataruu CLI Proxy](https://lmspeed.net/provider/wataruu-cli-proxy) | 0.00% | 0.00% | 14.75% | 14.75% | — | — | 0 | — | — | 18m ago |
| [无限畅享版](https://lmspeed.net/provider/wuxian-changxiangban) | 0.00% | 0.00% | 8.99% | 8.99% | — | — | 0 | — | — | 20m ago |
| [ChatGTP](https://lmspeed.net/provider/www-chatgtp-cn) | 0.00% | 0.00% | 98.78% | 98.78% | — | — | 0 | — | — | 8m ago |
| [Codex Easy](https://lmspeed.net/provider/www-codexeasy-com) | 0.00% | 0.00% | 92.86% | 92.86% | — | — | 0 | — | — | 19m ago |
| [发现AI](https://lmspeed.net/provider/www-findcg-com) | 0.00% | 0.00% | 98.12% | 98.12% | — | — | 0 | — | — | 19m ago |
| [至强API](https://lmspeed.net/provider/www-go1c-cn) | 0.00% | 0.00% | 4.55% | 4.55% | — | — | 0 | — | — | 17m ago |
| [Harui](https://lmspeed.net/provider/www-harui-edu-kg) | 0.00% | 0.00% | 46.30% | 46.30% | — | — | 0 | — | — | 8m ago |
| [Liuwang API](https://lmspeed.net/provider/www-liuwang520-xyz) | 0.00% | 0.00% | 99.88% | 99.88% | — | — | 0 | — | — | 15m ago |
| [逆龙傲公益站](https://lmspeed.net/provider/www-nlacloud-shop) | 0.00% | 0.00% | 36.28% | 36.28% | — | — | 0 | — | — | 16m ago |
| [米醋API](https://lmspeed.net/provider/www-openclaudecode-cn) | 0.00% | 0.00% | 98.48% | 98.48% | — | — | 0 | — | — | 19m ago |
| [汪汪中转站](https://lmspeed.net/provider/www-qianweikeji-fun) | 0.00% | 23.24% | 60.72% | 60.72% | — | — | 0 | — | — | 14m ago |
| [QQ Code](https://lmspeed.net/provider/www-qqcode-cc) | 0.00% | 0.00% | 63.49% | 63.49% | — | — | 0 | — | — | 19m ago |
| [GOU API](https://lmspeed.net/provider/www-rc-yun-cn) | 0.00% | 0.00% | 40.17% | 40.17% | — | — | 0 | — | — | 19m ago |
| [UniAiX](https://lmspeed.net/provider/www-uniaix-com) | 0.00% | 0.00% | 89.40% | 89.40% | — | — | 0 | — | — | 20m ago |
| [WXKYW API](https://lmspeed.net/provider/wxkyw-dpdns-org) | 0.00% | 0.00% | 77.23% | 77.23% | — | — | 0 | — | — | 6m ago |
| [Wxstudio](https://lmspeed.net/provider/wxstudio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [wzjself中转站](https://lmspeed.net/provider/wzjself-org) | 0.00% | 0.00% | 43.61% | 43.61% | — | — | 0 | — | — | 18m ago |
| [WONG公益站](https://lmspeed.net/provider/wzw-pp-ua) | 0.00% | 1.67% | 96.73% | 96.73% | — | — | 0 | — | — | 5m ago |
| [线衣api](https://lmspeed.net/provider/xianyi-zeabur-app) | 0.00% | 0.00% | 0.01% | 0.01% | — | — | 0 | — | — | 6m ago |
| [小豆包API](https://lmspeed.net/provider/xiaodoubao-api) | 0.00% | 0.00% | 24.63% | 24.63% | — | — | 0 | — | — | 5m ago |
| [Xiaomimimo API](https://lmspeed.net/provider/xiaomimimo-api) | 0.00% | 0.00% | 22.68% | 22.68% | — | — | 0 | — | — | 5m ago |
| [Xiaomimimo Token Plan CN](https://lmspeed.net/provider/xiaomimimo-token-plan-cn) | 0.00% | 0.00% | 60.97% | 60.97% | — | — | 0 | — | — | 18m ago |
| [XIMI-API](https://lmspeed.net/provider/ximi-api) | 0.00% | 79.42% | — | — | — | — | 0 | — | — | 13m ago |
| [Xinapi](https://lmspeed.net/provider/xinapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 7m ago |
| [Xmdbd](https://lmspeed.net/provider/xmdbd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 6m ago |
| [羊羊羊的API](https://lmspeed.net/provider/yangyangyang-api) | 0.00% | 0.00% | 38.37% | 38.37% | — | — | 0 | — | — | 9m ago |
| [SmokeDivine AI](https://lmspeed.net/provider/yansd666-com) | 0.00% | 0.00% | 99.76% | 99.76% | — | — | 0 | — | — | 15m ago |
| [YiAPI](https://lmspeed.net/provider/yiapi-ai) | 0.00% | 23.64% | — | — | — | — | 0 | — | — | 13m ago |
| [YSQD CLI Proxy](https://lmspeed.net/provider/ysqd-cli-proxy) | 0.00% | 0.00% | 17.59% | 17.59% | — | — | 0 | — | — | 20m ago |
| [Yuan API](https://lmspeed.net/provider/yuan-api) | 0.00% | 0.00% | 99.78% | 99.78% | — | — | 0 | — | — | 19m ago |
| [Your API](https://lmspeed.net/provider/yunrapi.cn) | 0.00% | 57.88% | 99.62% | 99.62% | — | — | 0 | — | — | 8m ago |
| [云智API](https://lmspeed.net/provider/yunzhiapi-cn) | 0.00% | 32.83% | 91.72% | 91.72% | — | — | 0 | — | — | 20m ago |
| [Sub2API](https://lmspeed.net/provider/yuzheng-me) | 0.00% | 0.00% | 99.77% | 99.77% | — | — | 0 | — | — | 15m ago |
| [ZetaTechs API](https://lmspeed.net/provider/zetatechs-api) | 0.00% | 0.00% | 99.17% | 99.17% | — | — | 0 | — | — | 10m ago |
| [中软 VO (HF Space)](https://lmspeed.net/provider/zhongruan-vo-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [Zone Veloera](https://lmspeed.net/provider/zone-veloera) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 8m ago |
| [左大臣](https://lmspeed.net/provider/zuodachen-zdc-mom) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 16m ago |
| [国信新网](https://lmspeed.net/provider/zygf-guoxincloud-cn-1025) | 0.00% | 0.00% | 75.15% | 75.15% | — | — | 0 | — | — | 6m ago |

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
