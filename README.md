# MertGameDevAI — AAA Game Development Agent Toolkit

A modular prompt + skill + agent toolkit for AI-assisted game development, with a focus on high-fidelity 3D, realistic off-road vehicles, browser games, (1—-12 and skıll), Babylon.js, Three.js and WebGPU.

> This repository is an agent instruction/toolkit. It does not itself contain a game engine, commercial assets, or guarantee native 4K/HDR output. Those depend on the chosen engine, hardware, display, assets and implementation.

## Quick start

1. Copy `AGENTS.md` into the root of your game project (or adapt it to your agent's instruction format).
2. Copy the relevant folders from `skills/` into your coding agent's skill directory.
3. Choose an engine:
   - `skills/unreal-engine-5/` for high-end PC/console AAA projects.
   - `skills/babylonjs-webgpu/` for browser-first 3D games.
   - `skills/threejs-webgpu/` for custom JavaScript/WebGPU experiences.
4. Start with `prompts/game-project-kickoff.md`.
5. Ask the agent to inspect the project before making changes, then implement one vertical slice at a time.
6. Require it to run build/tests and report verified results, not merely claim success.

## Included

- Global coding and quality instructions (`AGENTS.md`)
- Reusable skills for graphics, PBR/HDR, engine selection, vehicle physics, terrain, performance, QA and asset licensing
- Specialist agent role briefs
- Prompt templates for kickoff, visual upgrade, debugging and acceptance testing
- A practical AAA quality checklist

## Suggested agent setup

Use one orchestrator and specialist roles:
- Game Architect / Orchestrator
- Graphics & Rendering Engineer
- Vehicle Physics Engineer
- World & Environment Artist
- Gameplay / Input Engineer
- Performance Engineer
- QA & Build Engineer

If your agent does not support multi-agent workflows, run the roles sequentially as separate tasks.

## Important technical reality

- 4K means a 3840×2160 output/render target; render scale and dynamic resolution may lower internal resolution to maintain frame rate.
- HDR requires an HDR-capable rendering path, correct output/display configuration and an HDR display. A menu toggle alone is not real HDR.
- Browser WebGPU support varies by browser/device. Always provide WebGL2 or graceful fallback where practical.
- Unreal Engine source access and redistribution are governed by Epic's terms.
- Use only assets with compatible licenses; keep attribution and license records.

## Repository layout

```text
AGENTS.md
agents/
prompts/
skills/
tests/
```

## License

The original instruction files in this repository are provided under the MIT License. Third-party engines, libraries, assets and model outputs remain subject to their own licenses.
