---
layout: post
title: "LLM Price Watch — November 30, 2026"
date: 2026-11-30 00:00:00 -0500
summary: "November's market snapshot: OpenRouter's free catalog has rotated, DeepSeek search and fetch calls are now free, Alibaba retired the Qwen4-Max preview, Xiaomi moved from MiMo-V2.5 to V2.6, and OpenCode Go remains a $10 coding-agent subscription."
---

## 🚨 Top changes today

| Change | Why it matters |
|---|---|
| **OpenRouter's free pool has rotated** | The current first-party free collection highlights **Nemotron 3 Ultra**, **ERNIE-5.5-Flash-Preview**, **Nemotron 3.5 Super VL**, and Google **Gemma 4** variants at $0/M. Free variants remain rate-limited. |
| **DeepSeek Search and Fetch are now unmetered tool calls** | Starting **November 18, 2026 at 12:00 Beijing time**, model-triggered Search and Fetch calls no longer carry a separate tool charge; returned content is still billed as model tokens. |
| **Alibaba retired Qwen4-Max-Preview** | The preview ended at **10:00 Beijing time on November 25**. The old model ID still routes to Qwen4-Max, but the preview discount no longer applies. |
| **Xiaomi moved the MiMo line forward** | MiMo-V2.5 and V2.5-Pro were deprecated on October 21. The current overseas table lists **MiMo-V2.6-Flash at $0.14 input / $0.28 output** and **MiMo-V2.6-Pro at $0.435 / $0.87**, with cheaper batch prices. |
| **OpenCode Go is still $10/month** | The current Go page continues to advertise DeepSeek V4.1 Flash with a temporary 4x usage display, while the newer Go documentation lists a broader and changing model catalog. Treat the model list and promotional multipliers as live terms, not permanent entitlements. |
| **Azure is a governance route, not a clean price comparison today** | Microsoft's public DeepSeek Foundry table currently shows **$-** for token prices, including V4 Pro and V4 Flash, so this report does not invent a per-token Azure price. |

