---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 47 items, 2 important content pieces were selected

---

**AI Practitioner Intelligence**
1. [Measuring AI Uplift on a Fixed Research Task](#item-ai-practitioner-1) ⭐️ 8.0/10
2. [Disable Socket Memory Accounting to Prevent Cgroup TCP Throttling](#item-ai-practitioner-2) ⭐️ 7.0/10

---

## AI Practitioner Intelligence

<a id="item-ai-practitioner-1"></a>
### [Measuring AI Uplift on a Fixed Research Task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/) ⭐️ 8.0/10

METR piloted a method to measure researcher uplift by assigning 14 developers to optimize a fine-tuning script using either Fable 5 or Opus 4.6. Hybrid \(human + AI\) runs with Fable 5 reached Opus 4.6’s eight-hour performance after roughly 4.4 hours of active human work and produced scripts with half the runtime after eight hours, though neither difference was statistically significant. Autonomous agents outperformed hybrid runs at low expenditure budgets. Hybrid runs overtook autonomous agents for Opus 4.6 at roughly $1,100 total expenditure \(including wages\), but Fable 5 autonomous agents remained cost-effective up to $2,100 and were still improving at the end of their runs.

rss · METR · Nov 30, 08:00

**「Operator Takeaway」** Use autonomous agents for low-budget optimization tasks. Switch to hybrid human-in-the-loop workflows when the budget exceeds the &\#x27;expenditure horizon&\#x27; \(roughly $1,100 for Opus 4.6 in this pilot\), as human supervision becomes more cost-effective for higher-quality outcomes at that point.

**「Evidence and Limits」** The sample size was small \(14 participants\), so differences were not statistically significant. The task involved software engineering rather than frontier AI research, and participants were not ML experts. Autonomous agents used ReAct scaffolding while hybrid runs used Claude Code, which complicates direct comparison. Participants were not incentivized to minimize expenditure, so cost-effectiveness curves may shift if optimized for cost.

**Tags**: `#evaluation-methodology`, `#cost-benefit-analysis`, `#agent-workflows`, `#hybrid-intelligence`, `#productivity-metrics`

---

<a id="item-ai-practitioner-2"></a>
### [Disable Socket Memory Accounting to Prevent Cgroup TCP Throttling](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 7.0/10

Linux cgroup memory pressure metrics can cause unintended TCP throttling. The kernel calculates pressure based on memory reclaim efficiency within a cgroup, not total system free memory. If the kernel frees less than about 40% of scanned pages after walking roughly two megabytes, it throttles every socket in that cgroup for one second. This occurs even when the machine has ample free memory. Systemd places services like nginx into their own cgroups with default controllers, exposing them to this behavior.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「Add cgroup.memory=nosocket Boot Parameter」** Add the \`cgroup.memory=nosocket\` kernel boot parameter to disable socket memory accounting. This prevents cgroup memory pressure from triggering TCP throttling when socket memory counting is not critical.

**「Workaround Trade-offs and Cgroup Traps」** The workaround disables socket memory counting towards the cgroup limit, which is usually negligible. Note that the cgroup memory controller also counts filesystem caches and tmpfs usage. Relying on it solely to limit application leaks can degrade performance as cached file access suffers before the app is killed.

**「Community Corroboration and Context」** Users confirm the \`cgroup.memory=nosocket\` boot parameter as the current workaround. Commenters note that systemd automatically places services into cgroups, making this relevant for standard Linux deployments. Others highlight general traps in the cgroup memory controller, such as filesystem cache charging, which can worsen performance during memory pressure.

**Tags**: `#linux-kernel`, `#networking`, `#performance-debugging`, `#cgroups`, `#infrastructure-reliability`

---