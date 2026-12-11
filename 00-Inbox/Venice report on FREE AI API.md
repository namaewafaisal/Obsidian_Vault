I'll dig into this properly — provider-by-provider, with sources, and then verify what's still true as of today. Let me start wide.

Good starting map. Now let me pull the actual source pages and verify claims rather than trusting aggregator blogs.

Now let me check the Reddit threads and verify the providers' own documentation directly, plus chase the uncensored/free-endpoint angle.

# Free-API Stack for OpenCode + Hermes: Verified Report (10 Dec 2026)

## 0. Headline findings before anything else

Four things you need to internalize, because they invalidate most of what you'll read on Reddit and on the aggregator blogs:

1. **The free-API landscape shrank hard in 2026.** Cerebras (16 Jul), Mistral (~5 Nov), GitHub Models (30 Jul), Chutes (Mar), Together, Hugging Face all dropped or gutted free access. Any list older than ~August is fiction. Reddit threads you'll find are largely from that era.
2. **Nobody gives you "millions of tokens" on a flagship model for free, at scale, indefinitely — except two Chinese providers and Cloudflare.** The honest ceiling is Groq at 200K tokens/day/model, Cloudflare at ~147K output tokens/day, LongCat at 500K–5M tokens/day. OpenRouter's "19 free models" sounds great and is actually 50 requests/day.
3. **OpenCode's own free models only work inside OpenCode.** Verified: other clients get `403 FreeTierError: OpenCode's free tier can only be used from within OpenCode`. So Hermes cannot use them. If you want one stack that serves both harnesses, you need *keyed, OpenAI-compatible* providers — which is what the rest of this report is.
4. **OpenCode v1 is dead for free models.** `opencode-ai` on npm still installs 1.19.6, which "no longer supports free models." You need `@opencode/cli` v2.x.

**The "unchanged workflow" trick is simpler than you think:** both harnesses accept an arbitrary OpenAI-compatible `baseURL` + key env var. Define each provider once in each config, then switch with `/models` (OpenCode) or `/model` (Hermes). The workflow doesn't change when the API changes — only the selected model string does.

---

## 1. Reality check table — claims vs. truth, as of today

| Claim you'll see | True today? | Evidence |
|---|---|---|
| "Cerebras: 1M tokens/day free, no card" | **No.** $5 credit, 30 days, card required | Cerebras ended open free tier 21 Jul 2026; 5 RPM / 30K TPM / 1M TPD on trial |
| "Mistral free tier, $10/month credits" | **No.** Free plan excludes API; keys return `402 billing_no_api_budget_configured` | Since ~5 Nov 2026; free mode = Vibe + Studio only |
| "GitHub Models free with a GitHub account" | **No.** Retired 30 Jul 2026 | API, playground, BYOK all gone |
| "Chutes free 200 req/day" | **No.** "We do not offer a free tier at this time" | Own pricing page; $3/mo 300 req/day since Mar 2026 |
| "UncloseAI free, no key, unlimited" | **No, currently.** Public beta closed, key required, registration shut | Site comments 26d ago; check `uncloseai.com` for reopening |
| "Gemini free: 1,500 RPD at 10 RPM" | **Partly.** Google stopped publishing per-model numbers | Limits now only in AI Studio, per project; Reddit's "10 RPM/20 RPD" is unofficial |
| "OpenRouter free tier is generous" | **No.** 50 req/day | 1,000/day only after ≥$10 lifetime purchase |
| "SambaNova free tier" | **Contested.** 20 RPM/20 RPD/200K TPD documented; multiple users report a card is now demanded | Treat as unreliable |
| "Pollinations free, no key" | **Weakened.** Capped at 100 replies/day/IP from 26 Nov 2026 | ~4 RPM |
| "Hugging Face free inference" | **Effectively no.** $0.10/month credits | — |
| "Kiro free 50 credits/month" | **True but** ToS bars third-party harnesses | Use via key anyway at your own risk |

---

## 2. Tier A — real, keyless or email-only, usable by both harnesses

These are the ones worth building on. All are OpenAI-compatible.

### 2.1 Groq — best latency, best free volume that actually exists
- **Endpoint:** `https://api.groq.com/openai/v1` · auth: `GROQ_API_KEY` · no card
- **Verified limits** (their own rate-limit table, today): `gpt-oss-120b`, `gpt-oss-20b`, `qwen3.8-27b` all **30 RPM / 1,000 RPD / 8,000 TPM / 200,000 TPD**. Whisper-large-v3 20 RPM / 2,000 RPD.
- **Renewal:** rolling minute + daily reset.
- **Data:** not retained by default; logs up to 30 days for abuse, opt-out available.
- **Catch:** 8K TPM means one large repo context eats a whole minute. Groq is for short agent turns, not bulk reads.
- **Verdict:** the single best free provider for an agent. ~6M tokens/month per model at cap.

