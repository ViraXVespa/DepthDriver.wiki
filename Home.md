# DepthDriver

**Your agent does the work. You approve it. DepthDriver keeps it consistent.**

DepthDriver is an agent-native operations layer for media production. A **subject** — a character, an item, a place, any recurring thing in the work — is a single record holding its design, its lore, and every asset it needs (pictures, a 3D model, animation, sound), linked to the subjects around it. Your agent works through a real toolkit DepthDriver exposes to it — subject data, an imaging suite, validation, jobs — instead of improvising scripts, and a phone-first studio in plain words is where a human reviews and approves each step. After every run the studio asks *"Did that work?"* — the answers become Working / Broken marks and a Build list, so you always know which models and workflows actually work, and which are broken.

The pipeline takes its work by two routes. Your agent can drive it with its own tools — that route is proved, in daily production. Or DepthDriver's local AI can generate on **your own GPU**, through saved ComfyUI workflows under a per-project style lock: built in, and its results are the arriving proof, not the premise — the operations layer around both routes is what is proved in production today. No paid APIs, no cloud, no weights in the repo. Your GPU, your models, your rules.

**Where it's proved:** games are the flagship vertical — the full subject-to-export pipeline, proved end to end for Godot — and video is the second proved vertical: the same subject records and imaging operations are carrying real video production today.

## Who it's for

- **People making media with agents** — DepthDriver is built for agentic production: subject records keep a character's depth documented and findable between sessions instead of drifting across chats and files, and an MCP server (`dd mcp`) exposes the whole toolkit to agents.
- **Game developers** — the flagship vertical: a whole production's worth of consistent assets from local models, without subscription quotas deciding how much you may iterate.
- **Video creators** — the second proved vertical: character consistency across a production carried by subject records and references, not prompt luck.
- **Anyone who wants character-consistent generation** — generating *characters* (subjects with depth, carried across every asset they need), not independent one-off assets.

## Where to start

- **[Getting Started](Getting-Started)** — practice mode in your browser or on your phone in minutes; the full quick start; and the Godot trial that builds a complete DepthDriver setup inside one folder of your own project.
- **[Live studio demo](https://viraxvespa.github.io/DepthDriver/demo/)** — practice mode in your browser, made-up data, nothing to install.
- **[The repository](https://github.com/ViraXVespa/DepthDriver)** — README, full command reference, config and architecture docs, and the generated roadmap.

## Honest limits

DepthDriver states these on its own surfaces, and the wiki keeps them:

- **16 GB of VRAM is the proved baseline.** Everything shipped is built, measured, and tested on a 16 GB card. The 8, 12, and 24 GB hardware profiles are community recommendations, currently untested.
- **Two art style packs ship** — pixel-art and flat-finish. The pack format is contributable; other styles are yours to describe in your project's style lock.
- **Godot is the proved engine integration.** DepthDriver exports standard files any engine can import; Godot integration is the one proved end to end.
- **The studio interface is being rebuilt.** The studio on the current release is the pre-rebuild interface; a from-scratch rebuild is in progress.

## The family

DepthDriver is one of three projects developed in tandem, built with AI agents in the open:

- **[WhatDwellsBelow](https://github.com/ViraXVespa/WhatDwellsBelow)** — the game DepthDriver builds content for, on itch.io at [viraxvespa.itch.io/wdb](https://viraxvespa.itch.io/wdb).
- **[GameRight](https://github.com/ViraXVespa/GameRight)** — the portable agent coding harness both projects are built with.

## More in this wiki

- [Getting Started](Getting-Started)
- [Background History](DepthDriver-Background-History) — how DepthDriver came to exist, in the author's own words.
- [Credits](Credits) — the open-source projects DepthDriver learned from, and the prior art it studied.
