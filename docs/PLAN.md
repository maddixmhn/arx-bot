# Plan

## The base

| Project | Licence | Decision |
|---|---|---|
| [OpenMausBot](https://github.com/milind-soni/OpenMausBot) | Apache-2.0, except the folder `enterprise/` | The base: a chat app for bots with Codex and Claude Code, for Windows, macOS and Linux. `enterprise/` stays out |
| [OpenBot](https://github.com/openbot-hub/openbot) | PolyForm Noncommercial | Ideas only. No code, no pictures |
| [OpenCode](https://github.com/anomalyco/opencode), [Codex](https://github.com/openai/codex) | MIT, Apache-2.0 | Engines, started as their own programs |
| [browser-use](https://github.com/browser-use/browser-use), [cua](https://github.com/trycua/cua) | MIT | Hands: browser and closed computer |
| [mem0](https://github.com/mem0ai/mem0) | Apache-2.0 | Candidate for memory, against the base's own |

The base is pinned to one commit and our changes are kept as patches, so a new version of it can be taken over with a test instead of a new fork.

## Steps

1. **Radar.** Done.
2. **Base.** Pin it, build it without `enterprise/` on GitHub, own name and look, telemetry off, updates from our releases only.
3. **Engines.** One screen for Codex, OpenCode, Claude Code and local models: installed or not, signed in or not, rights, cost.
4. **Safety.** Rights per bot, a yes before every action that leaves the machine, a full log, a stop button. Text from pages and mail is data, never an order.
5. **Measuring.** See below.
6. **Into the other ARX apps.**

| App | What it gets |
|---|---|
| ARX AI | The same engine screen; it already has bots and agents, so parts are compared first and doubles removed |
| ARXCODE | Can be chosen as an engine of a bot |
| ARX Agent | Offers its tested actions to a bot, each with approval |
| ARX Arena | A bot that reads charts, news and the journal. It never trades |

## Measuring

- The same tasks, the same model and the same time limit for every candidate: the base unchanged, ARX Bot, and OpenCode or Codex alone
- Public sets where the licence allows it, first [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) (Apache-2.0), plus 30 own tasks published with their checks
- Written down for each run: solved or not, time, tokens, cost, asked for permission when it should, date, versions
- At least three runs per task, all results published, also the bad ones
- Closed products such as Grok Bot are compared only where their terms allow it, by hand, on the same tasks. Until then there is no claim to be on their level or above
