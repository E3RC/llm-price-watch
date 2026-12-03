---
layout: post
title: "LLM Price Watch — December 2, 2026"
date: 2026-12-02 00:00:00 -0500
summary: "OpenRouter's DeepSeek routes reward different cache profiles, OpenCode lists two temporary zero-retention free routes, and Go's paid models share one allowance."
---

## 🚨 Top changes today

| Change | Why it matters |
|---|---|
| **DeepSeek V4.1 Flash from $0.051 in / $0.48 out on OpenRouter** | Wafer has cheap uncached input, but its $0.018 cache-read rate makes River worth comparing on long coding sessions. |
| **Two temporary free, zero-retention routes on OpenCode Console** | Hy4 Flash Free and DeepSeek V4.1 Flash Free are both documented as no-training by their providers. Availability is not a quota guarantee. |
| **OpenCode Go uses one paid allowance across models** | Model-specific monthly figures are single-model equivalents, not independent balances. Switching models does not reset the shared allowance. |
| **Command Code clarified what $1 buys** | Go's subscription allowance funds the agent/CLI, not API requests. Its Provider API can use separately funded or eligible free credits; GOAT includes API use against plan credits. |

Prices are USD per million tokens unless noted. Free routes, provider slots, and promotions can change.

## OpenCode Go

| Tier | Cost | Access type |
|---|---:|---|
| Go | $10/month | Provider API for supported coding agents |
| Go Plus | $40/month | Same access model, higher usage limits |
| Go Teams | $20/member/month, two-member minimum | Individual allowance per member |

The five-hour cap is 20% of the monthly allowance and the weekly cap is 50%. A model with a higher single-model allowance consumes a smaller proportion for the same metered spend. Treat the provider's current model list and allowance display as authoritative, not a historical multiplier. [OpenCode Go documentation](https://opencode.ai/docs/console/go/)

### OPENCODE FREE / PREVIEW DEALS

| Model | Access type | Price and caveat |
|---|---|---|
| `hy4-flash-free` | OpenCode Console API | $0, temporary, zero retention and no training per provider |
| `deepseek-v4.1-flash-free` | OpenCode Console API | $0, temporary, zero retention and no training per provider |
| `tidepool-alpha-free`, `seaglass-alpha-free` | Console preview routes | Free previews; review retention/training before sending private code |
| GLM 5.3 | Console metered API | $0.56 in / $1.76 out at listed 60% discount |
| DeepSeek V4.1 Flash | Console metered API | $0.12 in / $0.48 out / $0.0024 cached at listed 60% discount |

