# Fishveil Awesome · Tech Reserve

[简体中文](README.md) · [繁體中文](README.hant.md) · English · [日本語](README.ja.md)

A personal, curated list of open-source projects and methods. Inclusion standard: actually reviewed and judged, with a note on why it stays and when to use it. Not a link dump — stale or superseded entries get removed.

## Game Development

| Project | One-line judgment | Use case |
|---|---|---|
| [Godot](https://github.com/godotengine/godot) | Open-source 2D/3D game engine; scenes and scripts are plain text, friendly to AI collaboration | Indie game development |
| [Dialogic 2](https://github.com/dialogic-godot/dialogic) | Dialogue/visual-novel plugin for Godot; mature structure, API may change during Alpha/Beta | AVG dialogue system reference |
| [godot-ai](https://github.com/hi-godot/godot-ai) | MCP server for Godot, letting AI tools operate the engine directly | AI-assisted Godot development |
| [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Procedural blockout skeletons lock direction/gait/feet first, then an image model paints the appearance; scripts slice and assemble sprite sheets | AI-generated pixel character sprites |
| [whisperwood-travelers](https://github.com/Return7-T/whisperwood-travelers) | A playable HD-2D game built with AI collaboration; good for studying scenes and battle UI. Asset licensing is layered — replace assets for commercial use | HD-2D implementation reference |
| [hd2d-world-builder](https://github.com/Return7-T/hd2d-world-builder) | Routes before buildings, walkable blockout before detailed models, checks at every stage, acceptance on real hardware | AI-assisted HD-2D map building |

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
| [muse-talk](https://github.com/nyosegawa/muse-talk) | Voice-conversation character template with per-sentence emotion and Japanese TTS | Voice character room |

## Working Methods

- **Memory audit**: AI assistants getting dumber usually traces back to duplicated/outdated/contradictory memory; inventory memory files monthly, report first, edit only after confirmation, back up before changes.
- **Three-line image fix**: before editing an image, write down the axis to change, the elements to protect, and what "too far" looks like; if the same defect swings twice, the third round is choosing between versions, not editing again.
- **Waiting classification**: sort waits into waiting-for-judgment/materials/timing/reply, each with why it stays untouched and what "done" looks like.