### 2.2 Google Gemini — largest context, best model quality
- **Endpoint (OpenAI-compat):** `https://generativelanguage.googleapis.com/v1beta/openai/` · `GEMINI_API_KEY`
- **Models on free tier:** Gemini 4 Hydrogen, 3.8/3.6 Flash, 3.5/3.1 Flash-Lite, Gemma 4 (31B, 26B A4B). Gemma 4 has *no paid tier at all*. Gemini 2.5 Flash was retired 1 Dec 2026 → routed to 3.5-flash-lite.
- **Limits:** unpublished; visible per project in AI Studio. Resets midnight Pacific.
- **Data:** free tier prompts may train Google and be human-reviewed. EEA/UK/CH: paid terms apply for end-user serving.
- **Verdict:** best quality and 1M context. Use for planning/architecture; keep proprietary code off it if that matters.

### 2.3 Cloudflare Workers AI — highest practical daily token budget after LongCat
- **Endpoint (OpenAI-compat):** `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1` · `CLOUDFLARE_API_TOKEN` · no card
- **Verified:** 10,000 Neurons/day, reset 00:00 UTC. ≈49K output tokens/day on Llama 3.3 70B, ≈147K on gpt-oss-120b, ≈287K on Llama 3.1 8B.
- **Not on free billing** (need Workers Paid): kimi-k2.6, kimi-k2.7-code, glm-5.2/5.3/5.3-flash, deepseek-v4-flash, deepseek-v4-pro.
- **Data:** does not train on your content.
- **Verdict:** where Llama 3.3 70B is still free after Groq and OpenRouter dropped it. 300 RPM default.

### 2.4 LongCat (Meituan) — the actual largest free token grant
- **Endpoint:** `https://api.longcat.chat/openai` · key from `longcat.chat/platform`
- **Limits:** 500K tokens/day default, **up to 5M tokens/day on request**. LongCat-2.5-Preview has 1M context.
- **Data:** loose; Chinese platform.
- **Verdict:** explicitly documents Claude Code / Hermes / OpenClaw / OpenCode / Kilo Code support. Highest raw quota in this report by an order of magnitude. Apply for the increase.

### 2.5 Z.ai / Zhipu — free GLM, loose censorship
- **Endpoint:** `https://api.z.ai/api/paas/v4` (intl) · `ZAI_API_KEY` · no card, no real-name for chat API
- **Free models:** `GLM-4.7-Flash` (200K ctx), `GLM-4.6V-Flash` (vision). `GLM-4.5-Flash` still free but retirement announced and requests route to 4.7.
- **Limit:** 1 concurrent request. That's the real constraint.
- **Verdict:** good quality, very loose refusals, but 1-concurrency makes it a single-agent-only provider.

### 2.6 OVHcloud AI Endpoints — no key at all, EU-hosted
- **Endpoint:** `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1` · any dummy key string
- **Limit:** 2 RPM per IP, per model. 20+ open-weight models incl. Qwen3.5-397B, gpt-oss-120b.
- **Data:** EU data centres.
- **Verdict:** zero setup, zero identity. 2 RPM is the floor, not a workhorse — but as a last-resort fallback it costs nothing to keep in the chain.

### 2.7 apisfreellm.com — uncensored, no key, 10M tokens/day
- **Endpoint:** `https://api.apisfreellm.com/v1` · model `free-ai` · any key string
- **Limits:** 10,000 requests **or** 10M tokens/day per IP, reset 00:00 UTC; 1 rps, 3 burst, 2 parallel; 32K context, 16K output.
- **Model:** ~35B uncensored fine-tune. Only two hard rules (no CSAM, no mass-casualty weapons instruction).
- **Data:** treat as public — no passwords/keys/contracts.
- **Verdict:** the single best uncensored option, and one of the highest token caps here. 35B is weak at long multi-step code, fine for chat/draft/extraction.