Sources: [OpenRouter free models](https://openrouter.ai/collections/free-models), [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing/), [Alibaba Token Plan updates](https://help.aliyun.com/en/model-studio/token-plan-product-updates), [Xiaomi overseas pricing](https://mimo.mi.com/docs/price), [OpenCode Go](https://dev.opencode.ai/go), [Azure Foundry DeepSeek pricing](https://azure.microsoft.com/en-us/pricing/details/ai-foundry-models/deepseek/).

## OpenRouter free access

The current free collection is a moving catalog rather than a fixed promise. The first-party page currently ranks these notable free routes:

| Model / route | Current page price | Context / note |
|---|---:|---|
| NVIDIA Nemotron 3 Ultra (free) | **$0/M input and output** | Up to 1M context; agent orchestration and coding use cases |
| Baidu ERNIE-5.5-Flash-Preview (free) | **$0/M input and output** | About 1.02M context; coding and agentic use cases |
| NVIDIA Nemotron 3.5 Super VL (free) | **$0/M input and output** | 1M context; multimodal documents, screenshots and video |
| Google Gemma 4 26B A4B (free) | **$0/M input and output** | 262K context; multimodal and tool calling |
| `openrouter/free` | **$0 route price** | Chooses among compatible free models |

OpenRouter says free variants ending in `:free` are rate-limited to 20 requests/minute and 50 requests/day, with a higher daily cap after buying credits. The page also warns that other $0 models can have provider-specific limits. “Free” therefore means no model-token charge, not guaranteed production capacity.

Source: [OpenRouter free-model collection](https://openrouter.ai/collections/free-models).

## DeepSeek direct API

DeepSeek's current pricing page makes two changes worth recording:

1. **Search API** is $0.75 per 1,000 successful requests and **Fetch API** is $0.75 per 1,000 requests as standalone services.
2. When those tools are triggered by a model call, the tool calls themselves became free at 12:00 Beijing time on November 18, 2026. The retrieved text is appended to context and billed at the selected model's token rate.

This is a real savings for agent workflows that use the model-integrated tools, but it is not free research context: the returned tokens still count.

The page also lists 50%-off limited-time prices for DeepSeek speech services:

| Service | List price | Limited-time price |
|---|---:|---:|
| Text-to-speech | $0.45 / 10,000 characters | $0.225 |
| Speech-to-text | $0.116 / audio hour | $0.058 |

Model pricing remains subject to change, so the direct pricing page is the source of truth before funding an account.

Source: [DeepSeek Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/).

## OpenCode Go

OpenCode Go remains a **$10/month** subscription intended for coding agents. The current landing page displays:

| Model | Estimated requests / 5 hours | Monthly usage display |
|---|---:|---:|
| DeepSeek V4.1 Flash | 26,000 during the displayed 4x promotion | $60 during the displayed promotion |
| MiMo-V2.5 | 30,100 | $60 |
| Muse Spark 1.3 Contributor | 45,300 | $60 |
| GLM-5.3-Flash | 6,320 | $60 |
| MiniMax M3 | 3,200 | $60 |

The newer Go documentation lists additional models including Grok 4.7, Claude Haiku 5.5, Gemini 4 Argon Contributor, LongCat 2.5 Preview Free, Step 5 Preview Free and Cat Jam Free, while also saying that the list changes as models are tested and added. The landing page and documentation are therefore both useful but not interchangeable: the landing page shows current promotional usage examples, while the docs describe the provider and model-selection workflow.

Go works like a provider with its own API key and can be connected through OpenCode's `/connect` flow. The subscription is for a single-member personal workspace.

Sources: [OpenCode Go landing page](https://dev.opencode.ai/go), [OpenCode Go documentation](https://dev.opencode.ai/v2/docs/console/go/).

## Chinese direct APIs

### Alibaba Cloud Model Studio

Alibaba's update log records that **Qwen4-Max-Preview was retired on November 25, 2026**. Existing calls using the preview ID are automatically routed to Qwen4-Max, but the preview discount no longer applies. This is a correction to any deal list that still describes Qwen4-Max-Preview as an active discounted promotion.

The pricing page continues to show regional and context-length tiers, plus a 90-day free quota for eligible new activations or model releases. The free quota is not universal: the page explicitly distinguishes China/Beijing availability from international regions.

Sources: [Alibaba Token Plan updates](https://help.aliyun.com/en/model-studio/token-plan-product-updates), [Alibaba model pricing](https://help.aliyun.com/en/model-studio/model-pricing).

### Xiaomi MiMo

The current overseas pricing table lists:

| Model | Cache-hit input | Cache-miss input | Output |
|---|---:|---:|---:|
| MiMo-V2.6-Pro | $0.0036/M | $0.435/M | $0.87/M |
| MiMo-V2.6-Flash | $0.0028/M | $0.14/M | $0.28/M |

Batch pricing is half of the real-time price for these models. Xiaomi's price documentation says MiMo-V2.5 and MiMo-V2.5-Pro were deprecated at 10:00 Beijing time on October 21, 2026. The old V2.5 model page still exists, but it should not be treated as the current route.

The separate MiMo Token Plan remains listed at **$6/month or ¥39/month** for its entry tier. Subscription quota and pay-as-you-go API balance are separate systems.

Sources: [Xiaomi pricing and deprecation notice](https://mimo.mi.com/docs/price), [Xiaomi Token Plan pricing](https://mimo.mi.com/docs/en-US/quick-start/faq/token-plan/Plans%26Pricing).

### Tencent Cloud TokenHub

Tencent's current TokenHub table lists **GLM-5.3-Flash at $0.11116/M input, $0.38907/M output and $0.03196/M cached input** on the international pricing page. The same table lists vendor-direct DeepSeek V4.1 Flash at $0.15/$0.60 off-peak with $0.003 cache hits, and peak pricing at $0.30/$1.20.

These are Tencent TokenHub prices, not a claim about the direct DeepSeek account or another Tencent product's subscription credits.

Source: [Tencent Cloud TokenHub model pricing](https://indonesia.tencentcloud.com/pt/document/product/1300/78937).

## Azure AI Foundry

The public Microsoft DeepSeek pricing page currently lists DeepSeek V4 Pro Global and DeepSeek V4 Flash Global, but displays **$-** for input, cached input and output. The public provisioned table likewise shows dashes rather than a usable hourly or monthly number for the visible models.

That means the current verified conclusion is:

- Azure Foundry remains relevant when Microsoft-hosted governance, geography and enterprise procurement matter.
- The public page does not support a responsible numeric $/M comparison for the current DeepSeek rows.
- Do not copy September's numeric Azure V4 prices forward without a fresh catalog or signed-in calculator result.

Source: [Microsoft Azure Foundry DeepSeek pricing](https://azure.microsoft.com/en-us/pricing/details/ai-foundry-models/deepseek/).

## Low-cost subscriptions

| Plan | Current verified price | Classification | Watch point |
|---|---:|---|---|
| OpenCode Go | **$10/month** | coding-agent provider/API | Model list and promotional usage change |
| Xiaomi MiMo Token Plan | **$6/month or ¥39/month** entry tier | tool-oriented plan | Separate from pay-as-you-go API balance |
| OpenRouter free tier | **$0 platform plan** | general API/chat access | 50 requests/day on the free plan; free model limits also apply |

OpenCode's current Go page is the strongest verified coding-agent subscription in the $3-$10 range for this snapshot. Alibaba's Token Plan remains worth watching, but the Qwen4-Max preview discount is no longer current.

## Best value today

1. **For no-cost experimentation:** start with the current OpenRouter free collection, especially Nemotron 3 Ultra, ERNIE-5.5-Flash-Preview, Nemotron 3.5 Super VL or Gemma 4. Confirm the model-specific limit before using it in an unattended agent.
2. **For a low-cost coding-agent subscription:** OpenCode Go remains $10/month, but treat its displayed 4x DeepSeek usage as a temporary promotion.
3. **For direct Chinese API price/value:** Xiaomi MiMo-V2.6-Flash at $0.14/$0.28 and Tencent's GLM-5.3-Flash at roughly $0.11/$0.39 are the clearest current first-party prices found in this scan.
4. **For research-heavy DeepSeek agents:** the integrated Search/Fetch calls are now free as tool calls, but the returned context is still billed.
5. **For Azure:** use Foundry for governance and deployment fit, not a supposed bargain token price; the public table currently reports dashes.

## Verification notes

This report records pages available on November 30, 2026. Prices, free pools, model IDs, quotas, regional availability and promotional terms can change without notice. A GitHub report is a publication commit, not proof that the GitHub Pages build has completed; deployment status must be checked separately.
