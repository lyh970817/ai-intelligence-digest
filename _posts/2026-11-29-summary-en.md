---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 31 items, 2 important content pieces were selected

---

**AI Practitioner Intelligence**
1. [Code-driven AI illustrations are more useful than images from dedicated image models](#item-ai-practitioner-1) ⭐️ 8.0/10
2. [Google Antigravity &\#x27;custom-agent&\#x27; consumes 4x quota and triggers rate limits](#item-ai-practitioner-2) ⭐️ 7.0/10

---

## AI Practitioner Intelligence

<a id="item-ai-practitioner-1"></a>
### [Code-driven AI illustrations are more useful than images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 8.0/10

Simon Willison argues that text-output LLMs generate more useful visual assets than dedicated image models by writing code \(SVG, HTML/CSS, Blender scripts\). He demonstrated this by creating a Kakapo recovery poster with Gemini 4 Neon. The workflow involved iterative prompts to refine SVG details, such as making the kakapo face more realistic and fixing text overflow. The resulting SVG allows direct editing of text and layers in tools like Inkscape or Adobe Illustrator. Dedicated image models output flat bitmaps with potential glitches and inconsistent typography. Code-driven outputs avoid these issues and enable precise element manipulation. This approach applies to explanatory diagrams, UI components, and game assets.

rss · Simon Willison - Coding Agents · Nov 28, 17:45

**「Operator Takeaway」** Route visual design tasks for diagrams, posters, and UI components to text-output LLMs that generate SVG or HTML code instead of using dedicated bitmap image models. Use coding agents to iterate on the generated code for precise edits and layer control.

**「Evidence and Limits」** The source notes that AI Studio does not render SVGs, which prevents models from spotting visual mistakes without assistance. Dedicated image models remain preferable for generating photorealistic images. The author checked that numbers included in the poster were correct after Google searches, but did not verify aesthetic quality beyond personal preference.

**Tags**: `#visual-design-workflow`, `#svg-generation`, `#agent-coordination`, `#iterative-editing`, `#model-routing`

---

<a id="item-ai-practitioner-2"></a>
### [Google Antigravity &\#x27;custom-agent&\#x27; consumes 4x quota and triggers rate limits](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 7.0/10

Using the &\#x27;custom-agent&\#x27; feature in Google Antigravity consumes 4x the expected token quota. The system also returns HTTP 429 errors when the system prompt contains specific trigger words, even if the rest of the request is identical.

hackernews · bloopernova · Nov 29, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50686688)

**「Avoid custom-agent configuration」** Do not use the &\#x27;custom-agent&\#x27; configuration in Google Antigravity to prevent unexpected cost spikes and service interruptions.

**「Intentional behavior and account risk」** One commenter states this behavior is intentional according to Google. Another notes that aggressive use risks broader Google account bans with poor recovery options.

**「Community corroboration and alternate workflows」** Users confirm HTTP 429 errors are triggered by system prompt content. Some operators route traffic to Anthropic, OpenRouter, or Cerebras instead due to reliability and account safety concerns.

**Tags**: `#cost-control`, `#agent-configuration`, `#google-antigravity`, `#failure-mode`, `#model-routing`

---