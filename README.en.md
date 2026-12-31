# Fishveil Awesome · Tech Reserve

[简体中文](README.md) · [繁體中文](README.hant.md) · English · [日本語](README.ja.md)

A personal, curated list of open-source projects and methods. Inclusion standard: actually reviewed and judged, with a note on why it stays and when to use it. Not a link dump — stale or superseded entries get removed.

## Game Development

| Project | One-line judgment | Use case |
|---|---|---|
| [Godot](https://github.com/godotengine/godot) | Open-source 2D/3D game engine; scenes and scripts are plain text, friendly to AI collaboration | Indie game development |
| [Dialogic 2](https://github.com/dialogic-godot/dialogic) | Dialogue/visual-novel plugin for Godot; mature structure, API may change during Alpha/Beta | AVG dialogue system reference |
| [Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager) | Lightweight branching dialogue; logic only, no staging, script-like plain text | NPC dialogue in non-VN games |
| [godot-ai](https://github.com/hi-godot/godot-ai) | MCP server for Godot, letting AI tools operate the engine directly | AI-assisted Godot development |
| [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Procedural blockout skeletons lock direction/gait/feet first, then an image model paints the appearance; scripts slice and assemble sprite sheets | AI-generated pixel character sprites |
| [whisperwood-travelers](https://github.com/Return7-T/whisperwood-travelers) | A playable HD-2D game built with AI collaboration; good for studying scenes and battle UI. Asset licensing is layered — replace assets for commercial use | HD-2D implementation reference |
| [hd2d-world-builder](https://github.com/Return7-T/hd2d-world-builder) | Routes before buildings, walkable blockout before detailed models, checks at every stage, acceptance on real hardware | AI-assisted HD-2D map building |
| [3D Game Shaders For Beginners](https://github.com/lettier/3d-game-shaders-for-beginners) | A shader-principles textbook, from lighting to fog, depth of field, bloom and LUT grading; examples port to Godot | HD-2D atmosphere and post-processing |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | A parts bin of game-dev skills for AI coding agents, Godot coverage deepest; take single skills as needed, do not install all | Agent-assisted game development |
| [Terrain3D](https://github.com/TokisanGames/Terrain3D) | The de facto terrain editor for Godot 4; high-performance C++, sculpting, painting and foliage in one | Outdoor terrain in Godot |
| [Phantom Camera](https://github.com/ramokz/phantom-camera) | Cinemachine for Godot: virtual cameras switch by priority with smooth blends and varied follow framing | Camera follow and transitions |
| [GodotSteam](https://godotsteam.com/) | The de facto Steamworks integration for Godot: achievements, cloud saves, leaderboards; prefer the GDExtension build | Shipping on Steam |
| [LimboAI](https://github.com/limbonaut/limboai) | Behavior trees and hierarchical state machines for Godot, with visual editing and debugging; hand-written code wins for simple AI, reach for this when it grows | Enemy and NPC behavior |
| [ProtonScatter](https://github.com/HungryProton/scatter) | Procedural scattering for Godot: fill an area with foliage and props, with avoidance; pairs with Terrain3D | Filling outdoor scenes |
| [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skill pack: one still image becomes a full moveset sprite sheet plus maps, deterministic scripts gate and pack, exports to Godot; chains with the nb3 skeleton method | AI-generated 2D character animation |
| [humanoit](https://github.com/azakhary/humanoit) | Open-source 3D character editor: body/face sculpting, strand-based hair, garment design and animation, free end-to-end | 3D character creation |
| [dotta-experiments](https://github.com/aimrdy/dotta-experiments) | Hi-bit style skill rendering real 3D objects as crisp pixel art, WebGPU + Three.js | Pixel-art style reference |

## AVG Presentation & Narrative

| Project | One-line judgment | Use case |
|---|---|---|
| [Of Sense and Soul VN cinematography devlog](https://itch.io/devlog/480454/sprites-camera-action-vn-cinematography-in-of-sense-and-soul.amp) | Shot size and camera movement follow emotion; transitions themselves are narrative punctuation | Visual novel presentation design |
| [AniBG consistent day/night backgrounds guide](https://anibg.com/guides/consistent-day-night-backgrounds/) | Paint the master time of day first, then relight via image-to-image; watch for repainted windows, invented lamps, and drift | Same scene at multiple times of day |
| [Visual novel sound cue map](http://novelez.com/blog/visual-novel-sound-design-cue-map) | Sound in four layers — silence/ambience/music/effects; ambience and silence often matter more than more BGM | Scene sound design |
| [Konado](https://github.com/godothub/konado) | Godot visual-novel framework by a Chinese team, with templates and example projects | Godot AVG implementation reference |
| [Pixi'VN](https://github.com/DRincs-Productions/pixi-vn) | TypeScript + PixiJS visual-novel engine emphasizing AI-assisted development and browser playtesting | AI workflow reference |
| [WebGAL](https://github.com/OpenWebGAL/WebGAL) | Chinese web-based visual-novel engine with a graphical editor | Web AVG reference |
| [Ren'Py](https://github.com/renpy/renpy) | Mature visual-novel engine; the benchmark for save/rollback/history/skip reading systems | AVG feature comparison |

## Art & Fonts

| Project | One-line judgment | Use case |
|---|---|---|
| [ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) | Completed character sheets for AI-girl designs: turnaround/expressions/outfits/props, CC BY-NC-SA non-commercial | Character design reference |
| [RepressedMouse](https://huggingface.co/Eas00000n/RepressedMouse) | A meme model fine-tuned from Gemma-4-12B; generates pseudo-academic copy from AI-girl/anime images, Apache-2.0, quantized build runs locally | Local multimodal fun |
| [ark-pixel-font](https://github.com/TakWolf/ark-pixel-font) | Open-source pan-CJK pixel font, sans-serif style | Chinese text in pixel games |
| [LxgwWenKai](https://github.com/lxgw/LxgwWenKai) | Open-source Chinese font derived from Klee One, warm handwriting feel | Chinese typesetting / game text |

## Documents & Tools

| Project | One-line judgment | Use case |
|---|---|---|
| [MinerU](https://github.com/opendatalab/MinerU) | PDF/Office/scans to AI-ready Markdown/JSON; tables, formulas, images extracted, cross-page stitching. The document-parsing benchmark | Feeding documents to AI |
| [Argus](https://github.com/Ray-lea/Argus) | Modern Windows task manager in Rust; history replay, SMART, file locks, leak hints, no telemetry | Windows performance troubleshooting |
| [rea](https://github.com/morluto/rea) | Reverse-engineering toolkit, from app behavior down to native binaries | Reverse engineering |
| [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse-engineers websites without an API into typed API clients: records page requests, generates a client, verifies it works; pairs with coding agents | Automating sites without APIs |
| [muse-talk](https://github.com/nyosegawa/muse-talk) | Voice-conversation character template with per-sentence emotion and Japanese TTS | Voice character room |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Multi-platform AI chatbot framework; mature QQ / OneBot ecosystem and plugin market, proven stable in use | Self-hosted AI character bots |
| [rime-ice](https://github.com/iDvel/rime-ice) | Ready-to-use Simplified Chinese Rime input method config with a maintained million-entry dictionary, fully offline, no hand-tuning Rime yourself | Privacy-friendly Chinese input |
| [Lin-K Lyrics](https://github.com/karaoke-studio/karaoke-studio) | Open-source karaoke subtitle studio: per-character timing against the waveform, lyrics/furigana/translation in one frame, per-singer colors, render once and export vocal and instrumental versions | Lyric videos / Japanese song practice / PV subtitles |

## Working Methods

- **Memory audit**: AI assistants getting dumber usually traces back to duplicated/outdated/contradictory memory; inventory memory files monthly, report first, edit only after confirmation, back up before changes.
- **Three-line image fix**: before editing an image, write down the axis to change, the elements to protect, and what "too far" looks like; if the same defect swings twice, the third round is choosing between versions, not editing again.
- **Waiting classification**: sort waits into waiting-for-judgment/materials/timing/reply, each with why it stays untouched and what "done" looks like.
- **pstack, anti AI-slop coding** ([cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)): skill pack in Cursor's official plugin repo by poteto (React core team); 22 playbooks constraining coding agents, multi-model cross-review, skills are portable markdown.
- **20 game design technique cards** ([Gogna](https://x.com/gognaa/status/2137959034422776174)): risk and reward, win-more, combo meter, perfect timing, pick-one-of-three, synergy, hard counters, one resource two uses, telegraphed danger, power spike, comeback, shrinking space, near miss, instant retry, unexpected reward, ghost racing, hidden shortcuts, tension and release, keys that open the world, systems colliding; each card covers principle, how to build it, AI prompt, exemplars and common mistakes — a checklist for prototyping mechanics.
  - Risk and reward: one more hit pays, or kills you (Dark Souls greed)
  - Win-more: advantages snowball (Slay the Spire deck coming online)
  - Combo meter: sustained offense raises rank (DMC5 SSS)
  - Perfect timing: big payoff inside the window (Sekiro deflect)
  - Pick one of three: forced trade-offs (Vampire Survivors level-ups)
  - Synergy: items combine into something new (Isaac item stacking)
  - Hard counters: type matchups decide fights (Pokémon types)
  - One resource, two uses: spend or save (Souls as currency and XP)
  - Telegraphed danger: wind-ups give reaction time (Monster Hunter)
  - Power spike: a key ability changes everything (BotW paraglider)
  - Comeback: trailing players get catch-up tools (Mario Kart blue shell)
  - Shrinking space: forced conflict (battle royale zone)
  - Near miss: almost winning hooks another try (slot machines)
  - Instant retry: death without breaking flow (Celeste)
  - Unexpected reward: random jackpot (legendary from a chest)
  - Ghost racing: race your own best (Mario Kart ghost)
  - Hidden shortcuts: exploration pays off (Dark Souls shortcut doors)
  - Tension and release: safe rooms after pressure (Resident Evil save rooms)
  - Keys that open the world: new abilities unlock old areas (Metroid)
  - Systems colliding: rules interact into emergent play (BotW fire+wind+grass)
- **DESIGN.md design-language format** ([VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)): 134 brand DESIGN.md files to drop in a project root so AI agents generate UI in that design language; the value is learning the format and writing your own, with Anthropic/Notion/Arc/Svelte closest in spirit for indie projects.
