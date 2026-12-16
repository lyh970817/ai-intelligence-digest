---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 41 items, 2 important content pieces were selected

---

**AI Practitioner Intelligence**
1. [Go binary size reduced by replacing AI SDKs with direct HTTP calls](#item-ai-practitioner-1) ⭐️ 7.0/10
2. [Agentic Engineering Patterns and Risks from Thoughtworks Retreat](#item-ai-practitioner-2) ⭐️ 7.0/10

---

## AI Practitioner Intelligence

<a id="item-ai-practitioner-1"></a>
### [Go binary size reduced by replacing AI SDKs with direct HTTP calls](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

Using the Anthropic and OpenAI Go SDKs increased a binary size by 75 MB. Replacing these SDKs with direct HTTP API calls for seven providers required 4,331 lines of code and added only 0.2 MB to the binary. The bulk in the SDKs stems from dependencies like html/template and gRPC&\#x27;s x/net, which disable method pruning.

hackernews · jo3\_l · Dec 15, 16:19 · [Discussion](https://news.ycombinator.com/item?id=50906767)

**「Action」** Replace vendor Go SDKs for AI providers with direct HTTP client calls to reduce binary size and dependency bloat.

**「Evidence and Limits」** OpenAI reduced their Go SDK binary size by 20% after this report and is considering an endpoint-only version. A separate Go desktop app managed a 30 MB download size despite including multiple bloated SDKs by addressing method pruning issues.

**「Community Signal」** Commenters confirmed that html/template and gRPC dependencies disable method pruning. One maintainer recommended sticking to a single API type \(messages or responses\) to simplify caching across providers like OpenRouter, Bedrock, and Azure. Another noted that .NET SDKs lag behind latest products, making direct HttpClient usage preferable.

**Tags**: `#Go`, `#dependency-management`, `#binary-size-optimization`, `#agent-architecture`, `#api-integration`

---

<a id="item-ai-practitioner-2"></a>
### [Agentic Engineering Patterns and Risks from Thoughtworks Retreat](https://martinfowler.com/fragments/2026-12-15.html) ⭐️ 7.0/10

Thoughtworks retreat notes highlight a key agentic engineering pattern: use cheap, fast computational tools for initial data extraction and structuring, reserving expensive inferential AI for higher-level reasoning. Participants warned against agents duplicating business logic, which causes integration hell and inconsistent answers. A common workflow involves extracting structured information from documents as a discrete step before integration. Agents currently show ROI in gathering unstructured data \(e.g., PDF reports\) but less in executing complex tasks. Security teams face immense load from LLM-fuelled hacking, with zero-trust architectures coping better. Kent Beck reported feeling &quot;empty&quot; after augmented development, citing frustration when agents fail at simple tasks. Marcus Olang’ noted that &quot;LLM Voice&quot; reflects training data from low-paid workers in developing countries. Paul Krugman argued open-weight models prevent AI quasi-monopolies by reducing switching costs.

rss · Thoughtworks and Martin Fowler · Dec 15, 14:29

**「Operator Takeaway」** Prioritize deterministic computational tools for data extraction and structuring before applying inferential AI models to reduce token costs and improve reliability.

**「Evidence and Limits」** The source is a summary of open-space sessions held under the Chatham House Rule, so specific comments are not attributed. The findings represent perspectives from a single retreat event rather than broad industry statistics. The note on Kent Beck reflects a personal experimental phase over 18 months.

**Tags**: `#agentic-workflows`, `#data-extraction-patterns`, `#system-integration`, `#cost-optimization`, `#software-architecture`

---