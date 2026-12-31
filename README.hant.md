# Fishveil Awesome · 技術儲備

[简体中文](README.md) · 繁體中文 · [English](README.en.md) · [日本語](README.ja.md)

個人蒐集整理的開源專案與方法清單。收錄標準：真正看過、判斷過，寫清為什麼留、什麼時候用。不是連結堆積，過期或被取代的會刪。

## 遊戲製作

| 專案 | 一句話判斷 | 適用場景 |
|---|---|---|
| [Godot](https://github.com/godotengine/godot) | 開源 2D/3D 遊戲引擎，場景與腳本皆純文字，對 AI 協作友善 | 獨立遊戲開發 |
| [Dialogic 2](https://github.com/dialogic-godot/dialogic) | Godot 對話／視覺小說插件，結構成熟，Alpha/Beta 階段 API 可能變化 | AVG 對話系統參考 |
| [Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager) | 輕量分支對話，只管對話邏輯不管演出，劇本式純文字 | 非 VN 遊戲的 NPC 對話 |
| [godot-ai](https://github.com/hi-godot/godot-ai) | Godot 的 MCP 伺服器，讓 AI 工具直接操作引擎 | AI 輔助 Godot 開發 |
| [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | 先用程序化白模骨架鎖方向／步態／腳底，再讓生圖模型覆蓋外觀，腳本切幀拼精靈表 | AI 生成像素角色序列幀 |
| [whisperwood-travelers《森語旅人》](https://github.com/Return7-T/whisperwood-travelers) | AI 協作做出的可試玩 HD-2D 遊戲完整專案，適合拆場景與戰鬥 UI；素材授權分層，商用須替換 | HD-2D 實作參考 |
| [hd2d-world-builder](https://github.com/Return7-T/hd2d-world-builder) | 先路線後建築、白模試走再精模、每階段檢查腳本、驗收看實機 | AI 輔助 HD-2D 地圖製作 |
| [3D Game Shaders For Beginners](https://github.com/lettier/3d-game-shaders-for-beginners) | Shader 原理教材，從光照講到霧效/景深/Bloom/LUT 調色，範例可移植到 Godot | HD-2D 氛圍與後處理調色 |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | AI 編碼 Agent 的遊戲開發技能零件庫，Godot 技能最全，按需單取不全裝 | Agent 輔助遊戲開發 |
| [Terrain3D](https://github.com/TokisanGames/Terrain3D) | Godot 4 地形編輯的事實標準，C++ 高效能，雕刻/繪製/植被全套 | Godot 戶外地形 |
| [Phantom Camera](https://github.com/ramokz/phantom-camera) | Godot 版 Cinemachine，虛擬相機按優先級切換、平滑過渡、多種跟隨構圖 | 鏡頭跟隨與轉場 |
| [GodotSteam](https://godotsteam.com/) | Godot 接入 Steamworks 的事實標準，成就/雲端存檔/排行榜，優先用 GDExtension 插件版 | 遊戲上架 Steam |
| [LimboAI](https://github.com/limbonaut/limboai) | Godot 行為樹 + 層級狀態機，視覺化編輯與除錯；簡單 AI 手寫程式更直接，複雜了再上它 | 敵人與 NPC 行為 |
| [ProtonScatter](https://github.com/HungryProton/scatter) | Godot 程序化散布，劃區域自動撒草木道具帶避讓，與 Terrain3D 成套 | 戶外場景填充 |
| [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent 技能包：一張靜態圖生成角色全套動作精靈圖與地圖，確定性腳本做門控/打包，可匯出 Godot；與 nb3 骨架法成鏈 | AI 生成 2D 角色動作 |
| [humanoit](https://github.com/azakhary/humanoit) | 開源 3D 角色編輯器：體型面部雕刻、髮絲級頭髮、服裝設計與動畫，免費全流程 | 3D 角色製作 |
| [dotta-experiments](https://github.com/aimrdy/dotta-experiments) | 真 3D 物體渲染成清晰像素畫的 hi-bit 風格技能，WebGPU + Three.js | 像素風格參考 |

## AVG 演出與敘事

| 專案 | 一句話判斷 | 適用場景 |
|---|---|---|
| [Of Sense and Soul VN 攝影 devlog](https://itch.io/devlog/480454/sprites-camera-action-vn-cinematography-in-of-sense-and-soul.amp) | 景別與鏡頭變化跟隨情緒，轉場本身是敘事標點 | 視覺小說演出設計 |
| [AniBG 同機位晝夜背景指南](https://anibg.com/guides/consistent-day-night-backgrounds/) | 先畫主時間，再圖生圖只改光線；防窗外重畫、憑空多燈、畫面漂移 | 同場景多時段背景 |
| [視覺小說聲音 Cue Map](http://novelez.com/blog/visual-novel-sound-design-cue-map) | 聲音分沉默／環境／音樂／音效四層，環境與沉默常比多加 BGM 重要 | 場景聲音設計 |
| [Konado](https://github.com/godothub/konado) | 中文團隊 Godot 視覺小說框架，帶模板與範例專案 | Godot AVG 落地參考 |
| [Pixi'VN](https://github.com/DRincs-Productions/pixi-vn) | TypeScript + PixiJS 視覺小說引擎，強調 AI 輔助開發與瀏覽器試玩 | AI 工作流程參考 |
| [WebGAL](https://github.com/OpenWebGAL/WebGAL) | 中文網頁端視覺小說引擎，圖形化編輯器 | 網頁 AVG 參考 |
| [Ren'Py](https://github.com/renpy/renpy) | 成熟視覺小說引擎，存檔／回滾／歷史／快進等閱讀系統功能標尺 | AVG 功能對照 |

## 美術與字型

| 專案 | 一句話判斷 | 適用場景 |
|---|---|---|
| [ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) | AI 娘立繪補全設定圖：三視圖／表情／服裝／道具拆解，CC BY-NC-SA 非商業 | 角色設定參考 |
| [RepressedMouse](https://huggingface.co/Eas00000n/RepressedMouse) | Gemma-4-12B 微調的梗模型，看 AI 娘／二次元圖生成偽學術式文案，Apache-2.0，量化版可本地跑 | 本地多模態整活 |
| [方舟像素字型 ark-pixel-font](https://github.com/TakWolf/ark-pixel-font) | 開源泛中日韓像素字型，黑體風格 | 像素遊戲中文顯示 |
| [霞鶩文楷 LxgwWenKai](https://github.com/lxgw/LxgwWenKai) | 基於 Klee One 衍生的開源中文字型，溫潤手寫感 | 中文排版／遊戲文本 |

## 文件與工具

| 專案 | 一句話判斷 | 適用場景 |
|---|---|---|
| [MinerU](https://github.com/opendatalab/MinerU) | PDF／Office／掃描件轉 AI-ready Markdown／JSON，表格公式圖片提取跨頁拼接，文件解析標杆 | 給 AI 餵文件資料 |
| [Argus](https://github.com/Ray-lea/Argus) | Rust 現代 Windows 工作管理員，歷史回溯／SMART／檔案佔用／洩漏提示，無遙測 | Windows 效能排查 |
| [rea](https://github.com/morluto/rea) | 逆向工程工具集，從應用行為到原生二進位 | 逆向分析 |
| [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 把沒有 API 的網站逆向成帶類型的 API 客戶端：錄頁面請求、生成客戶端、驗證能跑，配合編碼 Agent 使用 | 無 API 網站自動化 |
| [muse-talk](https://github.com/nyosegawa/muse-talk) | 角色語音對話模板，句級情緒 + 日語 TTS | 語音角色房間 |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | 多平台 AI 聊天機器人框架，QQ / OneBot 生態與插件市場成熟，實測穩定 | 自建 AI 角色機器人 |
| [rime-ice 霧凇拼音](https://github.com/iDvel/rime-ice) | 開箱即用的簡體 Rime 輸入法配置，長期維護的百萬詞庫，完全離線，免去自己調教 Rime 的折騰 | 隱私友好的中文輸入 |
| [Lin-K Lyrics 凛K](https://github.com/karaoke-studio/karaoke-studio) | 開源卡拉 OK 字幕工具：對照波形逐字打軸，原詞/注音/譯文同畫面，分角色配色，渲染一次配原唱與伴奏多版匯出 | 歌詞影片/日語歌練習/PV 字幕 |

## 工作方法

- **記憶體檢**：AI 助手變笨常源於記憶堆積重複／過時／矛盾資訊；每月盤點記憶檔案，先出報告、確認後再改、改前備份。
- **圖片修正三行法**：改圖前寫清改哪條軸、保護哪些元素、什麼樣算改過頭；同一缺陷來回擺兩次，第三輪二選一不再改。
- **等待分類**：等待分等判斷／等材料／等時機／等回覆，各寫清為什麼先不動、做完長什麼樣。
- **pstack 反 AI 垃圾程式碼**（[cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)）：Cursor 官方插件庫技能包，作者 poteto（React 核心組）；22 個 playbook 約束編碼 Agent，多模型交叉審查，技能為 markdown 可移植到其他 Agent。
- **20 個遊戲設計技巧圖卡**（[Gogna](https://x.com/gognaa/status/2137959034422776174)）：風險與回報、乘勝追擊、連擊條、完美時機、三選一、協同、硬克制、一種資源兩種用途、預警危險、力量躍升、逆風翻盤、空間收縮、就差一點、立即重試、意外獎勵、影子競速、隱藏捷徑、緊張與釋放、打開世界的工具、系統碰撞；每張含原理/構建方法/AI 提示詞/代表作/常見錯誤，做玩法原型時當檢查清單翻。
  - 風險與回報：貪一刀多賺、也可能暴斃（黑魂貪刀）
  - 乘勝追擊：優勢滾雪球（殺戮尖塔構築成型）
  - 連擊條：持續進攻漲評價（鬼泣5 SSS）
  - 完美時機：窗口內操作給大獎勵（隻狼彈反）
  - 三選一：有限選項做取捨（吸血鬼倖存者升級）
  - 協同：道具組合質變（以撒道具疊加）
  - 硬克制：屬性相剋定勝負（寶可夢屬性）
  - 一種資源兩種用途：花還是留（黑魂靈魂買東西/升級）
  - 預警危險：前搖給反應時間（魔物獵人招式前搖）
  - 力量躍升：拿到關鍵能力質變（薩爾達滑翔傘）
  - 逆風翻盤：落後方有追趕機制（瑪車藍龜殼）
  - 空間收縮：活動範圍變小逼衝突（吃雞毒圈）
  - 就差一點：近失感勾人再來（老虎機）
  - 立即重試：死亡秒復活不打斷心流（蔚藍）
  - 意外獎勵：隨機驚喜（開寶箱出傳說）
  - 影子競速：和自己的最佳紀錄比（瑪車幽靈）
  - 隱藏捷徑：探索回報（黑魂捷徑門）
  - 緊張與釋放：高壓後給安全屋（惡靈古堡存檔點）
  - 打開世界的工具：新能力解鎖舊區域（銀河戰士）
  - 系統碰撞：規則互相作用出 emergent 玩法（曠野之息火+風+草）
- **DESIGN.md 設計語言格式**（[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)）：134 個品牌 DESIGN.md 集合，放進專案根目錄讓 AI agent 照設計語言生成 UI；價值在學格式，給自己的專案寫一份 DESIGN.md，Anthropic/Notion/Arc/Svelte 的氣質最接近獨立專案。
