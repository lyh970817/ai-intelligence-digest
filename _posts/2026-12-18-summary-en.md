---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 71 items, 2 important content pieces were selected

---

**AI Practitioner Intelligence**
1. [Cleanroom Apple IIe ROM via Siloed AI Agents](#item-ai-practitioner-1) ⭐️ 8.0/10
2. [Write speech script first, then prompt AI for slides](#item-ai-practitioner-2) ⭐️ 7.0/10

---

## AI Practitioner Intelligence

<a id="item-ai-practitioner-1"></a>
### [Cleanroom Apple IIe ROM via Siloed AI Agents](https://openii.gs/) ⭐️ 8.0/10

Two siloed Claude instances produced a 99.7% compatible Apple IIe ROM in one week. The Implementor agent wrote code using only public documentation. The Lab agent provided behavioral measurements via JSON tickets without revealing reference ROM bytes. This workflow achieved higher compatibility than previous clones by pinning routines at addresses and specifying timings.

rss · Show HN \(10+ points\) · Dec 17, 14:31

**「Siloed Agent Workflow」** Isolate the code-generating agent from reference binaries. Use a separate agent to provide behavioral measurements and timing data through structured requests \(JSON tickets\) to maintain cleanroom separation while guiding implementation.

**「Compatibility Metrics and Dependencies」** Compatibility was measured by booting nearly 2000 disks in 10 minutes and comparing screenshots. The project benefits from Microsoft 6502 BASIC becoming MIT-licensed in 2025. The source describes this as a provisional field report based on one week of work.

**Tags**: `#agent-orchestration`, `#cleanroom-design`, `#reverse-engineering`, `#workflow-pattern`

---

<a id="item-ai-practitioner-2"></a>
### [Write speech script first, then prompt AI for slides](https://martinfowler.com/articles/never-send-slides/owning-the-story.html) ⭐️ 7.0/10

Martin Fowler advises writing a detailed speech script before using AI to generate slides or videos. The script acts as a tight specification that prevents generic, wordy outputs. He tested this by feeding subtitles to Claude with brand guidelines, resulting in minimalist decks with precise builds and transitions. For video, he used voiceovers and subtitle files to constrain motion graphics generated via Remotion or Hyperframes. He warns against &quot;one-shotting&quot; from raw documents, which produces plausible-sounding slop.

rss · Thoughtworks and Martin Fowler · Dec 17, 14:36

**「Actionable step」** Draft your full speech narrative first, then use that text as the primary prompt for AI slide or video generation tools alongside specific brand assets.

**「Constraints and tools」** The method relies on providing strict design constraints \(brand guidelines, media assets\) to avoid unconstrained generation. Fowler uses Claude for slide creation and Remotion/Hyperframes for programmatic video generation. He notes that AI avatars and synthetic voiceovers often sound inauthentic compared to human delivery.

**Tags**: `#ai-workflow`, `#prompt-engineering`, `#content-creation`, `#presentation-design`, `#agent-coordination`

---