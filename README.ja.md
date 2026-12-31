# Fishveil Awesome · 技術リザーブ

[简体中文](README.md) · [繁體中文](README.hant.md) · [English](README.en.md) · 日本語

個人的に集めて整理した、オープンソースのプロジェクトと手法のリスト。収録基準は、実際に見て判断したものだけ。「なぜ残すか」「いつ使うか」を書く。リンクの山にはしない。古くなったもの、置き換えられたものは消す。

## ゲーム制作

| プロジェクト | 一言評価 | 使いどころ |
|---|---|---|
| [Godot](https://github.com/godotengine/godot) | オープンソースの2D/3Dゲームエンジン。シーンもスクリプトもプレーンテキストで、AIとの協業に向いている | インディーゲーム開発 |
| [Dialogic 2](https://github.com/dialogic-godot/dialogic) | Godot向け対話／ビジュアルノベルプラグイン。構造は成熟しているが、Alpha/Beta期はAPIが変わりうる | AVG対話システムの参考 |
| [Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager) | 軽量な分岐対話。演出は持たず対話ロジックのみ、脚本風プレーンテキスト | VN以外のゲームのNPC対話 |
| [godot-ai](https://github.com/hi-godot/godot-ai) | Godot用MCPサーバー。AIツールがエンジンを直接操作できる | AI支援のGodot開発 |
| [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | プログラム生成の白モデル骨格で方向・歩容・足元を固定してから、画像モデルに外見を描かせ、スクリプトで切り分けてスプライトシート化 | AI生成のピクセルキャラ |
| [whisperwood-travelers](https://github.com/Return7-T/whisperwood-travelers) | AI協業で作られた遊べるHD-2Dゲームの完全なプロジェクト。シーンと戦闘UIの分解に良い。素材のライセンスは階層的で、商用には差し替えが必要 | HD-2D実作の参考 |
| [hd2d-world-builder](https://github.com/Return7-T/hd2d-world-builder) | 建築より先に動線、白モデルで歩いて確認してから精密モデル、各段階にチェック、受け入れは実機で | AI支援のHD-2Dマップ制作 |
| [3D Game Shaders For Beginners](https://github.com/lettier/3d-game-shaders-for-beginners) | シェーダー原理の教科書。ライティングから霧・被写界深度・ブルーム・LUTまで、Godotへ移植可能 | HD-2Dの雰囲気とポストプロセス |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | AIコーディングエージェント向けゲーム開発スキルの部品庫。Godotが最も充実、必要なものだけ単品で取る | エージェント支援のゲーム開発 |
| [Terrain3D](https://github.com/TokisanGames/Terrain3D) | Godot 4地形編集の事実上の標準。C++で高速、彫刻・ペイント・植生まで一式 | Godotの屋外地形 |
| [Phantom Camera](https://github.com/ramokz/phantom-camera) | Godot版Cinemachine。仮想カメラが優先度で切り替わり、滑らかに遷移、多彩な追従構図 | カメラ追従と遷移 |
| [GodotSteam](https://godotsteam.com/) | GodotのSteamworks連携の事実上の標準。実績・クラウドセーブ・ランキング、GDExtension版推奨 | Steamでのリリース |
| [LimboAI](https://github.com/limbonaut/limboai) | Godot向けビヘイビアツリー＋階層ステートマシン。視覚編集とデバッグ付き。単純なAIは手書きが速く、複雑化したらこれ | 敵とNPCの挙動 |
| [ProtonScatter](https://github.com/HungryProton/scatter) | Godot向けプロシージャル散布。エリアに草木や小物を自動配置、回避付き。Terrain3Dと好相性 | 屋外シーンの充填 |
| [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent スキルパック：静止画1枚からキャラクターの全モーションのスプライトシートとマップを生成、決定的スクリプトで検証・梱包、Godot へ書き出し可能。nb3 の骨格法と連携 | AI による2Dキャラクターアニメーション生成 |
| [humanoit](https://github.com/azakhary/humanoit) | オープンソースの3Dキャラクターエディタ：体型・顔の彫刻、毛束単位の髪、衣装デザインとアニメーションまで無料で一貫 | 3Dキャラクター制作 |
| [dotta-experiments](https://github.com/aimrdy/dotta-experiments) | 実3Dオブジェクトを鮮明なピクセルアートとして描画する hi-bit スタイルのスキル、WebGPU + Three.js | ピクセルアートのスタイル参考 |

## AVGの演出と物語

| プロジェクト | 一言評価 | 使いどころ |
|---|---|---|
| [Of Sense and Soul VN撮影devlog](https://itch.io/devlog/480454/sprites-camera-action-vn-cinematography-in-of-sense-and-soul.amp) | 画角とカメラの動きは感情に従う。転換そのものが物語の句読点 | ビジュアルノベルの演出設計 |
| [AniBG 同一画角の昼夜背景ガイド](https://anibg.com/guides/consistent-day-night-backgrounds/) | まず基準の時間帯を描き、画像変換で光だけ変える。窓外の描き直し、勝手に増える灯り、画面のずれに注意 | 同じ場所の時間帯違い背景 |
| [ビジュアルノベルのサウンドCue Map](http://novelez.com/blog/visual-novel-sound-design-cue-map) | 音は静寂／環境音／音楽／効果音の四層。環境音と静寂は、BGMを増やすより大事なことが多い | シーンの音響設計 |
| [Konado](https://github.com/godothub/konado) | 中国チームのGodot向けビジュアルノベルフレームワーク。テンプレートとサンプル付き | Godot AVG実装の参考 |
| [Pixi'VN](https://github.com/DRincs-Productions/pixi-vn) | TypeScript + PixiJSのビジュアルノベルエンジン。AI支援開発とブラウザ試遊を重視 | AIワークフローの参考 |
| [WebGAL](https://github.com/OpenWebGAL/WebGAL) | 中国のWeb向けビジュアルノベルエンジン。グラフィカルエディタ付き | Web AVGの参考 |
| [Ren'Py](https://github.com/renpy/renpy) | 成熟したビジュアルノベルエンジン。セーブ／ロールバック／履歴／スキップなど読書システムの基準 | AVG機能の比較 |

## 美術とフォント

| プロジェクト | 一言評価 | 使いどころ |
|---|---|---|
| [ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) | AI娘の補完設定画。三面図／表情／服装／小物を分解。CC BY-NC-SA非商用 | キャラ設定の参考 |
| [RepressedMouse](https://huggingface.co/Eas00000n/RepressedMouse) | Gemma-4-12Bを微調整したネタモデル。AI娘／アニメ画像から疑似学術風の文章を生成。Apache-2.0、量子化版はローカルで動く | ローカルマルチモーダルの遊び |
| [ark-pixel-font（方舟ピクセルフォント）](https://github.com/TakWolf/ark-pixel-font) | オープンソースの汎中日韓ピクセルフォント。ゴシック体風 | ピクセルゲームの中国語表示 |
| [LxgwWenKai（霞鹜文楷）](https://github.com/lxgw/LxgwWenKai) | Klee One派生のオープンソース中国語フォント。温かい手書き感 | 中国語組版／ゲームテキスト |

## ドキュメントとツール

| プロジェクト | 一言評価 | 使いどころ |
|---|---|---|
| [MinerU](https://github.com/opendatalab/MinerU) | PDF／Office／スキャンをAI向けMarkdown／JSONへ。表・数式・画像の抽出、ページ跨ぎの結合。文書解析の基準 | AIに文書資料を渡すとき |
| [Argus](https://github.com/Ray-lea/Argus) | Rust製のモダンなWindowsタスクマネージャー。履歴遡り、SMART、ファイル占有、リーク提示、テレメトリなし | Windowsの性能調査 |
| [rea](https://github.com/morluto/rea) | リバースエンジニアリングのツール集。アプリの挙動からネイティブバイナリまで | 逆解析 |
| [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | APIのないサイトを型付きAPIクライアントに逆解析。ページのリクエストを記録し、クライアントを生成して動作検証。コーディングAgentと併用 | APIのないサイトの自動化 |
| [muse-talk](https://github.com/nyosegawa/muse-talk) | 文単位の感情と日本語TTSを備えた、音声会話キャラのテンプレート | 音声キャラ部屋 |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | マルチプラットフォームAIチャットボットフレームワーク。QQ / OneBotエコシステムとプラグインマーケットが成熟し、実運用で安定 | 自前AIキャラボット |
| [rime-ice（霧凇拼音）](https://github.com/iDvel/rime-ice) | そのまま使える簡体字Rime入力設定。長期メンテの百万語辞書、完全オフライン、Rimeを自分で調教する手間なし | プライバシー重視の中国語入力 |
| [Lin-K Lyrics 凛K](https://github.com/karaoke-studio/karaoke-studio) | オープンソースのカラオケ字幕ツール：波形に合わせて一文字ずつタイミング、原詞/ルビ/訳文を同一画面に、歌手別配色、一度レンダリングして原唱版と伴奏版を書き出し | 歌詞動画/日本語の歌の練習/PV字幕 |

## 仕事の手法

- **記憶の健康診断**：AIアシスタントが鈍くなる原因は、たいてい記憶の重複・陳腐化・矛盾の蓄積。毎月記憶ファイルを棚卸しし、まず報告、確認後に修正、修正前にバックアップ。
- **画像修正の三行法**：画像を直す前に、変える軸、守る要素、「行き過ぎ」の姿を書く。同じ欠陥が二度振れたら、三度目は修正ではなく二択。
- **待ちの分類**：待ちを「判断待ち／材料待ち／時期待ち／返信待ち」に分け、それぞれ触らない理由と完了の姿を書く。
- **pstack、AI スラッジ対策コーディング**（[cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)）：Cursor 公式プラグインリポジトリのスキルパック、作者 poteto（React コアチーム）；22 のプレイブックでコーディング Agent を制約し、複数モデルで相互レビュー、スキルは移植可能な markdown。
- **ゲームデザイン技法カード20枚**（[Gogna](https://x.com/gognaa/status/2137959034422776174)）：リスクと報酬、勝ち馬に乗る、コンボゲージ、完璧なタイミング、3択、シナジー、ハードカウンター、1資源2用途、危険の予告、パワースパイク、逆転、空間の収縮、あと少し、即リトライ、意外な報酬、ゴースト競走、隠し近道、緊張と解放、世界を開く道具、システムの衝突。各カードに原理・作り方・AIプロンプト・代表作・よくある失敗。メカニクス試作時のチェックリストに。
  - リスクと報酬：もう一太刀で稼ぐか死ぬか（ダークソウル）
  - 勝ち馬に乗る：優位が雪だるま式に（Slay the Spire）
  - コンボゲージ：攻め続けてランク上昇（デビルメイクライ5 SSS）
  - 完璧なタイミング：窓内の操作に大報酬（SEKIRO 弾き）
  - 3択：限られた選択の取捨（Vampire Survivors）
  - シナジー：アイテムの組み合わせで質的変化（Isaac）
  - ハードカウンター：相性が勝敗を決める（ポケモン）
  - 1資源2用途：使うか貯めるか（ソウル）
  - 危険の予告：予備動作で反応時間（モンハン）
  - パワースパイク：鍵能力で質的変化（BotW パラセール）
  - 逆転：劣勢側に追いつき手段（マリカー青甲羅）
  - 空間の収縮：衝突を強制（バトロワのゾーン）
  - あと少し：ニアミスが再挑戦を誘う（スロット）
  - 即リトライ：フローを切らない死（Celeste）
  - 意外な報酬：ランダムな大当たり（宝箱のレジェンダリー）
  - ゴースト競走：自己ベストと競う（マリカー）
  - 隠し近道：探索の報酬（ダークソウルの近道）
  - 緊張と解放：高圧後の安全地帯（バイオハザード）
  - 世界を開く道具：新能力で旧エリア解放（メトロイド）
  - システムの衝突：規則の相互作用で emergent（BotW 火+風+草）
- **DESIGN.md デザイン言語フォーマット**（[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)）：134ブランドの DESIGN.md 集、プロジェクトルートに置くと AI agent がそのデザイン言語で UI を生成。価値はフォーマットを学んで自分のプロジェクト用に書くこと。Anthropic/Notion/Arc/Svelte が独立系の気質に近い。
