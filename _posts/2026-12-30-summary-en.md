---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 40 items, 1 important content pieces were selected

---

**AI Practitioner Intelligence**
1. [Coding agents edit video and generate annotated transcripts](#item-ai-practitioner-1) ⭐️ 8.0/10

---

## AI Practitioner Intelligence

<a id="item-ai-practitioner-1"></a>
### [Coding agents edit video and generate annotated transcripts](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/) ⭐️ 8.0/10

Simon Willison used coding agents \(Claude Code, Codex\) to edit daily demo videos and generate annotated transcript pages. He recorded 15-20 minute single-take screencasts in Descript, applied &quot;Studio Sound&quot; for audio cleanup, and exported MP4s. He generated SRT subtitles with MacWhisper. Agents used ffmpeg to edit the video files, guided by the SRT text and visual context from waveform images or contact sheets \(grids of frames\). Willison maintained a long-running chat session to accumulate editing preferences, allowing later commands like &quot;edit day 23&quot; to apply consistent styles. For documentation, agents combined lightly edited transcripts with static screenshots into HTML pages, avoiding AI-generated prose by using his spoken words. Agents also recovered lost video data from Descript cache after a crash.

rss · Simon Willison - Coding Agents · Dec 29, 20:24

**「Use long-running chats and SRT files for agent video editing」** Maintain a single long-running chat session with your coding agent to accumulate editing preferences across multiple videos. Provide both the MP4 file and its SRT subtitle file as context, and use waveform images or contact sheets to give the agent visual understanding of the video layout.

**「Model capabilities and workflow constraints」** GPT-6.3 Astra accepts audio input and has video understanding skills. Claude Opus 5.6 does not accept audio input but generates waveform images and runs code snippets for audio analysis. Both models are skilled at using ffmpeg. The workflow relies on local file paths \(e.g., ~/Dropbox/Presentations/2026/advent/day23\) and requires the operator to manage file exports from Descript and subtitle generation via MacWhisper before agent intervention.

**Tags**: `#agent-workflow`, `#video-editing`, `#documentation-generation`, `#ffmpeg-automation`, `#context-management`

---