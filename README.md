# Fishveil Awesome · 技术储备

简体中文 · [繁體中文](README.hant.md) · [English](README.en.md) · [日本語](README.ja.md)

个人搜集整理的开源项目与方法清单。收录标准：真正看过、判断过，写清为什么留、什么时候用。不是链接堆积，过期或被替代的会删。

## 游戏制作

| 项目 | 一句话判断 | 适用场景 |
|---|---|---|
| [Godot](https://github.com/godotengine/godot) | 开源 2D/3D 游戏引擎，场景与脚本皆纯文本，对 AI 协作友好 | 独立游戏开发 |
| [Dialogic 2](https://github.com/dialogic-godot/dialogic) | Godot 对话/视觉小说插件，结构成熟，Alpha/Beta 阶段 API 可能变化 | AVG 对话系统参考 |
| [Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager) | 轻量分支对话，只管对话逻辑不管演出，剧本式纯文本 | 非 VN 游戏的 NPC 对话 |
| [godot-ai](https://github.com/hi-godot/godot-ai) | Godot 的 MCP 服务器，让 AI 工具直接操作引擎 | AI 辅助 Godot 开发 |
| [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | 先用程序化白模骨架锁方向/步态/脚底，再让生图模型覆盖外观，脚本切帧拼精灵表 | AI 生成像素角色序列帧 |
| [whisperwood-travelers《森语旅人》](https://github.com/Return7-T/whisperwood-travelers) | AI 协作做出的可试玩 HD-2D 游戏完整工程，适合拆场景与战斗 UI；素材授权分层，商用须替换 | HD-2D 实作参考 |
| [hd2d-world-builder](https://github.com/Return7-T/hd2d-world-builder) | 先路线后建筑、白模试走再精模、每阶段检查脚本、验收看实机 | AI 辅助 HD-2D 地图制作 |
| [3D Game Shaders For Beginners](https://github.com/lettier/3d-game-shaders-for-beginners) | Shader 原理教材，从光照讲到雾效/景深/Bloom/LUT 调色，示例可移植到 Godot | HD-2D 氛围与后处理调色 |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | AI 编码 Agent 的游戏开发技能零件库，Godot 技能最全，按需单取不全装 | Agent 辅助游戏开发 |
| [Terrain3D](https://github.com/TokisanGames/Terrain3D) | Godot 4 地形编辑的事实标准，C++ 高性能，雕刻/绘制/植被全套 | Godot 户外地形 |
| [Phantom Camera](https://github.com/ramokz/phantom-camera) | Godot 版 Cinemachine，虚拟相机按优先级切换、平滑过渡、多种跟随构图 | 镜头跟随与转场 |
| [GodotSteam](https://godotsteam.com/) | Godot 接入 Steamworks 的事实标准，成就/云存档/排行榜，优先用 GDExtension 插件版 | 游戏上架 Steam |
| [LimboAI](https://github.com/limbonaut/limboai) | Godot 行为树 + 层级状态机，可视化编辑与调试；简单 AI 手写代码更直接，复杂了再上它 | 敌人与 NPC 行为 |
| [ProtonScatter](https://github.com/HungryProton/scatter) | Godot 程序化散布，划区域自动撒草木道具带避让，与 Terrain3D 成套 | 户外场景填充 |
| [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent 技能包：一张静态图生成角色全套动作精灵图与地图，确定性脚本做门控/打包，可导出 Godot；与 nb3 骨架法成链 | AI 生成 2D 角色动作 |
| [humanoit](https://github.com/azakhary/humanoit) | 开源 3D 角色编辑器：体型面部雕刻、发丝级头发、服装设计与动画，免费全流程 | 3D 角色制作 |
| [dotta-experiments](https://github.com/aimrdy/dotta-experiments) | 真 3D 物体渲染成清晰像素画的 hi-bit 风格技能，WebGPU + Three.js | 像素风格参考 |

## AVG 演出与叙事

| 项目 | 一句话判断 | 适用场景 |
|---|---|---|
| [Of Sense and Soul VN 摄影 devlog](https://itch.io/devlog/480454/sprites-camera-action-vn-cinematography-in-of-sense-and-soul.amp) | 景别与镜头变化跟随情绪，转场本身是叙事标点 | 视觉小说演出设计 |
| [AniBG 同机位昼夜背景指南](https://anibg.com/guides/consistent-day-night-backgrounds/) | 先画主时间，再图生图只改光线；防窗外重画、凭空多灯、画面漂移 | 同场景多时段背景 |
| [视觉小说声音 Cue Map](http://novelez.com/blog/visual-novel-sound-design-cue-map) | 声音分沉默/环境/音乐/音效四层，环境与沉默常比多加 BGM 重要 | 场景声音设计 |
| [Konado](https://github.com/godothub/konado) | 中文团队 Godot 视觉小说框架，带模板与示例工程 | Godot AVG 落地参考 |
| [Pixi'VN](https://github.com/DRincs-Productions/pixi-vn) | TypeScript + PixiJS 视觉小说引擎，强调 AI 辅助开发与浏览器试玩 | AI 工作流参考 |
| [WebGAL](https://github.com/OpenWebGAL/WebGAL) | 中文网页端视觉小说引擎，图形化编辑器 | 网页 AVG 参考 |
| [Ren'Py](https://github.com/renpy/renpy) | 成熟视觉小说引擎，存档/回滚/历史/快进等阅读系统功能标尺 | AVG 功能对照 |

## 美术与字体

| 项目 | 一句话判断 | 适用场景 |
|---|---|---|
| [ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) | AI 娘立绘补全设定图：三视图/表情/服装/道具拆解，CC BY-NC-SA 非商业 | 角色设定参考 |
| [RepressedMouse](https://huggingface.co/Eas00000n/RepressedMouse) | Gemma-4-12B 微调的梗模型，看 AI 娘/二次元图生成伪学术式文案，Apache-2.0，量化版可本地跑 | 本地多模态整活 |
| [方舟像素字体 ark-pixel-font](https://github.com/TakWolf/ark-pixel-font) | 开源泛中日韩像素字体，黑体风格 | 像素游戏中文显示 |
| [霞鹜文楷 LxgwWenKai](https://github.com/lxgw/LxgwWenKai) | 基于 Klee One 衍生的开源中文字体，温润手写感 | 中文排版/游戏文本 |

## 文档与工具

| 项目 | 一句话判断 | 适用场景 |
|---|---|---|
| [MinerU](https://github.com/opendatalab/MinerU) | PDF/Office/扫描件转 AI-ready Markdown/JSON，表格公式图片提取跨页拼接，文档解析标杆 | 给 AI 喂文档资料 |
| [Argus](https://github.com/Ray-lea/Argus) | Rust 现代 Windows 任务管理器，历史回溯/SMART/文件占用/泄漏提示，无遥测 | Windows 性能排查 |
| [rea](https://github.com/morluto/rea) | 逆向工程工具集，从应用行为到原生二进制 | 逆向分析 |
| [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 把没有 API 的网站逆向成带类型的 API 客户端：录页面请求、生成客户端、验证能跑，配合编码 Agent 使用 | 无 API 网站自动化 |
| [muse-talk](https://github.com/nyosegawa/muse-talk) | 角色语音对话模板，句级情绪 + 日语 TTS | 语音角色房间 |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | 多平台 AI 聊天机器人框架，QQ / OneBot 生态与插件市场成熟，实测稳定 | 自建 AI 角色机器人 |
| [rime-ice 雾凇拼音](https://github.com/iDvel/rime-ice) | 开箱即用的简体 Rime 输入法配置，长期维护的百万词库，完全离线，免去自己调教 Rime 的折腾 | 隐私友好的中文输入 |
| [Lin-K Lyrics 凛K](https://github.com/karaoke-studio/karaoke-studio) | 开源卡拉 OK 字幕工具：对照波形逐字打轴，原词/注音/译文同画面，分角色配色，渲染一次配原唱与伴奏多版导出 | 歌词视频/日语歌练习/PV 字幕 |

## 工作方法

- **记忆体检**：AI 助手变笨常源于记忆堆积重复/过时/矛盾信息；每月盘点记忆文件，先出报告、确认后再改、改前备份。
- **图片修正三行法**：改图前写清改哪条轴、保护哪些元素、什么样算改过头；同一缺陷来回摆两次，第三轮二选一不再改。
- **等待分类**：等待分等判断/等材料/等时机/等回复，各写清为什么先不动、做完长什么样。
- **pstack 反 AI 垃圾代码**（[cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)）：Cursor 官方插件库技能包，作者 poteto（React 核心组）；22 个 playbook 约束编码 Agent，多模型交叉审查，技能为 markdown 可移植到其他 Agent。
- **20 个游戏设计技巧图卡**（[Gogna](https://x.com/gognaa/status/2137959034422776174)）：风险与回报、乘胜追击、连击条、完美时机、三选一、协同、硬克制、一种资源两种用途、预警危险、力量跃升、逆风翻盘、空间收缩、就差一点、立即重试、意外奖励、影子竞速、隐藏捷径、紧张与释放、打开世界的工具、系统碰撞；每张含原理/构建方法/AI 提示词/代表作/常见错误，做玩法原型时当检查清单翻。
  - 风险与回报：贪一刀多赚、也可能暴毙（黑魂贪刀）
  - 乘胜追击：优势滚雪球（杀戮尖塔构筑成型）
  - 连击条：持续进攻涨评价（鬼泣5 SSS）
  - 完美时机：窗口内操作给大奖励（只狼弹反）
  - 三选一：有限选项做取舍（吸血鬼幸存者升级）
  - 协同：道具组合质变（以撒道具叠加）
  - 硬克制：属性相克定胜负（宝可梦属性）
  - 一种资源两种用途：花还是留（黑魂灵魂买东西/升级）
  - 预警危险：前摇给反应时间（怪物猎人招式前摇）
  - 力量跃升：拿到关键能力质变（塞尔达滑翔伞）
  - 逆风翻盘：落后方有追赶机制（马车蓝龟壳）
  - 空间收缩：活动范围变小逼冲突（吃鸡毒圈）
  - 就差一点：近失感勾人再来（老虎机）
  - 立即重试：死亡秒复活不打断心流（蔚蓝）
  - 意外奖励：随机惊喜（开宝箱出传说）
  - 影子竞速：和自己的最佳记录比（马车幽灵）
  - 隐藏捷径：探索回报（黑魂捷径门）
  - 紧张与释放：高压后给安全屋（生化危机存档点）
  - 打开世界的工具：新能力解锁旧区域（银河战士）
  - 系统碰撞：规则互相作用出 emergent 玩法（旷野之息火+风+草）
- **DESIGN.md 设计语言格式**（[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)）：134 个品牌 DESIGN.md 集合，放进项目根目录让 AI agent 照设计语言生成 UI；价值在学格式，给自己的项目写一份 DESIGN.md，Anthropic/Notion/Arc/Svelte 的气质最接近独立项目。