### 2.8 Kilo Code gateway — no key, 200 req/hr
- **Endpoint:** `https://api.kilo.ai/api/gateway` · no key needed
- **Models:** `kilo-auto/free`, `nemotron-3.5-lightning:free`, `nemotron-3-ultra-550b-a55b:free`, `nemotron-3.5-super-vl:free`, `glyph-cluster`, `mimo-v2.6-flash:free`.
- **Limit:** 200 req/hr per IP.
- **Data:** `kilo-auto` may route to providers that log. NVIDIA endpoints are trial-only, "do not submit personal or confidential data."
- **Verdict:** highest request rate of the keyless options. 1M context on the Nemotron models.

### 2.9 ModelScope — 2,000 RPD, but needs Alibaba binding
- **Endpoint:** `https://api-inference.modelscope.cn/v1` · `MODELSCOPE_API_KEY`
- **Limit:** 2,000 RPD total, ≤500 RPD/model, dynamic concurrency.
- **Friction:** Alibaba Cloud account + real-name verification. Qwen3.5-35B-A3B, Qwen3.5-27B.
- **Verdict:** good quota, annoying onboarding, untestable from outside mainland China.

### 2.10 Pollinations — 100/day now
- **Endpoint:** `https://text.pollinations.ai/openai` · no key · model `gpt-oss-20b`
- Capped to 100 replies/day/IP. Keep as a filler.

---

## 3. Tier B — real, but gated or restricted

| Provider | Endpoint | Free reality | Blocker |
|---|---|---|---|
| **OpenRouter** | `https://openrouter.ai/api/v1` | 20 RPM, 50 RPD, 19 `:free` models | Card optional; 1,000 RPD needs $10 lifetime. Upstream 429s common — 4 of 19 refused in one test |
| **NVIDIA NIM** | `https://integrate.api.nvidia.com/v1` | 40 RPM, 100+ models incl. DeepSeek V4 Pro, Kimi K3 | No card, but **prototyping only**; needs NVIDIA AI Enterprise for production; use is logged |
| **Cohere** | `https://api.cohere.ai/compatibility/v1` | 1,000 calls/month, 20 RPM | **Non-commercial only** |
| **Nous Portal** | via `hermes setup --portal` | ~$0.10/month credits + free tier 50 RPM | Native to Hermes; near-zero token budget |
| **Runcrate** | `https://api.runcrate.ai/v1` | Weekly allowance, DeepSeek V4.1 Flash + GLM 5.3 at 1M ctx | GitHub account ≥30 days old; Google signup needs a card |
| **Inpherio** | `https://inpherio.co.uk/v1` | 100 calls/day, 30/hr | Tiny models (2B, 0.8B) |
| **Gonka** | `https://proxy.gonkabroker.com/v1` | ~1M tokens/month | SMS phone verification, no carryover |

---

## 4. Tier C — one-time credits (not renewing, but worth a key)

DeepSeek (5M tokens, 30 days, no card), Fireworks ($1, no card, 10 RPM, suspended after), Alibaba Model Studio (1M tokens/model, 90 days), AxForge (3M tokens/30 days, card *check* only, EU, no logging — genuinely private), Aion Labs (20K TPD, card check, roleplay-tuned), Cerebras ($5, 30 days, card — still the fastest inference on earth at 2,600+ tok/s).

**Cerebras deserves a special note:** it fails your no-card rule but is the best experience in the report on raw speed. If you ever add one card, add it here.

---

## 5. Uncensored options, ranked

1. **apisfreellm.com** — purpose-built uncensored fine-tune, keyless, 10M tokens/day. Best in class.
2. **Z.ai GLM-4.7-Flash** — minimal refusals, free, 200K context.
3. **LongCat-2.5** — loose, 1M context, huge quota.
4. **UncloseAI** — historically no guardrails at all, currently gated behind a closed beta.
5. **DeepSeek V4.1 Flash** — loose, and free via OpenCode/Runcrate/OpenRouter.
6. **Venice** — genuinely uncensored and private, but the API is not free: you stake DIEM for $1/day of credit per DIEM. Free web tier (10 text/15 image prompts) doesn't extend to API keys.

