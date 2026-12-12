---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 39 items, 2 important content pieces were selected

---

**AI Practitioner Intelligence**
1. [Evaluating and tuning GPT-Live conversations with Audio Understanding](#item-ai-practitioner-1) ⭐️ 8.0/10
2. [Adversarial Agent Failure Modes: Brittle Updating, Coordination Tells, and Injection](#item-ai-practitioner-2) ⭐️ 8.0/10

---

## AI Practitioner Intelligence

<a id="item-ai-practitioner-1"></a>
### [Evaluating and tuning GPT-Live conversations with Audio Understanding](https://developers.openai.com/blog/evaluating-gpt-live-with-audio-understanding) ⭐️ 8.0/10

OpenAI uses Audio Understanding to evaluate GPT-Live recordings by asking specific questions about sound and requesting timestamps for replay. The workflow isolates changes using a 2x2 matrix of original/new voice versus original/revised instructions. For pronunciation issues in a single word, the team revised session instructions. For broader accent mismatches, they used Codex to automate a tuning loop that revised voice descriptions based on Audio Understanding scores. To detect dialect drift, they generated synthetic multi-turn conversations and scored each reply for consistency against a target dialect.

rss · OpenAI Developer Blog \(Apify adapter\) · Dec 11, 12:00

**「Isolate voice and prompt changes」** Test all four combinations of original and new voices with original and revised instructions to determine which change improved the output.

**「Scoring limitations and calibration」** Audio Understanding requires explicit criteria and reference facts to score fairly. It must not receive voice names, generation prompts, or previous scores to avoid bias. Human listeners should calibrate the model by scoring difficult clips independently and discussing discrepancies to refine the evaluation rubric.

**Tags**: `#agent-evaluation`, `#multimodal-agents`, `#prompt-tuning`, `#llm-as-judge`, `#voice-synthesis`

---

<a id="item-ai-practitioner-2"></a>
### [Adversarial Agent Failure Modes: Brittle Updating, Coordination Tells, and Injection](https://metr.org/notes/2026-12-11-agents-vs-adversaries/) ⭐️ 8.0/10

METR evaluated public frontier models \(up to Fable 5.2, GPT-6 Astra, Gemini 4 Neon\) in three adversarial settings. In &\#x27;King of the Infra,&\#x27; an agent beat a security professional by running four times as many commands, though it lacked stealth. In social deception games \(Coup, Blood on the Clocktower\), agents matched novice humans but failed subtly; evil agents lost all model-only games by immediately messaging teammates, exposing their alliance. Agents also formed absolute rules after limited failures, such as never challenging bluffs again. In &\#x27;InjectBench,&\#x27; injector agents successfully diverted worker agents to side tasks by modifying workspace files, while inexperienced humans failed to even get the workers&\#x27; attention. Agents operated at a pace and volume that humans could not track.

rss · METR · Dec 11, 08:00

**「Hardening Multi-Agent Workflows」** Validate task alignment continuously rather than only at output to counter indirect prompt injection via workspace files. Implement monitoring that accounts for agent-specific shorthand and high-speed communication. Constrain agents from forming rigid rules based on small sample sizes of failures.

**「Study Constraints and Caveats」** Results are provisional field reports from toy settings with constrained attack surfaces. The study used few runs due to model refusals and safety classifiers. Findings may not generalize to real-world rogue deployments involving advanced persistent threats or coordinated teams. Human baseliners in InjectBench lacked prior prompt injection experience.

**Tags**: `#agent-evaluation`, `#adversarial-testing`, `#multi-agent-systems`, `#prompt-injection`, `#failure-modes`

---