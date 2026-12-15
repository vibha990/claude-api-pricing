# Claude API Pricing (2026) — Model Rates & Cost Breakdown

If you are building with Anthropic's models in 2026, official Claude API pricing spans from **$0.10 / $0.50 per million tokens** on Claude Haiku 5.5 up to **$8 / $40 per million tokens** on Claude Fable 5.2 (and **$10 / $50** on Fable 5.1). Between input/output ratios, prompt caching, Batch API discounts, fast mode, and data-residency multipliers, two teams running the exact same traffic can end up with bills that are **10x apart**.

> **Want ~69% off across Haiku 5.5, Sonnet 5.5, Opus 5.5, and Fable 5.2 right now?** Compare live discounted channels and real-time uptime on [SlashModel's Claude Models page](https://slashmodel.com/models/claude) before paying full retail token rates.

This guide breaks down every official Claude API rate as of December 2026, explains the hidden multipliers that inflate production bills, walks through real-world cost math, and shows how to slash your spend across the entire Claude lineup without changing your SDK or model IDs.

## Official Claude API Pricing Table (December 2026)

Anthropic bills Claude API usage strictly on a **pay-as-you-go basis per million tokens (MTok)** with no monthly subscription required. Below are the current official rates across active flagship and previous-generation models.

| Model | Best For | Input (/MTok) | Output (/MTok) | 5m Cache Write | 1h Cache Write | Cache Read | Batch Input / Output | Context Window |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Claude Haiku 5.5** (≤100K prompt) | Classification, extraction, routing | $0.10 | $0.50 | $0.125 | $0.20 | $0.01 | $0.05 / $0.25 | 1M |
| **Claude Haiku 5.5** (>100K prompt) | High-volume long-prompt tasks | $0.50 | $2.50 | $0.625 | $1.00 | $0.05 | $0.25 / $1.25 | 1M |
| **Claude Sonnet 5.5** | Everyday coding & production apps | $2.00 | $10.00 | $2.50 | $4.00 | $0.10 | $1.00 / $5.00 | 1M |
| **Claude Opus 5.5** | Agentic coding & deep knowledge work | $4.00 | $20.00 | $5.00 | $8.00 | $0.20 | $2.00 / $10.00 | 1M |
| **Claude Fable 5.2** | Frontier reasoning & long-horizon agents | $8.00 | $40.00 | $10.00 | $16.00 | $0.20 | $4.00 / $20.00 | 1M |
| **Claude Fable 5.1** | Frontier reasoning (prior release) | $10.00 | $50.00 | $12.50 | $20.00 | $0.25 | $5.00 / $25.00 | 1M |
| **Claude Opus 5** | Legacy Opus tier | $5.00 | $25.00 | $6.25 | $10.00 | $0.50 | $2.50 / $12.50 | 1M |
| **Claude Sonnet 5** | Legacy Sonnet tier | $2.00 | $10.00 | $2.50 | $4.00 | $0.20 | $1.00 / $5.00 | 1M |
| **Claude Haiku 4.5** | Legacy fast tier | $1.00 | $5.00 | $1.25 | $2.00 | $0.10 | $0.50 / $2.50 | 200K |

### Key Takeaways From the 2026 Price Ladder

- **Output tokens cost 5x input tokens** across every current Claude model, making response verbosity and extended thinking tokens your biggest bill driver.
- **Haiku 5.5 is 10x cheaper than Haiku 4.5** on prompts up to 100K tokens ($0.10/$0.50 vs. $1/$5), making it the clearest immediate migration win for legacy apps.
- **Watch the 100K-token cliff on Haiku 5.5:** Crossing 100,000 prompt tokens moves Haiku 5.5 to a 5x pricing tier ($0.50/$2.50). By contrast, Sonnet 5.5, Opus 5.5, and Fable 5.2 include their full 1M-token context window at standard flat rates.

## How Claude API Billing Works (Discounts & Multipliers)

Sticker prices only tell half the story. In production, six pricing levers determine your actual monthly invoice:

| Pricing Lever | Official Rate Impact | Stacks With | When to Use It |
| :--- | :--- | :--- | :--- |
| **Prompt Caching (5-min TTL)** | Write: 1.25x input · Read: 0.025x–0.1x input | Batch API, Data Residency | Repeated system prompts, tool schemas, and coding sessions |
| **Prompt Caching (1-hour TTL)** | Write: 2x input · Read: 0.025x–0.1x input | Batch API, Data Residency | Long-lived RAG knowledge bases and asynchronous batches |
| **Batch API** | 50% off both input and output tokens | Prompt Caching, Data Residency | Offline evals, bulk extraction, overnight summarization (24h window) |
| **US-Only Inference** | 1.1x multiplier (+10% on all token types) | Caching, Batch API | Compliance workloads requiring US data residency |
| **Fast Mode (Opus 5.5 / Fable 5.2)** | 2x standard rates ($8/$40 Opus 5.5; $16/$80 Fable 5.2) | Prompt Caching (not Batch) | Latency-critical interactive experiences only |
| **Built-In Platform Tools** | Web Search: $10/1K searches · Managed Agents: $0.08/active hr | Standard token rates | Agentic pipelines using Anthropic-hosted search or containers |

### Why Prompt Caching Breaks Even Almost Immediately

On Claude Sonnet 5.5 and Opus 5.5, cache reads cost just **5% of fresh input** ($0.10/MTok on Sonnet 5.5; $0.20/MTok on Opus 5.5), and on Fable 5.2 they drop to **2.5%** ($0.20/MTok). Even after paying the 1.25x one-time write fee, reusing a static system prompt or repository context just **twice** within 5 minutes puts you ahead. Make sure static instructions and tool definitions stay at the top of your prompt—any dynamic timestamp or user ID before the cache breakpoint breaks cache hits.

## Claude API vs. Claude Subscriptions (Which One Do You Need?)

A common point of confusion is whether a Claude Pro or Max subscription covers API calls. They are billed separately, though higher consumer and team tiers now bundle monthly API credits:

| Plan | Monthly Price | Billing Model | Included API Credits | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Claude API (Pay-as-you-go)** | Usage-based ($0 base) | Per million tokens | N/A | Production apps, SaaS products, custom agents |
| **Claude Pro** | $20/mo ($17/mo annual) | Flat subscription | None | Individual daily chat and Claude Code use |
| **Claude Max** | $100/mo | Flat subscription | $100/mo API credits | Heavy power users building alongside chat |
| **Claude Ultra** | $200/mo | Flat subscription | $200/mo API credits | All-day heavy usage with no 5-hour limit |
| **Team (Standard / Premium)** | $20–$25 / $100–$125 per seat | Per-seat subscription | Up to $500/mo pooled | Collaborative teams needing shared workspaces |
| **Enterprise** | $20/seat/mo (20-seat min) + API | Seat + API usage | Billed at API rates | Orgs requiring SSO, SCIM, audit logs, and spend caps |

If you are building software, running automated workflows, or powering heavy **Claude Code** sessions across a team, direct API billing (or a discounted API gateway) gives you predictable scaling without 5-hour session caps.

## Real-World Claude API Cost Examples

To see how model choice and caching affect real budgets, look at three common production workloads using official December 2026 rates:

1. **RAG Knowledge Assistant (100,000 requests/month, 50K context + 1K output):**
   - *Sonnet 5.5 without caching:* 5,000 MTok input ($10,000) + 100 MTok output ($1,000) = **$11,000/month**.
   - *Sonnet 5.5 with prompt caching (95% read discount on static context):* Drops input spend to a fraction—cutting total spend to **~$1,600–$2,450/month** depending on cache-write frequency.

2. **Document Classification Pipeline (100,000 docs/month):**
   - Routing 85% of routine docs to **Haiku 5.5** ($0.10/$0.50) and escalating only 15% of complex edge cases to **Sonnet 5.5** ($2/$10) lowers your blended rate from $2/$10 to roughly **$0.39 / $1.93 per MTok**—an ~80% reduction before caching or batching.

3. **Single Claude Code Turn on Opus 5.5 (50K cache read, 2K cache write, 500 fresh input, 500 output):**
   - *Official Anthropic API:* **~$0.032 per turn** (adds up quickly across hundreds of daily coding turns).
   - *Via SlashModel's cheapest live channel:* **~$0.0097 per turn**—more than **3x cheaper** for the exact same Opus 5.5 model.

## How to Cut Your Claude API Costs by ~69% Across All Models With SlashModel

Optimizing prompts, enabling caching, and using Batch API are essential—but even after doing all three, you are still paying 100% of Anthropic's retail token rate.

> **Ready to cut your LLM bill without rewriting code?** Explore [SlashModel's unified Anthropic- and OpenAI-compatible API gateway](https://slashmodel.com/)—one API key for Claude, GPT, Gemini, DeepSeek, Kimi, and GLM with automatic multi-channel failover and prompt-cache discounts passed straight through.

You keep your exact SDK, your exact model IDs (`claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5`, `claude-fable-5-2`, `claude-fable-5-1`, or OpenRouter-style IDs), and the exact model you requested—SlashModel never swaps in a weaker model.

### Official Anthropic Pricing vs. SlashModel Pricing (All Latest Claude Models, Per 1M Tokens)

| Claude Model | Model ID | Official Input / Output | SlashModel Cheapest Live Channel | Context / Max Output | Savings |
| :--- | :--- | ---: | ---: | :---: | ---: |
| **Claude Haiku 5.5** | `claude-haiku-5-5` | $0.10 / $0.50 | **$0.031 / $0.152** | 1M / 128K | **~69% off** |
| **Claude Sonnet 5.5** | `claude-sonnet-5-5` | $2.00 / $10.00 | **$0.607 / $3.034** | 1M / 64K | **~69% off** |
| **Claude Opus 5.5** | `claude-opus-5-5` | $4.00 / $20.00 | **$1.214 / $6.067** | 1M / 128K | **~69% off** |
| **Claude Fable 5.2** | `claude-fable-5-2` | $8.00 / $40.00 | **$2.427 / $12.134** | 1M / 128K | **~69% off** |
| **Claude Fable 5.1** | `claude-fable-5-1` | $10.00 / $50.00 | **$3.034 / $15.167** | 1M / 128K | **~69% off** |

*Note: SlashModel prices reflect live channel rates as of mid-December 2026 and follow channel costs day to day. Prompt-caching discounts are also passed through on every channel (for example, Opus 5.5 cache reads drop from $0.20 to $0.061/MTok, and Sonnet 5.5 cache reads drop from $0.10 to $0.031/MTok).*

### Why Engineering Teams Switch to SlashModel

- **Full Claude Lineup Coverage:** Run Haiku 5.5, Sonnet 5.5, Opus 5.5, Fable 5.2, and Fable 5.1 from one balance—all with the same ~69% live-channel discount profile.
- **Drop-In Compatibility:** Works natively with **Claude Code**, the Anthropic Messages API, and OpenAI Chat Completions tools like Cursor, Cline, and Zed.
- **Automatic Multi-Channel Failover:** Every request automatically retries up to 3 channels if one stalls before streaming. You pay only for the channel that answers—and **$0** if none responds.
- **Granular Key Controls:** Choose routing modes (`:auto`, `:floor` cheapest-first, `:nitro` fastest-first, or `:stable`), set per-key maximum token price ceilings, and pin spending caps.
- **One Key, Multi-Model Freedom:** Top up prepaid balances starting at **$10**—with **UPI, cards, PayPal, and crypto** supported and no monthly subscription.

### Switch in 30 Seconds (Claude Code & SDK Example)

For **Claude Code**, point your terminal to SlashModel without changing a single workflow:

```bash
export ANTHROPIC_BASE_URL=[https://api.slashmodel.com](https://api.slashmodel.com)
export ANTHROPIC_AUTH_TOKEN=sk-sm-your-key-here
claude --model claude-opus-5-5
```

For **OpenAI-compatible apps**, set `base_url="https://api.slashmodel.com/v1"` and keep using your existing SDK.

## Frequently Asked Questions About Claude API Pricing

### What is the cheapest Claude API model in 2026?
**Claude Haiku 5.5** is the most affordable model at **$0.10 per million input tokens** and **$0.50 per million output tokens** officially (or from **$0.031 / $0.152 per MTok** on SlashModel). Using Anthropic's Batch API cuts official rates in half to **$0.05 / $0.25 per MTok**.

### Does prompt caching work together with the Batch API?
Yes. Anthropic's Batch API 50% discount stacks with prompt caching multipliers, which can reduce repeated input costs by over 90% on eligible asynchronous workloads.

### Why are Haiku, Sonnet, Opus, and Fable cheaper on SlashModel than directly on Anthropic?
SlashModel sources capacity across multiple AI infrastructure channels and routes each request to the lowest-cost healthy channel based on your key's routing strategy—passing those wholesale savings directly to developers while keeping exact model fidelity.

### Can I use SlashModel with Claude Code and Cursor?
Yes. SlashModel speaks both the **Anthropic Messages API** (used by Claude Code) and **OpenAI Chat Completions** (used by Cursor, Cline, and Zed), and it passes prompt-caching discounts straight through so multi-turn coding sessions stay dramatically cheaper.

### Is there a free trial to test Claude API on SlashModel?
Yes. New users receive free starter credit on signup with no credit card required, and prepaid top-ups start at just $10 whenever you are ready to scale.

## Stop Overpaying for Claude Tokens — Start Free Today

Whether you are running high-volume Haiku 5.5 pipelines, coding all day on Sonnet 5.5 or Opus 5.5, or tackling frontier reasoning with Fable 5.2, paying full retail per-token rates leaves thousands of dollars on the table every quarter. Swap one base URL, keep your exact code, and start saving ~69% immediately.

> **Test Haiku 5.5, Sonnet 5.5, Opus 5.5, and Fable 5.2 with zero risk:** [Create your free SlashModel account now](https://slashmodel.com/register) to claim free starter credits—no credit card required—and generate your API key in under 60 seconds.
