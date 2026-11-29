# provider-health

Historical health records for [LMSpeed](https://lmspeed.net) providers.

Healthchecks older than 35 days are moved out of the live database and archived into this repo once a day by [`archive.yml`](.github/workflows/archive.yml).

## Status

**728 providers** — 247 🟢 operational · 101 🟡 degraded · 378 🔴 down · 2 ⚫ unknown

_Updated 2026-11-29 11:41 UTC. 7d/30d come from `provider_healthchecks`; 1y and all-time combine archived `history/` entries with unarchived rows in the live DB._

## Metrics

- **7d / 30d / 1y / All-time uptime** — rolling-window uptime = `ok checks ÷ total checks` over the window.
- **p95 (7d)** — 95th-percentile latency of successful checks in the last 7 days. More representative than avg for tail-sensitive workloads, where a few slow requests dominate user-perceived latency.
- **Trend** — `7d avg latency ÷ 30d avg latency`. `↑ 1.30x` means the last week is ~30% slower than the trailing month; `↓` means faster; `→` is within ±5%. Catches regressions that uptime hides.
- **Incidents (30d)** — consecutive fail runs over the last 30 days. Same 99% uptime can be "1 big outage" vs "50 flakes" — incident count tells you which.
- **MTTR** — mean time to recovery = average fail-run duration (first fail → last fail of a run). Complements incident count from a reliability-engineering angle: low count + long MTTR means rare but severe, high count + short MTTR means flaky.
- **Last incident** — timestamp of the most recent fail-run start. Quickly distinguishes "just broke" from "stable for a month".

<details open>
<summary><strong>🟢 Operational (247)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [PawsAI](https://lmspeed.net/provider/ai-furry-edu-gr) | 100.00% | 98.90% | 99.34% | 99.34% | — | ↑ 1.09x | 0 | — | — | 22m ago |
| [Huainova 公益站](https://lmspeed.net/provider/ai-huaibao-top) | 100.00% | 99.84% | 99.08% | 99.08% | — | → 1.02x | 0 | — | — | 24m ago |
| [云飞 AI](https://lmspeed.net/provider/ai-yunfei-best) | 100.00% | 99.69% | 98.56% | 98.56% | — | → 1.05x | 0 | — | — | 26m ago |
| [AIHubMix](https://lmspeed.net/provider/aihubmix-com) | 100.00% | 99.82% | 99.98% | 99.98% | — | ↑ 1.15x | 0 | — | — | 16m ago |
| [KJK API](https://lmspeed.net/provider/api-865199-xyz) | 100.00% | 99.69% | 31.33% | 31.33% | — | ↑ 1.12x | 0 | — | — | 25m ago |
| [AI Wave](https://lmspeed.net/provider/api-ai-wave-org) | 100.00% | 99.74% | 99.85% | 99.85% | — | ↑ 1.14x | 0 | — | — | 15m ago |
| [ETOS API](https://lmspeed.net/provider/api-ericterminal-com) | 100.00% | 99.59% | 97.57% | 97.57% | — | → 0.98x | 0 | — | — | 29m ago |
| [Lumi API](https://lmspeed.net/provider/api-heang-top) | 100.00% | 99.81% | 99.61% | 99.61% | — | ↓ 0.92x | 0 | — | — | 23m ago |
| [乐天图书馆](https://lmspeed.net/provider/api-lotte-library-top) | 100.00% | 99.62% | 84.58% | 84.58% | — | → 1.01x | 0 | — | — | 28m ago |
| [wuer的api站](https://lmspeed.net/provider/api-minewuer-com) | 100.00% | 99.73% | 39.40% | 39.40% | — | → 1.00x | 0 | — | — | 23m ago |
| [Mitchll-API](https://lmspeed.net/provider/api-mitchll-com) | 100.00% | 99.81% | 100.00% | 100.00% | — | → 1.04x | 0 | — | — | 24m ago |
| [N1N](https://lmspeed.net/provider/api-n1n-ai) | 100.00% | 99.59% | 93.26% | 93.26% | — | ↓ 0.82x | 0 | — | — | 28m ago |
| [NUWA](https://lmspeed.net/provider/api-nuwaapi-com) | 100.00% | 99.88% | 98.83% | 98.83% | — | ↓ 0.93x | 0 | — | — | 26m ago |
| [OfoxAI](https://lmspeed.net/provider/api-ofox-ai) | 100.00% | 99.85% | 99.86% | 99.86% | — | ↓ 0.94x | 0 | — | — | 27m ago |
| [Sunskii](https://lmspeed.net/provider/api-sunskii-com) | 100.00% | 99.65% | 99.85% | 99.85% | — | ↑ 1.44x | 0 | — | — | 23m ago |
| [SwifllyLLM](https://lmspeed.net/provider/api-swiflly-com) | 100.00% | 99.62% | 77.97% | 77.97% | — | ↓ 0.89x | 0 | — | — | 28m ago |
| [向量引擎](https://lmspeed.net/provider/api-vectorengine-ai) | 100.00% | 99.70% | 54.70% | 54.70% | — | ↓ 0.83x | 0 | — | — | 29m ago |
| [binaryYuki](https://lmspeed.net/provider/binaryyuki) | 100.00% | 99.55% | 99.49% | 99.49% | — | ↓ 0.90x | 0 | — | — | 3m ago |
| [头顶冒火](https://lmspeed.net/provider/burn-hair) | 100.00% | 99.82% | 99.90% | 99.90% | — | → 1.01x | 0 | — | — | 16m ago |
| [Chutes](https://lmspeed.net/provider/chutes) | 100.00% | 99.86% | 99.65% | 99.65% | — | → 0.99x | 0 | — | — | 2m ago |
| [Codex Proxy](https://lmspeed.net/provider/codex-miaomiaocode-com) | 100.00% | 99.42% | 97.80% | 97.80% | — | ↑ 1.13x | 0 | — | — | 26m ago |
| [IllSky CPA](https://lmspeed.net/provider/cpa-illsky-com) | 100.00% | 99.46% | 74.74% | 74.74% | — | → 1.00x | 0 | — | — | 25m ago |
| [Zhetoo CPA API](https://lmspeed.net/provider/cpa-zhetoo-com) | 100.00% | 95.55% | 99.25% | 99.25% | — | → 0.98x | 0 | — | — | 24m ago |
| [Elysiver API](https://lmspeed.net/provider/elysiver-api) | 100.00% | 97.75% | 22.80% | 22.80% | — | ↑ 1.25x | 0 | — | — | 29m ago |
| [FreeModel](https://lmspeed.net/provider/freemodel) | 100.00% | 99.73% | 100.00% | 100.00% | — | ↑ 1.19x | 0 | — | — | 22m ago |
| [Fusecode](https://lmspeed.net/provider/fusecode) | 100.00% | 99.80% | 99.48% | 99.48% | — | ↑ 1.26x | 0 | — | — | 22m ago |
| [Groq](https://lmspeed.net/provider/groq) | 100.00% | 99.71% | 76.97% | 76.97% | — | ↑ 1.10x | 0 | — | — | 15m ago |
| [Ciallo 公益站](https://lmspeed.net/provider/ioll-pp-ua) | 100.00% | 99.54% | 98.88% | 98.88% | — | ↑ 1.31x | 0 | — | — | 24m ago |
| [Joverna](https://lmspeed.net/provider/jiuuij-de5-net) | 100.00% | 99.81% | 89.89% | 89.89% | — | → 1.01x | 0 | — | — | 24m ago |
| [KFCV50](https://lmspeed.net/provider/kfcv50) | 100.00% | 99.58% | 99.90% | 99.90% | — | → 1.00x | 0 | — | — | 2m ago |
| [Kilo](https://lmspeed.net/provider/kilo-ai) | 100.00% | 99.50% | 43.48% | 43.48% | — | ↓ 0.81x | 0 | — | — | 27m ago |
| [Koyeb Ollama Proxy](https://lmspeed.net/provider/koyeb-ollama-proxy) | 100.00% | 99.89% | 99.64% | 99.64% | — | → 0.98x | 0 | — | — | 2m ago |
| [RenRen API](https://lmspeed.net/provider/llm-whitedream-top) | 100.00% | 98.88% | 96.94% | 96.94% | — | ↑ 1.23x | 0 | — | — | 26m ago |
| [慕鸢の公益站](https://lmspeed.net/provider/newapi-linuxdo-edu-rs) | 100.00% | 96.15% | 98.59% | 98.59% | — | → 1.00x | 0 | — | — | 24m ago |
| [Murycarry API](https://lmspeed.net/provider/newapi-murycarry-asia) | 100.00% | 99.69% | 0.00% | 0.00% | — | ↑ 1.22x | 0 | — | — | 23m ago |
| [OminiGen](https://lmspeed.net/provider/ominigen) | 100.00% | 99.77% | 28.78% | 28.78% | — | → 1.00x | 0 | — | — | 26m ago |
| [OpenRouter](https://lmspeed.net/provider/openrouter) | 100.00% | 99.79% | 99.97% | 99.97% | — | ↑ 1.05x | 0 | — | — | 2m ago |
| [Embedding](https://lmspeed.net/provider/router-tumuer-me) | 100.00% | 99.96% | 100.00% | 100.00% | — | ↑ 1.10x | 0 | — | — | 24m ago |
| [Sub2API](https://lmspeed.net/provider/s2a-865199-xyz) | 100.00% | 99.85% | 99.97% | 99.97% | — | ↑ 1.10x | 0 | — | — | 25m ago |
| [QuicklyAPI](https://lmspeed.net/provider/sub-jlypx-de) | 100.00% | 99.81% | 99.30% | 99.30% | — | ↓ 0.94x | 0 | — | — | 27m ago |
| [MKE AI](https://lmspeed.net/provider/tb-api-mkeai-com) | 100.00% | 99.58% | 99.49% | 99.49% | — | → 0.99x | 0 | — | — | 2m ago |
| [UU API](https://lmspeed.net/provider/uuapi-net) | 100.00% | 99.76% | — | — | — | → 1.02x | 0 | — | — | 22m ago |
| [小辣椒](https://lmspeed.net/provider/yyds-215-im) | 100.00% | 99.88% | 98.78% | 98.78% | — | ↑ 1.12x | 0 | — | — | 26m ago |
| [SanShui API](https://lmspeed.net/provider/sanshui-api) | 99.85% | 99.62% | 95.68% | 95.68% | — | ↑ 1.12x | 0 | — | — | 3m ago |
| [天絮 API](https://lmspeed.net/provider/tianxu-api) | 99.85% | 99.83% | 96.43% | 96.43% | — | ↓ 0.93x | 0 | — | — | 3m ago |
| [UniAPI](https://lmspeed.net/provider/uniai) | 99.85% | 99.72% | 99.81% | 99.81% | — | → 0.96x | 0 | — | — | 3m ago |
| [xAI](https://lmspeed.net/provider/xai) | 99.85% | 99.79% | 23.13% | 23.13% | — | → 1.02x | 0 | — | — | 3m ago |
| [小波 API](https://lmspeed.net/provider/xiaobo-api) | 99.84% | 99.37% | 99.92% | 99.92% | — | ↑ 1.13x | 0 | — | — | 2m ago |
| [Sisuo API](https://lmspeed.net/provider/sisuo-new-api) | 99.84% | 99.68% | 99.58% | 99.58% | — | → 1.03x | 0 | — | — | 2m ago |
| [X666 API](https://lmspeed.net/provider/x666-me) | 99.83% | 99.68% | 99.87% | 99.87% | — | → 1.03x | 0 | — | — | 1m ago |
| [Your API](https://lmspeed.net/provider/yunrapi.cn) | 99.83% | 99.68% | 99.62% | 99.62% | — | → 0.97x | 0 | — | — | 1m ago |
| [OAPI UK](https://lmspeed.net/provider/oapi-uk) | 99.82% | 99.75% | 99.95% | 99.95% | — | ↑ 1.08x | 0 | — | — | 15m ago |
| [Zhongzhuan Chat](https://lmspeed.net/provider/api-zhongzhuan-chat) | 99.81% | 99.63% | 99.34% | 99.34% | — | → 0.97x | 0 | — | — | 15m ago |
| [Feiyametta HF Space](https://lmspeed.net/provider/feiyametta-hf-space) | 99.81% | 99.63% | 99.77% | 99.77% | — | → 1.03x | 0 | — | — | 15m ago |
| [Ngrok Proxy](https://lmspeed.net/provider/ngrok-proxy) | 99.81% | 99.89% | 88.17% | 88.17% | — | → 1.04x | 0 | — | — | 15m ago |
| [OpenCode](https://lmspeed.net/provider/opencode-ai) | 99.80% | 99.40% | 5.16% | 5.16% | — | → 0.98x | 0 | — | — | 29m ago |
| [Shiyucheng API](https://lmspeed.net/provider/shiyucheng-api) | 99.80% | 99.78% | 25.33% | 25.33% | — | ↑ 1.28x | 0 | — | — | 29m ago |
| [哈基米API站](https://lmspeed.net/provider/api-gemai-cc) | 99.79% | 99.47% | 57.00% | 57.00% | — | ↑ 1.25x | 0 | — | — | 29m ago |
| [钱多多 API](https://lmspeed.net/provider/api2-aigcbest-top) | 99.79% | 99.66% | 65.57% | 65.57% | — | ↑ 1.21x | 0 | — | — | 28m ago |
| [PackyCode](https://lmspeed.net/provider/codex-api-packycode-com) | 99.79% | 99.92% | 99.09% | 99.09% | — | → 1.05x | 0 | — | — | 29m ago |
| [Google Gemini API](https://lmspeed.net/provider/google-gemini-api) | 99.79% | 99.55% | 2.34% | 2.34% | — | → 0.95x | 0 | — | — | 28m ago |
| [GRSAI API](https://lmspeed.net/provider/grsai-api) | 99.79% | 99.81% | 30.20% | 30.20% | — | ↑ 1.26x | 0 | — | — | 29m ago |
| [新生智码工坊](https://lmspeed.net/provider/apiport-cc-cd) | 99.79% | 99.62% | 99.61% | 99.61% | — | ↑ 1.12x | 0 | — | — | 28m ago |
| [KZW API](https://lmspeed.net/provider/newapi-kzwbelieve-top) | 99.79% | 99.66% | 99.31% | 99.31% | — | → 0.97x | 0 | — | — | 27m ago |
| [哈基米公益站](https://lmspeed.net/provider/ai-td-ee) | 99.79% | 99.81% | 97.03% | 97.03% | — | ↑ 1.10x | 0 | — | — | 27m ago |
| [0CHAT](https://lmspeed.net/provider/api-0chat-vip) | 99.79% | 99.58% | 96.69% | 96.69% | — | → 1.01x | 0 | — | — | 27m ago |
| [Ollama](https://lmspeed.net/provider/ollama-com) | 99.79% | 99.70% | 92.20% | 92.20% | — | ↑ 1.10x | 0 | — | — | 27m ago |
| [Smz Ai](https://lmspeed.net/provider/smz6-com) | 99.79% | 99.81% | 98.47% | 98.47% | — | → 0.99x | 0 | — | — | 26m ago |
| [E-larex's AI Proxy](https://lmspeed.net/provider/ai-e-larex-com) | 99.79% | 99.85% | 98.81% | 98.81% | — | ↓ 0.93x | 0 | — | — | 26m ago |
| [Supabase AI Proxy](https://lmspeed.net/provider/supabase-ai-proxy) | 99.79% | 99.88% | 29.98% | 29.98% | — | → 0.96x | 0 | — | — | 26m ago |
| [MapleLeaf API](https://lmspeed.net/provider/ai-071129-xyz) | 99.79% | 99.65% | 95.85% | 95.85% | — | ↑ 1.07x | 0 | — | — | 26m ago |
| [无限智能](https://lmspeed.net/provider/ai-oneinfinityai-com) | 99.79% | 99.77% | 99.87% | 99.87% | — | ↑ 1.35x | 0 | — | — | 25m ago |
| [DreamChatBot](https://lmspeed.net/provider/dreamchatbot-top) | 99.79% | 99.65% | 98.43% | 98.43% | — | ↑ 1.13x | 0 | — | — | 25m ago |
| [AI发财网](https://lmspeed.net/provider/ai-facai-cloudns-org) | 99.78% | 99.54% | 96.89% | 96.89% | — | ↑ 1.17x | 0 | — | — | 24m ago |
| [Kunkunout API](https://lmspeed.net/provider/api-kunkunout-cn) | 99.78% | 98.69% | 92.56% | 92.56% | — | → 0.98x | 0 | — | — | 25m ago |
| [Omini Api](https://lmspeed.net/provider/api-ominiapi-top) | 99.78% | 99.73% | 99.51% | 99.51% | — | ↑ 1.08x | 0 | — | — | 24m ago |
| [CLIPROXYAPI](https://lmspeed.net/provider/cpa-tongxin-de) | 99.78% | 99.50% | 14.21% | 14.21% | — | ↑ 1.06x | 0 | — | — | 25m ago |
| [TokenFlux](https://lmspeed.net/provider/tokenflux-cloud) | 99.78% | 99.46% | 99.34% | 99.34% | — | → 1.02x | 0 | — | — | 25m ago |
| [ArkAPI (Wind Hub)](https://lmspeed.net/provider/windhub-cc) | 99.78% | 99.77% | 97.35% | 97.35% | — | ↓ 0.88x | 0 | — | — | 24m ago |
| [Aitoke](https://lmspeed.net/provider/www-aitoke-top) | 99.78% | 98.18% | 98.04% | 98.04% | — | ↑ 1.19x | 0 | — | — | 25m ago |
| [Completions](https://lmspeed.net/provider/www-completions-me) | 99.78% | 99.81% | 0.69% | 0.69% | — | → 1.04x | 0 | — | — | 25m ago |
| [Lemon API](https://lmspeed.net/provider/justdoitme-me) | 99.78% | 98.45% | 0.00% | 0.00% | — | ↑ 1.28x | 0 | — | — | 24m ago |
| [SoraApi](https://lmspeed.net/provider/api-67-si) | 99.78% | 99.69% | 99.33% | 99.33% | — | ↑ 1.15x | 0 | — | — | 24m ago |
| [Kauboo API](https://lmspeed.net/provider/proxy-kauboo-com) | 99.78% | 99.69% | 0.00% | 0.00% | — | → 0.96x | 0 | — | — | 23m ago |
| [FluAPI](https://lmspeed.net/provider/www-fluapi-com) | 99.78% | 99.49% | 99.97% | 99.97% | — | ↓ 0.95x | 0 | — | — | 23m ago |
| [草丛GPT中转站](https://lmspeed.net/provider/ai-adbog-com) | 99.78% | 99.38% | 73.96% | 73.96% | — | ↓ 0.91x | 0 | — | — | 23m ago |
| [Smart API](https://lmspeed.net/provider/ai-smartall-cloud) | 99.78% | 99.84% | 99.97% | 99.97% | — | → 1.01x | 0 | — | — | 23m ago |
| [霁风的小圈](https://lmspeed.net/provider/cpa-2006038-xyz) | 99.78% | 99.73% | 16.67% | 16.67% | — | ↓ 0.93x | 0 | — | — | 23m ago |
| [ABC Relay](https://lmspeed.net/provider/www-abcrelay-com) | 99.78% | 99.53% | 99.86% | 99.86% | — | → 1.02x | 0 | — | — | 23m ago |
| [Liunew API](https://lmspeed.net/provider/688-qzz-io) | 99.78% | 99.37% | 99.45% | 99.45% | — | ↑ 1.11x | 0 | — | — | 23m ago |
| [NowCoding AI](https://lmspeed.net/provider/nowcoding-ai) | 99.78% | 99.37% | 99.85% | 99.85% | — | ↑ 1.11x | 0 | — | — | 23m ago |
| [9527 API](https://lmspeed.net/provider/9527code-com) | 99.78% | 99.45% | 99.61% | 99.61% | — | → 0.99x | 0 | — | — | 22m ago |
| [Maolao API](https://lmspeed.net/provider/maolaoapi-com) | 99.78% | 99.84% | 100.00% | 100.00% | — | → 0.95x | 0 | — | — | 22m ago |
| [Mentoe API](https://lmspeed.net/provider/www-mentoe-com) | 99.78% | 98.24% | 76.63% | 76.63% | — | → 0.95x | 0 | — | — | 22m ago |
| [Water255 API](https://lmspeed.net/provider/api-water255-top) | 99.78% | 99.37% | 100.00% | 100.00% | — | ↑ 1.11x | 0 | — | — | 22m ago |
| [灵算](https://lmspeed.net/provider/lingsuan-top) | 99.78% | 99.57% | — | — | — | ↑ 1.15x | 0 | — | — | 22m ago |
| [Tokeness.io](https://lmspeed.net/provider/tokeness-cn) | 99.78% | 99.80% | 99.66% | 99.66% | — | ↓ 0.87x | 0 | — | — | 22m ago |
| [APIMart](https://lmspeed.net/provider/apimart) | 99.78% | 99.84% | — | — | — | ↑ 1.06x | 0 | — | — | 22m ago |
| [MHOO API](https://lmspeed.net/provider/mhoo-api) | 99.77% | 99.65% | — | — | — | ↑ 1.08x | 0 | — | — | 20m ago |
| [ApolloHub](https://lmspeed.net/provider/apollohub) | 99.77% | 99.55% | — | — | — | → 0.99x | 0 | — | — | 19m ago |
| [Sidrune AI Global](https://lmspeed.net/provider/sidrune-ai-global) | 99.77% | 99.88% | — | — | — | → 1.03x | 0 | — | — | 19m ago |
| [丸美小沐写作](https://lmspeed.net/provider/wanmei-xiaomu-xiezuo) | 99.71% | 99.22% | 93.42% | 93.42% | — | ↑ 1.23x | 0 | — | — | 4m ago |
| [Huawei Cloud](https://lmspeed.net/provider/huawei-modelarts) | 99.70% | 99.07% | 17.47% | 17.47% | — | ↓ 0.95x | 0 | — | — | 3m ago |
| [KKSJ-AI](https://lmspeed.net/provider/kksj-ai) | 99.70% | 99.72% | 99.92% | 99.92% | — | → 1.00x | 0 | — | — | 3m ago |
| [DuckDuck API](https://lmspeed.net/provider/duckduck-api) | 99.69% | 98.81% | 99.74% | 99.74% | — | → 0.98x | 0 | — | — | 3m ago |
| [QWQ Chat API](https://lmspeed.net/provider/qwq-chat-api) | 99.69% | 99.83% | 44.95% | 44.95% | — | ↑ 1.18x | 0 | — | — | 3m ago |
| [Yuegle](https://lmspeed.net/provider/yuegle) | 99.69% | 99.65% | 99.90% | 99.90% | — | → 0.98x | 0 | — | — | 3m ago |
| [Gpt API](https://lmspeed.net/provider/gpt-api) | 99.69% | 99.65% | 99.96% | 99.96% | — | → 0.96x | 0 | — | — | 2m ago |
| [GitHub Models](https://lmspeed.net/provider/github-models) | 99.68% | 99.44% | 98.00% | 98.00% | — | ↓ 0.95x | 0 | — | — | 2m ago |
| [AI Tools](https://lmspeed.net/provider/platform-aitools-cfd) | 99.67% | 96.07% | 76.88% | 76.88% | — | ↑ 1.15x | 0 | — | — | 2m ago |
| [智谱 AI](https://lmspeed.net/provider/zhipu-ai) | 99.67% | 99.54% | 100.00% | 100.00% | — | ↓ 0.94x | 0 | — | — | 2m ago |
| [ZEN-AI VIP](https://lmspeed.net/provider/vip-zen-ai-top) | 99.66% | 99.71% | 99.84% | 99.84% | — | → 1.00x | 0 | — | — | 1m ago |
| [OhMyGPT](https://lmspeed.net/provider/www-ohmygpt-com) | 99.66% | 99.18% | 76.89% | 76.89% | — | ↓ 0.94x | 0 | — | — | 1m ago |
| [20230621 API](https://lmspeed.net/provider/20230621-xyz) | 99.64% | 99.64% | 63.31% | 63.31% | — | → 1.02x | 0 | — | — | 15m ago |
| [火山引擎](https://lmspeed.net/provider/volcengine) | 99.63% | 98.62% | 85.28% | 85.28% | — | ↓ 0.85x | 0 | — | — | 15m ago |
| [GPT Load (Shiho)](https://lmspeed.net/provider/gpt-load-shiho-top) | 99.63% | 99.78% | 99.48% | 99.48% | — | ↑ 1.08x | 0 | — | — | 15m ago |
| [云AI](https://lmspeed.net/provider/new-yunai-link) | 99.63% | 89.17% | 99.26% | 99.26% | — | → 1.02x | 0 | — | — | 15m ago |
| [Mistral AI](https://lmspeed.net/provider/mistral-ai-api) | 99.63% | 99.85% | 99.87% | 99.87% | — | ↑ 1.06x | 0 | — | — | 15m ago |
| [NewCLI Code API](https://lmspeed.net/provider/code-newcli-com) | 99.60% | 34.97% | 0.00% | 0.00% | — | → 1.04x | 0 | — | — | 29m ago |
| [ZenMux](https://lmspeed.net/provider/zenmux-ai) | 99.60% | 99.63% | 99.67% | 99.67% | — | → 1.02x | 0 | — | — | 29m ago |
| [SMLC666 API](https://lmspeed.net/provider/api-smlc666-top) | 99.59% | 99.77% | 50.15% | 50.15% | — | → 0.96x | 0 | — | — | 29m ago |
| [鲨鱼魔法](https://lmspeed.net/provider/openai-sharkmagic-top) | 99.59% | 99.70% | 96.32% | 96.32% | — | ↑ 1.20x | 0 | — | — | 29m ago |
| [A3](https://lmspeed.net/provider/a3-awsl-app) | 99.59% | 99.70% | 98.73% | 98.73% | — | → 0.97x | 0 | — | — | 28m ago |
| [Immersive Translate](https://lmspeed.net/provider/aigw1-immersivetranslate-com) | 99.59% | 99.62% | 27.04% | 27.04% | — | ↓ 0.92x | 0 | — | — | 28m ago |
| [Isley](https://lmspeed.net/provider/proxy-isley-org) | 99.59% | 99.77% | 63.68% | 63.68% | — | → 0.98x | 0 | — | — | 28m ago |
| [CatClaw API](https://lmspeed.net/provider/www-catclawai-top) | 99.59% | 99.59% | 98.88% | 98.88% | — | → 1.01x | 0 | — | — | 28m ago |
| [GPT Load (PP.UA)](https://lmspeed.net/provider/20230621-pp-ua) | 99.58% | 99.28% | 94.26% | 94.26% | — | → 1.05x | 0 | — | — | 27m ago |
| [Hajimi API](https://lmspeed.net/provider/hajimi) | 99.58% | 99.58% | 91.09% | 91.09% | — | ↓ 0.92x | 0 | — | — | 27m ago |
| [Nova AI](https://lmspeed.net/provider/once-novai-su) | 99.58% | 99.40% | 81.53% | 81.53% | — | ↑ 4.34x | 0 | — | — | 28m ago |
| [小天公益站](https://lmspeed.net/provider/new-api-xt-url-com) | 99.58% | 99.51% | 98.38% | 98.38% | — | → 1.00x | 0 | — | — | 27m ago |
| [紫脑喵](https://lmspeed.net/provider/newapi-aisonnet-org) | 99.58% | 99.51% | 99.89% | 99.89% | — | ↑ 1.07x | 0 | — | — | 27m ago |
| [Yunchu API](https://lmspeed.net/provider/api-qiulingyan-top) | 99.58% | 99.54% | 98.16% | 98.16% | — | ↑ 1.07x | 0 | — | — | 27m ago |
| [APIPool](https://lmspeed.net/provider/apipool) | 99.58% | 99.47% | 99.83% | 99.83% | — | ↓ 0.90x | 0 | — | — | 27m ago |
| [Good HIDNS](https://lmspeed.net/provider/good-hidns) | 99.58% | 98.82% | 98.66% | 98.66% | — | ↓ 0.95x | 0 | — | — | 27m ago |
| [My Claude Code](https://lmspeed.net/provider/my-claude-code) | 99.58% | 99.58% | 56.85% | 56.85% | — | ↓ 0.88x | 0 | — | — | 27m ago |
| [MyDamoxing](https://lmspeed.net/provider/mydamoxing-cn) | 99.58% | 99.16% | 91.87% | 91.87% | — | ↓ 0.79x | 0 | — | — | 27m ago |
| [PoloAPI](https://lmspeed.net/provider/poloai-top) | 99.58% | 99.43% | 99.95% | 99.95% | — | → 1.00x | 0 | — | — | 27m ago |
| [Vercel AI Gateway](https://lmspeed.net/provider/vercel-ai-gateway) | 99.58% | 99.85% | 76.90% | 76.90% | — | → 0.96x | 0 | — | — | 27m ago |
| [Chlink API](https://lmspeed.net/provider/api-chlink-de5-net) | 99.58% | 99.50% | 98.11% | 98.11% | — | → 1.04x | 0 | — | — | 26m ago |
| [VoAPI公益站](https://lmspeed.net/provider/demo-voapi-top) | 99.58% | 99.77% | 98.81% | 98.81% | — | → 1.02x | 0 | — | — | 26m ago |
| [性价比API](https://lmspeed.net/provider/xingjiabiapi-org) | 99.58% | 98.97% | 99.76% | 99.76% | — | → 0.95x | 0 | — | — | 26m ago |
| [Piaochong](https://lmspeed.net/provider/api-piaochong-us-ci) | 99.57% | 98.96% | 43.99% | 43.99% | — | ↑ 1.41x | 0 | — | — | 26m ago |
| [AI派](https://lmspeed.net/provider/api-aipaibox-com) | 99.57% | 99.19% | 99.74% | 99.74% | — | → 1.04x | 0 | — | — | 26m ago |
| [VVCode](https://lmspeed.net/provider/vvcode-top) | 99.57% | 99.62% | 98.37% | 98.37% | — | ↑ 1.32x | 0 | — | — | 26m ago |
| [EasyMore](https://lmspeed.net/provider/ai-easymoreapi-com) | 99.57% | 99.23% | 97.00% | 97.00% | — | ↑ 3.94x | 0 | — | — | 25m ago |
| [PICO API](https://lmspeed.net/provider/pico-api) | 99.57% | 99.85% | 97.87% | 97.87% | — | ↑ 1.18x | 0 | — | — | 25m ago |
| [XShuLab Sub2API](https://lmspeed.net/provider/xshulab-sub2api) | 99.57% | 92.25% | 97.10% | 97.10% | — | → 0.99x | 0 | — | — | 25m ago |
| [331112 AI](https://lmspeed.net/provider/ai-331112-xyz) | 99.57% | 99.42% | 97.07% | 97.07% | — | → 1.05x | 0 | — | — | 24m ago |
| [6655 翻译小站](https://lmspeed.net/provider/translate-api-6655-pp-ua) | 99.57% | 99.65% | 100.00% | 100.00% | — | ↑ 1.16x | 0 | — | — | 24m ago |
| [APIKEY 公益站](https://lmspeed.net/provider/welfare-apikey-cc) | 99.57% | 99.61% | 25.49% | 25.49% | — | ↑ 1.14x | 0 | — | — | 24m ago |
| [帆软](https://lmspeed.net/provider/fanruan) | 99.57% | 98.77% | 68.59% | 68.59% | — | ↑ 1.10x | 0 | — | — | 4m ago |
| [Tencent](https://lmspeed.net/provider/tencent) | 99.57% | 99.49% | 99.98% | 99.98% | — | ↓ 0.88x | 0 | — | — | 4m ago |
| [讯飞星火](https://lmspeed.net/provider/iflytek-spark) | 99.57% | 99.56% | 98.78% | 98.78% | — | → 1.02x | 0 | — | — | 4m ago |
| [Koyeb AI Gateway](https://lmspeed.net/provider/new-api-koyeb-app) | 99.56% | 99.14% | 98.56% | 98.56% | — | ↓ 0.86x | 0 | — | — | 24m ago |
| [Aiberm](https://lmspeed.net/provider/aiberm-com) | 99.56% | 99.69% | 99.95% | 99.95% | — | ↑ 1.10x | 0 | — | — | 23m ago |
| [IKunCode](https://lmspeed.net/provider/api-ikuncode-cc) | 99.56% | 99.73% | 99.98% | 99.98% | — | ↑ 1.16x | 0 | — | — | 23m ago |
| [MyWebUI API](https://lmspeed.net/provider/api-mywebui-com) | 99.56% | 98.12% | 93.54% | 93.54% | — | ↑ 1.13x | 0 | — | — | 23m ago |
| [Wzjself API](https://lmspeed.net/provider/api-wzjself-org) | 99.56% | 99.77% | 0.00% | 0.00% | — | → 0.99x | 0 | — | — | 23m ago |
| [DeepKey API](https://lmspeed.net/provider/deepkey-top) | 99.56% | 99.61% | 99.92% | 99.92% | — | ↑ 1.09x | 0 | — | — | 23m ago |
| [Dapicloud API](https://lmspeed.net/provider/dapicloud-com) | 99.56% | 99.61% | 99.85% | 99.85% | — | ↓ 0.95x | 0 | — | — | 22m ago |
| [LinkAi](https://lmspeed.net/provider/linkai-shop) | 99.55% | 99.65% | — | — | — | ↑ 1.06x | 0 | — | — | 22m ago |
| [AkashChat API](https://lmspeed.net/provider/akashchat-api) | 99.54% | 99.44% | 97.98% | 97.98% | — | ↑ 1.12x | 0 | — | — | 3m ago |
| [GPT Proto](https://lmspeed.net/provider/gpt-proto) | 99.53% | 99.58% | 99.73% | 99.73% | — | ↑ 1.09x | 0 | — | — | 2m ago |
| [RinkoAI](https://lmspeed.net/provider/rinkoai-com) | 99.51% | 99.15% | 98.94% | 98.94% | — | → 1.03x | 0 | — | — | 2m ago |
| [TBAI API](https://lmspeed.net/provider/tbai-api) | 99.51% | 99.40% | 5.08% | 5.08% | — | ↑ 1.35x | 0 | — | — | 2m ago |
| [YUNWU API](https://lmspeed.net/provider/yunwu-ai) | 99.49% | 99.39% | 99.77% | 99.77% | — | ↑ 1.15x | 0 | — | — | 1m ago |
| [AI98](https://lmspeed.net/provider/ai98-vip) | 99.45% | 99.16% | 80.20% | 80.20% | — | ↑ 1.30x | 0 | — | — | 15m ago |
| [BytesBoost](https://lmspeed.net/provider/bytesboost) | 99.41% | 99.31% | 75.23% | 75.23% | — | ↓ 0.83x | 0 | — | — | 3m ago |
| [毫秒API](https://lmspeed.net/provider/haomiao-api) | 99.40% | 96.47% | 99.65% | 99.65% | — | ↑ 1.23x | 0 | — | — | 3m ago |
| [老张API](https://lmspeed.net/provider/laozhang-api) | 99.40% | 99.17% | 99.62% | 99.62% | — | ↑ 1.12x | 0 | — | — | 3m ago |
| [速创API](https://lmspeed.net/provider/suchuang) | 99.40% | 99.14% | 49.74% | 49.74% | — | ↑ 1.28x | 0 | — | — | 3m ago |
| [Cerebras](https://lmspeed.net/provider/api-cerebras-ai) | 99.39% | 99.55% | 77.28% | 77.28% | — | → 1.01x | 0 | — | — | 29m ago |
| [CPAPI EU (2)](https://lmspeed.net/provider/cpapi-eu-2) | 99.39% | 99.22% | 99.03% | 99.03% | — | ↑ 1.06x | 0 | — | — | 29m ago |
| [AZ Rix](https://lmspeed.net/provider/az-rix) | 99.38% | 99.48% | 99.74% | 99.74% | — | ↓ 0.89x | 0 | — | — | 3m ago |
| [七牛云](https://lmspeed.net/provider/qiniu-2) | 99.38% | 99.48% | 99.58% | 99.58% | — | → 1.01x | 0 | — | — | 3m ago |
| [TheoremHub API](https://lmspeed.net/provider/theoremhub-api) | 99.38% | 95.71% | 51.42% | 51.42% | — | ↓ 0.59x | 0 | — | — | 3m ago |
| [Huan666 API](https://lmspeed.net/provider/huan666-api) | 99.38% | 99.77% | 24.91% | 24.91% | — | ↑ 1.21x | 0 | — | — | 29m ago |
| [LMProxy](https://lmspeed.net/provider/lmproxy) | 99.38% | 99.40% | 71.79% | 71.79% | — | → 1.03x | 0 | — | — | 28m ago |
| [钠 API](https://lmspeed.net/provider/naapi-cc) | 99.38% | 99.51% | 99.35% | 99.35% | — | ↑ 1.18x | 0 | — | — | 28m ago |
| [MAMMOUTH API](https://lmspeed.net/provider/api-mammouth-ai) | 99.38% | 99.62% | 68.50% | 68.50% | — | → 1.00x | 0 | — | — | 28m ago |
| [R的API小站](https://lmspeed.net/provider/api-xiaor-online) | 99.37% | 98.68% | 83.46% | 83.46% | — | ↑ 1.25x | 0 | — | — | 28m ago |
| [数标标API-FS](https://lmspeed.net/provider/apifs-shubiaobiao-cn) | 99.37% | 99.13% | 90.95% | 90.95% | — | ↑ 1.06x | 0 | — | — | 27m ago |
| [F2API](https://lmspeed.net/provider/api-f2api-com) | 99.37% | 99.66% | 97.00% | 97.00% | — | ↑ 1.08x | 0 | — | — | 27m ago |
| [Kriora](https://lmspeed.net/provider/api-kriora-com) | 99.37% | 99.58% | 99.18% | 99.18% | — | ↓ 0.89x | 0 | — | — | 27m ago |
| [BUZZ](https://lmspeed.net/provider/buzzai-cc) | 99.37% | 99.73% | 77.59% | 77.59% | — | → 1.01x | 0 | — | — | 27m ago |
| [91VIP API](https://lmspeed.net/provider/hcg-pippi-top) | 99.37% | 97.22% | 96.18% | 96.18% | — | ↑ 1.16x | 0 | — | — | 27m ago |
| [VSLLM](https://lmspeed.net/provider/vsllm-com) | 99.37% | 99.47% | 98.90% | 98.90% | — | ↑ 1.20x | 0 | — | — | 27m ago |
| [MonkingAI](https://lmspeed.net/provider/www-monking-ai) | 99.37% | 95.10% | 99.82% | 99.82% | — | → 1.02x | 0 | — | — | 27m ago |
| [SakuraCode](https://lmspeed.net/provider/codex-sakurapy-de) | 99.37% | 99.54% | 26.43% | 26.43% | — | → 1.03x | 0 | — | — | 27m ago |
| [天宫造物](https://lmspeed.net/provider/cpa-tgzw-shop) | 99.37% | 99.62% | 98.96% | 98.96% | — | → 1.03x | 0 | — | — | 27m ago |
| [MMKG](https://lmspeed.net/provider/api-mmkg-cloud) | 99.37% | 99.77% | 98.85% | 98.85% | — | ↑ 1.07x | 0 | — | — | 26m ago |
| [NVIDIA NIM](https://lmspeed.net/provider/nvidia-nim) | 99.36% | 99.44% | 99.91% | 99.91% | — | ↑ 1.09x | 0 | — | — | 2m ago |
| [Zer0by](https://lmspeed.net/provider/ai-1seey-com) | 99.36% | 99.35% | 98.02% | 98.02% | — | → 1.00x | 0 | — | — | 26m ago |
| [蜜音AI](https://lmspeed.net/provider/code-coolyeah-net) | 99.36% | 99.11% | 86.85% | 86.85% | — | → 1.00x | 0 | — | — | 26m ago |
| [XiaMiAPI](https://lmspeed.net/provider/xiamiapi-xyz) | 99.36% | 98.42% | 97.48% | 97.48% | — | ↑ 1.70x | 0 | — | — | 26m ago |
| [Astrdark](https://lmspeed.net/provider/api-astrdark-cyou) | 99.36% | 99.65% | 96.80% | 96.80% | — | ↑ 1.19x | 0 | — | — | 25m ago |
| [贵州大模型云算力 Token](https://lmspeed.net/provider/gpt-agent-cc) | 99.36% | 99.54% | 93.06% | 93.06% | — | ↑ 1.06x | 0 | — | — | 25m ago |
| [GuaiHub](https://lmspeed.net/provider/guaihub) | 99.36% | 99.73% | 99.71% | 99.71% | — | → 0.97x | 0 | — | — | 25m ago |
| [llm-2-api](https://lmspeed.net/provider/llm-2-api-com) | 99.36% | 99.46% | 99.93% | 99.93% | — | → 1.03x | 0 | — | — | 25m ago |
| [Dialagram](https://lmspeed.net/provider/www-dialagram-me) | 99.36% | 99.27% | 3.93% | 3.93% | — | ↑ 1.20x | 0 | — | — | 25m ago |
| [熊猫 API](https://lmspeed.net/provider/api520-pro) | 99.35% | 98.57% | 99.89% | 99.89% | — | ↑ 1.11x | 0 | — | — | 24m ago |
| [星辰·AI](https://lmspeed.net/provider/ai-centos-hk) | 99.35% | 99.65% | 99.95% | 99.95% | — | ↑ 1.10x | 0 | — | — | 24m ago |
| [AIsa](https://lmspeed.net/provider/console-aisa-one) | 99.34% | 99.02% | 99.95% | 99.95% | — | ↓ 0.60x | 0 | — | — | 23m ago |
| [Last API](https://lmspeed.net/provider/last-api-ai) | 99.34% | 99.14% | 99.98% | 99.98% | — | ↑ 1.16x | 0 | — | — | 23m ago |
| [兔子API](https://lmspeed.net/provider/api-tu-zi-com) | 99.34% | 98.98% | 100.00% | 100.00% | — | ↓ 0.23x | 0 | — | — | 23m ago |
| [一点通](https://lmspeed.net/provider/web-01yq888-com) | 99.34% | 99.34% | 99.94% | 99.94% | — | ↑ 1.12x | 0 | — | — | 23m ago |
| [小蓝AI服务站](https://lmspeed.net/provider/www-inroi-shop) | 99.34% | 99.53% | 99.77% | 99.77% | — | ↑ 1.19x | 0 | — | — | 23m ago |
| [180txt API](https://lmspeed.net/provider/180txt-cn) | 99.34% | 99.41% | 99.82% | 99.82% | — | ↓ 0.90x | 0 | — | — | 22m ago |
| [TradingBase API](https://lmspeed.net/provider/gw-stg-tradingbase-ai) | 99.34% | 99.69% | 100.00% | 100.00% | — | ↑ 1.12x | 0 | — | — | 22m ago |
| [Can API](https://lmspeed.net/provider/api-guantou-space) | 99.33% | 99.73% | 98.72% | 98.72% | — | → 0.95x | 0 | — | — | 22m ago |
| [1024x AI](https://lmspeed.net/provider/api-1024x-ai) | 99.33% | 99.37% | 100.00% | 100.00% | — | ↑ 1.17x | 0 | — | — | 22m ago |
| [SophNet](https://lmspeed.net/provider/www-sophnet-com) | 99.32% | 99.25% | 99.92% | 99.92% | — | ↑ 1.14x | 0 | — | — | 1m ago |
| [NovAI](https://lmspeed.net/provider/novai) | 99.32% | 99.64% | — | — | — | ↑ 1.07x | 0 | — | — | 20m ago |
| [Aizex API](https://lmspeed.net/provider/aizex-top) | 99.31% | 99.53% | 99.02% | 99.02% | — | ↑ 1.15x | 0 | — | — | 53s ago |
| [心流](https://lmspeed.net/provider/apis-iflow-cn) | 99.29% | 98.84% | 0.11% | 0.11% | — | → 0.96x | 0 | — | — | 16m ago |
| [丸美小沐](https://lmspeed.net/provider/ai-api-xn-fiqs8s) | 99.28% | 99.49% | 93.57% | 93.57% | — | ↑ 1.25x | 0 | — | — | 4m ago |
| [DeepSeek](https://lmspeed.net/provider/deepseek) | 99.28% | 99.22% | 99.98% | 99.98% | — | ↑ 1.09x | 0 | — | — | 4m ago |
| [GG公益站-云GCLI](https://lmspeed.net/provider/gcli-ggchan-dev) | 99.27% | 99.67% | 98.93% | 98.93% | — | ↑ 1.18x | 0 | — | — | 15m ago |
| [Zhipu Z.ai](https://lmspeed.net/provider/z-ai) | 99.27% | 98.62% | 99.79% | 99.79% | — | → 0.98x | 0 | — | — | 15m ago |
| [专盾Procdn](https://lmspeed.net/provider/procdn) | 99.26% | 99.07% | 0.00% | 0.00% | — | → 1.05x | 0 | — | — | 3m ago |
| [SUFY](https://lmspeed.net/provider/sufy) | 99.26% | 99.45% | 99.60% | 99.60% | — | ↑ 1.15x | 0 | — | — | 3m ago |
| [Atlas Cloud](https://lmspeed.net/provider/api-atlascloud-ai) | 99.26% | 99.20% | 22.30% | 22.30% | — | ↑ 1.12x | 0 | — | — | 15m ago |
| [3173721 API](https://lmspeed.net/provider/3173721-new-api) | 99.19% | 99.55% | 24.43% | 24.43% | — | → 0.96x | 0 | — | — | 29m ago |
| [BestAI API](https://lmspeed.net/provider/api-bestai-cfd) | 99.19% | 38.48% | 0.00% | 0.00% | — | → 1.00x | 0 | — | — | 29m ago |
| [API 额度共享平台](https://lmspeed.net/provider/2c2ch1u11-share-api-0-hf-space) | 99.17% | 99.47% | 74.11% | 74.11% | — | → 1.04x | 0 | — | — | 28m ago |
| [GPTPlus5 API](https://lmspeed.net/provider/gptplus5-api) | 99.17% | 98.91% | 99.88% | 99.88% | — | → 0.98x | 0 | — | — | 28m ago |
| [NanoGPT](https://lmspeed.net/provider/nano-gpt-com) | 99.17% | 99.66% | 69.43% | 69.43% | — | ↓ 0.94x | 0 | — | — | 28m ago |
| [Seamee API](https://lmspeed.net/provider/napi-seaya-link) | 99.17% | 99.06% | 96.88% | 96.88% | — | ↑ 1.18x | 0 | — | — | 28m ago |
| [Only AV](https://lmspeed.net/provider/ai-onlyav-cn) | 99.16% | 98.25% | 97.21% | 97.21% | — | → 1.01x | 0 | — | — | 27m ago |
| [Zeabur](https://lmspeed.net/provider/cli-proxy-api-667-zeabur-app) | 99.16% | 99.47% | 28.39% | 28.39% | — | ↓ 0.85x | 0 | — | — | 27m ago |
| [晴辰云](https://lmspeed.net/provider/gpt-qt-cool) | 99.16% | 90.41% | 99.83% | 99.83% | — | ↑ 1.59x | 0 | — | — | 27m ago |
| [Fucheers](https://lmspeed.net/provider/www-fucheers-top) | 99.16% | 99.39% | 98.74% | 98.74% | — | → 0.95x | 0 | — | — | 27m ago |
| [小爱AI](https://lmspeed.net/provider/xiaoai-plus) | 99.16% | 98.86% | 99.85% | 99.85% | — | ↑ 1.54x | 0 | — | — | 1m ago |
| [Sub2API](https://lmspeed.net/provider/api-243706-xyz) | 99.14% | 99.61% | 99.87% | 99.87% | — | ↑ 1.09x | 0 | — | — | 25m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-luckyx-cn) | 99.14% | 98.50% | 98.16% | 98.16% | — | ↑ 1.22x | 0 | — | — | 25m ago |
| [9Router](https://lmspeed.net/provider/rb6k9jv-9router-com) | 99.14% | 99.58% | 93.73% | 93.73% | — | ↑ 1.18x | 0 | — | — | 25m ago |
| [AI API](https://lmspeed.net/provider/aiapi-exe-xyz) | 99.14% | 99.65% | 99.67% | 99.67% | — | ↑ 1.07x | 0 | — | — | 24m ago |
| [DuckCoding](https://lmspeed.net/provider/www-duckcoding-ai) | 99.13% | 99.42% | 99.67% | 99.67% | — | ↑ 2.00x | 0 | — | — | 23m ago |
| [Compute Token](https://lmspeed.net/provider/computetoken-ai) | 99.12% | 99.69% | 99.94% | 99.94% | — | → 1.00x | 0 | — | — | 23m ago |
| [Sub2API](https://lmspeed.net/provider/api-1475258-xyz) | 99.12% | 99.57% | 100.00% | 100.00% | — | ↑ 1.15x | 0 | — | — | 23m ago |
| [CaMeL AI](https://lmspeed.net/provider/api-kr777-top) | 99.12% | 99.14% | 99.09% | 99.09% | — | → 0.97x | 0 | — | — | 23m ago |
| [Wahoo AI](https://lmspeed.net/provider/api-wahooai-com) | 99.12% | 99.13% | 38.65% | 38.65% | — | ↓ 0.84x | 0 | — | — | 16m ago |
| [ePhone AI](https://lmspeed.net/provider/ephone-ai-2) | 99.12% | 99.21% | 99.75% | 99.75% | — | ↑ 1.12x | 0 | — | — | 3m ago |
| [6345ywz API](https://lmspeed.net/provider/api-6345ywz-cn) | 99.11% | 99.33% | 99.88% | 99.88% | — | → 1.00x | 0 | — | — | 22m ago |
| [GPTGod](https://lmspeed.net/provider/gptgod) | 99.11% | 99.14% | 99.28% | 99.28% | — | ↑ 2.96x | 0 | — | — | 3m ago |
| [A6api](https://lmspeed.net/provider/a6api-com) | 99.11% | 98.23% | — | — | — | ↑ 1.22x | 0 | — | — | 22m ago |
| [Jectora](https://lmspeed.net/provider/jectora) | 99.10% | 99.57% | — | — | — | → 1.03x | 0 | — | — | 20m ago |

</details>

<details open>
<summary><strong>🟡 Degraded (101)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Yun API](https://lmspeed.net/provider/api-zyai-online) | 98.96% | 99.25% | 62.65% | 62.65% | — | ↑ 1.07x | 0 | — | — | 28m ago |
| [PrismAI](https://lmspeed.net/provider/ai-prism-uno) | 98.96% | 99.14% | 98.92% | 98.92% | — | ↑ 1.28x | 0 | — | — | 52s ago |
| [S.A.](https://lmspeed.net/provider/api-komeiji-shiki-top) | 98.95% | 99.32% | 66.50% | 66.50% | — | ↑ 1.08x | 0 | — | — | 27m ago |
| [小水管 API](https://lmspeed.net/provider/edge-pieixan-icu) | 98.95% | 97.26% | 98.24% | 98.24% | — | ↓ 0.90x | 0 | — | — | 27m ago |
| [梦德 API](https://lmspeed.net/provider/new-api-5) | 98.94% | 58.83% | 99.77% | 99.77% | — | ↑ 1.69x | 0 | — | — | 3m ago |
| [TokenPony](https://lmspeed.net/provider/api-tokenpony-cn) | 98.94% | 98.77% | 56.98% | 56.98% | — | → 1.00x | 0 | — | — | 16m ago |
| [Codex API](https://lmspeed.net/provider/codex-ai02-cn) | 98.93% | 99.15% | 100.00% | 100.00% | — | ↑ 3.27x | 0 | — | — | 25m ago |
| [词元流动](https://lmspeed.net/provider/tokenflux-dev) | 98.93% | 99.19% | 99.82% | 99.82% | — | → 1.01x | 0 | — | — | 25m ago |
| [CHSH API](https://lmspeed.net/provider/api-chshapi-cn) | 98.90% | 99.38% | 24.52% | 24.52% | — | ↑ 1.08x | 0 | — | — | 23m ago |
| [Code0 AI](https://lmspeed.net/provider/code0-ai) | 98.90% | 99.18% | 100.00% | 100.00% | — | → 1.04x | 0 | — | — | 23m ago |
| [APIArc](https://lmspeed.net/provider/apiarc) | 98.87% | 98.78% | — | — | — | ↑ 3.19x | 0 | — | — | 20m ago |
| [ocool AI](https://lmspeed.net/provider/ocool-ai) | 98.80% | 98.62% | 99.56% | 99.56% | — | ↓ 0.95x | 0 | — | — | 3m ago |
| [CxyKevin API](https://lmspeed.net/provider/newapi-cxykevin-top) | 98.76% | 99.06% | 69.87% | 69.87% | — | ↑ 1.07x | 0 | — | — | 28m ago |
| [爱次元API](https://lmspeed.net/provider/aicy-pro) | 98.74% | 98.82% | 97.90% | 97.90% | — | ↑ 1.07x | 0 | — | — | 27m ago |
| [简易-API中转站](https://lmspeed.net/provider/jeniya-top) | 98.74% | 81.41% | 99.00% | 99.00% | — | → 1.01x | 0 | — | — | 27m ago |
| [Deno Deploy Proxy](https://lmspeed.net/provider/deno-deploy-proxy) | 98.74% | 98.95% | 99.94% | 99.94% | — | → 1.00x | 0 | — | — | 2m ago |
| [Zhang19hao CLI Proxy](https://lmspeed.net/provider/zhang19hao-cli-proxy) | 98.73% | 93.64% | 55.08% | 55.08% | — | ↑ 1.10x | 0 | — | — | 27m ago |
| [QYES AI](https://lmspeed.net/provider/ai-qyes-top) | 98.72% | 89.92% | 66.05% | 66.05% | — | ↑ 1.08x | 0 | — | — | 26m ago |
| [TokenX24](https://lmspeed.net/provider/tokenx24-com) | 98.71% | 99.58% | 99.86% | 99.86% | — | ↑ 1.51x | 0 | — | — | 25m ago |
| [阿里云百炼 DashScope](https://lmspeed.net/provider/dashscope) | 98.70% | 95.97% | 78.01% | 78.01% | — | ↓ 0.60x | 0 | — | — | 4m ago |
| [CharTyr](https://lmspeed.net/provider/api-char-icu) | 98.70% | 99.27% | 0.11% | 0.11% | — | ↓ 0.60x | 0 | — | — | 15m ago |
| [JuCode](https://lmspeed.net/provider/api-jucode-cn) | 98.69% | 98.91% | 87.87% | 87.87% | — | → 0.99x | 0 | — | — | 23m ago |
| [Jeniya AI API](https://lmspeed.net/provider/jeniya-ai-api) | 98.58% | 81.73% | 24.54% | 24.54% | — | → 1.03x | 0 | — | — | 29m ago |
| [火山引擎 Ark](https://lmspeed.net/provider/volcengine-ark) | 98.56% | 98.57% | 36.33% | 36.33% | — | ↓ 0.88x | 0 | — | — | 4m ago |
| [Kouri Ai](https://lmspeed.net/provider/api-kourichat-com) | 98.54% | 98.76% | 97.28% | 97.28% | — | → 1.04x | 0 | — | — | 15m ago |
| [无限AI](https://lmspeed.net/provider/tokenwuxian-top) | 98.54% | 99.43% | 89.57% | 89.57% | — | → 1.00x | 0 | — | — | 27m ago |
| [AI新境](https://lmspeed.net/provider/aixj-vip) | 98.53% | 99.47% | 99.10% | 99.10% | — | ↓ 0.48x | 0 | — | — | 27m ago |
| [ClaudeAPI Relay](https://lmspeed.net/provider/console-claudeapi-com) | 98.46% | 98.83% | 100.00% | 100.00% | — | ↑ 1.39x | 0 | — | — | 23m ago |
| [Moyanjdc API](https://lmspeed.net/provider/moyanjdc-api) | 98.28% | 80.73% | 25.44% | 25.44% | — | ↑ 1.38x | 0 | — | — | 25m ago |
| [CM-API 公益站](https://lmspeed.net/provider/api-chengmo-cc-cd) | 98.27% | 97.67% | 93.61% | 93.61% | — | ↑ 1.28x | 0 | — | — | 24m ago |
| [PPToken API](https://lmspeed.net/provider/api-pptoken-org) | 98.23% | 97.07% | 99.92% | 99.92% | — | → 1.02x | 0 | — | — | 23m ago |
| [飞桨AI Studio](https://lmspeed.net/provider/aistudio-baidu) | 98.23% | 97.83% | 99.76% | 99.76% | — | ↓ 0.91x | 0 | — | — | 16m ago |
| [Novita AI](https://lmspeed.net/provider/novita-ai) | 98.18% | 94.98% | 99.93% | 99.93% | — | ↓ 0.59x | 0 | — | — | 3m ago |
| [SCNET](https://lmspeed.net/provider/api-scnet-cn) | 98.13% | 98.53% | 22.07% | 22.07% | — | → 0.98x | 0 | — | — | 28m ago |
| [DNSHE](https://lmspeed.net/provider/imsnake-dart-us-ci) | 98.12% | 98.82% | 58.17% | 58.17% | — | → 1.02x | 0 | — | — | 27m ago |
| [Any Router](https://lmspeed.net/provider/anyrouter-top) | 97.89% | 98.44% | 99.64% | 99.64% | — | ↑ 1.10x | 0 | — | — | 27m ago |
| [NSCC 广州超算 DeepSeek](https://lmspeed.net/provider/nscc-gz-deepseek) | 97.83% | 97.82% | 69.98% | 69.98% | — | → 1.03x | 0 | — | — | 15m ago |
| [CCLL API](https://lmspeed.net/provider/ccll-xyz) | 97.41% | 99.42% | 99.70% | 99.70% | — | → 1.03x | 0 | — | — | 24m ago |
| [AIGC Arthals](https://lmspeed.net/provider/aigc-arthals-ink) | 97.36% | 93.65% | 67.23% | 67.23% | — | ↓ 0.74x | 0 | — | — | 3m ago |
| [DeepRouter](https://lmspeed.net/provider/deeprouter) | 97.31% | 97.37% | 26.84% | 26.84% | — | ↑ 1.30x | 0 | — | — | 29m ago |
| [初叶🍂Furry API](https://lmspeed.net/provider/ai-chuyel-top) | 97.21% | 98.57% | 95.25% | 95.25% | — | ↑ 1.07x | 0 | — | — | 25m ago |
| [AIStack](https://lmspeed.net/provider/aistack) | 97.06% | 92.24% | 94.11% | 94.11% | — | → 0.98x | 0 | — | — | 3m ago |
| [北极星星](https://lmspeed.net/provider/www-beijixingxing-com) | 96.99% | 90.05% | 96.10% | 96.10% | — | ↓ 0.76x | 0 | — | — | 24m ago |
| [Hi API](https://lmspeed.net/provider/hiapi-online) | 96.89% | 98.46% | 63.14% | 63.14% | — | ↑ 2.59x | 0 | — | — | 28m ago |
| [AAAI](https://lmspeed.net/provider/aaai) | 96.62% | 90.70% | 98.89% | 98.89% | — | ↓ 0.83x | 0 | — | — | 3m ago |
| [SeoSycy API](https://lmspeed.net/provider/seosycy-api) | 95.68% | 90.31% | 54.05% | 54.05% | — | ↓ 0.47x | 0 | — | — | 4m ago |
| [柠檬API](https://lmspeed.net/provider/new-lemonapi-site) | 95.62% | 95.29% | 44.99% | 44.99% | — | ↓ 0.86x | 0 | — | — | 27m ago |
| [V-API](https://lmspeed.net/provider/v-api) | 95.26% | 98.55% | 99.76% | 99.76% | — | ↑ 3.04x | 0 | — | — | 3m ago |
| [hibestoic](https://lmspeed.net/provider/cpa-hibestoic-de) | 94.97% | 82.06% | 78.42% | 78.42% | — | ↓ 0.91x | 0 | — | — | 23m ago |
| [老魔公益站](https://lmspeed.net/provider/api-2020111-xyz) | 94.55% | 96.77% | 99.10% | 99.10% | — | ↑ 1.17x | 0 | — | — | 24m ago |
| [Xiao Wan](https://lmspeed.net/provider/web-xiaowan-ggff-net) | 93.95% | 94.19% | 74.00% | 74.00% | — | ↑ 1.13x | 0 | — | — | 28m ago |
| [Fireworks AI](https://lmspeed.net/provider/api-fireworks-ai) | 93.27% | 88.79% | 1.90% | 1.90% | — | ↓ 0.57x | 0 | — | — | 16m ago |
| [Hornsun](https://lmspeed.net/provider/hornsun) | 93.23% | 83.11% | 75.11% | 75.11% | — | ↓ 0.93x | 0 | — | — | 4m ago |
| [Lufei公益站](https://lmspeed.net/provider/xgent-me) | 93.06% | 90.84% | 99.85% | 99.85% | — | ↑ 1.25x | 0 | — | — | 24m ago |
| [共绩算力（算了么 API）](https://lmspeed.net/provider/api-suanli-cn) | 92.78% | 82.56% | 68.41% | 68.41% | — | → 1.00x | 0 | — | — | 4m ago |
| [全球AI](https://lmspeed.net/provider/globalai-vip) | 92.70% | 98.14% | 99.37% | 99.37% | — | ↑ 4.06x | 0 | — | — | 29m ago |
| [hzfox](https://lmspeed.net/provider/hzfox) | 92.63% | 83.07% | 66.07% | 66.07% | — | → 1.01x | 0 | — | — | 4m ago |
| [FineOneAPI](https://lmspeed.net/provider/fineoneapi) | 92.35% | 81.67% | 98.92% | 98.92% | — | ↑ 1.06x | 0 | — | — | 4m ago |
| [ModelPool](https://lmspeed.net/provider/www-modelpool-cn) | 92.26% | 87.68% | 87.06% | 87.06% | — | ↑ 1.08x | 0 | — | — | 27m ago |
| [sur](https://lmspeed.net/provider/text-pollinations-ai) | 91.65% | 96.36% | 89.02% | 89.02% | — | → 1.00x | 0 | — | — | 2m ago |
| [中国教育和科研计算机网CERNET](https://lmspeed.net/provider/models-sjtu-edu-cn) | 91.63% | 87.60% | 10.72% | 10.72% | — | → 1.03x | 0 | — | — | 27m ago |
| [ModelScope](https://lmspeed.net/provider/api-inference-modelscope-cn) | 91.61% | 79.90% | 99.65% | 99.65% | — | → 0.97x | 0 | — | — | 15m ago |
| [Stark GPT Load](https://lmspeed.net/provider/stark-gpt-load-onrender-com) | 90.95% | 95.27% | 39.41% | 39.41% | — | → 1.02x | 0 | — | — | 23m ago |
| [百度千帆](https://lmspeed.net/provider/baidu-qianfan) | 90.75% | 78.76% | 91.98% | 91.98% | — | ↑ 1.15x | 0 | — | — | 4m ago |
| [zeabur API](https://lmspeed.net/provider/new-api-abrdns-com) | 89.76% | 93.00% | 97.85% | 97.85% | — | ↓ 0.89x | 0 | — | — | 24m ago |
| [联通云](https://lmspeed.net/provider/aigw-jnzs5-cucloud-cn-8443) | 89.12% | 84.10% | 44.62% | 44.62% | — | → 0.98x | 0 | — | — | 27m ago |
| [DMXAPI](https://lmspeed.net/provider/www-dmxapi-cn) | 88.70% | 80.45% | 86.29% | 86.29% | — | ↓ 0.59x | 0 | — | — | 1m ago |
| [6i2](https://lmspeed.net/provider/www-6i2-com) | 88.55% | 76.96% | 6.48% | 6.48% | — | ↓ 0.69x | 0 | — | — | 23m ago |
| [遂人API](https://lmspeed.net/provider/qkznpnwlumic-sealosgzg-site) | 88.08% | 86.73% | 83.85% | 83.85% | — | ↓ 0.47x | 0 | — | — | 27m ago |
| [极速AI](https://lmspeed.net/provider/v2-aicodee-com) | 87.02% | 75.34% | 83.10% | 83.10% | — | ↓ 0.67x | 0 | — | — | 26m ago |
| [中国科技云大模型 API 开放平台](https://lmspeed.net/provider/uni-api-cstcloud-cn) | 87.00% | 74.81% | 98.53% | 98.53% | — | → 1.02x | 0 | — | — | 23m ago |
| [腾讯混元](https://lmspeed.net/provider/tencent-hunyuan) | 86.92% | 72.93% | 64.20% | 64.20% | — | ↓ 0.84x | 0 | — | — | 3m ago |
| [简小智API中转站](https://lmspeed.net/provider/newapi-jianxiaozhi-chat) | 86.75% | 76.49% | 86.83% | 86.83% | — | ↓ 0.71x | 0 | — | — | 29m ago |
| [LLMService](https://lmspeed.net/provider/llmservice) | 86.48% | 77.88% | 23.09% | 23.09% | — | ↓ 0.84x | 0 | — | — | 2m ago |
| [共绩算力](https://lmspeed.net/provider/550c-cloud) | 86.17% | 72.40% | 68.13% | 68.13% | — | → 1.03x | 0 | — | — | 15m ago |
| [Rnglg2 API](https://lmspeed.net/provider/rnglg2-api) | 85.71% | 74.16% | 96.79% | 96.79% | — | ↓ 0.72x | 0 | — | — | 29m ago |
| [Sealos](https://lmspeed.net/provider/new-api-imnlocrv-sealoshzh-site) | 85.36% | 76.49% | 48.46% | 48.46% | — | ↓ 0.95x | 0 | — | — | 27m ago |
| [AiroeAI](https://lmspeed.net/provider/ai-airoe-cn) | 85.02% | 58.81% | 74.22% | 74.22% | — | → 0.98x | 0 | — | — | 15m ago |
| [百万API](https://lmspeed.net/provider/baiwan-api) | 85.01% | 74.69% | 99.09% | 99.09% | — | → 1.00x | 0 | — | — | 3m ago |
| [Moonshot](https://lmspeed.net/provider/moonshot) | 84.66% | 71.72% | 86.23% | 86.23% | — | ↓ 0.83x | 0 | — | — | 3m ago |
| [SiliconFlow](https://lmspeed.net/provider/siliconflow) | 84.21% | 65.19% | 93.77% | 93.77% | — | → 0.95x | 0 | — | — | 3m ago |
| [PPIO](https://lmspeed.net/provider/ppio) | 84.08% | 73.77% | 52.45% | 52.45% | — | → 0.98x | 0 | — | — | 4m ago |
| [Lanyun](https://lmspeed.net/provider/lanyun) | 83.79% | 72.92% | 96.32% | 96.32% | — | ↓ 0.92x | 0 | — | — | 2m ago |
| [MiniMax](https://lmspeed.net/provider/minimax) | 81.80% | 68.59% | 93.16% | 93.16% | — | ↓ 0.93x | 0 | — | — | 27m ago |
| [YueZh-AI](https://lmspeed.net/provider/yuezh-ai-cloud) | 81.46% | 14.43% | 99.92% | 99.92% | — | → 1.00x | 0 | — | — | 23m ago |
| [LongCat API](https://lmspeed.net/provider/longcat-api) | 80.71% | 66.45% | 54.78% | 54.78% | — | ↑ 1.12x | 0 | — | — | 16m ago |
| [Gitee AI](https://lmspeed.net/provider/gitee-ai) | 80.14% | 65.86% | 63.15% | 63.15% | — | ↑ 1.20x | 0 | — | — | 16m ago |
| [箴理科技](https://lmspeed.net/provider/provider) | 70.23% | 73.83% | 75.72% | 75.72% | — | → 0.98x | 0 | — | — | 3m ago |
| [Infini AI](https://lmspeed.net/provider/infini-ai) | 64.03% | 51.61% | 99.78% | 99.78% | — | → 0.96x | 0 | — | — | 3m ago |
| [Fengsili API](https://lmspeed.net/provider/api-fengsili-online) | 62.03% | 51.08% | 98.37% | 98.37% | — | ↑ 1.41x | 0 | — | — | 23m ago |
| [LLM PM](https://lmspeed.net/provider/llm-pm) | 60.24% | 72.47% | 40.01% | 40.01% | — | → 1.02x | 0 | — | — | 52s ago |
| [WxiAI API](https://lmspeed.net/provider/api-wxiai-com) | 58.00% | 66.64% | 99.85% | 99.85% | — | ↑ 1.12x | 0 | — | — | 22m ago |
| [Joyue](https://lmspeed.net/provider/joyue) | 52.08% | 30.60% | 0.00% | 0.00% | — | ↓ 0.86x | 0 | — | — | 51s ago |
| [零一万物](https://lmspeed.net/provider/lingyiwanwu) | 51.91% | 44.88% | 70.89% | 70.89% | — | → 0.95x | 0 | — | — | 3m ago |
| [352287 API](https://lmspeed.net/provider/352287-api) | 51.77% | 17.29% | 97.57% | 97.57% | — | ↑ 1.23x | 0 | — | — | 2m ago |
| [Xinference](https://lmspeed.net/provider/xinference) | 49.13% | 27.65% | 0.00% | 0.00% | — | ↑ 1.18x | 0 | — | — | 51s ago |
| [我不是AI神](https://lmspeed.net/provider/api-udcode-cn) | 40.71% | 14.64% | 69.01% | 69.01% | — | ↑ 1.23x | 0 | — | — | 28m ago |
| [Real AI WAN](https://lmspeed.net/provider/token-realaiwan-com) | 37.69% | 6.67% | 82.00% | 82.00% | — | → 1.00x | 0 | — | — | 22m ago |
| [OpenRouter Fans](https://lmspeed.net/provider/openrouter-fans) | 32.42% | 70.01% | 98.73% | 98.73% | — | ↓ 0.89x | 0 | — | — | 27m ago |
| [Fangyuan API](https://lmspeed.net/provider/gptpay-store) | 19.01% | 3.79% | 90.53% | 90.53% | — | → 1.00x | 0 | — | — | 15m ago |
| [1984](https://lmspeed.net/provider/1984-hosting) | 10.16% | 72.18% | 76.22% | 76.22% | — | ↑ 1.90x | 0 | — | — | 3m ago |

</details>

<details open>
<summary><strong>🔴 Down (378)</strong></summary>

| Provider | 7d | 30d | 1y | All-time | p95 (7d) | Trend | Incidents (30d) | MTTR | Last incident | Last check |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [AI Fujcloud](https://lmspeed.net/provider/ai-fujcloud) | 100.00% | 99.68% | — | — | — | → 0.99x | 0 | — | — | 22m ago |
| [exosai](https://lmspeed.net/provider/exosai) | 100.00% | 99.50% | — | — | — | → 1.05x | 0 | — | — | 19m ago |
| [Jasper](https://lmspeed.net/provider/jasper) | 100.00% | 98.23% | — | — | — | ↑ 1.29x | 0 | — | — | 21m ago |
| [柚子的公益站](https://lmspeed.net/provider/provider-ai-bayunzi-shop) | 100.00% | 99.61% | — | — | — | ↑ 4.61x | 0 | — | — | 22m ago |
| [Unlimited AI](https://lmspeed.net/provider/unlimited-ai) | 100.00% | 99.46% | — | — | — | ↑ 1.05x | 0 | — | — | 19m ago |
| [zlkpro](https://lmspeed.net/provider/zlkpro) | 100.00% | 99.61% | — | — | — | → 0.99x | 0 | — | — | 22m ago |
| [UoCode](https://lmspeed.net/provider/uocode) | 99.78% | 98.25% | 99.94% | 99.94% | — | → 1.04x | 0 | — | — | 23m ago |
| [N89医费](https://lmspeed.net/provider/zyf-12040414-xyz) | 99.78% | 99.84% | 100.00% | 100.00% | — | ↓ 0.80x | 0 | — | — | 22m ago |
| [辉哥公益站](https://lmspeed.net/provider/ccwucc) | 99.77% | 78.01% | — | — | — | ↑ 1.10x | 0 | — | — | 22m ago |
| [极速蹬](https://lmspeed.net/provider/jisudeng) | 99.77% | 99.65% | — | — | — | → 1.04x | 0 | — | — | 22m ago |
| [Vyce Ai](https://lmspeed.net/provider/vyce-ai) | 99.77% | 97.64% | — | — | — | ↓ 0.36x | 0 | — | — | 22m ago |
| [DeadlySignal API](https://lmspeed.net/provider/deadlysignal) | 99.77% | 98.18% | — | — | — | → 0.99x | 0 | — | — | 20m ago |
| [LinoRoute](https://lmspeed.net/provider/linoroute) | 99.77% | 99.17% | — | — | — | ↓ 0.82x | 0 | — | — | 20m ago |
| [AIWave](https://lmspeed.net/provider/aiwave-team) | 99.77% | 99.65% | — | — | — | → 1.05x | 0 | — | — | 19m ago |
| [ohmyapis.store](https://lmspeed.net/provider/ohmyapis-store) | 99.77% | 99.44% | — | — | — | → 0.98x | 0 | — | — | 19m ago |
| [CKey API](https://lmspeed.net/provider/ckey-vn) | 99.55% | 98.82% | 99.67% | 99.67% | — | ↑ 1.12x | 0 | — | — | 22m ago |
| [绿API](https://lmspeed.net/provider/lvapi-vip) | 99.55% | 99.72% | — | — | — | ↑ 1.05x | 0 | — | — | 20m ago |
| [QuartzRouter](https://lmspeed.net/provider/quartzrouter) | 99.55% | 99.49% | — | — | — | → 1.03x | 0 | — | — | 20m ago |
| [Yomi API](https://lmspeed.net/provider/yomi-api) | 99.55% | 99.53% | — | — | — | → 0.99x | 0 | — | — | 20m ago |
| [LGDfortAPI · 藜谷地区](https://lmspeed.net/provider/lgdfortapi) | 99.55% | 96.81% | — | — | — | ↑ 1.11x | 0 | — | — | 19m ago |
| [Cuz AI](https://lmspeed.net/provider/ai-cuz-lab-space) | 99.33% | 99.61% | 100.00% | 100.00% | — | ↑ 1.11x | 0 | — | — | 22m ago |
| [优质企业级中转API 始终坚持只做 Pro 号池、高品质 ,尊重安全隐私。](https://lmspeed.net/provider/api-17nas-com) | 99.33% | 99.37% | 99.75% | 99.75% | — | → 1.00x | 0 | — | — | 22m ago |
| [iTokens](https://lmspeed.net/provider/itokens) | 99.32% | 99.09% | — | — | — | → 1.03x | 0 | — | — | 22m ago |
| [KiosAPI](https://lmspeed.net/provider/kiosapi) | 99.32% | 99.61% | — | — | — | ↓ 0.83x | 0 | — | — | 20m ago |
| [XIMI-API](https://lmspeed.net/provider/ximi-api) | 99.32% | 99.57% | — | — | — | → 1.00x | 0 | — | — | 22m ago |
| [GrooRoute Pro](https://lmspeed.net/provider/grooroutepro) | 99.32% | 99.01% | — | — | — | ↑ 1.07x | 0 | — | — | 20m ago |
| [Right Code](https://lmspeed.net/provider/right-codes) | 99.17% | 99.21% | 31.58% | 31.58% | — | ↑ 2.06x | 0 | — | — | 29m ago |
| [TokenGo](https://lmspeed.net/provider/thorbase) | 99.14% | 99.46% | 98.95% | 98.95% | — | ↓ 0.90x | 0 | — | — | 25m ago |
| [Profundo AI](https://lmspeed.net/provider/profundo-ai) | 99.10% | 99.49% | — | — | — | ↑ 1.11x | 0 | — | — | 20m ago |
| [IMIKUFANS-CyaniAgent](https://lmspeed.net/provider/mix-api) | 98.96% | 49.46% | 38.36% | 38.36% | — | ↓ 0.92x | 0 | — | — | 28m ago |
| [Openference](https://lmspeed.net/provider/openference) | 98.87% | 99.41% | — | — | — | ↓ 0.89x | 0 | — | — | 20m ago |
| [PollyAI](https://lmspeed.net/provider/pollyai) | 98.87% | 99.17% | — | — | — | → 1.00x | 0 | — | — | 20m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-lm-studio) | 98.77% | 98.54% | 66.42% | 66.42% | — | → 1.04x | 0 | — | — | 29m ago |
| [S3AI API](https://lmspeed.net/provider/s3ai-api) | 98.42% | 97.64% | — | — | — | ↑ 1.75x | 0 | — | — | 22m ago |
| [NightRouter](https://lmspeed.net/provider/nightrouter) | 97.96% | 99.37% | — | — | — | ↑ 1.18x | 0 | — | — | 20m ago |
| [Lutheos](https://lmspeed.net/provider/lutheos) | 97.41% | 97.41% | — | — | — | → 1.00x | 0 | — | — | 19m ago |
| [跑路中转站](https://lmspeed.net/provider/mrcwoods) | 93.67% | 95.70% | — | — | — | → 1.03x | 0 | — | — | 20m ago |
| [AIGCBAR](https://lmspeed.net/provider/api-aigc-bar) | 92.26% | 82.01% | 97.75% | 97.75% | — | ↑ 1.21x | 0 | — | — | 27m ago |
| [美团团 API](https://lmspeed.net/provider/max-openai365-top) | 91.44% | 97.29% | 82.26% | 82.26% | — | ↑ 3.31x | 0 | — | — | 27m ago |
| [ASI1 API](https://lmspeed.net/provider/asi1-api) | 80.72% | 95.97% | 22.94% | 22.94% | — | ↑ 1.25x | 0 | — | — | 15m ago |
| [IXIOCCAPI](https://lmspeed.net/provider/ixioccapi) | 75.12% | 94.15% | 89.73% | 89.73% | — | → 0.99x | 0 | — | — | 2m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-wtxlab-com) | 71.40% | 94.63% | 99.92% | 99.92% | — | → 1.04x | 0 | — | — | 23m ago |
| [小老鼠的奶酪工坊-酒馆聊天api](https://lmspeed.net/provider/api-tniay-top) | 62.03% | 88.46% | 96.87% | 96.87% | — | ↑ 1.08x | 0 | — | — | 23m ago |
| [霸气公益平台](https://lmspeed.net/provider/ai-121628-xyz) | 61.44% | 90.01% | 99.82% | 99.82% | — | ↑ 1.11x | 0 | — | — | 24m ago |
| [ChatAnywhere](https://lmspeed.net/provider/chatanywhere) | 60.44% | 90.32% | 99.95% | 99.95% | — | ↑ 1.09x | 0 | — | — | 3m ago |
| [YearnstudioAI](https://lmspeed.net/provider/yearnstudio) | 57.92% | 75.48% | — | — | — | ↓ 0.92x | 0 | — | — | 20m ago |
| [Altare](https://lmspeed.net/provider/console-altr-cc) | 55.46% | 78.38% | 48.81% | 48.81% | — | ↓ 0.81x | 0 | — | — | 16m ago |
| [GPTs API](https://lmspeed.net/provider/gptsapi) | 53.92% | 89.18% | 99.74% | 99.74% | — | ↑ 1.06x | 0 | — | — | 3m ago |
| [天翼云](https://lmspeed.net/provider/ctyun) | 53.37% | 72.29% | 50.52% | 50.52% | — | ↑ 1.15x | 0 | — | — | 4m ago |
| [free_chatgpt_api](https://lmspeed.net/provider/free-chatgpt-api) | 50.08% | 71.34% | 99.92% | 99.92% | — | ↑ 1.32x | 0 | — | — | 3m ago |
| [云智API](https://lmspeed.net/provider/yunzhiapi-cn) | 40.08% | 76.63% | 91.72% | 91.72% | — | ↑ 1.10x | 0 | — | — | 27m ago |
| [WAADRI](https://lmspeed.net/provider/new-waadri-top) | 35.41% | 14.48% | 7.76% | 7.76% | — | ↑ 1.58x | 0 | — | — | 25m ago |
| [DeerAPI](https://lmspeed.net/provider/deerapi) | 28.55% | 78.92% | 99.85% | 99.85% | — | ↓ 0.82x | 0 | — | — | 3m ago |
| [星见雅 API](https://lmspeed.net/provider/api-xinjianya-top) | 27.07% | 14.24% | 98.12% | 98.12% | — | ↑ 1.22x | 0 | — | — | 29m ago |
| [YiAPI](https://lmspeed.net/provider/yiapi-ai) | 25.06% | 61.98% | — | — | — | → 1.00x | 0 | — | — | 21m ago |
| [神马中转API](https://lmspeed.net/provider/api-whatai-cc) | 18.28% | 85.01% | 99.98% | 99.98% | — | → 1.04x | 0 | — | — | 23m ago |
| [CookingAI](https://lmspeed.net/provider/oneapi-gemiaude-com) | 16.28% | 30.15% | 87.63% | 87.63% | — | ↑ 1.52x | 0 | — | — | 27m ago |
| [Dext API](https://lmspeed.net/provider/ai-dext-top) | 14.89% | 11.26% | — | — | — | ↓ 0.89x | 0 | — | — | 22m ago |
| [Imerji LLM](https://lmspeed.net/provider/imerji-llm) | 5.76% | 1.28% | 0.10% | 0.10% | — | → 1.03x | 0 | — | — | 15m ago |
| [Sealos AI Gateway](https://lmspeed.net/provider/new-api-fivvoakg-sealosbja-site) | 3.50% | 47.04% | 100.00% | 100.00% | — | ↓ 0.90x | 0 | — | — | 23m ago |
| [081007 API](https://lmspeed.net/provider/081007-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [Zero API](https://lmspeed.net/provider/0api-qzz-io) | 0.00% | 20.10% | 98.47% | 98.47% | — | — | 0 | — | — | 25m ago |
| [429496 AI](https://lmspeed.net/provider/429496-ai) | 0.00% | 0.00% | 59.84% | 59.84% | — | — | 0 | — | — | 27m ago |
| [665 API](https://lmspeed.net/provider/665-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [一叶知秋API](https://lmspeed.net/provider/88996-cloud) | 0.00% | 0.00% | 97.94% | 97.94% | — | — | 0 | — | — | 15m ago |
| [91VIP](https://lmspeed.net/provider/91vip-futureppo-top) | 0.00% | 0.00% | 70.78% | 70.78% | — | — | 0 | — | — | 27m ago |
| [97公益站 AI API Gateway](https://lmspeed.net/provider/97gongyizhan-ai-api-gateway) | 0.00% | 0.00% | 52.44% | 52.44% | — | — | 0 | — | — | 27m ago |
| [theoldllm-api-pro](https://lmspeed.net/provider/a1-6661966-xyz) | 0.00% | 0.00% | 5.20% | 5.20% | — | — | 0 | — | — | 29m ago |
| [AASS API](https://lmspeed.net/provider/aass-api) | 0.00% | 0.00% | 99.61% | 99.61% | — | — | 0 | — | — | 3m ago |
| [Academic Sanctum](https://lmspeed.net/provider/academic-sanctum) | 0.00% | 0.00% | 10.24% | 10.24% | — | — | 0 | — | — | 4m ago |
| [Pspi API](https://lmspeed.net/provider/ah-pspi-ink) | 0.00% | 0.00% | 88.73% | 88.73% | — | — | 0 | — | — | 25m ago |
| [AI中转站](https://lmspeed.net/provider/ai-192700-xyz) | 0.00% | 0.00% | 47.31% | 47.31% | — | — | 0 | — | — | 26m ago |
| [Amethyst AI](https://lmspeed.net/provider/ai-amethyst-ltd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [Freddy Greve](https://lmspeed.net/provider/ai-api-freddygreve-com) | 0.00% | 0.00% | 3.13% | 3.13% | — | — | 0 | — | — | 15m ago |
| [祥云互联](https://lmspeed.net/provider/ai-cloudcatc-cn-91) | 0.00% | 0.00% | 79.86% | 79.86% | — | — | 0 | — | — | 25m ago |
| [丰思理 AI](https://lmspeed.net/provider/ai-fengsili-online) | 0.00% | 0.00% | 64.61% | 64.61% | — | — | 0 | — | — | 26m ago |
| [黑与白公益站](https://lmspeed.net/provider/ai-hybgzs-com) | 0.00% | 0.00% | 40.15% | 40.15% | — | — | 0 | — | — | 15m ago |
| [JC AI API](https://lmspeed.net/provider/ai-jc-ai-co) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 22m ago |
| [Lumin AI](https://lmspeed.net/provider/ai-luminai-cc) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [AI Platform](https://lmspeed.net/provider/ai-platform-danke666-top) | 0.00% | 0.00% | 76.64% | 76.64% | — | — | 0 | — | — | 16m ago |
| [AI Proxy Service](https://lmspeed.net/provider/ai-proxy-4ba-cn-co) | 0.00% | 0.00% | 33.64% | 33.64% | — | — | 0 | — | — | 16m ago |
| [WSocket AI](https://lmspeed.net/provider/ai-wsocket-xyz) | 0.00% | 0.00% | 88.70% | 88.70% | — | — | 0 | — | — | 26m ago |
| [Nebula AI](https://lmspeed.net/provider/ai-xae-ccwu-cc) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 23m ago |
| [Xem8k5 AI](https://lmspeed.net/provider/ai-xem8k5-top) | 0.00% | 0.00% | 99.65% | 99.65% | — | — | 0 | — | — | 23m ago |
| [Neb 公益站](https://lmspeed.net/provider/ai-zzhdsgsss-xyz) | 0.00% | 0.00% | 90.14% | 90.14% | — | — | 0 | — | — | 25m ago |
| [Yanami](https://lmspeed.net/provider/aiapi-yanami-vip) | 0.00% | 0.00% | 85.33% | 85.33% | — | — | 0 | — | — | 26m ago |
| [艾可API](https://lmspeed.net/provider/aicanapi-com) | 0.00% | 0.00% | 83.18% | 83.18% | — | — | 0 | — | — | 28m ago |
| [AICNN](https://lmspeed.net/provider/aicnn) | 0.00% | 0.00% | 83.66% | 83.66% | — | — | 0 | — | — | 3m ago |
| [Aidaxianyi Endpoint](https://lmspeed.net/provider/aidaxianyi-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [AidRouter](https://lmspeed.net/provider/aidrouter-qzz-io) | 0.00% | 0.00% | 21.09% | 21.09% | — | — | 0 | — | — | 28m ago |
| [AIO通用智能服务平台](https://lmspeed.net/provider/aio-intelligence) | 0.00% | 0.00% | 84.65% | 84.65% | — | — | 0 | — | — | 2m ago |
| [Akass API](https://lmspeed.net/provider/akass-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [Akemidia MUA (HF Space)](https://lmspeed.net/provider/akemidia-mua-hf) | 0.00% | 0.00% | 75.27% | 75.27% | — | — | 0 | — | — | 3m ago |
| [阿里巴巴 IdeaLab](https://lmspeed.net/provider/alibaba-idealab) | 0.00% | 0.00% | 57.88% | 57.88% | — | — | 0 | — | — | 2m ago |
| [Alibaba PAI-EAS Endpoint](https://lmspeed.net/provider/alibaba-pai-eas-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [GPT Load (AllAI)](https://lmspeed.net/provider/allaiload-dpdns-org) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 53s ago |
| [ALMZBH API](https://lmspeed.net/provider/almzbh-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [Puzhehei](https://lmspeed.net/provider/api) | 0.00% | 0.00% | 70.96% | 70.96% | — | — | 0 | — | — | 3m ago |
| [FastRouter](https://lmspeed.net/provider/api-055ai-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [SkyAI](https://lmspeed.net/provider/api-071572-xyz) | 0.00% | 0.00% | 19.82% | 19.82% | — | — | 0 | — | — | 15m ago |
| [Spaceship](https://lmspeed.net/provider/api-102298-xyz) | 0.00% | 0.00% | 83.11% | 83.11% | — | — | 0 | — | — | 25m ago |
| [102417 API](https://lmspeed.net/provider/api-102417-xyz) | 0.00% | 0.00% | 13.15% | 13.15% | — | — | 0 | — | — | 27m ago |
| [10dian-API](https://lmspeed.net/provider/api-10dian-ai-top) | 0.00% | 0.00% | 44.49% | 44.49% | — | — | 0 | — | — | 28m ago |
| [哈基米API](https://lmspeed.net/provider/api-123chat-top) | 0.00% | 0.00% | 87.39% | 87.39% | — | — | 0 | — | — | 16m ago |
| [Sub2API](https://lmspeed.net/provider/api-123nhh-me) | 0.00% | 0.00% | 30.30% | 30.30% | — | — | 0 | — | — | 28m ago |
| [霁风のAPI站](https://lmspeed.net/provider/api-2006038-xyz) | 0.00% | 0.00% | 68.70% | 68.70% | — | — | 0 | — | — | 23m ago |
| [42公益站](https://lmspeed.net/provider/api-42w-shop) | 0.00% | 10.06% | 98.75% | 98.75% | — | — | 0 | — | — | 24m ago |
| [CHB API](https://lmspeed.net/provider/api-464888-xyz) | 0.00% | 0.00% | 78.14% | 78.14% | — | — | 0 | — | — | 29m ago |
| [包子铺](https://lmspeed.net/provider/api-5202030-xyz) | 0.00% | 0.00% | 98.15% | 98.15% | — | — | 0 | — | — | 16m ago |
| [AI Claw API](https://lmspeed.net/provider/api-ai-claw-cloud) | 0.00% | 23.72% | 91.90% | 91.90% | — | — | 0 | — | — | 22m ago |
| [AI5](https://lmspeed.net/provider/api-ai5-my) | 0.00% | 0.00% | 78.64% | 78.64% | — | — | 0 | — | — | 26m ago |
| [AiXiaobai API](https://lmspeed.net/provider/api-aixiaobai-pro) | 0.00% | 0.00% | 99.93% | 99.93% | — | — | 0 | — | — | 22m ago |
| [Amethyst AI](https://lmspeed.net/provider/api-amethyst-ltd) | 0.00% | 0.00% | 3.12% | 3.12% | — | — | 0 | — | — | 28m ago |
| [Anannas](https://lmspeed.net/provider/api-anannas-ai) | 0.00% | 0.00% | 32.40% | 32.40% | — | — | 0 | — | — | 16m ago |
| [Aoixx API](https://lmspeed.net/provider/api-aoixx-com) | 0.00% | 0.00% | 76.21% | 76.21% | — | — | 0 | — | — | 23m ago |
| [情酱的API站](https://lmspeed.net/provider/api-byebug-cn) | 0.00% | 0.00% | 72.40% | 72.40% | — | — | 0 | — | — | 23m ago |
| [Chibanban](https://lmspeed.net/provider/api-chibanban-de) | 0.00% | 0.00% | 48.90% | 48.90% | — | — | 0 | — | — | 16m ago |
| [CodeXE](https://lmspeed.net/provider/api-codexe-top) | 0.00% | 0.00% | 90.67% | 90.67% | — | — | 0 | — | — | 22m ago |
| [碳硅生命体](https://lmspeed.net/provider/api-csmindai-com) | 0.00% | 0.00% | 47.85% | 47.85% | — | — | 0 | — | — | 53s ago |
| [DEV88](https://lmspeed.net/provider/api-dev88-tech) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 24m ago |
| [YX 公益站](https://lmspeed.net/provider/api-dx001-ggff-net) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 24m ago |
| [EnenCloud API](https://lmspeed.net/provider/api-enencloud-top) | 0.00% | 0.00% | 31.88% | 31.88% | — | — | 0 | — | — | 28m ago |
| [ETC API](https://lmspeed.net/provider/api-etc-moe) | 0.00% | 0.00% | 99.73% | 99.73% | — | — | 0 | — | — | 24m ago |
| [Frontier Intelligence](https://lmspeed.net/provider/api-frontier-intelligence-tech) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [Future Hub](https://lmspeed.net/provider/api-futureppo-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 22m ago |
| [Gue API](https://lmspeed.net/provider/api-gueai-com) | 0.00% | 0.00% | 84.44% | 84.44% | — | — | 0 | — | — | 51s ago |
| [Hank Workspace API](https://lmspeed.net/provider/api-hankworkspace-cn) | 0.00% | 0.00% | 32.34% | 32.34% | — | — | 0 | — | — | 23m ago |
| [fffaa AI](https://lmspeed.net/provider/api-heabl-top) | 0.00% | 0.00% | 64.69% | 64.69% | — | — | 0 | — | — | 26m ago |
| [HotaruAPI](https://lmspeed.net/provider/api-hotaruapi-top) | 0.00% | 0.00% | 46.41% | 46.41% | — | — | 0 | — | — | 28m ago |
| [Only for Linux.DO](https://lmspeed.net/provider/api-ibs-gss-top) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [Kterna](https://lmspeed.net/provider/api-kterna-xyz) | 0.00% | 0.00% | 50.25% | 50.25% | — | — | 0 | — | — | 15m ago |
| [SWT-API](https://lmspeed.net/provider/api-lhyb-dpdns-org) | 0.00% | 0.00% | 96.06% | 96.06% | — | — | 0 | — | — | 15m ago |
| [LiteRouter](https://lmspeed.net/provider/api-literouter-com) | 0.00% | 0.00% | 69.29% | 69.29% | — | — | 0 | — | — | 25m ago |
| [MineWuer API](https://lmspeed.net/provider/api-minewuer-top) | 0.00% | 0.00% | 64.35% | 64.35% | — | — | 0 | — | — | 28m ago |
| [天云港模型开放平台](https://lmspeed.net/provider/api-model-yungnet-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 23m ago |
| [mol](https://lmspeed.net/provider/api-mol-us-ci) | 0.00% | 0.00% | 26.33% | 26.33% | — | — | 0 | — | — | 26m ago |
| [Navy API](https://lmspeed.net/provider/api-navy) | 0.00% | 0.00% | 98.70% | 98.70% | — | — | 0 | — | — | 23m ago |
| [OnprsCodexApi](https://lmspeed.net/provider/api-onprs-top) | 0.00% | 0.00% | 97.23% | 97.23% | — | — | 0 | — | — | 22m ago |
| [ORBIAI](https://lmspeed.net/provider/api-orbiai-cloud) | 0.00% | 0.00% | 50.43% | 50.43% | — | — | 0 | — | — | 16m ago |
| [Poixe API](https://lmspeed.net/provider/api-poixe-com) | 0.00% | 0.00% | 75.41% | 75.41% | — | — | 0 | — | — | 25m ago |
| [Sliam](https://lmspeed.net/provider/api-sliam-site) | 0.00% | 0.00% | 90.79% | 90.79% | — | — | 0 | — | — | 25m ago |
| [uglycat](https://lmspeed.net/provider/api-uglycat-cc) | 0.00% | 0.00% | 98.37% | 98.37% | — | — | 0 | — | — | 27m ago |
| [Venlacy](https://lmspeed.net/provider/api-venlacy-top) | 0.00% | 0.00% | 32.48% | 32.48% | — | — | 0 | — | — | 29m ago |
| [Grok2API](https://lmspeed.net/provider/api-xiaowan-us-ci) | 0.00% | 0.00% | 64.92% | 64.92% | — | — | 0 | — | — | 28m ago |
| [巨量API](https://lmspeed.net/provider/api-yidvps-cn) | 0.00% | 1.99% | 97.74% | 97.74% | — | — | 0 | — | — | 26m ago |
| [ZhenHaoJi API](https://lmspeed.net/provider/api-zhenhaoji-qzz-io) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 23m ago |
| [智增增API](https://lmspeed.net/provider/api-zhizengzeng-com) | 0.00% | 0.00% | 98.45% | 98.45% | — | — | 0 | — | — | 15m ago |
| [素墨API](https://lmspeed.net/provider/apifree-rensumo-top) | 0.00% | 0.00% | 99.27% | 99.27% | — | — | 0 | — | — | 28m ago |
| [Dibin84 API Hub](https://lmspeed.net/provider/apihub-dibin84-eu-org) | 0.00% | 0.00% | 48.30% | 48.30% | — | — | 0 | — | — | 25m ago |
| [玄黄](https://lmspeed.net/provider/apis-soys-site) | 0.00% | 0.00% | 98.00% | 98.00% | — | — | 0 | — | — | 28m ago |
| [ApiToken Online](https://lmspeed.net/provider/apitoken-online) | 0.00% | 0.00% | 91.43% | 91.43% | — | — | 0 | — | — | 22m ago |
| [ASXS API](https://lmspeed.net/provider/asxs-api) | 0.00% | 0.00% | 46.73% | 46.73% | — | — | 0 | — | — | 4m ago |
| [AutoRouter](https://lmspeed.net/provider/autorouter-io) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [AWA1 API](https://lmspeed.net/provider/awa1-api) | 0.00% | 0.00% | 21.32% | 21.32% | — | — | 0 | — | — | 27m ago |
| [空悲切b2b API](https://lmspeed.net/provider/b2b-xn-lbr707ayot-cn) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 23m ago |
| [Baize 聚合 (HF Space)](https://lmspeed.net/provider/baize-juhe-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [BLJJ API](https://lmspeed.net/provider/bljj-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [柏拉图AI](https://lmspeed.net/provider/bltcy-cn) | 0.00% | 0.03% | 98.29% | 98.29% | — | — | 0 | — | — | 3m ago |
| [RRJ99 API](https://lmspeed.net/provider/bt-rrj99-com) | 0.00% | 0.00% | 4.63% | 4.63% | — | — | 0 | — | — | 27m ago |
| [BT6 API](https://lmspeed.net/provider/bt6-api) | 0.00% | 0.00% | 60.67% | 60.67% | — | — | 0 | — | — | 2m ago |
| [雪少公益站](https://lmspeed.net/provider/bwh-333491-xyz) | 0.00% | 0.00% | 99.92% | 99.92% | — | — | 0 | — | — | 23m ago |
| [C85 API](https://lmspeed.net/provider/c85-api) | 0.00% | 0.00% | 68.44% | 68.44% | — | — | 0 | — | — | 25m ago |
| [CatClaw API](https://lmspeed.net/provider/catclaw-moetu-vip) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 22m ago |
| [CCH-NP API](https://lmspeed.net/provider/cch-np-cat-beer) | 0.00% | 0.00% | 98.40% | 98.40% | — | — | 0 | — | — | 23m ago |
| [ChatST API](https://lmspeed.net/provider/chatst-api) | 0.00% | 0.00% | 99.74% | 99.74% | — | — | 0 | — | — | 3m ago |
| [Cheersgo API](https://lmspeed.net/provider/cheersgo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 27m ago |
| [Chiban API](https://lmspeed.net/provider/chiban-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [CIA](https://lmspeed.net/provider/cia-288878-xyz) | 0.00% | 0.00% | 5.52% | 5.52% | — | — | 0 | — | — | 26m ago |
| [MIXAPI-3.3](https://lmspeed.net/provider/ck67-top) | 0.00% | 69.37% | 90.32% | 90.32% | — | — | 0 | — | — | 27m ago |
| [Claw API](https://lmspeed.net/provider/claw-88888868-xyz) | 0.00% | 0.00% | 81.13% | 81.13% | — | — | 0 | — | — | 27m ago |
| [ClawCloud Proxy (akmf)](https://lmspeed.net/provider/clawcloud-akmf-3) | 0.00% | 0.00% | 73.53% | 73.53% | — | — | 0 | — | — | 15m ago |
| [ClawCloud Proxy (jhgpt)](https://lmspeed.net/provider/clawcloud-jhgpt) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [ClawCloud Proxy (rdao)](https://lmspeed.net/provider/clawcloud-rdao) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 1m ago |
| [ClawCloud Run](https://lmspeed.net/provider/clawcloud-run) | 0.00% | 0.00% | 74.18% | 74.18% | — | — | 0 | — | — | 3m ago |
| [CloseAI Asia Proxy](https://lmspeed.net/provider/closeai-asia-proxy) | 0.00% | 0.00% | 99.84% | 99.84% | — | — | 0 | — | — | 3m ago |
| [云端API](https://lmspeed.net/provider/cloudapi-wdyu-eu-cc) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 23m ago |
| [FindCG API](https://lmspeed.net/provider/cn-findcg-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 23m ago |
| [CNB Run Workspace Endpoint](https://lmspeed.net/provider/cnb-run-workspace-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 26m ago |
| [CCTQ](https://lmspeed.net/provider/code-b886-top) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 23m ago |
| [Codex For Me](https://lmspeed.net/provider/codex-for-me) | 0.00% | 0.00% | 83.98% | 83.98% | — | — | 0 | — | — | 27m ago |
| [Codex666](https://lmspeed.net/provider/codex666) | 0.00% | 0.00% | 20.14% | 20.14% | — | — | 0 | — | — | 26m ago |
| [Leonhard API](https://lmspeed.net/provider/codexe-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 22m ago |
| [Cotton API](https://lmspeed.net/provider/cotton-api) | 0.00% | 0.00% | 83.92% | 83.92% | — | — | 0 | — | — | 2m ago |
| [865199 CPA API](https://lmspeed.net/provider/cpa-865199-xyz) | 0.00% | 0.00% | 67.73% | 67.73% | — | — | 0 | — | — | 25m ago |
| [933999 CPA API](https://lmspeed.net/provider/cpa-933999-xyz) | 0.00% | 0.00% | 83.84% | 83.84% | — | — | 0 | — | — | 24m ago |
| [CLI Proxy API Server](https://lmspeed.net/provider/cpa-mn1-top) | 0.00% | 0.00% | 47.90% | 47.90% | — | — | 0 | — | — | 27m ago |
| [Cita777 CPA API](https://lmspeed.net/provider/cpa1-cita777-me) | 0.00% | 0.00% | 6.05% | 6.05% | — | — | 0 | — | — | 25m ago |
| [TokenClub API](https://lmspeed.net/provider/cpatp7eu3nc8-tokenclub-top) | 0.00% | 0.00% | 91.99% | 91.99% | — | — | 0 | — | — | 25m ago |
| [Crond](https://lmspeed.net/provider/crond) | 0.00% | 0.00% | 22.80% | 22.80% | — | — | 0 | — | — | 15m ago |
| [CRS 802011 API](https://lmspeed.net/provider/crs-802011-xyz) | 0.00% | 0.00% | 98.05% | 98.05% | — | — | 0 | — | — | 23m ago |
| [APDSM](https://lmspeed.net/provider/cto-ntbsd-eu-org) | 0.00% | 0.00% | 55.75% | 55.75% | — | — | 0 | — | — | 26m ago |
| [DasuApi](https://lmspeed.net/provider/dasuapi-com) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [DAW Claude Code](https://lmspeed.net/provider/dawclaudecode-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 23m ago |
| [DeepSeek R1 Shop](https://lmspeed.net/provider/deepseek-r1-shop) | 0.00% | 0.00% | 43.20% | 43.20% | — | — | 0 | — | — | 15m ago |
| [Dev Tunnels Proxy](https://lmspeed.net/provider/dev-tunnels-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 4m ago |
| [DawnLoadAI DF2](https://lmspeed.net/provider/df-dawnloadai-com-8443) | 0.00% | 0.00% | 16.44% | 16.44% | — | — | 0 | — | — | 24m ago |
| [DOI9 Translate](https://lmspeed.net/provider/doi9-translate) | 0.00% | 1.10% | 39.16% | 39.16% | — | — | 0 | — | — | 2m ago |
| [Done Hub](https://lmspeed.net/provider/done-hub) | 0.00% | 0.00% | 74.31% | 74.31% | — | — | 0 | — | — | 3m ago |
| [Supersb API](https://lmspeed.net/provider/ds-supersb-me) | 0.00% | 10.89% | 20.55% | 20.55% | — | — | 0 | — | — | 23m ago |
| [EdgeFN API](https://lmspeed.net/provider/edgefn-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 27m ago |
| [Fanyi 963312](https://lmspeed.net/provider/fanyi-963312-xyz) | 0.00% | 0.00% | 54.39% | 54.39% | — | — | 0 | — | — | 15m ago |
| [枫叶](https://lmspeed.net/provider/fengyeai-chat) | 0.00% | 0.00% | 75.74% | 75.74% | — | — | 0 | — | — | 24m ago |
| [FFA API](https://lmspeed.net/provider/ffa-api) | 0.00% | 0.00% | 35.55% | 35.55% | — | — | 0 | — | — | 3m ago |
| [Fitue API](https://lmspeed.net/provider/fitue-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [Fo-API](https://lmspeed.net/provider/fo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [52公益站](https://lmspeed.net/provider/free-9e-nz) | 0.00% | 0.00% | 65.91% | 65.91% | — | — | 0 | — | — | 27m ago |
| [DGBMC Free API](https://lmspeed.net/provider/freeapi-dgbmc-top) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 24m ago |
| [FRP Proxy Endpoint](https://lmspeed.net/provider/frp-proxy-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [FuturePPO API](https://lmspeed.net/provider/futureppo-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 16m ago |
| [Futureppo](https://lmspeed.net/provider/futureppo-fuck-me) | 0.00% | 0.00% | 70.74% | 70.74% | — | — | 0 | — | — | 27m ago |
| [Gemini Balance](https://lmspeed.net/provider/gemini-balance-clawcloud) | 0.00% | 0.00% | 34.00% | 34.00% | — | — | 0 | — | — | 16m ago |
| [Gemma](https://lmspeed.net/provider/gemma-san-baby) | 0.00% | 0.00% | 62.39% | 62.39% | — | — | 0 | — | — | 26m ago |
| [GitCode AI](https://lmspeed.net/provider/gitcode-ai) | 0.00% | 0.00% | 34.65% | 34.65% | — | — | 0 | — | — | 28m ago |
| [GLM BigModel Relay](https://lmspeed.net/provider/glm-bigmodel-relay) | 0.00% | 0.00% | 99.68% | 99.68% | — | — | 0 | — | — | 15m ago |
| [gmi-serving](https://lmspeed.net/provider/gmi-serving) | 0.00% | 0.00% | 45.59% | 45.59% | — | — | 0 | — | — | 3m ago |
| [GPT Load (0fee)](https://lmspeed.net/provider/gpt-load) | 0.00% | 0.00% | 76.99% | 76.99% | — | — | 0 | — | — | 2m ago |
| [GPT API US](https://lmspeed.net/provider/gptapi-us) | 0.00% | 0.00% | 38.64% | 38.64% | — | — | 0 | — | — | 29m ago |
| [GPTBest](https://lmspeed.net/provider/gptbest) | 0.00% | 0.00% | 22.32% | 22.32% | — | — | 0 | — | — | 2m ago |
| [ThatAPI](https://lmspeed.net/provider/gyapi-zxiaoruan-cn) | 0.00% | 0.00% | 91.04% | 91.04% | — | — | 0 | — | — | 24m ago |
| [微雨API](https://lmspeed.net/provider/hu-weiyusc-top) | 0.00% | 0.00% | 42.69% | 42.69% | — | — | 0 | — | — | 25m ago |
| [猫羽霖API](https://lmspeed.net/provider/huashang-dpdns-org) | 0.00% | 0.00% | 88.31% | 88.31% | — | — | 0 | — | — | 23m ago |
| [HanYue_AI](https://lmspeed.net/provider/hyapi-hanyue-xyz) | 0.00% | 0.00% | 39.95% | 39.95% | — | — | 0 | — | — | 28m ago |
| [冰のCodex](https://lmspeed.net/provider/icoe-pp-ua) | 0.00% | 0.00% | 84.75% | 84.75% | — | — | 0 | — | — | 26m ago |
| [InstCopilot API](https://lmspeed.net/provider/instcopilot-api-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [ChooseC API](https://lmspeed.net/provider/ipv4-beta-kxcym-top-3001) | 0.00% | 0.00% | 99.29% | 99.29% | — | — | 0 | — | — | 22m ago |
| [IQGeAI API](https://lmspeed.net/provider/iqgeai-api) | 0.00% | 0.00% | 24.01% | 24.01% | — | — | 0 | — | — | 25m ago |
| [JD Cloud Model Service](https://lmspeed.net/provider/jd-cloud-model-service) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 26m ago |
| [Jianxiaoru US Endpoint](https://lmspeed.net/provider/jianxiaoru-us-endpoint) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [酒馆无限制免费API](https://lmspeed.net/provider/jiuguan-wuxianzhi-mianfei-api) | 0.00% | 0.00% | 81.34% | 81.34% | — | — | 0 | — | — | 3m ago |
| [K2Think](https://lmspeed.net/provider/k2t-shiho-top) | 0.00% | 0.00% | 73.32% | 73.32% | — | — | 0 | — | — | 15m ago |
| [KFC API](https://lmspeed.net/provider/kfc-api-sxxe-net) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 24m ago |
| [Kiro](https://lmspeed.net/provider/kiro-nuiziyyds-com) | 0.00% | 0.00% | 2.87% | 2.87% | — | — | 0 | — | — | 28m ago |
| [KuaeCloud Coding Plan Endpoint](https://lmspeed.net/provider/kuaecloud-coding-plan-endpoint) | 0.00% | 0.00% | 49.45% | 49.45% | — | — | 0 | — | — | 27m ago |
| [【公益】莱斯超级API](https://lmspeed.net/provider/laisiapi) | 0.00% | 80.22% | — | — | — | — | 0 | — | — | 20m ago |
| [ZenScale AI](https://lmspeed.net/provider/lc-zenscaleai-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 24m ago |
| [联无所AI](https://lmspeed.net/provider/lianwusuoai) | 0.00% | 0.00% | 39.57% | 39.57% | — | — | 0 | — | — | 3m ago |
| [LLM API](https://lmspeed.net/provider/llm-api) | 0.00% | 0.00% | 98.87% | 98.87% | — | — | 0 | — | — | 2m ago |
| [GankInterview LLM](https://lmspeed.net/provider/llm-gankinterview-com) | 0.00% | 0.00% | 98.69% | 98.69% | — | — | 0 | — | — | 25m ago |
| [国产大模型 API](https://lmspeed.net/provider/llm-undefined-qzz-io) | 0.00% | 0.00% | 98.35% | 98.35% | — | — | 0 | — | — | 26m ago |
| [并行科技](https://lmspeed.net/provider/llmapi-paratera-com) | 0.00% | 0.00% | 20.82% | 20.82% | — | — | 0 | — | — | 15m ago |
| [MagicAI](https://lmspeed.net/provider/magic-ai-zeabur-app) | 0.00% | 0.00% | 20.58% | 20.58% | — | — | 0 | — | — | 24m ago |
| [OAI Open](https://lmspeed.net/provider/magic-api-oaiopen) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 1m ago |
| [猫羽雫API](https://lmspeed.net/provider/maoyulin-xyz) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 22m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-31328) | 0.00% | 0.00% | 33.55% | 33.55% | — | — | 0 | — | — | 25m ago |
| [Mars HK](https://lmspeed.net/provider/mars-hk-duckdns-org-38317) | 0.00% | 0.00% | 52.99% | 52.99% | — | — | 0 | — | — | 27m ago |
| [Marswjf API](https://lmspeed.net/provider/marswjf-api) | 0.00% | 0.00% | 82.46% | 82.46% | — | — | 0 | — | — | 16m ago |
| [Meta API](https://lmspeed.net/provider/meta-api) | 0.00% | 0.00% | 99.80% | 99.80% | — | — | 0 | — | — | 2m ago |
| [Midjourney API](https://lmspeed.net/provider/midjourney-api) | 0.00% | 0.00% | 92.62% | 92.62% | — | — | 0 | — | — | 3m ago |
| [MiluKey API](https://lmspeed.net/provider/milukey-cn) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 23m ago |
| [Mine](https://lmspeed.net/provider/mine) | 0.00% | 0.00% | 23.25% | 23.25% | — | — | 0 | — | — | 4m ago |
| [ModCon](https://lmspeed.net/provider/modcon-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [ModelGate](https://lmspeed.net/provider/modelgate) | 0.00% | 21.81% | 32.93% | 32.93% | — | — | 0 | — | — | 25m ago |
| [ModelVerse API](https://lmspeed.net/provider/modelverse-api) | 0.00% | 0.00% | 27.77% | 27.77% | — | — | 0 | — | — | 28m ago |
| [MrHua API](https://lmspeed.net/provider/mrhua-api) | 0.00% | 0.00% | 22.33% | 22.33% | — | — | 0 | — | — | 2m ago |
| [我的旅行日志](https://lmspeed.net/provider/my-travel-log) | 0.00% | 0.00% | 86.17% | 86.17% | — | — | 0 | — | — | 1m ago |
| [MyNav AI](https://lmspeed.net/provider/mynav-website) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 24m ago |
| [AIMZ](https://lmspeed.net/provider/mzlone-top) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [Nahcrof AI](https://lmspeed.net/provider/nahcrof-ai) | 0.00% | 0.00% | 98.93% | 98.93% | — | — | 0 | — | — | 3m ago |
| [GGBand API](https://lmspeed.net/provider/nbr-ggband-tech) | 0.00% | 0.00% | 99.89% | 99.89% | — | — | 0 | — | — | 23m ago |
| [Zeabur](https://lmspeed.net/provider/neapi-zeabur-app) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [Nebius AI Studio](https://lmspeed.net/provider/nebius-ai-studio) | 0.00% | 41.21% | 24.53% | 24.53% | — | — | 0 | — | — | 15m ago |
| [PlanetAber API](https://lmspeed.net/provider/neo-api-2) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [Netease Mom API](https://lmspeed.net/provider/netease-mom-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 28m ago |
| [123NHH API](https://lmspeed.net/provider/new-123nhh-xyz) | 0.00% | 0.00% | 49.10% | 49.10% | — | — | 0 | — | — | 16m ago |
| [华际 API](https://lmspeed.net/provider/new-api-4) | 0.00% | 0.00% | 86.30% | 86.30% | — | — | 0 | — | — | 3m ago |
| [Kingo API分享站](https://lmspeed.net/provider/new-api-bxhm-onrender-com) | 0.00% | 0.00% | 99.94% | 99.94% | — | — | 0 | — | — | 24m ago |
| [Koru API](https://lmspeed.net/provider/new-api-koru-ink) | 0.00% | 0.00% | 65.07% | 65.07% | — | — | 0 | — | — | 26m ago |
| [Lido LLM](https://lmspeed.net/provider/new-api-shiho-top) | 0.00% | 0.00% | 99.12% | 99.12% | — | — | 0 | — | — | 16m ago |
| [TommyLam API](https://lmspeed.net/provider/new-api-tommylam-me) | 0.00% | 0.00% | 60.60% | 60.60% | — | — | 0 | — | — | 28m ago |
| [Feng Love API](https://lmspeed.net/provider/new-feng-love) | 0.00% | 0.00% | 92.19% | 92.19% | — | — | 0 | — | — | 27m ago |
| [微B API](https://lmspeed.net/provider/new-wei-bi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [Xem8K5 API](https://lmspeed.net/provider/new-xem8k5-top-3000) | 0.00% | 0.00% | 96.14% | 96.14% | — | — | 0 | — | — | 23m ago |
| [拼好站](https://lmspeed.net/provider/new-xigua-wiki) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [Xinjianya API](https://lmspeed.net/provider/new-xinjianya-top) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 22m ago |
| [Newagiai](https://lmspeed.net/provider/newagiai) | 0.00% | 0.00% | 99.77% | 99.77% | — | — | 0 | — | — | 3m ago |
| [小智API](https://lmspeed.net/provider/newai-aichat-ink) | 0.00% | 0.00% | 16.23% | 16.23% | — | — | 0 | — | — | 15m ago |
| [DF-H API](https://lmspeed.net/provider/newapi-df-h-com) | 0.00% | 0.00% | 45.98% | 45.98% | — | — | 0 | — | — | 16m ago |
| [Synapse](https://lmspeed.net/provider/newapi-exynos-top-8443) | 0.00% | 0.00% | 92.63% | 92.63% | — | — | 0 | — | — | 27m ago |
| [Higobs API](https://lmspeed.net/provider/newapi-higobs-com) | 0.00% | 0.00% | 98.92% | 98.92% | — | — | 0 | — | — | 24m ago |
| [Hizui API](https://lmspeed.net/provider/newapi-hizui-cn) | 0.00% | 0.00% | 46.05% | 46.05% | — | — | 0 | — | — | 27m ago |
| [不知道叫啥](https://lmspeed.net/provider/newapi-kl-edu-kg) | 0.00% | 0.00% | 16.77% | 16.77% | — | — | 0 | — | — | 24m ago |
| [Medu Chat](https://lmspeed.net/provider/newapi-medu-chat) | 0.00% | 0.00% | 81.07% | 81.07% | — | — | 0 | — | — | 28m ago |
| [Netlib API](https://lmspeed.net/provider/newapi-netlib-re) | 0.00% | 0.00% | 51.26% | 51.26% | — | — | 0 | — | — | 15m ago |
| [NewAPI502](https://lmspeed.net/provider/newapi502) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [Nuizi API](https://lmspeed.net/provider/nuizi-api) | 0.00% | 0.00% | 35.56% | 35.56% | — | — | 0 | — | — | 28m ago |
| [OAI2API](https://lmspeed.net/provider/oai2api-com) | 0.00% | 68.03% | 99.97% | 99.97% | — | — | 0 | — | — | 23m ago |
| [Octopus API](https://lmspeed.net/provider/octopus-api) | 0.00% | 0.00% | 19.49% | 19.49% | — | — | 0 | — | — | 26m ago |
| [Ollama](https://lmspeed.net/provider/ollama-joyuerpa) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [933999 API](https://lmspeed.net/provider/openai-933999-xyz) | 0.00% | 0.00% | 99.81% | 99.81% | — | — | 0 | — | — | 23m ago |
| [XuYa公益站](https://lmspeed.net/provider/openai-xuya-dev) | 0.00% | 0.00% | 46.51% | 46.51% | — | — | 0 | — | — | 26m ago |
| [Jey-API](https://lmspeed.net/provider/openai-zidianidc-com) | 0.00% | 0.00% | 85.02% | 85.02% | — | — | 0 | — | — | 26m ago |
| [OpenOpen8 API](https://lmspeed.net/provider/openopen8-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 25m ago |
| [OpenApi](https://lmspeed.net/provider/openrealm) | 0.00% | 11.12% | — | — | — | — | 0 | — | — | 20m ago |
| [OptAI](https://lmspeed.net/provider/optai-cap-1ktower-com) | 0.00% | 0.00% | 72.39% | 72.39% | — | — | 0 | — | — | 27m ago |
| [Dream API](https://lmspeed.net/provider/opus-gptuu-com) | 0.00% | 0.00% | 83.68% | 83.68% | — | — | 0 | — | — | 2m ago |
| [Orange233 OneAPI](https://lmspeed.net/provider/orange233-oneapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [Perplexity AI](https://lmspeed.net/provider/perplexity-ai) | 0.00% | 0.00% | 26.68% | 26.68% | — | — | 0 | — | — | 29m ago |
| [Peterlyf HGB (HF Space)](https://lmspeed.net/provider/peterlyf-hgb-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [PICO AI](https://lmspeed.net/provider/picoai-top) | 0.00% | 0.00% | 46.80% | 46.80% | — | — | 0 | — | — | 23m ago |
| [Plumage API](https://lmspeed.net/provider/plumage-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 3m ago |
| [Yuen Sze Hong](https://lmspeed.net/provider/poe-yuen-network-top) | 0.00% | 0.00% | 75.88% | 75.88% | — | — | 0 | — | — | 2m ago |
| [Harui Edu API](https://lmspeed.net/provider/ppapi-harui-edu-kg) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [Pptoymit API](https://lmspeed.net/provider/pptoymit-api) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 1m ago |
| [Privnode](https://lmspeed.net/provider/privnode) | 0.00% | 0.00% | 22.72% | 22.72% | — | — | 0 | — | — | 29m ago |
| [Probe API](https://lmspeed.net/provider/probe-api) | 0.00% | 0.00% | 68.72% | 68.72% | — | — | 0 | — | — | 3m ago |
| [Punklorde17 API](https://lmspeed.net/provider/punklorde17-api) | 0.00% | 0.00% | 18.10% | 18.10% | — | — | 0 | — | — | 29m ago |
| [清风阁API](https://lmspeed.net/provider/qfg996) | 0.00% | 42.89% | — | — | — | — | 0 | — | — | 19m ago |
| [Qwen](https://lmspeed.net/provider/qwen-chat-aigpu-cn) | 0.00% | 0.00% | 54.28% | 54.28% | — | — | 0 | — | — | 3m ago |
| [QZZ CLI Proxy](https://lmspeed.net/provider/qzz-cli-proxy) | 0.00% | 0.00% | 35.49% | 35.49% | — | — | 0 | — | — | 26m ago |
| [Realpics](https://lmspeed.net/provider/realpics) | 0.00% | 0.00% | 3.84% | 3.84% | — | — | 0 | — | — | 16m ago |
| [Rix](https://lmspeed.net/provider/rix-chataiapi) | 0.00% | 0.00% | 63.55% | 63.55% | — | — | 0 | — | — | 2m ago |
| [Hugging Face](https://lmspeed.net/provider/router-huggingface-co) | 0.00% | 0.00% | 23.11% | 23.11% | — | — | 0 | — | — | 2m ago |
| [DDNSTO](https://lmspeed.net/provider/rpi-sl-api-kooldns-cn) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [随时跑路公益站](https://lmspeed.net/provider/runanytime-hxi-me) | 0.00% | 0.00% | 99.60% | 99.60% | — | — | 0 | — | — | 24m ago |
| [RunAPI](https://lmspeed.net/provider/runapi-co) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [S1AI API](https://lmspeed.net/provider/s1ai-api) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 20m ago |
| [Saipubw API](https://lmspeed.net/provider/saipubw-api) | 0.00% | 0.00% | 22.23% | 22.23% | — | — | 0 | — | — | 27m ago |
| [Old 公益站](https://lmspeed.net/provider/sakuradori-dpdns-org) | 0.00% | 0.00% | 100.00% | 100.00% | — | — | 0 | — | — | 24m ago |
| [San Baby AI](https://lmspeed.net/provider/san-baby-ai) | 0.00% | 0.00% | 6.70% | 6.70% | — | — | 0 | — | — | 27m ago |
| [南北红豆](https://lmspeed.net/provider/shinve-eu-cc) | 0.00% | 0.00% | 22.60% | 22.60% | — | — | 0 | — | — | 24m ago |
| [Catiecli](https://lmspeed.net/provider/skyag-xiamu-asia) | 0.00% | 0.00% | 99.97% | 99.97% | — | — | 0 | — | — | 27m ago |
| [SMNet Koyeb Proxy](https://lmspeed.net/provider/smnet-koyeb-proxy) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [SMNet Studio](https://lmspeed.net/provider/smnet-studio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 53s ago |
| [Square LLM Hub](https://lmspeed.net/provider/square-llm-hub) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 29m ago |
| [酸枝云](https://lmspeed.net/provider/suanzhi-cloud) | 0.00% | 0.00% | 62.64% | 62.64% | — | — | 0 | — | — | 3m ago |
| [Sub2API](https://lmspeed.net/provider/sub-adrenjc-cn) | 0.00% | 0.00% | 30.92% | 30.92% | — | — | 0 | — | — | 25m ago |
| [GPT0 Shop API](https://lmspeed.net/provider/sub-gpt0-shop) | 0.00% | 0.00% | 68.76% | 68.76% | — | — | 0 | — | — | 24m ago |
| [Cita777 Sub API](https://lmspeed.net/provider/sub1-cita777-me) | 0.00% | 0.00% | 3.80% | 3.80% | — | — | 0 | — | — | 25m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-fenglq-com) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 24m ago |
| [Sub2API](https://lmspeed.net/provider/sub2api-ttzqmel-cn) | 0.00% | 0.00% | 44.20% | 44.20% | — | — | 0 | — | — | 25m ago |
| [Soul 公益站](https://lmspeed.net/provider/sunlea-de) | 0.00% | 0.00% | 38.02% | 38.02% | — | — | 0 | — | — | 24m ago |
| [温云](https://lmspeed.net/provider/sxtuyxrxcgim-ap-northeast-1-clawcloudrun-com) | 0.00% | 0.00% | 17.16% | 17.16% | — | — | 0 | — | — | 25m ago |
| [TanAPI](https://lmspeed.net/provider/tanapi) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [TeamPlus](https://lmspeed.net/provider/teamplus) | 0.00% | 0.00% | 10.15% | 10.15% | — | — | 0 | — | — | 27m ago |
| [天枢](https://lmspeed.net/provider/tian-shu-org) | 0.00% | 0.00% | — | — | — | — | 0 | — | — | 22m ago |
| [天智大模型网关](https://lmspeed.net/provider/tianzhi-llm-gateway) | 0.00% | 0.00% | 23.40% | 23.40% | — | — | 0 | — | — | 28m ago |
| [Tokaify](https://lmspeed.net/provider/tokaify) | 0.00% | 0.00% | 99.06% | 99.06% | — | — | 0 | — | — | 22m ago |
| [UnifyLLM](https://lmspeed.net/provider/unifyllm) | 0.00% | 0.00% | 99.53% | 99.53% | — | — | 0 | — | — | 3m ago |
| [Cerebras Sandbox](https://lmspeed.net/provider/v-ag-api-eu-cc) | 0.00% | 0.00% | 16.69% | 16.69% | — | — | 0 | — | — | 15m ago |
| [Yixya API](https://lmspeed.net/provider/veloera) | 0.00% | 0.00% | 21.71% | 21.71% | — | — | 0 | — | — | 16m ago |
| [Veloera (HF Space)](https://lmspeed.net/provider/veloera-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 2m ago |
| [Undy API](https://lmspeed.net/provider/vip-undyingapi-com) | 0.00% | 0.00% | 99.87% | 99.87% | — | — | 0 | — | — | 16m ago |
| [Wataruu CLI Proxy](https://lmspeed.net/provider/wataruu-cli-proxy) | 0.00% | 0.00% | 14.75% | 14.75% | — | — | 0 | — | — | 26m ago |
| [无限畅享版](https://lmspeed.net/provider/wuxian-changxiangban) | 0.00% | 0.00% | 8.99% | 8.99% | — | — | 0 | — | — | 28m ago |
| [ChatGTP](https://lmspeed.net/provider/www-chatgtp-cn) | 0.00% | 0.00% | 98.78% | 98.78% | — | — | 0 | — | — | 55s ago |
| [Codex Easy](https://lmspeed.net/provider/www-codexeasy-com) | 0.00% | 12.45% | 92.86% | 92.86% | — | — | 0 | — | — | 26m ago |
| [发现AI](https://lmspeed.net/provider/www-findcg-com) | 0.00% | 0.00% | 98.12% | 98.12% | — | — | 0 | — | — | 26m ago |
| [至强API](https://lmspeed.net/provider/www-go1c-cn) | 0.00% | 0.00% | 4.55% | 4.55% | — | — | 0 | — | — | 25m ago |
| [Harui](https://lmspeed.net/provider/www-harui-edu-kg) | 0.00% | 0.00% | 46.30% | 46.30% | — | — | 0 | — | — | 1m ago |
| [Liuwang API](https://lmspeed.net/provider/www-liuwang520-xyz) | 0.00% | 0.00% | 99.88% | 99.88% | — | — | 0 | — | — | 23m ago |
| [MN API](https://lmspeed.net/provider/www-mnapi-com) | 0.00% | 0.00% | 32.96% | 32.96% | — | — | 0 | — | — | 53s ago |
| [逆龙傲公益站](https://lmspeed.net/provider/www-nlacloud-shop) | 0.00% | 0.00% | 36.28% | 36.28% | — | — | 0 | — | — | 24m ago |
| [米醋API](https://lmspeed.net/provider/www-openclaudecode-cn) | 0.00% | 0.00% | 98.48% | 98.48% | — | — | 0 | — | — | 27m ago |
| [汪汪中转站](https://lmspeed.net/provider/www-qianweikeji-fun) | 0.00% | 82.06% | 60.72% | 60.72% | — | — | 0 | — | — | 22m ago |
| [QQ Code](https://lmspeed.net/provider/www-qqcode-cc) | 0.00% | 0.00% | 63.49% | 63.49% | — | — | 0 | — | — | 26m ago |
| [GOU API](https://lmspeed.net/provider/www-rc-yun-cn) | 0.00% | 0.00% | 40.17% | 40.17% | — | — | 0 | — | — | 27m ago |
| [UniAiX](https://lmspeed.net/provider/www-uniaix-com) | 0.00% | 0.00% | 89.40% | 89.40% | — | — | 0 | — | — | 28m ago |
| [WXKYW API](https://lmspeed.net/provider/wxkyw-dpdns-org) | 0.00% | 0.00% | 77.23% | 77.23% | — | — | 0 | — | — | 15m ago |
| [Wxstudio](https://lmspeed.net/provider/wxstudio) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 16m ago |
| [wzjself中转站](https://lmspeed.net/provider/wzjself-org) | 0.00% | 0.00% | 43.61% | 43.61% | — | — | 0 | — | — | 25m ago |
| [WONG公益站](https://lmspeed.net/provider/wzw-pp-ua) | 0.00% | 67.93% | 96.73% | 96.73% | — | — | 0 | — | — | 29m ago |
| [线衣api](https://lmspeed.net/provider/xianyi-zeabur-app) | 0.00% | 0.00% | 0.01% | 0.01% | — | — | 0 | — | — | 15m ago |
| [小豆包API](https://lmspeed.net/provider/xiaodoubao-api) | 0.00% | 0.00% | 24.63% | 24.63% | — | — | 0 | — | — | 29m ago |
| [Xiaomimimo API](https://lmspeed.net/provider/xiaomimimo-api) | 0.00% | 0.00% | 22.68% | 22.68% | — | — | 0 | — | — | 29m ago |
| [Xiaomimimo Token Plan CN](https://lmspeed.net/provider/xiaomimimo-token-plan-cn) | 0.00% | 0.00% | 60.97% | 60.97% | — | — | 0 | — | — | 26m ago |
| [Xinapi](https://lmspeed.net/provider/xinapi) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [Xmdbd](https://lmspeed.net/provider/xmdbd) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 15m ago |
| [羊羊羊的API](https://lmspeed.net/provider/yangyangyang-api) | 0.00% | 0.00% | 38.37% | 38.37% | — | — | 0 | — | — | 2m ago |
| [SmokeDivine AI](https://lmspeed.net/provider/yansd666-com) | 0.00% | 0.00% | 99.76% | 99.76% | — | — | 0 | — | — | 23m ago |
| [YouYouMao API](https://lmspeed.net/provider/youyoumao-site) | 0.00% | 0.00% | 1.35% | 1.35% | — | — | 0 | — | — | 25m ago |
| [YSQD CLI Proxy](https://lmspeed.net/provider/ysqd-cli-proxy) | 0.00% | 0.00% | 17.59% | 17.59% | — | — | 0 | — | — | 28m ago |
| [Yuan API](https://lmspeed.net/provider/yuan-api) | 0.00% | 0.00% | 99.78% | 99.78% | — | — | 0 | — | — | 27m ago |
| [Sub2API](https://lmspeed.net/provider/yuzheng-me) | 0.00% | 0.00% | 99.77% | 99.77% | — | — | 0 | — | — | 23m ago |
| [ZetaTechs API](https://lmspeed.net/provider/zetatechs-api) | 0.00% | 0.00% | 99.17% | 99.17% | — | — | 0 | — | — | 3m ago |
| [中软 VO (HF Space)](https://lmspeed.net/provider/zhongruan-vo-hf) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 52s ago |
| [Zone Veloera](https://lmspeed.net/provider/zone-veloera) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 53s ago |
| [左大臣](https://lmspeed.net/provider/zuodachen-zdc-mom) | 0.00% | 0.00% | 0.00% | 0.00% | — | — | 0 | — | — | 24m ago |
| [国信新网](https://lmspeed.net/provider/zygf-guoxincloud-cn-1025) | 0.00% | 0.00% | 75.15% | 75.15% | — | — | 0 | — | — | 15m ago |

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