The two no-training free models don't have a verified expiry date or request cap here. Console promotional rates are not a promise about a Go subscription's request capacity. [OpenCode Console model catalog](https://opencode.ai/docs/console/models/)

## OPENROUTER DEALS

| DeepSeek V4.1 Flash route | Access type | Input | Output | Cache read |
|---|---|---:|---:|---:|
| Wafer, low-priced slot | OpenAI-compatible API | $0.051 | $0.48 | $0.018 |
| River | OpenAI-compatible API | $0.12 | $0.48 | $0.0024 |
| Relace | OpenAI-compatible API | $0.12 | $0.50 | $0.003 |
| Fireworks Spot | OpenAI-compatible API | $0.15 | $0.60 | $0.003 |
| DeepSeek direct, off-peak | Vendor API | $0.15 | $0.60 | $0.003 |

At these rates, River overtakes the cheaper Wafer slot above roughly **82% input cache hits** if output usage is the same and all other charges are ignored. Compare the actual provider slot, measured cache hits, reliability, and data terms before routing production traffic. [OpenRouter provider table](https://openrouter.ai/deepseek/deepseek-v4.1-flash) · [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing/)

## NEW MODELS

- **Hy4 Flash** is listed on Tencent's international metered service and as a separate temporary free Console route. Neither fact makes the vendor API generally free. [Tencent TokenHub pricing](https://www.tencentcloud.com/document/product/1300/78937) · [OpenCode Console](https://opencode.ai/docs/console/models/)
- **MiniMax M3.1 Flash** is a distinct, lower-cost entry in MiniMax's direct API table. [MiniMax pricing](https://platform.minimax.io/docs/guides/pricing-paygo)
- **Tidepool Alpha and Seaglass Alpha** are current free preview listings, not confirmed vendor identities or necessarily same-day model launches. [OpenCode Console](https://opencode.ai/docs/console/models/)

## DIRECT CHINESE API PRICING

| Official route | Access type | Input | Output | Cache read |
|---|---|---:|---:|---:|
| [DeepSeek V4.1 Flash](https://api-docs.deepseek.com/quick_start/pricing/), off-peak | Vendor API | $0.15 | $0.60 | $0.003 |
| [Xiaomi MiMo V2.6 Flash](https://mimo.mi.com/en-US/price/pay-as-you-go) | Vendor API | $0.14 | $0.28 | $0.0028 |
| [MiniMax M3.1 Flash](https://platform.minimax.io/docs/guides/pricing-paygo) | Vendor API | $0.15 | $0.60 | $0.015 |
| [Tencent Hy4 Flash](https://www.tencentcloud.com/document/product/1300/78937), international | Vendor API | $0.07 | $0.281 | $0.003 |

[Alibaba Model Studio](https://help.aliyun.com/en/model-studio/model-pricing) lists Qwen4 Max across deployment modes; compare matching regions and context tiers before extrapolating. Moonshot, Zhipu, Baidu, ByteDance, StepFun, SenseNova, and 01.AI were on the research shortlist, but this post does not quote unverified direct rates for them. A reseller rate is not a vendor-direct quote.

## AZURE AI FOUNDRY COMPARISON

Microsoft's [DeepSeek pricing page](https://azure.microsoft.com/en-us/pricing/details/ai-foundry-models/deepseek/) lists V4.1 Flash Global under serverless pricing but displayed dashes in the public rate cells. Direct DeepSeek, OpenRouter, and OpenCode have visible token prices above; Azure can't be ranked cheaper or dearer from this evidence. Use the signed-in Azure calculator for the intended region, deployment type and offer.

| Mode | What to compare |
|---|---|
| Azure serverless PAYG | Confirm USD input/output/cache rates, Global versus other deployment geography, quota and available region. |
| Azure provisioned | Compare throughput, required PTUs and effective commitment over the workload. No V4.1 commitment or price is inferred from older DeepSeek entries. |
| Azure managed compute | Compare instance or endpoint hours and achieved throughput, not headline token rates. |
| Fireworks on Foundry | Treat partner billing and data handling separately; Microsoft documents data sharing with the partner. |

Azure can still be worth evaluating for identity, procurement, and data-governance requirements. Availability in a US region, residency for a named SKU, and trial eligibility need separate verification. [Azure data privacy](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy) · [Fireworks on Foundry privacy](https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/privacy-compliance-faq)

## FREE ACCESS

- **OpenRouter Free Router:** general OpenAI-compatible API that chooses among compatible free models. Typical `:free` model limits are 20 requests/minute and 50/day, with a higher daily limit after a qualifying credit purchase. Check capabilities and privacy per route. [OpenRouter free catalog](https://openrouter.ai/collections/free-models/)
- **OpenCode:** start with the two documented no-training routes above for $0 testing. Don't assume that other free or contributor models have the same retention or training terms. [OpenCode model policies](https://opencode.ai/docs/console/models/)

## LOW-COST SUBSCRIPTIONS

| Plan | Price | Access type |
|---|---:|---|
| [Command Code Go](https://commandcode.ai/docs/plans/go) | $1/month | Agent/CLI allowance; API can use separate eligible credits, not Go plan credits |
| [Command Code GOAT](https://commandcode.ai/docs/plans/goat) | $10/month | Agent/CLI and included Provider API access against plan credits |
| [OpenCode Go](https://opencode.ai/docs/console/go/) | $10/month | Supported coding-agent API; shared proportional allowance |

[Command Code Provider API terms](https://commandcode.ai/docs/provider) distinguish a documented endpoint from what the subscription actually pays for.

## BEST VALUE TODAY

For no-cost testing, start with OpenCode's two verified no-training free routes. For metered coding, benchmark direct DeepSeek against the lowest OpenRouter slot on the same workload, especially if prompts are cache-heavy. Keep Azure on the shortlist when governance matters, not because of an unverified rate. These are point-in-time observations; check the linked price and terms before committing spend.
