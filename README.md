# AI Inference Gateway: What It Actually Does, the Two Kinds Nobody Distinguishes, and What Each One Costs You

If you've searched for "AI inference gateway," you've probably hit three kinds of pages: Kubernetes docs written for platform engineers, a GitHub README for an open-source proxy, and marketing pages for hosted routers. They all use the same words — routing, OpenAI-compatible, model-aware — but they solve genuinely different problems, and buying the wrong kind is an expensive way to learn that. This article sorts them out, runs the real numbers, and tells you honestly when a hosted gateway like Vynaris is the right call and when you should walk away.

## What an AI inference gateway is, in one paragraph

It's a proxy that sits between your application and the models it calls. Your app speaks one API format — almost always the OpenAI wire format, `/v1/chat/completions` with a `model` field in the JSON body — and the gateway decides which actual model server or provider handles each request. That's it. Everything else (authentication, guardrails, rate limits, cost accounting, fallback) is layered on top of that single idea.

The reason the category exploded: nobody wants to embed per-provider logic in their application anymore. The open-source [Inference Gateway project](https://github.com/inference-gateway/inference-gateway) puts it plainly — one OpenAI-compatible API unifying providers from Ollama to OpenAI, Anthropic, Groq, Cohere, Cloudflare, and DeepSeek. You send `model: "openai/gpt-5.6"` and the gateway infers the provider from the model name and proxies the request. Change providers by changing the model string, not your code.

## The split most articles miss: two completely different products share this name

This is the part that cost me the most time to untangle, and it's the question to answer before you look at any vendor:

**1. Provider-routing gateways.** Your models live at external providers (Anthropic, OpenAI, DeepSeek...). The gateway picks *which provider and which model* serves each request — for cost, capability, or policy reasons. Traffic leaves your network. Vynaris and the open-source Inference Gateway are in this camp.

**2. Cluster-routing gateways.** You're *self-hosting* model replicas — vLLM pods on GPUs in your own Kubernetes cluster — and the gateway routes each request to the best replica based on live signals: queue depth, accelerator availability, KV-cache state, request priority. Nothing leaves your infrastructure. Google's GKE Inference Gateway, Azure's Application Gateway for Containers inference gateway, and HashiCorp's Consul AI Inference Gateway are all here.

These words from Microsoft's docs explain why category 2 exists at all: AI inference workloads "don't behave like traditional stateless HTTP applications. Requests are often model-specific, long-running, expensive to serve, and sensitive to runtime signals such as accelerator availability, queue depth, request priority, token budget, and model server capacity." Round-robin load balancing actively hurts you there, because it ignores whether a GPU pod is already mid-generation on a 4,000-token stream.

The same building blocks show up in both camps, which is why they get confused. Kubernetes' [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/) defines an `InferencePool` (a group of model server pods) and an **Endpoint Picker (EPP)** contract — the component that selects a pod per request. Since v1.6, the full-featured picker lives in the separate [llm-d](https://github.com/llm-d/llm-d-router) project, and both GKE and Azure use it. Azure's gateway runs a managed **body-based routing (BBR)** processor that extracts the model name from the request body into an `X-Gateway-Model-Name` header — the same "read the `model` field" trick every provider-routing gateway uses.

## The four main options, honestly compared

| Option | What it routes to | You need | Cost | Watch out for |
| --- | --- | --- | --- | --- |
| **GKE Inference Gateway** (Google) | Self-hosted model pods in a GKE cluster | GKE, Gateway API, an InferencePool | No extra charge; you pay for underlying Google Cloud resources | Streaming responses are not retried on error; requests with priority below 0 get dropped first under load |
| **Application Gateway for Containers** (Azure) | Self-hosted model pods behind the managed gateway | AKS/Azure, Gateway API, your own InferencePool + EPP | Standard AGC pricing; inference gateway is in **preview** | You supply the InferencePool and endpoint picker yourself; endpoint selection, priority, and model rewrites depend on which EPP you run |
| **Consul AI Inference Gateway** (HashiCorp) | Models registered in the Consul catalog, over the service mesh | **Consul Enterprise license**, Envoy 1.38.2+, the `consul-ai` feature gate | Enterprise-only; officially a **beta** feature HashiCorp discourages in production | Not a standalone product — it's one piece of Consul Agentic Runtime Fabric |
| **Vynaris** (hosted) | External providers plus its own hosted models | An API key and a prepaid balance | Provider list price + 3% (drops to 1% after $500/month); hosted models at published token rates | Early-stage vendor; savings figures are its own, not independently audited |

If you're serving models you run yourself on your own GPUs, the first three are your territory, and you should read Google's or Microsoft's docs directly rather than a marketing page. If your models live at providers — which is most teams below serious scale — a provider-routing gateway is what you want, and that's where the buying decision gets interesting.

## Where an inference gateway actually saves money — and where the receipts come in

The honest version of the savings pitch is not "this gateway makes models cheaper." The provider list prices are the provider list prices. The savings come from **routing easy requests to cheaper models**, and that only works if two things hold:

1. **The routing decisions are safe.** Vynaris routes down from a quality-safe frontier pool "only when current, exact-version eval evidence certifies a cheaper model for that task," per its own operator manual. If you send a frontier model name, a cheaper model may serve it — but the substitution is disclosed in the response, not hidden. That disclosure principle matters: HashiCorp's docs make the same architectural point from the operator side — a gateway "must not silently substitute an unrelated model," and the requested model and the model that actually served the request are separate attribution values.

2. **You can audit every request.** This is the part most gateways skip, and the reason a per-request receipt is the feature I'd insist on. Every Vynaris response carries a block like this, plus `x-vynaris-*` headers:

json
"vynaris": {
  "request_id": "req_...",
  "requested_model": "...",
  "served_model": "...",
  "cost_usd": 0.0000053,
  "direct_equivalent_usd": 0.000159,
  "baseline": "provider list price, uncached"
}


You can see, per request, which model served it and what the same tokens would have cost at the requested model's list price. Exportable ledger included. If a router claims 96–98% savings but won't show you the per-request math, treat the claim as marketing.

Now the actual arithmetic, using Anthropic's published list prices as read in early December 2026: Claude Opus 5.5 costs $4 per million input tokens and $20 per million output; a typical 10,000-input / 1,000-output request runs $0.06. On Vynaris, that same request billed against Opus would be $0.06 × 1.03 while you're under $500 of monthly usage — about $0.062, a rounding error. If the router serves it with a smaller certified model instead, the bill collapses; Vynaris's own blog points out Haiku 5.5 handles that identical request for $0.0015, roughly 40× less.

The counter-argument deserves equal space, and Vynaris makes it itself: pay for Opus "when a failed attempt costs more than the price gap." One Sonnet retry on that 10k/1k request ($0.03 × 2) already equals one Opus call. Multi-step agent runs and large refactors are exactly where aggressive down-routing backfires. A good gateway keeps the frontier model for those and routes the classification-and-extraction traffic down — which is precisely why the receipt matters more than the headline percentage.

There's also a spend-control angle that prepaid routing solves cleanly: no overages, ever. Requests stop when your balance hits zero, with at most one in-flight request of float because streams are never cut mid-completion. Per-key caps let you fence off experiments from production traffic.

## Plans and pricing, as shown on the official site

Everything below is from Vynaris's own pricing page and operator manual. One structural thing to understand first: monthly plans aren't subscriptions in the SaaS sense — each renewal **adds the stated amount to your prepaid API balance**, and unused credit rolls over.

| Plan | Price | What you get | Notes | Buy |
| --- | --- | --- | --- | --- |
| Prepaid top-ups | $20 / $50 / $100 / $250 / $500 | API credit for routed requests at provider list price + 3% (1% after $500/mo) | Credit doesn't expire; refundable on request minus processor fees; card or stablecoins; no hosted uncensored models | [ Vynaris pricing page](https://vynaris.com/pricing?via=i7m8f9h4) |
| S monthly plan | $20/month | $20 of API credit added each month | Card/stablecoin only (no XMR on this tier) | [ Start with the S plan](https://vynaris.com/pricing?via=i7m8f9h4) |
| L monthly plan | $50/month | $50 of monthly credit **plus access to the privately hosted uncensored models** | Can be paid in Monero (XMR) at +20%, one month of credit, no renewal, credited after 2 network confirmations | [ See the L plan](https://vynaris.com/pricing?via=i7m8f9h4) |
| XL monthly plan | $150/month | $150 of monthly credit **plus hosted uncensored model access** | XMR accepted at +20%, same terms as L | [ See the XL plan](https://vynaris.com/pricing?via=i7m8f9h4) |
| Enterprise self-hosted | $5,000/year | The gateway installed on your own infrastructure, routing through **your own provider accounts at your rates** — Vynaris never appears in your compute bill | Covers installation, updates, and security patches; aimed at teams spending $5k–$100k/month on model APIs | [ Enterprise details](https://vynaris.com/?via=i7m8f9h4) |

The hosted uncensored models sit behind the same OpenAI-compatible API with published rates and 128K context — Qwen3.6-35B-A3B at $1/$5 per million input/output tokens, Qwen3.8-27B at $1/$7, DeepSeek-V4-Flash at $2/$11, and GLM-5.3 at $5/$20. Prompt and output bodies are never persisted. These are included only with the $50 and $150 monthly plans, not with top-ups or the S plan.

Two signup facts worth knowing before you click: there's **no free credit** — a human has to add at least $20 of prepaid credit before the first billable request — and API keys (`vyn_sk_live_...`) are shown exactly once at creation, so store them properly.

👉 [Create your Vynaris account and pick a plan here](https://vynaris.com/?via=i7m8f9h4) — the pricing page is where both the top-up flow and the monthly plans live. Full disclosure: that's an affiliate link, so I earn a commission if you sign up through it. It doesn't change any price you pay, and it's also why every number in this article is the kind you can verify against the official pages yourself.

## What routing looks like in code

Switching takes one line: point any OpenAI or Anthropic SDK client at `https://api.vynaris.com/v1` as the `base_url`. From there you have three ways to use it:

- Send `model: "auto"` and let the router pick.
- Send a frontier model name (a Claude or GPT model ID) and let it be transparently right-sized — with the substitution disclosed in the response receipt.
- Pin the exact model you want, when the task demands it.

Verification is scriptable: `GET /v1/ping` with your key confirms the setup, and there are account and usage endpoints for balance checks and cost reporting. If you prefer not to touch a browser at all, programmatic signup exists — `POST /v1/accounts` with an email returns a provisional key that a human verifies and funds.

The lock-in question has an unusually clean answer: because the API is OpenAI-compatible, leaving is a one-line `base_url` change back to any provider, and Vynaris publicly commits to 90 days' notice plus refunds of unused credits if it ever shuts down.

## When you should *not* buy this

I'd rather lose the commission than set you up for a refund request, so here's the other side, drawn from independent reviews and Vynaris's own disclosures:

- **You always need one specific model.** If your compliance regime or your evals require that the requested model and the serving model are always identical, routing down is a non-starter. The receipt tells you when it happens; if "never" is the requirement, a router is the wrong tool.
- **You need an established vendor with a track record and compliance paperwork.** Vynaris is an early beta-stage company. Its headline savings figures are its own measurements against list price — consistent with published research on model cascades, but not independently audited, and its public routing-stats page is still listed as upcoming rather than live. If procurement needs SOC reports and years of history, this isn't it yet.
- **You can't send traffic through a third-party gateway.** Some orgs simply won't route prompts through an external party. The self-hosted enterprise build at $5,000/year exists for exactly this objection — it runs inside your network on your provider contracts — but if even the software vendor relationship is a problem, stick with the open-source Inference Gateway or the Kubernetes-native options above.
- **You're serving your own models on your own GPUs.** GKE Inference Gateway costs nothing beyond the underlying Google Cloud resources, and Azure's version is built into infrastructure you may already run. A hosted router adds nothing there except an extra hop.

## The short version

If your workloads are self-hosted, learn the Gateway API Inference Extension and pick your cloud's implementation. If you're calling provider APIs and your traffic mixes trivial requests with ones that genuinely need frontier models, a router with per-request receipts converts that mix into real savings — and lets you verify the savings claim request by request instead of trusting a homepage number. Vynaris is the most transparent offer in that second category: provider list price plus 3% (1% past $500/month), prepaid with no overages, refundable credit, no lock-in by construction, and a per-request receipt showing exactly which model served you and what it cost.

The cheapest sensible way to find out if it fits your traffic is a $20 top-up — one-line `base_url` change, `GET /v1/ping` to verify, receipts from the first request on. 👉 [Get your Vynaris API key here](https://vynaris.com/pricing?via=i7m8f9h4)