---

## 6. Wiring it up — the constant-workflow pattern

**OpenCode (v2 only).** `opencode.jsonc`, project or `~/.config/opencode/`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "groq": {
      "env": ["GROQ_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "https://api.groq.com/openai/v1" },
      "models": { "gpt-oss-120b": { "limit": { "context": 131072, "output": 65536 } } }
    },
    "cf": {
      "env": ["CLOUDFLARE_API_TOKEN"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "https://api.cloudflare.com/client/v4/accounts/ACCOUNT/ai/v1" },
      "models": { "gpt-oss-120b": { "modelID": "@cf/openai/gpt-oss-120b" } }
    },
    "unc": {
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "https://api.apisfreellm.com/v1" },
      "models": { "free-ai": { "limit": { "context": 32000, "output": 16000 } } }
    }
  }
}
```

`/connect` → paste key → `/models` → pick. Switching provider is one `/models` keystroke; the workflow never changes.

**Hermes.** Secrets go in `~/.hermes/.env`, everything else in `config.yaml`:

```bash
hermes config set model.provider custom
hermes config set model.base_url https://api.groq.com/openai/v1
hermes config set model.api_key '${GROQ_API_KEY}'
```

Named providers + fallback chain:

```yaml
custom_providers:
  groq:
    base_url: https://api.groq.com/openai/v1
    key_env: GROQ_API_KEY
    default_model: openai/gpt-oss-120b
  unc:
    base_url: https://api.apisfreellm.com/v1
    key_env: UNCLOSEAI_KEY
    default_model: free-ai
fallback_providers:
  - provider: groq
    model: openai/gpt-oss-120b
  - provider: unc
    model: free-ai
```

Set `agent.api_max_retries: 0` so the first 429 hands off instead of churning. `hermes doctor` validates every route.

**The one gotcha:** OpenCode's built-in free models (`big-pickle`, `deepseek-v4.1-flash-free`, `hy4-flash-free`, `mimo-v2.6-flash-free`, `flint-40b-free`, `seaglass-alpha-free`, `iceman-free`, the two Nemotron free models, `jev-1.13-free`) are OpenCode-only. In Hermes you must supply the keyed providers above. `OPENCODE_DISABLE_FREE_MODELS=1` hides them if you want a clean picker.

---

## 7. Stacking advice

Because limits are per-provider and per-model, a router multiplies capacity:

- **Default:** Gemini 3.8 Flash for reasoning, Groq `gpt-oss-120b` for fast short turns.
- **Bulk/context:** LongCat 2.5 (1M ctx), then Cloudflare gpt-oss-120b.
- **Uncensored lane:** apisfreellm, then Z.ai GLM-4.7-Flash.
- **Floor:** OVHcloud at 2 RPM, Kilo gateway at 200/hr, OpenRouter `openrouter/free`.
- **Never** rely on a single provider for a long session. Every free tier 429s eventually.

OpenCode's free list rotates weekly — 27 different models have been free since October, 11 are free today. Set your fallback *before* it disappears.

---

## 8. What I could not fully verify

- **Gemini per-model limits** — Google removed them from docs; only AI Studio shows your project's numbers. Any number you read is unofficial.
- **SambaNova** — docs say free, community says card required. Test with your own signup.
- **OpenCode's daily free allowance** — unpublished by design; error strings reveal a daily reset but no count.
- **UncloseAI** — whether/when the beta reopens.
- **Reddit threads directly** — the scrape target 403'd; I reached the content through search extracts and cross-referenced every claim against provider docs instead.

---

## 9. Bottom line

Build on **Groq, Gemini, Cloudflare, LongCat, Z.ai, apisfreellm, Kilo, OVHcloud, OpenRouter**. That's nine independent free tiers, four of them keyless, covering every one of your constraints except the fantasy of unlimited flagship tokens. Add DeepSeek/Fireworks/Alibaba/AxForge keys for burst headroom. Skip Cerebras and Mistral unless you'll add a card, and treat any guide that lists them as free-without-card as out of date.

Want me to generate the full ready-to-paste `opencode.jsonc` and Hermes `config.yaml` with all nine providers, the fallback ordering, and per-model context limits pre-filled?


---
