# DepthDriver

**Describe it. Approve it from your phone. Ship it to your game.**

DepthDriver is a local-first content pipeline for game developers. A **subject** — one character, item, or place in your game — is a single record holding its design, its lore, and every asset it needs (pictures, a 3D model, animation, sound), linked to the subjects around it. Saved ComfyUI workflows generate those assets on **your own GPU** under a per-game style lock, and a phone-first studio in plain words is where a human approves each step. After every run the studio asks *"Did that work?"* — the answers become Working / Broken marks and a Build list, so you always know which models and workflows actually work, and which are broken.

No paid APIs, no cloud, no weights in the repo. Your GPU, your models, your game's rules.

## Who it's for

- **People developing video games using agents** — DepthDriver is built for agentic development: subject records keep character depth documented and findable between sessions instead of drifting across chats and files, and an MCP server (`dd mcp`) exposes the whole pipeline to agents.
- **Indie devs** who need a whole game's worth of art from local models, without subscription quotas deciding how much they may iterate.
- **Anyone who wants character-consistent generation** — generating *characters* (subjects with depth, carried across every asset they need), not independent one-off assets.

## Where to start

- **[Getting Started](Getting-Started)** — practice mode in your browser or on your phone in minutes; the full quick start; and the Godot trial that builds a complete DepthDriver setup inside one folder of your own project.
- **[Live studio demo](https://viraxvespa.github.io/DepthDriver/demo/)** — practice mode in your browser, made-up data, nothing to install.
- **[The repository](https://github.com/ViraXVespa/DepthDriver)** — README, full command reference, config and architecture docs, and the generated roadmap.

## Honest limits

DepthDriver states these on its own surfaces, and the wiki keeps them:

- **16 GB of VRAM is the proved baseline.** Everything shipped is built, measured, and tested on a 16 GB card. The 8, 12, and 24 GB hardware profiles are community recommendations, currently untested.
- **Two art style packs ship** — pixel-art and flat-finish. The pack format is contributable; other styles are yours to describe in your game's style lock.
- **Godot is the proved engine integration.** DepthDriver exports standard files any engine can import; Godot integration is the one proved end to end.
- **The studio interface is being rebuilt.** The studio on the current release is the pre-rebuild interface; a from-scratch rebuild is in progress.

## The family

DepthDriver is one of three projects developed in tandem, built with AI agents in the open:

- **[WhatDwellsBelow](https://github.com/ViraXVespa/WhatDwellsBelow)** — the game DepthDriver builds content for, on itch.io at [viraxvespa.itch.io/wdb](https://viraxvespa.itch.io/wdb).
- **[GameRight](https://github.com/ViraXVespa/GameRight)** — the portable agent coding harness both projects are built with.

## More in this wiki

- [Getting Started](Getting-Started)
- [Background History](DepthDriver-Background-History) — how DepthDriver came to exist, in the author's own words.
- [Special Thank You](Special-Thank-You) — the open-source projects DepthDriver learned from.
