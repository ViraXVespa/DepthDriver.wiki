# Getting Started

Three ways in, in increasing order of commitment. This page is the short version — the full text lives in the [README](https://github.com/ViraXVespa/DepthDriver) and the [command reference](https://github.com/ViraXVespa/DepthDriver/blob/main/docs/CLI.md), and this page links there rather than duplicating them in depth.

## 1. Try the studio in your browser (nothing to install)

The [live studio demo](https://viraxvespa.github.io/DepthDriver/demo/) is practice mode running in your browser on made-up data. It shows the shape of the work — subjects, steps, pictures waiting for your OK — with no install, no GPU, and no risk to anything real.

## 2. Practice mode on your own machine

```text
git clone https://github.com/ViraXVespa/DepthDriver
cd DepthDriver
pip install -e .                 # gives you the `dd` command (or: pip install -r requirements.txt; python dd.py)

cd path/to/your-game
dd init --name "My Game"         # depthdriver.toml, depthdriver/ with the starter types, a host file template
dd check                         # validates the config offline
dd doctor                        # this machine: ComfyUI, models, Blender, GPU, hardware profile, port
dd studio --simulate             # practice mode: open the printed address on your phone
```

No GPU and no ComfyUI needed for practice mode. `dd init` never overwrites files; pick starter types with `--types character,item,area`. DepthDriver can also live inside your game repo as a submodule — see the README's quick start for that form.

**Before real generation**, know the proved hardware baseline: real runs are built, measured, and tested on a **16 GB VRAM** NVIDIA GPU with ComfyUI and Blender (for the 3D steps). The 8, 12, and 24 GB profiles ship as untested community recommendations.

## 3. The Godot trial (watch the whole loop in your own project)

Already have a Godot 4 project and want to see the whole loop — store, studio, export, art on a stage in your own engine — before committing to anything?

```text
dd godot trial --into <your Godot project>
```

The trial builds a small, complete DepthDriver setup inside **one folder** of your project; deleting the folder removes it completely. Full details: [docs/TRIAL.md](https://github.com/ViraXVespa/DepthDriver/blob/main/docs/TRIAL.md). Godot is the engine integration proved end to end; DepthDriver's exports are standard files any engine can import.

## Where next

- [Home](Home) — what DepthDriver is and who it's for.
- [Command reference](https://github.com/ViraXVespa/DepthDriver/blob/main/docs/CLI.md) — every `dd` command.
- [Configuration](https://github.com/ViraXVespa/DepthDriver/blob/main/docs/CONFIG.md) — the style lock, subject types, and config.
- [Models](https://github.com/ViraXVespa/DepthDriver/blob/main/docs/MODELS.md) — which models, their licenses, and what fits your card.
