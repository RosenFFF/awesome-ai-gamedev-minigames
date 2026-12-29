# Awesome AI GameDev, WeChat/Web Mini-Games & Indie Game Monetization

> AI 独立游戏、微信/抖音小游戏与海外 Web H5 游戏变现全景库：开源引擎 (Godot/Phaser/Three.js)、游戏 Coding MCP、AI 像素美术/3D/音乐生成、IAA 激励广告与 Steam/Poki 发行

[![Interactive Portal](https://img.shields.io/badge/🌐_在线交互式可视化门户-GitHub_Pages-1B4DFF?style=for-the-badge)](https://rosenfff.github.io/awesome-ai-gamedev-minigames/) [![Items](https://img.shields.io/badge/精选收录-236_条-0D9488?style=for-the-badge)](#完整分类索引表) [![Stars](https://img.shields.io/badge/覆盖_GitHub_Stars-1,586,017-D97706?style=for-the-badge)](INDEX.md) [![Auto Update](https://img.shields.io/github/actions/workflow/status/RosenFFF/awesome-ai-gamedev-minigames/scheduled-update.yml?style=for-the-badge&label=定时自动更新)](https://github.com/RosenFFF/awesome-ai-gamedev-minigames/actions/workflows/scheduled-update.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

**最后同步日期**：`2026-12-29` ｜ **GitHub 已核验开源项目**：`206` 个 ｜ **未来追踪留空槽位**：`73` 个 ｜ **自动更新频率**：每周一 10:00 (UTC+8) 自动同步

## 🌐 快速入口

- **交互式可视化门户**：👉 [https://rosenfff.github.io/awesome-ai-gamedev-minigames/](https://rosenfff.github.io/awesome-ai-gamedev-minigames/)（支持全文搜索、多维筛选、统计图表、索引表/卡片/架构视图切换与一键复制；本地 clone 后直接双击 `docs/index.html` 同样可用）
- **一页全量索引大表**：👉 [INDEX.md](INDEX.md)（全部条目扁平汇总，方便 `Ctrl+F` 极速检索）
- **未来留空扩展与定时发现池**：👉 [BACKLOG.md](BACKLOG.md)（预留更新槽位 + 定时巡检候选队列）
- **更新日志与贡献指南**：👉 [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗺️ 知识体系全景架构

```mermaid
flowchart LR
    E["01 轻量开源游戏引擎<br>Godot / Phaser / Three.js"] --> A["02 AI 编码与资产管线<br>引擎 MCP / 像素立绘 / 3D / 音效"] --> P["03 多端小游戏封装<br>微信/抖音小游戏 / H5 / Steam"] --> M["04 广告内购与发行变现<br>IAA 激励视频 / Poki / 游戏模板"]
```

## 🗂️ 12 大核心方向分类总览

| 编号 | 分类方向 | 精选数 | 累计 Stars | 核心定位 | 深度专题文档 | 留空槽位 |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: |
| 01 | [**Godot 开源游戏引擎生态、核心插件与着色器库**](#cat-01-godot-engine-ecosystem) | **21** | ⭐ 197.2k | 全面覆盖一人独立游戏（Solo Indie）首选开源引擎 Godot 4.x 核心底座、着色器资产平台及高成熟度开源插件矩阵，涵盖叙事对话（Dialogic 2 / Dial… | [专题指南 →](categories/01-godot-engine-ecosystem.md) | 6 项 |
| 02 | [**HTML5 / WebGL / 小游戏轻量前端引擎 (Phaser / Pixi / KAPLAY)**](#cat-02-html5-web-game-engines) | **21** | ⭐ 221.9k | 面向网页即点即玩（Instant Play）、可玩广告（Playable Ads）及微信/抖音/Telegram 小游戏生态的高效 JS/TS 开源游戏引擎、WebGL/We… | [专题指南 →](categories/02-html5-web-game-engines.md) | 6 项 |
| 03 | [**Web 3D 与高性能开源游戏引擎 (Three.js/PlayCanvas/Bevy)**](#cat-03-3d-rust-game-engines) | **20** | ⭐ 366.9k | 深度覆盖 WebGPU 世代跨端 Web 3D 渲染底座（Three.js、PlayCanvas、Babylon.js）、React 声明式 3D 与 Rust/WASM 刚… | [专题指南 →](categories/03-3d-rust-game-engines.md) | 7 项 |
| 04 | [**游戏引擎 MCP Servers (Godot/Unity/Unreal) 与 AI 游戏编程**](#cat-04-game-engine-mcp-coding) | **19** | ⭐ 99.2k | 全面覆盖 Godot、Unity、Unreal Engine 5、Phaser、Three.js、PlayCanvas、Roblox 与 Bevy 等主流游戏引擎及 Blen… | [专题指南 →](categories/04-game-engine-mcp-coding.md) | 6 项 |
| 05 | [**AI 2D 游戏立绘、像素精灵图 (Pixel Art) 与骨骼动画工具**](#cat-05-ai-2d-sprites-pixelart) | **21** | ⭐ 95.1k | 系统梳理独立游戏与商业 2D 研发的全链路美术工具生态，涵盖 Aseprite/LibreSprite/Pixelorama 等开源像素画工作站、ComfyUI 像素 LoR… | [专题指南 →](categories/05-ai-2d-sprites-pixelart.md) | 6 项 |
| 06 | [**8-bit 游戏音效合成器、动态配乐与智能 NPC 对话系统**](#cat-06-game-audio-npc-ai) | **20** | ⭐ 125.1k | 聚焦独立游戏与现代交互娱乐的两大核心增效领域：一是以 jsfxr、sfxr、rFXGen、Bosca Ceoil Blue、LMMS 与 Strudel 为代表的 100%… | [专题指南 →](categories/06-game-audio-npc-ai.md) | 6 项 |
| 07 | [**高星完整开源商业级游戏源码库（可直接学习架构与玩法）**](#cat-07-opensource-complete-games) | **20** | ⭐ 184.5k | 收录 GitHub 上星数领先、经过百万玩家检验的完整开源商业级游戏与现象级轻量小游戏源码库，覆盖自动化工厂、RTS、4X 策略、硬核 Roguelike、多人模拟与休闲爆款… | [专题指南 →](categories/07-opensource-complete-games.md) | 6 项 |
| 08 | [**关卡瓦片地图编辑器 (LDtk/Tiled)、波函数坍缩与程序化生成**](#cat-08-level-editors-tilemaps) | **20** | ⭐ 86.2k | 覆盖现代 2D/3D 关卡瓦片编辑器（LDtk、Tiled、TrenchBroom）、跨引擎自动化导入管线、波函数坍缩（WFC / DeBroglie / MarkovJun… | [专题指南 →](categories/08-level-editors-tilemaps.md) | 6 项 |
| 09 | [**轻量多人联机服务器、帧同步/状态同步与排行榜后端**](#cat-09-multiplayer-backends) | **19** | ⭐ 151.8k | 聚焦 IO 实时对战小游戏、网页端及跨平台独立游戏的快速联机与全球排行榜架构，全面覆盖轻量房间权威服务端（Colyseus、PartyKit）、开源游戏社交与排行榜后端（Na… | [专题指南 →](categories/09-multiplayer-backends.md) | 6 项 |
| 10 | [**微信小游戏 / 抖音小游戏适配、首包优化与 IAA 流量主变现**](#cat-10-wechat-douyin-minigames) | **16** | ⭐ 20.3k | 系统梳理微信与抖音双端小游戏从跨引擎导出适配（Unity/团结引擎官方快适配、抖音 TTSDK、Godot 4 双端导出、Cocos/Laya 原生管线）、4MB 首包瘦身与… | [专题指南 →](categories/10-wechat-douyin-minigames.md) | 6 项 |
| 11 | [**海外 Web 游戏平台 (Poki/CrazyGames/itch.io) 与 Steam 独立发行**](#cat-11-web-portals-steam-publishing) | **21** | ⭐ 11.8k | 系统梳理独立游戏全球零买量美金变现与 PC 买断制发行全链路：涵盖 Poki 与 CrazyGames 免买量广告分成门户、Playgama 跨平台聚合 SDK、YouTub… | [专题指南 →](categories/11-web-portals-steam-publishing.md) | 6 项 |
| 12 | [**免费可商用游戏素材宝库 (Kenney CC0) 与 GameDev 精选合集**](#cat-12-cc0-game-assets-awesome) | **18** | ⭐ 25.9k | 系统盘点以 Kenney.nl、Quaternius、KayKit、Poly Haven、Freesound 为核心的零成本合法商用（CC0 公共领域及免版税）2D/3D/P… | [专题指南 →](categories/12-cc0-game-assets-awesome.md) | 6 项 |

## 📑 完整分类索引表

> 💡 提示：点击每个分类标题后的 **「深度综述与图谱」** 可阅读该方向的系统方法论、选型对比、实操路线与专属 Mermaid 图。

<a id="cat-01-godot-engine-ecosystem"></a>

### 01. Godot 开源游戏引擎生态、核心插件与着色器库（21 条）

> 全面覆盖一人独立游戏（Solo Indie）首选开源引擎 Godot 4.x 核心底座、着色器资产平台及高成熟度开源插件矩阵，涵盖叙事对话（Dialogic 2 / Dialogue Manager）、智能相机与输入（Phantom Camera / G.U.I.D.E）、行为树与状态机 AI（LimboAI / Beehave）、3D/2D 世界构建（Terrain3D / ProtonScatter / SmartShape2D）、自动化测试（GdUnit4 / GUT）、Steam 商业化集成与 MCP AI 协同工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/01-godot-engine-ecosystem.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Godot Engine**](https://github.com/godotengine/godot) | 引擎核心与生态导航 | `Game Engine` | 必看核心 | ⭐ 123.1k | 全球增长最快的跨平台 2D 与 3D 开源游戏引擎，凭借直观的节点与场景树架构、极速原型迭代能力及无任何商业分成条款，成为一人独立游戏开发者与中小型工作室的首选研发底座。 |
| [**Awesome Godot**](https://github.com/Calinou/awesome-godot) | 引擎核心与生态导航 | `Awesome List` | 必看核心 | ⭐ 11.2k | 官方维护的 Godot 开源生态权威精选清单，系统汇集了经过社区验证的开源游戏案例、核心编辑器插件、模块扩展、着色器方案与学习指南，是技术选型的第一站。 |
| [**Dialogic 2**](https://github.com/dialogic-godot/dialogic) | 叙事对话与视觉小说 | `GitHub Repo` | 必看核心 | ⭐ 6.28k | Godot 生态最具代表性的全功能视觉小说与角色对话系统插件，为独立开发者提供开箱即用的剧情演出、角色立绘调度、分支叙事与存档管理一站式工作流。 |
| [**Phantom Camera**](https://github.com/ramokz/phantom-camera) | 相机控制与输入管理 | `GitHub Repo` | 必看核心 | ⭐ 3.75k | Godot 4 标杆级动态虚拟相机系统插件，将复杂的跟随阻尼、多目标同屏缩放、过场机位平滑切镜与震动反馈封装为声明式节点，大幅提升游戏手感与电影化镜头表现力。 |
| [**Beehave**](https://github.com/bitbrain/beehave) | 游戏 AI、行为树与状态机 | `GitHub Repo` | 必看核心 | ⭐ 3.36k | 轻量直观的纯 GDScript 行为树 AI 框架，完美契合 Godot 原生“一切皆节点”的场景树直觉，让独立开发者无需学习外部 DSL 即可构建模块化且可实时可视化调试的 NPC 行为逻辑。 |
| [**LimboAI**](https://github.com/limbonaut/limboai) | 游戏 AI、行为树与状态机 | `GitHub Repo` | 必看核心 | ⭐ 3.25k | 面向 Godot 4 的高性能 C++ 行为树与状态机混合 AI 框架，兼顾大规模单位同屏寻路决策的原生算力与专属可视化编辑调试体验，是复杂动作游戏与策略游戏 AI 的旗舰方案。 |
| [**GdUnit4**](https://github.com/godot-gdunit-labs/gdUnit4) | 自动化测试与工程质量 | `Tool` | 必看核心 | ⭐ 1.36k | 专为 Godot 4 打造的现代化嵌入式单元测试与场景端到端（E2E）测试框架，为独立游戏长线迭代中的核心战斗数值、存档兼容性与 UI 交互重构提供坚实工程护栏。 |
| [**Godot Shaders**](https://godotshaders.com/) | 着色器库与视觉特效 | `Platform` | 必看核心 | — | Godot 生态规模最大的社区驱动着色器共享平台，提供水体、卡通渲染（Toon/Cel Shading）、CRT 复古滤镜、溶解描边、全息投影等即插即用的免费着色器资产。 |
| [**Terrain3D**](https://github.com/TokisanGames/Terrain3D) | 3D 地形、物理与关卡构建 | `GitHub Repo` | 强烈推荐 | ⭐ 5.75k | Godot 4 生产级高性能可编辑 3D 大地形系统，弥补了引擎核心不含原生地形编辑器的空白，让一人或小团队也能流畅搭建高帧率开放世界与自然地貌场景。 |
| [**GDQuest Godot Shaders**](https://github.com/gdquest-demos/godot-shaders) | 着色器库与视觉特效 | `GitHub Repo` | 强烈推荐 | ⭐ 4.28k | 知名开源游戏教育团队 GDQuest 出品的着色器代码库与可玩演示合集，兼具高品质视觉特效复用价值与系统的 Godot 着色器编程教学参考意义。 |
| [**Godot Dialogue Manager**](https://github.com/nathanhoad/godot_dialogue_manager) | 叙事对话与视觉小说 | `GitHub Repo` | 强烈推荐 | ⭐ 4.07k | 轻量高效的非线性文本驱动对话管理插件，专注于解耦叙事脚本与游戏自定义 UI，极度契合 RPG、冒险解谜及需要高频读写游戏状态的叙事驱动型独立游戏。 |
| [**GodotSteam**](https://github.com/GodotSteam/GodotSteam) | 跨语言绑定、商业发行与 AI 协同 | `SDK/Library` | 强烈推荐 | ⭐ 3.78k | 独立游戏上架 Steam 平台的事实标准商业化集成方案，打通了从成就解锁、创意工坊 Mod 生态到基于 Steam 中继网络的零服务器成本多人联机全链路。 |
| [**ProtonScatter**](https://github.com/HungryProton/scatter) | 3D 地形、物理与关卡构建 | `Tool` | 强烈推荐 | ⭐ 3.07k | 非破坏性 3D 场景物件与植被程序化散布插件，通过直观的修改器堆栈与 GPU MultiMesh 合批技术，帮助独立开发者在数分钟内完成高细节自然场景填充且不牺牲帧率。 |
| [**GUT (Godot Unit Test)**](https://github.com/bitwes/Gut) | 自动化测试与工程质量 | `Tool` | 强烈推荐 | ⭐ 2.83k | 成熟稳健的 Godot 单元测试与 TDD 工具，以简洁的测试语法和精准的孤儿节点泄漏排查能力广受好评，适合对游戏背包数据层、状态机逻辑与工具插件进行自动化验证。 |
| [**SmartShape2D**](https://github.com/SirRamEsq/SmartShape2D) | 2D 关卡造型与可视化脚本 | `Tool` | 强烈推荐 | ⭐ 1.77k | 2D 横版平台跳跃与俯视角游戏必备的矢量有机地形构建神器，彻底告别繁琐的手动异形瓦片拼接，让一人开发者以极高效率绘制出富有手绘曲线美感的 2D 关卡。 |
| [**Godot State Charts**](https://github.com/derkork/godot-statecharts) | 游戏 AI、行为树与状态机 | `GitHub Repo` | 强烈推荐 | ⭐ 1.64k | 专为消除传统有限状态机“状态爆炸”而生的层级与并行状态图插件，特别适合管控横版动作游戏复杂角色连招、移动并发状态、Boss 阶段转换及 UI 交互流。 |
| [**G.U.I.D.E (Godot Unified Input Detection Engine)**](https://github.com/godotneers/G.U.I.D.E) | 相机控制与输入管理 | `GitHub Repo` | 强烈推荐 | ⭐ 446 | 现代化统一输入检测与上下文映射插件，彻底解决原生 InputMap 在菜单/驾驶/战斗多模态切换、跨平台手柄键位图标适配与玩家自定义改键时的工程痛点。 |
| [**Godot MCP Server (Coding-Solo)**](https://github.com/Coding-Solo/godot-mcp) | 跨语言绑定、商业发行与 AI 协同 | `MCP Server` | 前沿追踪 | ⭐ 7.43k | 连接大语言模型智能体与 Godot 4 编辑器的核心 MCP 服务端，突破纯代码补全局限，让 AI 能够直接感知并操控场景树结构、验证游戏运行日志并协助一人开发者自动化装配关卡。 |
| [**godot-rust (gdext)**](https://github.com/godot-rust/gdext) | 跨语言绑定、商业发行与 AI 协同 | `SDK/Library` | 进阶扩展 | ⭐ 5.54k | Godot 4 官方社区级的 Rust 语言绑定库，适用于将重度程序化地图生成、高并发弹幕结算、确定性帧同步模拟等算力瓶颈模块下沉至 Rust 原生代码执行。 |
| [**Godot Jolt**](https://github.com/godot-jolt/godot-jolt) | 3D 地形、物理与关卡构建 | `SDK/Library` | 进阶扩展 | ⭐ 2.62k | 将工业级 Jolt 3D 物理引擎引入 Godot 4 的里程碑级扩展项目，彻底扭转了早期 GodotPhysics 在复杂 3D 碰撞与刚体模拟上的短板，并成功推动了引擎官方物理底座的代际升级。 |
| [**Orchestrator**](https://github.com/CraterCrash/godot-orchestrator) | 2D 关卡造型与可视化脚本 | `Tool` | 进阶扩展 | ⭐ 1.70k | 填补 Godot 4 移除官方旧版 VisualScript 后空白的新一代节点图可视化编程扩展，赋能美术主导的独立创作者与关卡策划通过连线流程图快速编写交互机关与技能逻辑。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] LibGodot 嵌入式引擎形态：Godot 4.6 引入的 LibGodot 支持将引擎作为原生库嵌入宿主应用与自定义工业软件，持续追踪其在跨端混合应用与专业编辑器工具链中的落地。
- [ ] 官方新一代 Godot Asset Store 商业化闭环：追踪官方新资产商店从免费开源插件库（Asset Library）向支持付费商用资产、自动版本兼容校验与一键依赖管理的生态升级。
- [ ] MCP 驱动的 AI 场景编排与实时调优：关注 godot-mcp 等 MCP Server 与多模态编码 Agent 的深度融合，实现从场景树（.tscn）构建、着色器实时预览到报错自修复的闭环开发。
- [ ] 渲染管线现代化（Shader Baker、Stencil Buffer 与 WebGPU）：追踪预编译着色器烘焙在移动端与主机端的启动提速表现，以及 WebGPU 后端成熟后对网页端 3D 独立游戏分发的破局。
- [ ] GDExtension 多语言高性能生态扩张：关注 godot-rust (gdext)、SwiftGodot 与 C++ GDExtension 在零引擎重编译前提下承接大规模体素计算、流体模拟与复杂 ECS 系统的工程实践。
- [ ] Jolt Physics 转正后的 3D 物理与角色动画管线：随着 Jolt 成为 Godot 4.6 默认 3D 物理后端并配合全新重构的逆向动力学（IK）框架，追踪中小团队在硬核 3D 动作与物理沙盒品类上的商业突破。

</details>

<a id="cat-02-html5-web-game-engines"></a>

### 02. HTML5 / WebGL / 小游戏轻量前端引擎 (Phaser / Pixi / KAPLAY)（21 条）

> 面向网页即点即玩（Instant Play）、可玩广告（Playable Ads）及微信/抖音/Telegram 小游戏生态的高效 JS/TS 开源游戏引擎、WebGL/WebGPU 渲染内核、跨端适配器与核心配套工具链图谱。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/02-html5-web-game-engines.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**PixiJS**](https://github.com/pixijs/pixijs) | 高性能 WebGL/WebGPU 渲染内核与生态 | `SDK/Library` | 必看核心 | ⭐ 49.4k | 业界最快、最灵活的开源 2D WebGPU / WebGL 图形渲染引擎。专注极致渲染吞吐与现代前端交互，广泛用于高帧率 H5 小游戏、互动营销页、老虎机/卡牌游戏及通过 Adapter 运行的微信小游戏。 |
| [**Phaser**](https://github.com/phaserjs/phaser) | 全栈轻量 2D H5 引擎 | `Game Engine` | 必看核心 | ⭐ 41.2k | 全球生态最成熟、社区规模最大的开源 HTML5 2D 全功能游戏框架（涵盖成熟的 v3 生态与采用全新高性能 WebGL 渲染管线的 v4 Arrakis 系列），开箱即用即可开发桌面与移动端浏览器小游戏。 |
| [**Cocos Engine (Cocos Creator 核心运行时)**](https://github.com/cocos/cocos-engine) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 必看核心 | ⭐ 10.0k | Cocos Creator 游戏编辑器的官方开源核心运行时框架，针对移动端 Web 与小游戏深度定制，原生支持一键构建发布至微信小游戏、抖音小游戏、支付宝小游戏及 H5 Web，在亚太商业小游戏市场占有率稳居第一梯队。 |
| [**KAPLAY**](https://github.com/kaplayjs/kaplay) | 全栈轻量 2D H5 引擎 | `Game Engine` | 必看核心 | ⭐ 1.86k | 原人气引擎 Kaboom.js 的官方社区继任者（稳定版 v3001 及高速迭代的 v4000 系列），主打趣味、扁平的函数式组件组合（ECS 风格）API，是目前开发网页 2D 小游戏原型、Game Jam 与 AI Vibe Coding 速度… |
| [**Howler.js**](https://github.com/goldfire/howler.js) | 物理、音频、联机与生态索引配套 | `SDK/Library` | 强烈推荐 | ⭐ 25.5k | HTML5 网页与移动端小游戏领域事实标准的开源音频引擎库，默认采用高性能 Web Audio API 并支持平滑回退至 HTML5 Audio，可与 PixiJS、LittleJS、Kontra 等无重度音频模块的渲染引擎无缝搭档。 |
| [**PlayCanvas Engine**](https://github.com/playcanvas/engine) | 高性能 WebGL/WebGPU 渲染内核与生态 | `Game Engine` | 强烈推荐 | ⭐ 17.6k | 专为浏览器即时加载设计的开源高性能 Web 3D/2D 游戏与图形引擎，以超小运行时体积与卓越的移动端渲染帧率著称，广泛用于轻量 3D 网页小游戏、微信 3D 小游戏及互动试玩广告。 |
| [**melonJS**](https://github.com/melonjs/melonJS) | 全栈轻量 2D H5 引擎 | `Game Engine` | 强烈推荐 | ⭐ 6.59k | 历经十余年演进并完成现代化重构（melonJS 2）的轻量级开源 HTML5 2D 游戏引擎，无外部运行时依赖，对 Tiled 地图工作流支持极为深入，适合横版过关、RPG 与复古像素类网页小游戏。 |
| [**Defold**](https://github.com/defold/defold) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 强烈推荐 | ⭐ 6.57k | 最初由《糖果传奇》开发商 King 打造并移交基金会开源的跨平台高效率 2D/3D 游戏引擎，凭借极致精简的 WebAssembly/WebGL 导出包体与零版税许可，成为 Poki、CrazyGames、Yandex Games 等海外网页秒开小… |
| [**Galacean Engine**](https://github.com/galacean/engine) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 强烈推荐 | ⭐ 5.94k | 蚂蚁集团开源的移动优先 WebGL 2D/3D 互动图形与小游戏引擎（原 Oasis Engine），针对移动端低功耗、小包体高帧率渲染深度调优，广泛应用于支付宝/微信互动营销小游戏与消费级 App 内嵌玩法。 |
| [**LittleJS**](https://github.com/KilledByAPixel/LittleJS) | 全栈轻量 2D H5 引擎 | `Game Engine` | 强烈推荐 | ⭐ 4.45k | 超轻量、零外部依赖的高性能 HTML5 2D 游戏引擎（兼具拓展 3D 渲染能力），专为秒开网页小游戏、买量试玩广告（Playable Ads）与 js13kGames 等极致包体场景打造。 |
| [**Excalibur.js**](https://github.com/excaliburjs/Excalibur) | 全栈轻量 2D H5 引擎 | `Game Engine` | 强烈推荐 | ⭐ 2.40k | 原生采用 TypeScript 从零构建的面向对象开源 2D Web 游戏引擎，兼顾清晰优雅的软件工程架构、详尽的官方文档与内置物理相机系统，非常适合中大型前端团队以标准 TS 工程规范研发 H5 游戏。 |
| [**LayaAir**](https://github.com/layabox/LayaAir) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 强烈推荐 | ⭐ 2.29k | 国内小游戏与重度 H5 游戏赛道的核心开源全平台 2D/3D 引擎，底层支持 WebGL/WebGPU 渲染管线，在微信小游戏买量畅销榜（如放置卡牌、塔防、SLG 与休闲副玩法）中拥有庞大的商业验证案例。 |
| [**PixiJS Open Games**](https://github.com/pixijs/open-games) | 高性能 WebGL/WebGPU 渲染内核与生态 | `GitHub Repo` | 强烈推荐 | ⭐ 473 | PixiJS 官方团队出品的商业级品质开源 HTML5 休闲小游戏源码合集，是学习如何从单一 2D 渲染引擎搭建起完整商业小游戏工程架构（屏幕路由、资源分包、对象池、UI 弹窗）的最佳实战参考。 |
| [**Colyseus**](https://github.com/colyseus/colyseus) | 物理、音频、联机与生态索引配套 | `SDK/Library` | 前沿追踪 | ⭐ 7.75k | 专为 Node.js 与 HTML5/TypeScript 生态量身打造的开源权威多人联机游戏服务器框架与跨引擎客户端 SDK，是快速构建 .io 类网页休闲竞技对战、派对联机小游戏与社交同屏互动游戏的行业首选方案。 |
| [**ZzFX**](https://github.com/KilledByAPixel/ZzFX) | 物理、音频、联机与生态索引配套 | `Tool` | 前沿追踪 | ⭐ 867 | 压缩后体积不足 1KB 的微型开源程序化 JavaScript 音效合成器与设计工具，彻底免去加载外部 MP3/OGG 音频文件的网络开销，在买量试玩广告（Playable Ads）、超微 H5 游戏与 AI 自动生成小游戏中极具实用价值。 |
| [**GDevelop**](https://github.com/4ian/GDevelop) | 可视化 H5 游戏编辑器 | `Game Engine` | 进阶扩展 | ⭐ 30.7k | 底层基于 PixiJS 与现代 Web 技术栈构建的开源跨平台事件驱动/无代码 2D & 3D 游戏引擎，让游戏策划、独立开发者与美术人员能够以极低门槛快速产出并发布商业级 HTML5 小游戏。 |
| [**Planck.js**](https://github.com/piqnt/planck.js) | 物理、音频、联机与生态索引配套 | `SDK/Library` | 进阶扩展 | ⭐ 5.34k | 传奇 C++ 2D 物理引擎 Box2D 的纯 JavaScript/TypeScript 原生重写版（非晦涩 Emscripten 转译），针对 Web 与移动端小游戏高度调优，是研发《合成大西瓜》《愤怒的小鸟》等重物理交互小游戏的首选物理内核。 |
| [**Kontra.js**](https://github.com/straker/kontra) | 全栈轻量 2D H5 引擎 | `SDK/Library` | 进阶扩展 | ⭐ 1.08k | 专为 js13kGames（13KB ZIP 包体极限挑战赛）设计的超微型模块化 JavaScript 游戏微库，舍弃一切臃肿抽象，适合嵌入式品牌彩蛋小游戏、离线落地页游戏与极致窄带分发场景。 |
| [**Awesome JSGames**](https://github.com/proyecto26/awesome-jsgames) | 物理、音频、联机与生态索引配套 | `Awesome List` | 进阶扩展 | ⭐ 1.02k | GitHub 上高星权威的开源 JavaScript / HTML5 网页游戏与轻量引擎实战案例全景索引库，为小游戏开发者提供数百款完整可运行、可阅读源码的玩法原型参考。 |
| [**weapp-adapter (ES6 Enhanced)**](https://github.com/finscn/weapp-adapter) | 微信小游戏与跨端商业开源引擎 | `SDK/Library` | 进阶扩展 | ⭐ 438 | 专为微信小游戏无 DOM/BOM 封闭运行环境打造的 ES6 开源浏览器环境模拟适配器，重点针对 PixiJS、Phaser、Three.js 等纯 Web 游戏引擎做了深度 API 补齐与兼容性修复。 |
| [**Ct.js**](https://github.com/ct-js/ct-js) | 可视化 H5 游戏编辑器 | `Tool` | 进阶扩展 | ⭐ 357 | 基于 PixiJS 渲染内核的开源 2D HTML5 可视化游戏 IDE 与引擎，精准填补了纯代码 JS 库（如原生 PixiJS）缺乏可视化关卡/UI/动画编排工具的空白，开发轻量 2D 网页小游戏效率极高。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] WebGPU 2D/3D 统一渲染管线普及：追踪 PixiJS v8、Phaser v4、PlayCanvas 与 Cocos/LayaAir 新一代 WebGPU 后端及 Compute Shader 在移动端浏览器与小游戏高性能模式下的渲染吞吐红利。
- [ ] AI Vibe Coding 与扁平化引擎 DSL 耦合：以 KAPLAY 函数式组件组合语法与 Phaser 模块化场景为代表的轻量 JS/TS 引擎，正成为大模型直出可玩小游戏（Text-to-Minigame）与引擎专用 MCP Server 的首选目标运行时。
- [ ] 全球超级 App 即时小游戏新渠道扩张：Telegram Mini Apps、Discord Activities、YouTube Playables 与 TikTok 互动小游戏快速崛起，持续放大免安装、首屏秒开轻量 H5 引擎的商业变现价值。
- [ ] 微信小游戏高性能模式与 WebAssembly 加速：随着移动端小游戏宿主对 Wasm 内存与 JIT 限制的优化，Defold 等超小包体 Wasm 运行时及 Rust/Wasm 高性能物理库在小游戏端的渗透率稳步提升。
- [ ] 零资产程序化合成技术（Procedural Assets）升温：受买量试玩广告（Playable Ads）单 HTML 文件体积（<2MB）严苛约束推动，LittleJS + ZzFX + Shader 纯代码生成视听资产的工作流成为高转化买量团队标配。
- [ ] 边缘 Serverless 实时联机小游戏架构：追踪 Colyseus 等轻量状态增量同步框架与边缘有状态计算节点的融合，大幅降低 .io 类多人休闲竞技网页小游戏的全球同步延迟与运维成本。

</details>

<a id="cat-03-3d-rust-game-engines"></a>

### 03. Web 3D 与高性能开源游戏引擎 (Three.js/PlayCanvas/Bevy)（20 条）

> 深度覆盖 WebGPU 世代跨端 Web 3D 渲染底座（Three.js、PlayCanvas、Babylon.js）、React 声明式 3D 与 Rust/WASM 刚体物理生态（R3F + Rapier + Koota）、现代 Rust 数据驱动 ECS 游戏引擎（Bevy、Fyrox、Macroquad、wgpu）以及经商业爆款验证的代码优先轻量级游戏框架（raylib、LÖVE、Sokol）。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/03-3d-rust-game-engines.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Three.js**](https://github.com/mrdoob/three.js) | Web 3D 核心引擎与资产管线 | `SDK/Library` | 必看核心 | ⭐ 123.3k | 全球生态最庞大的开源 JavaScript/TypeScript 3D 图形库，提供场景图、PBR 材质、光影管线及跨 WebGPU/WebGL2 的现代实时渲染能力。 |
| [**Bevy**](https://github.com/bevyengine/bevy) | Rust 数据驱动引擎与图形底座 | `Game Engine` | 必看核心 | ⭐ 51.0k | 采用模块化插件与纯正数据驱动 ECS（实体组件系统）架构构建的现代高性能开源 Rust 2D/3D 游戏引擎。 |
| [**raylib**](https://github.com/raysan5/raylib) | 代码优先轻量级跨端引擎 (C / Lua) | `SDK/Library` | 必看核心 | ⭐ 36.2k | 极度简洁易用的跨平台 C 语言游戏编程库，提供硬件加速 2D/3D 图形、音频、数学库与 VR 模拟，是全球最受欢迎的代码优先（Code-First）开源游戏开发底座之一。 |
| [**React Three Fiber (R3F)**](https://github.com/pmndrs/react-three-fiber) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 必看核心 | ⭐ 34.8k | 基于 React 自定义调和器构建的 Three.js 声明式渲染器，让前端团队能以可复用组件树构建复杂交互式 3D 应用与游戏。 |
| [**Babylon.js**](https://github.com/BabylonJS/Babylon.js) | Web 3D 核心引擎与资产管线 | `Game Engine` | 必看核心 | ⭐ 26.9k | 微软主导支持的工业级全功能开源 Web 3D 渲染与游戏引擎，开箱集成物理插件架构、GUI 系统、音频引擎、节点材质与企业级数字孪生工具链。 |
| [**wgpu**](https://github.com/gfx-rs/wgpu) | Rust 数据驱动引擎与图形底座 | `SDK/Library` | 必看核心 | ⭐ 19.0k | 基于 WebGPU 标准用 Rust 实现的安全、可移植、现代跨平台图形与通用 GPU 计算抽象层。 |
| [**Rapier**](https://github.com/dimforge/rapier) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 必看核心 | ⭐ 6.62k | 由 Dimforge 使用 Rust 打造的超高速跨平台 2D 与 3D 刚体动力学、碰撞检测、关节约束与角色控制器物理引擎。 |
| [**PlayCanvas SuperSplat**](https://github.com/playcanvas/supersplat) | Web 3D 核心引擎与资产管线 | `Tool` | 强烈推荐 | ⭐ 10.9k | PlayCanvas 开源的浏览器端 3D Gaussian Splatting（3D 高斯泼溅）可视化检查、编辑、清洗、优化与发布工具。 |
| [**@react-three/drei**](https://github.com/pmndrs/drei) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 强烈推荐 | ⭐ 10.4k | React Three Fiber 官方配套的高阶辅助组件与 Hooks 标准库，大幅消除相机、光照、加载器与交互控制的样板代码。 |
| [**Fyrox**](https://github.com/FyroxEngine/Fyrox) | Rust 数据驱动引擎与图形底座 | `Game Engine` | 强烈推荐 | ⭐ 9.81k | 配备全功能可视化场景编辑器与原生代码热重载能力的生产级开源 Rust 3D/2D 通用游戏引擎。 |
| [**LÖVE (Love2D)**](https://github.com/love2d/love) | 代码优先轻量级跨端引擎 (C / Lua) | `Game Engine` | 强烈推荐 | ⭐ 9.11k | 极速、轻量且久经商业考验的跨平台开源 2D Lua 游戏引擎框架，支持桌面端、iOS 与 Android 高效分发。 |
| [**Macroquad**](https://github.com/not-fl3/macroquad) | Rust 数据驱动引擎与图形底座 | `Game Engine` | 强烈推荐 | ⭐ 4.80k | 极简、极速编译且零系统级复杂依赖的跨平台 Rust 代码优先 2D/轻量 3D 游戏库，非常适合独立原型开发与 Game Jam。 |
| [**Avian**](https://github.com/avianphysics/avian) | Rust 数据驱动引擎与图形底座 | `SDK/Library` | 强烈推荐 | ⭐ 3.35k | 专为 Bevy 游戏引擎原生构建的模块化、ECS 驱动型 2D 与 3D 实时物理仿真与碰撞检测引擎。 |
| [**@react-three/rapier**](https://github.com/pmndrs/react-three-rapier) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 强烈推荐 | ⭐ 2.56k | 专为 React Three Fiber 设计的 Rapier WASM 3D 物理引擎封装库，通过 `<Physics>` 与 `<RigidBody>` 组件实现即插即用的声明式物理仿真。 |
| [**glTF-Transform**](https://github.com/donmccurdy/glTF-Transform) | Web 3D 核心引擎与资产管线 | `Tool` | 强烈推荐 | ⭐ 2.25k | 运行于 Node.js 与 Web 端的模块化 glTF 2.0 3D 模型底层处理、优化与自动化资产管线 SDK 及 CLI 工具。 |
| [**Koota**](https://github.com/pmndrs/koota) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 前沿追踪 | ⭐ 783 | Poimandres 推出的基于 ECS（实体-组件-系统）架构的高性能状态管理库，专为 Web 3D 游戏、实时仿真与空间计算应用打造。 |
| [**@playcanvas/react**](https://github.com/playcanvas/react) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 前沿追踪 | ⭐ 560 | PlayCanvas 官方推出的 React 声明式 3D 场景开发套件，内置完整的资产流式加载、物理与渲染管线集成。 |
| [**Sokol**](https://github.com/floooh/sokol) | 代码优先轻量级跨端引擎 (C / Lua) | `SDK/Library` | 进阶扩展 | ⭐ 10.6k | 采用 STB 风格单头文件设计的极简跨平台 C 图形、窗口、输入与音频抽象库，是自研超轻量跨端 3D/2D 引擎与 WebAssembly 原生渲染器的黄金底座。 |
| [**Threlte**](https://github.com/threlte/threlte) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 进阶扩展 | ⭐ 3.38k | 面向 Svelte 生态的声明式、响应式 Three.js 3D Web 应用与游戏开发框架。 |
| [**Are We Game Yet?**](https://arewegameyet.rs/) | Rust 数据驱动引擎与图形底座 | `Guide` | 进阶扩展 | ⭐ 776 | 由 Rust 游戏开发工作组维护的权威生态追踪门户与选型指南，全景索引 Rust 游戏引擎、中间件与工具链。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] Bevy 官方可视化编辑器与下一代场景系统（BSN / Next-Gen Scene）落地进程，评估其向主流商业团队渗透的工程成熟度
- [ ] WebGPU Compute Shader 在浏览器端百万级粒子仿真、GPU 驱动间接绘制（Indirect Drawing）与实时物理求解中的规模化应用
- [ ] 3D Gaussian Splatting (3DGS) 与传统多边形 glTF 网格在 PlayCanvas / Three.js 管线中的混合光照及压缩传输标准演进
- [ ] Three Shader Language (TSL) 与原生 WGSL 结合大模型程序化着色器生成（AI-Assisted Shader Authoring）的标准化工作流
- [ ] Rust 游戏生态基于 WebAssembly Component Model 与 WebGPU 实现的“单代码库原生 + 浏览器零损耗同源分发”架构实践
- [ ] Poimandres 生态（R3F + Koota ECS + pmndrs/uikit）在 Apple Vision Pro / Android XR 等空间计算 WebXR 消费级应用中的交互范式演进
- [ ] raylib v6 CPU 软光栅后端（rlsw）与轻量级代码优先框架在 RISC-V 开源掌机、嵌入式终端及高创意独立游戏爆款中的商业表现

</details>

<a id="cat-04-game-engine-mcp-coding"></a>

### 04. 游戏引擎 MCP Servers (Godot/Unity/Unreal) 与 AI 游戏编程（19 条）

> 全面覆盖 Godot、Unity、Unreal Engine 5、Phaser、Three.js、PlayCanvas、Roblox 与 Bevy 等主流游戏引擎及 Blender/Aseprite/Blockbench 资产管线的开源 MCP Servers 与 AI 游戏编程 Agent Skills 深度情报库。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/04-game-engine-mcp-coding.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**ahujasid/mcp-for-blender (Blender MCP)**](https://github.com/ahujasid/mcp-for-blender) | 3D/2D 游戏资产管线 MCP | `MCP Server` | 必看核心 | ⭐ 42.3k | 原名 blender-mcp 的顶级开源 3D 资产创作 MCP Server。通过 Blender 本地 Socket 插件与 Python MCP 服务连接 Claude Code、Cursor 等客户端，使 AI 能够用自然语言直接创建与修改… |
| [**gamedev-skills/awesome-gamedev-agent-skills**](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Web / HTML5 游戏 MCP & Skills | `Awesome List` | 必看核心 | ⭐ 19.1k | 面向现代 AI CLI 与 IDE 编程智能体的跨引擎游戏开发 Agent Skills 综合精选仓库与技能集。包含数十个可移植的标准化技能模块及主控路由机制（Master Router），系统覆盖 Phaser、Three.js、Godot、Un… |
| [**CoplayDev/unity-mcp (MCP for Unity)**](https://github.com/CoplayDev/unity-mcp) | Unity Engine MCP | `MCP Server` | 必看核心 | ⭐ 17.2k | 最初由 Justin Barnett（justinpbarnett/unity-mcp）创建、现由 CoplayDev 社区持续维护的主流 Unity Editor MCP 桥接插件。采用 Python FastMCP + WebSocket Hu… |
| [**CloudAI-X/threejs-skills**](https://github.com/CloudAI-X/threejs-skills) | Web / HTML5 游戏 MCP & Skills | `GitHub Repo` | 必看核心 | ⭐ 5.83k | 遵循标准 SKILL.md 规范的高质量现代 Three.js AI 编程技能集（Agent Skills）。专门针对大模型预训练语料滞后问题，为 Claude Code、Cursor、Antigravity 等智能体注入最新验证的 Three.j… |
| [**IvanMurzak/Unity-MCP (AI Game Developer)**](https://github.com/IvanMurzak/Unity-MCP) | Unity Engine MCP | `MCP Server` | 必看核心 | ⭐ 4.91k | 面向工业级 AI 游戏开发闭环的高性能 Unity MCP 工具链与 CLI。内置 RQL（Resource Query Language）、Roslyn 动态编译校验及 EditMode/PlayMode 自动化测试执行器，并支持开发者通过 C#… |
| [**chongdashu/unreal-mcp**](https://github.com/chongdashu/unreal-mcp) | Unreal Engine MCP | `MCP Server` | 必看核心 | ⭐ 2.21k | Unreal Engine 5 社区最具代表性的高星开源 MCP Server 与编辑器插件。通过本地 C++ 插件与 Python FastMCP 服务通信，赋予 Claude、Cursor、Windsurf 等客户端通过自然语言在 UE5 中生… |
| [**phaserjs/editor-mcp-server**](https://github.com/phaserjs/editor-mcp-server) | Web / HTML5 游戏 MCP & Skills | `MCP Server` | 必看核心 | ⭐ 38 | Phaser 官方团队为 Phaser Editor v5 打造的原厂 MCP Server。将本地运行中的 Phaser Editor v5 可视化编辑器暴露给 Claude Code、Cursor 等编程智能体，允许 AI 在编写 TypeSc… |
| [**CoderGamester/mcp-unity**](https://github.com/CoderGamester/mcp-unity) | Unity Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 2.02k | 基于 Node.js 与 WebSocket 架构的轻量级 Unity Editor MCP 插件。专为连接 Cursor、Claude Code、Codex 与 Windsurf 设计，支持场景节点树检视、组件属性编辑、Prefab 实例化、菜单… |
| [**flopperam/unreal-engine-mcp**](https://github.com/flopperam/unreal-engine-mcp) | Unreal Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 1.13k | 专注于自主世界构建（Autonomous World-Building）与关卡原型搭建的 Unreal Engine 5.5+ MCP Server 及 C++ 插件套件。除常规 Actor 控制与蓝图脚本编辑外，特别强化了大型建筑结构预设、地形环… |
| [**ee0pdt/Godot-MCP**](https://github.com/ee0pdt/Godot-MCP) | Godot Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 623 | 采用“编辑器内置插件（Addon）+ 本地桥接服务”架构的 Godot 4.x 深度集成 MCP Server。支持在活跃编辑器会话中安全读写场景、节点、资源与脚本，内置 GDScript/C# 编译诊断与视口截图反馈能力。 |
| [**Roblox/studio-rust-mcp-server (及 Roblox Studio 原生内置 MCP)**](https://github.com/Roblox/studio-rust-mcp-server) | 沙盒与新兴原生引擎 MCP | `MCP Server` | 强烈推荐 | ⭐ 518 | Roblox 官方开源的 Rust 版 Roblox Studio MCP 参考实现（目前已升级为直接原生内置于 Roblox Studio 客户端中的官方 StudioMCP 服务）。使外部 AI 编码工具能够与活跃的 Studio 会话安全交互… |
| [**playcanvas/editor-mcp-server**](https://github.com/playcanvas/editor-mcp-server) | Web / HTML5 游戏 MCP & Skills | `MCP Server` | 强烈推荐 | ⭐ 159 | WebGL / WebGPU 3D 游戏引擎 PlayCanvas 官方开源的编辑器 MCP Server（@playcanvas/editor-mcp-server）。允许 AI 编码智能体直接自动化操控浏览器端 PlayCanvas Edito… |
| [**IvanMurzak/Unreal-MCP**](https://github.com/IvanMurzak/Unreal-MCP) | Unreal Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 75 | 由 Unity-MCP 作者 Ivan Murzak 打造的姊妹篇 Unreal Editor MCP 集成方案。采用原生 C++ 编辑器插件结合 .NET 桥接层架构，支持 AI 智能体在虚幻引擎中生成 Actor、编辑关卡属性、编译蓝图与 C+… |
| [**phaserjs/phaser-game-agent**](https://github.com/phaserjs/phaser-game-agent) | Web / HTML5 游戏 MCP & Skills | `Tool` | 强烈推荐 | ⭐ 11 | Phaser 官方推出的 AI 游戏开发 CLI 与托管云沙盒 MCP 集成套件（@phaserjs/game-agent）。支持将本地主流 AI 编码 Agent 一键接入受管游戏开发沙盒，提供自动编译构建、无头浏览器运行校验、实时画面截图巡检与… |
| [**enfp-dev-studio/blockbench-mcp**](https://github.com/enfp-dev-studio/blockbench-mcp) | 3D/2D 游戏资产管线 MCP | `MCP Server` | 前沿追踪 | ⭐ 34 | 让 AI Agent 直接操控轻量级低多边形（Low-Poly）与体素 3D 建模工具 Blockbench 的 MCP Server。支持程序化生成几何块（Cuboids）、UV 纹理映射绘制、层级骨骼绑定（Rigging）与关键帧动画制作，输出… |
| [**natepiano/bevy_brp_mcp**](https://github.com/natepiano/bevy_brp_mcp-ARCHIVED) | 沙盒与新兴原生引擎 MCP | `MCP Server` | 前沿追踪 | ⭐ 1 | 基于 Rust 数据驱动游戏引擎 Bevy 官方内置远程协议（Bevy Remote Protocol, BRP）打造的 MCP Server。允许 Claude Code、Cursor 等 AI 助手直接连接运行中的 Bevy 应用程序，实时查询… |
| [**diivi/aseprite-mcp**](https://github.com/diivi/aseprite-mcp) | 3D/2D 游戏资产管线 MCP | `MCP Server` | 进阶扩展 | ⭐ 1.31k | 专为 2D 像素游戏开发者打造的 Aseprite MCP Server。将大语言模型与像素画工业标准软件 Aseprite 桥接，支持通过工具调用创建画布、管理图层与调色板、程序化绘制像素图形与逐帧动画，并一键导出供 Godot、Phaser、U… |
| [**ChiR24/Unreal_mcp (EngineWire)**](https://github.com/ChiR24/Unreal_mcp) | Unreal Engine MCP | `MCP Server` | 进阶扩展 | ⭐ 1.19k | 代号 EngineWire 的全能型开源 Unreal Engine MCP Server 与编辑器插件，广泛兼容 UE 5.0 至最新 5.x 版本。将关卡场景、蓝图系统、材质编辑器、骨骼动画与项目自动化构建管线统一暴露给外部 MCP 编程智能体。 |
| [**tugcantopaloglu/godot-mcp**](https://github.com/tugcantopaloglu/godot-mcp) | Godot Engine MCP | `MCP Server` | 进阶扩展 | ⭐ 584 | 面向 Godot 4.x 全栈自主游戏开发的大规模扩展版 MCP Server。提供超过 150 个细分专用工具，全面覆盖 2D/3D 物理刚体与关节、TileMap 铺设、AnimationTree 动画状态机、Shader 参数、寻路导航、音频… |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 游戏引擎官方原生内置 MCP 标配化：继 Roblox Studio、Phaser Editor v5 与 PlayCanvas 官方推出原生 MCP 后，追踪 Unity Editor、Godot 官方核心仓库与 Epic Unreal Engine 原生内置官方 MCP Host/Server 的路线图。
- [ ] 高 Token 效率的场景图查询 DSL（如 RQL）：针对大型 3D 关卡动辄数万节点易撑爆上下文窗口的痛点，追踪类似 IvanMurzak/Unity-MCP 中 Resource Query Language 的紧凑场景检索与局部 Diff 协议标准化。
- [ ] 多模态视觉闭环自动试玩（VLM Live Playtesting）：从当前的静态视口截图（Screenshot Tool）升级为低延迟视频流采样 + 自动化输入模拟（Input Simulation），让 AI Agent 能自主测试跳跃手感、碰撞穿模与帧率掉帧。
- [ ] 可视化节点图（Blueprint / Shader Graph）双向语义编译：追踪 UE5 蓝图、材质节点与 Godot/Unity Shader Graph 的高可靠文本序列化表示，彻底解决大模型直接操作二进制资产易损坏的问题。
- [ ] 跨 DCC 与游戏引擎的多 MCP 协同管线（Blender/Aseprite -> Engine）：关注在单一 Claude Code / Antigravity 会话中同时挂载建模、像素画、音效生成与游戏引擎 MCP 的自动化资产导入、骨骼重定向与 Prefab 组装工作流。
- [ ] 打包后运行态（Runtime / Standalone Build）AI 接入架构：追踪将 MCP 桥接层编译进开发版游戏包体以支持实时联机压测、动态数值平衡调优及智能 QA 机器人的前沿实践。

</details>

<a id="cat-05-ai-2d-sprites-pixelart"></a>

### 05. AI 2D 游戏立绘、像素精灵图 (Pixel Art) 与骨骼动画工具（21 条）

> 系统梳理独立游戏与商业 2D 研发的全链路美术工具生态，涵盖 Aseprite/LibreSprite/Pixelorama 等开源像素画工作站、ComfyUI 像素 LoRA 与八方向角色序列帧 AI 生成方案、伪像素网格还原算法、Spine/Rive/Inochi2D/DragonBones 2D 骨骼蒙皮与交互状态机，以及 Laigter 法线光照增强和 Free Texture Packer 图集打包管线。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/05-ai-2d-sprites-pixelart.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Aseprite**](https://github.com/aseprite/aseprite) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 必看核心 | ⭐ 41.9k | 2D 独立游戏行业公认的像素画与逐帧精灵动画标杆编辑器，源码公开托管于 GitHub，拥有极丰富的调色板、Lua 扩展与 AI/MCP 插件生态。 |
| [**Pixelorama**](https://github.com/Orama-Interactive/Pixelorama) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 必看核心 | ⭐ 11.6k | 采用 GDScript 基于 Godot 引擎研发的高颜值开源像素美术与瓦片动画多面手，对 Godot 独立游戏管线具有极佳的亲和度。 |
| [**LibreSprite**](https://github.com/LibreSprite/LibreSprite) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 必看核心 | ⭐ 9.12k | 完全免费开源（GPLv2）的像素精灵绘制与帧动画编辑器，为预算有限的独立开发者与开源游戏项目提供无商业限制的经典 Aseprite 体验。 |
| [**Spine Runtimes**](https://github.com/EsotericSoftware/spine-runtimes) | 2D 骨骼动画与动态立绘绑定 | `SDK/Library` | 必看核心 | ⭐ 5.42k | 商业与精品独立 2D 游戏骨骼动画领域的绝对工业标准运行时库，以极高的内存效率实现丝滑角色动作混合、局部换装与程序化视线追踪。 |
| [**Rive Runtime**](https://github.com/rive-app/rive-runtime) | 2D 骨骼动画与动态立绘绑定 | `SDK/Library` | 必看核心 | ⭐ 1.31k | 新一代实时交互设计与 2D 骨骼状态机动画开源运行时，在现代游戏动态 HUD、卡牌交互特效及事件驱动角色立绘中正快速普及。 |
| [**Free Texture Packer**](https://github.com/odrick/free-tex-packer) | 精灵图集打包与 2D 光照增强管线 | `Tool` | 必看核心 | ⭐ 1.30k | 集跨平台桌面 GUI、Web 在线端与 Node.js CLI 构建插件于一体的全能开源精灵图集打包器，显著降低游戏引擎 Draw Call 与显存占用。 |
| [**PixelLab (AI Pixel Art & MCP Platform)**](https://www.pixellab.ai) | AI 像素生成与八方向序列工具 | `Platform` | 必看核心 | — | 面向 2D 游戏开发的专业级 AI 像素美术平台，彻底攻克了角色 4/8 方向一致性旋转、多帧骨骼动画驱动与无缝地图块生成的行业难题。 |
| [**Universal LPC Spritesheet Character Generator**](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator) | 精灵图集打包与 2D 光照增强管线 | `Asset Pack` | 强烈推荐 | ⭐ 2.34k | 开源社区规模最大的模块化 2D RPG 角色精灵动作图集生成器，既是俯视角游戏原型开发的宝库，也是 AI 多方向像素角色训练的重要参考标准。 |
| [**Laigter**](https://github.com/azagaya/laigter) | 精灵图集打包与 2D 光照增强管线 | `Tool` | 强烈推荐 | ⭐ 1.46k | 让扁平 2D 像素精灵瞬间获得现代 HD-2D 动态点光源体积感与金属高光反射的开源法线/视差贴图自动烘焙神器。 |
| [**Inochi Creator (Inochi2D)**](https://github.com/Inochi2D/inochi-creator) | 2D 骨骼动画与动态立绘绑定 | `Tool` | 强烈推荐 | ⭐ 1.30k | 面向二次元动态角色立绘、AVG 视觉小说与虚拟化身的开源实时 2D 网格变形绑定软件，打破了商业 Live2D 闭源授权限制。 |
| [**unfake.py**](https://github.com/painebenjamin/unfake.py) | AI 像素生成与八方向序列工具 | `SDK/Library` | 强烈推荐 | ⭐ 67 | 专为治愈通用 AI 模型“伪像素（Mixels）”顽疾而生的 Rust 加速 Python 像素网格自动对齐与色彩量化清洗库。 |
| [**ComfyUI Pixel Art Nodes**](https://github.com/thalismind/comfyui-pixel-art-nodes) | AI 像素生成与八方向序列工具 | `GitHub Repo` | 强烈推荐 | ⭐ 28 | ComfyUI 像素游戏美术管线的核心后处理与图集编排节点包，解决了扩散模型输出色彩数超标与精灵帧切片对齐问题。 |
| [**Pixel Art XL (nerijs/pixel-art-xl)**](https://huggingface.co/nerijs/pixel-art-xl) | AI 像素生成与八方向序列工具 | `Model` | 强烈推荐 | — | Hugging Face 与 ComfyUI 社区广泛采用的基准级 SDXL Pixel Art LoRA 权重模型，兼容 ControlNet OpenPose/Depth 约束进行可控游戏资产生产。 |
| [**pixel-mcp (Aseprite MCP Server)**](https://github.com/willibrandon/pixel-mcp) | AI 像素生成与八方向序列工具 | `MCP Server` | 前沿追踪 | ⭐ 171 | 连接大模型 Agent 与 Aseprite 原生像素编辑引擎的开源 MCP 服务器，实现了代码逻辑与像素精灵工程文件的双向可编程协同。 |
| [**Retro Diffusion rd-flow-64**](https://github.com/Retro-Diffusion/rd-flow-64) | AI 像素生成与八方向序列工具 | `Model` | 前沿追踪 | ⭐ 121 | 由 Retro Diffusion 团队开源的原生 64x64 像素网格流匹配文生图模型，代表了“原生晶格推理”替代“高清扩散+降采样”的新一代 AI 像素美术技术路线。 |
| [**SpriteKiln (ComfyUI 2D Game Art Suite)**](https://github.com/brunocpf/spritekiln) | AI 像素生成与八方向序列工具 | `GitHub Repo` | 前沿追踪 | ⭐ 91 | 聚焦本地私有化 2D 游戏资产管线的 ComfyUI 综合扩展套件，打通了八方向角色转身、帧动画图集与骨骼切分部件生成的完整工作流。 |
| [**Piskel**](https://github.com/piskelapp/piskel) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 进阶扩展 | ⭐ 13.1k | 轻量级开源 Web 与桌面像素精灵动画绘制工具，学习成本极低，非常适合 Game Jam 敏捷资产创作与教学演示。 |
| [**Synfig Studio**](https://github.com/synfig/synfig) | 2D 骨骼动画与动态立绘绑定 | `Tool` | 进阶扩展 | ⭐ 2.59k | 功能深厚的开源跨平台 2D 矢量补间与骨骼扭曲动画软件，适用于独立游戏 2D 过场动画及高分辨率手绘风横版动作序列生产。 |
| [**Awesome Pixel Art**](https://github.com/Siilwyn/awesome-pixel-art) | 精灵图集打包与 2D 光照增强管线 | `Awesome List` | 进阶扩展 | ⭐ 1.31k | GitHub 上结构最清晰的像素艺术技法教程、调色板规范与工具生态精选指南，助力技术美术建立正统像素审美与工程标准。 |
| [**COA Tools (Blender 2D Cutout Animation)**](https://github.com/ndee85/coa_tools) | 2D 骨骼动画与动态立绘绑定 | `Tool` | 进阶扩展 | ⭐ 981 | 将开源 3D 巨头 Blender 转化为专业 2D 骨骼蒙皮与剪纸动画工作站的经典插件，为熟悉 Blender 的团队提供零成本 Spine 替代管线。 |
| [**DragonBonesJS**](https://github.com/DragonBones/DragonBonesJS) | 2D 骨骼动画与动态立绘绑定 | `SDK/Library` | 进阶扩展 | ⭐ 870 | 国内与海外独立开发者广泛使用的零授权费 2D 骨骼动画开源运行时生态，适合轻量级 Web 游戏、微信小游戏与独立 2D 项目。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 原生像素晶格扩散/流匹配模型（如 Retro Diffusion rd-flow 架构向 128x128 及多帧时序一致性扩展，彻底淘汰高清图下采样路线）
- [ ] MCP 驱动的 IDE 内置 2D 美术自动化（通过 PixelLab MCP 与 Aseprite MCP 实现代码提交时同步按需生成和热更新角色动作图集）
- [ ] AI 自动分层拆件与一键 2D 骨骼蒙皮（从单张扁平角色立绘利用分割与重绘大模型自动补全遮挡部位并直出 Spine / Inochi2D 网格权重）
- [ ] Rive 状态机与游戏逻辑层的深度融合（以事件驱动的矢量/骨骼混合 .riv 状态机替代传统硬编码动画状态树与复杂游戏 HUD）
- [ ] 3D-to-2D 像素化实时渲染与预烘焙混合管线（利用 Blender/Godot 正交像素着色器结合 AI 风格迁移快速量产全八方向战斗动作帧）
- [ ] 端侧轻量化 ComfyUI 游戏资产工作流（基于 FLUX / SDXL 蒸馏加速的本地低显存八方向旋转与无缝 Wang Tileset 实时生成插件）

</details>

<a id="cat-06-game-audio-npc-ai"></a>

### 06. 8-bit 游戏音效合成器、动态配乐与智能 NPC 对话系统（20 条）

> 聚焦独立游戏与现代交互娱乐的两大核心增效领域：一是以 jsfxr、sfxr、rFXGen、Bosca Ceoil Blue、LMMS 与 Strudel 为代表的 100% 零版权风险程序化 8-bit 音效合成与动态代码编曲工具链；二是以 Stanford Generative Agents、AI Town、Inworld AI 及 NobodyWho / LLMUnity 端侧本地小模型为核心的智能 NPC 记忆对话与行为涌现系统。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/06-game-audio-npc-ai.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Stanford Generative Agents**](https://github.com/joonspk-research/generative_agents) | 智能 NPC 记忆涌现架构与本地小模型套件 (Intelligent NPC & Local SLMs) | `Paper/Dataset` | 必看核心 | ⭐ 22.5k | 定义了“记忆流 + 反思 + 规划”三元认知闭环与多 NPC 社交行为涌现范式的斯坦福官方开源沙盒与论文。 |
| [**AI Town**](https://github.com/a16z-infra/ai-town) | 智能 NPC 记忆涌现架构与本地小模型套件 (Intelligent NPC & Local SLMs) | `GitHub Repo` | 必看核心 | ⭐ 11.0k | a16z 开源的生产级可定制 2D 虚拟小镇多智能体记忆社交模拟脚手架，原生支持本地 Ollama 小模型。 |
| [**LMMS**](https://github.com/LMMS/lmms) | 零版权复古编曲与代码编曲 (Chiptune & Live Coding) | `Tool` | 必看核心 | ⭐ 10.9k | 内置多款硬件级 8-bit 游戏机芯片合成器的跨平台开源数字音频工作站（DAW）。 |
| [**Strudel**](https://github.com/tidalcycles/strudel) | 零版权复古编曲与代码编曲 (Chiptune & Live Coding) | `Platform` | 必看核心 | ⭐ 3.05k | 基于 TidalCycles 模式语法的浏览器端 JavaScript 实时代码编曲（Live Coding）与动态算法音乐平台。 |
| [**Bosca Ceoil: The Blue Album**](https://github.com/YuriSizov/boscaceoil-blue) | 零版权复古编曲与代码编曲 (Chiptune & Live Coding) | `Tool` | 必看核心 | ⭐ 850 | 基于 Godot 引擎现代化重制的零门槛开源独立游戏循环配乐与复古合成编曲神器。 |
| [**jsfxr**](https://github.com/chr15m/jsfxr) | 8-bit 程序化音效合成器 (Procedural SFX) | `SDK/Library` | 必看核心 | ⭐ 588 | 基于 Web Audio API 的经典 8-bit 复古游戏音效在线生成器与 JavaScript 实时程序化合成库。 |
| [**sfxr**](https://github.com/grimfang4/sfxr) | 8-bit 程序化音效合成器 (Procedural SFX) | `Tool` | 必看核心 | ⭐ 319 | 开创独立游戏一键随机复古音效生成范式的 C++/SDL 开源桌面合成器始祖。 |
| [**Inworld AI**](https://inworld.ai) | 智能 NPC 记忆涌现架构与本地小模型套件 (Intelligent NPC & Local SLMs) | `Platform` | 必看核心 | — | 面向商业游戏开发者的企业级多模态智能 NPC 角色引擎，集成长期记忆、情绪状态、安全护栏与实时语音。 |
| [**Tone.js**](https://github.com/Tonejs/Tone.js) | 动态交互音频引擎与生成式音效模型 (Dynamic Audio & Generative Models) | `SDK/Library` | 强烈推荐 | ⭐ 15.2k | 面向 Web 游戏与交互应用的 Web Audio 动态音乐节拍调度与实时合成器框架。 |
| [**Furnace**](https://github.com/tildearrow/furnace) | 零版权复古编曲与代码编曲 (Chiptune & Live Coding) | `Tool` | 强烈推荐 | ⭐ 4.02k | 支持 50 余种经典主机与街机声音芯片精确硬件级模拟的开源专业复古音乐 Tracker。 |
| [**SoLoud**](https://github.com/jarikomppa/soloud) | 动态交互音频引擎与生成式音效模型 (Dynamic Audio & Generative Models) | `SDK/Library` | 强烈推荐 | ⭐ 2.21k | 内置 sfxr 程序化音效发生器与多轨动态混音能力的开源免版税 C/C++ 跨平台游戏音频引擎。 |
| [**LLMUnity**](https://github.com/undreamai/LLMUnity) | 智能 NPC 记忆涌现架构与本地小模型套件 (Intelligent NPC & Local SLMs) | `SDK/Library` | 强烈推荐 | ⭐ 1.77k | 专为 Unity 打造的 MIT 开源本地离线大/小语言模型推理与多 NPC RAG 记忆对话框架。 |
| [**NobodyWho**](https://github.com/nobodywho-ooo/nobodywho) | 智能 NPC 记忆涌现架构与本地小模型套件 (Intelligent NPC & Local SLMs) | `SDK/Library` | 强烈推荐 | ⭐ 1.74k | 基于 Rust 与 llama.cpp 的 Godot / Unity 本地离线小语言模型（SLM）NPC 对话与工具调用插件。 |
| [**BeepBox**](https://github.com/johnnesky/beepbox) | 零版权复古编曲与代码编曲 (Chiptune & Live Coding) | `Tool` | 强烈推荐 | ⭐ 1.25k | 支持将完整曲谱直接编码进 URL 链接的免安装在线 Chiptune 复古游戏配乐编曲器。 |
| [**Bfxr**](https://github.com/increpare/bfxr) | 8-bit 程序化音效合成器 (Procedural SFX) | `Tool` | 强烈推荐 | ⭐ 1.04k | 支持多波形扩展与多轨复合音效混音（Mixer）的进阶版复古街机音效设计工具。 |
| [**rFXGen**](https://github.com/raysan5/rfxgen) | 8-bit 程序化音效合成器 (Procedural SFX) | `Tool` | 强烈推荐 | ⭐ 532 | raylib 生态旗下的零依赖跨平台复古游戏音效合成桌面工具与命令行资产构建器。 |
| [**AudioCraft (MusicGen & AudioGen)**](https://github.com/facebookresearch/audiocraft) | 动态交互音频引擎与生成式音效模型 (Dynamic Audio & Generative Models) | `Model` | 前沿追踪 | ⭐ 24.1k | Meta 开源的深度学习文本/旋律条件配乐（MusicGen）与环境音效（AudioGen）生成模型库。 |
| [**Kokoro (Kokoro-82M)**](https://github.com/hexgrad/kokoro) | 智能 NPC 记忆涌现架构与本地小模型套件 (Intelligent NPC & Local SLMs) | `Model` | 前沿追踪 | ⭐ 11.2k | Apache-2.0 开源权重的 82M 超轻量高自然度本地 TTS 模型，是构建全离线有声智能 NPC 的理想配音组件。 |
| [**Sonic Pi**](https://github.com/sonic-pi-net/sonic-pi) | 零版权复古编曲与代码编曲 (Chiptune & Live Coding) | `Tool` | 进阶扩展 | ⭐ 12.4k | 基于 Ruby 与 SuperCollider 的开源实时代码编曲环境，支持通过 OSC 协议与游戏引擎交互联动。 |
| [**ZzFXM**](https://github.com/keithclark/ZzFXM) | 动态交互音频引擎与生成式音效模型 (Dynamic Audio & Generative Models) | `SDK/Library` | 进阶扩展 | ⭐ 477 | 基于 ZzFX 的超轻量级 JavaScript 多声部程序化复古游戏配乐合成与追踪播放器。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] WebGPU 与端侧 NPU 加速的游戏内超小语言模型（Sub-2B SLMs）：追踪端侧量化模型在浏览器 WebGPU 及消费级显卡/掌机上与 60FPS 渲染管线零显存抢占的异步推理调度方案。
- [ ] 完全可商用的零版权争议神经音效与动态配乐模型：关注基于纯 CC0/公有领域数据集训练、权重采用 Apache-2.0/MIT 协议且支持实时游戏状态参数控制的开源音频基础模型。
- [ ] 大规模多智能体并行认知与群体文明涌现架构（如 Project Sid / PIANO 演进）：追踪百人至千人级 NPC 异步认知模块在沙盒模拟游戏中自发形成分工、经济与派系的低成本工程落地。
- [ ] 声明式代码编曲（Strudel / TidalCycles 范式）与游戏引擎原生融合：关注轻量级算法音乐 DSL 直接嵌入 Godot、Unity 与 Web 游戏运行时以替代大体量静态音频切片的趋势。
- [ ] 百兆级高表现力端侧情感语音合成（Expressive Local TTS）与实时口型同步：追踪如 Kokoro 等极轻量开源 TTS 在耳语、咆哮、紧张等戏剧化游戏角色情绪控制上的突破。
- [ ] 主流游戏发行平台（Steam / 主机商店）对生成式 AI 与程序化资产的合规审查演进：持续区分算法参数合成、端侧实时对话推理与预训练模型生成资产的版权披露边界。

</details>

<a id="cat-07-opensource-complete-games"></a>

### 07. 高星完整开源商业级游戏源码库（可直接学习架构与玩法）（20 条）

> 收录 GitHub 上星数领先、经过百万玩家检验的完整开源商业级游戏与现象级轻量小游戏源码库，覆盖自动化工厂、RTS、4X 策略、硬核 Roguelike、多人模拟与休闲爆款六大赛道，可直接用于研读工业级 ECS、确定性帧同步、JSON 数据驱动规则引擎及开源双轨商业化架构。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/07-opensource-complete-games.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Mindustry**](https://github.com/Anuken/Mindustry) | 自动化工厂与沙盒塔防 | `GitHub Repo` | 必看核心 | ⭐ 30.3k | GitHub 超 30k Star 的现象级沙盒自动化工厂结合塔防与 RTS 的完整商业级开源游戏（GPL-3.0），基于 Java 与自研 Arc 框架实现了同屏数万传送带物流、电力流体网络与大规模兵团战斗。 |
| [**osu! (osu!lazer)**](https://github.com/ppy/osu) | 音乐节奏与竞技客户端 | `GitHub Repo` | 必看核心 | ⭐ 19.8k | 全球最具影响力的开源音乐节奏游戏次世代客户端（MIT 协议，~20k Stars），使用 C# 与 .NET 构建，在低延迟音频时钟同步、复杂声明式硬件加速 UI 动效与跨平台谱面生态上代表了开源客户端最高工业水准。 |
| [**OpenRA**](https://github.com/OpenRA/OpenRA) | 即时战略与历史交通模拟 | `Game Engine` | 必看核心 | ⭐ 18.0k | 使用 C# 构建的现代化经典即时战略（RTS）开源引擎与完整游戏套件（GPL-3.0，~18k Stars），内置《红色警戒》《命令与征服：泰伯利亚黎明》《沙丘 2000》三大现代化重制版及联机对战大厅。 |
| [**Cataclysm: Dark Days Ahead (CDDA)**](https://github.com/CleverRaven/Cataclysm-DDA) | 硬核 Roguelike 与系统涌现模拟 | `GitHub Repo` | 必看核心 | ⭐ 13.7k | GitHub 超 13.7k Star 的开放世界末日生存硬核 Roguelike 巅峰之作（CC BY-SA 3.0），使用 C++ 构建底层模拟内核，将数以万计的枪械改装、载具拼装、人体伤病、生化变异与合成配方彻底解耦至外部 JSON。 |
| [**2048**](https://github.com/gabrielecirulli/2048) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 必看核心 | ⭐ 13.6k | 席卷全球的现象级数字滑块合成益智游戏官方原版开源仓库（MIT 协议，~13.6k Stars），仅用纯原生 HTML5、CSS3 与不到两千行零依赖 JavaScript 便构建出极度丝滑的跨端微内核小游戏架构范本。 |
| [**Unciv**](https://github.com/yairm210/Unciv) | 4X 策略与回合制战棋 | `GitHub Repo` | 必看核心 | ⭐ 11.8k | 采用 Kotlin 与 LibGDX 编写的《文明 5》跨平台（Android / Desktop）轻量级开源重制版（MPL-2.0，~11.8k Stars），仅数十 MB 体积即完整复刻了庞大的 4X 帝国建设、科技文化树、外交战争与海量社区… |
| [**Veloren**](https://github.com/veloren/veloren) | 多人联机体素与商业模拟大作 | `GitHub Repo` | 必看核心 | ⭐ 7.79k | 完全使用 Rust 语言从零构建的开源多人联机体素动作 RPG（GPL-3.0），融合《Cube World》《塞尔达传说》与《矮人要塞》设计灵感，具备无缝大世界过程式地形生成、滑翔攀爬动作战斗与动态生态模拟。 |
| [**shapez.io**](https://github.com/tobspr-games/shapez.io) | 自动化工厂与沙盒塔防 | `GitHub Repo` | 必看核心 | ⭐ 7.03k | Steam 好评如潮的极简几何自动化工厂游戏完整开源仓库（GPL-3.0，~7k Stars），采用 JavaScript/HTML5 Canvas 与自研轻量 ECS 架构，专注几何图形的开采、切割、旋转、混色与流水线组合。 |
| [**Shattered Pixel Dungeon (破碎的像素地牢)**](https://github.com/00-Evan/shattered-pixel-dungeon) | 硬核 Roguelike 与系统涌现模拟 | `GitHub Repo` | 必看核心 | ⭐ 7.03k | 基于 Java 与 LibGDX 开发的商业级传统像素风 Roguelike 地牢探险标杆（GPL-3.0），衍生自 Watabou 原版并历经十年深度重构，在 Steam 与 App Store 取得极高付费销量与好评率，代码整洁度极高。 |
| [**Luanti (原 Minetest)**](https://github.com/luanti-org/luanti) | 多人联机体素与商业模拟大作 | `Game Engine` | 强烈推荐 | ⭐ 14.0k | GitHub 超 14k Star 的老牌跨平台开源体素游戏引擎与游戏创作平台（LGPL-2.1），采用高性能 C++ 区块渲染/网络底层配合全功能 Lua 游戏逻辑层，是学习类 Minecraft 体素流式世界架构的首选开源工程。 |
| [**OpenTTD**](https://github.com/OpenTTD/OpenTTD) | 即时战略与历史交通模拟 | `GitHub Repo` | 强烈推荐 | ⭐ 8.64k | 经典模拟经营名作《运输大亨豪华版》的开源重制与全面扩展版（GPL-2.0，~8.6k Stars），采用 C++ 构建，支持超大规模铁路信号联锁、航运航空网络、最多 255 人联机公司竞争与内置插件下载中心。 |
| [**The Battle for Wesnoth (韦诺之战)**](https://github.com/wesnoth/wesnoth) | 4X 策略与回合制战棋 | `GitHub Repo` | 强烈推荐 | ⭐ 7.05k | 开源游戏史上最成功、内容最丰满的奇幻六边形回合制战棋策略游戏（GPL-2.0+），采用 C++ 核心与 WML/Lua 剧本驱动，拥有十余部史诗级单人战役、200+ 兵种晋升树与跨平台在线多人对战。 |
| [**Barotrauma (潜渊症)**](https://github.com/FakeFishGames/Barotrauma) | 多人联机体素与商业模拟大作 | `GitHub Repo` | 强烈推荐 | ⭐ 2.33k | Steam 百万销量商业级 2D 多人合作科幻潜艇生存模拟大作《潜渊症》官方公开源码库，使用 C# 与 MonoGame 构建，完整呈现了复杂物理舱压、电路接线、医疗毒理与多人角色分工的高耦合商业工程架构。 |
| [**daxigua (合成大西瓜开源定制工程)**](https://github.com/liyupi/daxigua) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 强烈推荐 | ⭐ 1.43k | 现象级病毒传播 H5 物理下落合成小游戏（合成大西瓜 / Suika-like 玩法）的高星开源魔改与快速部署工程（~1.4k Stars），基于 Cocos 2D Web 物理管线展示圆形刚体堆叠挤压、碰撞同级合体触发链与警戒线判定机制。 |
| [**Open Source Games List (OSGL)**](https://github.com/Trilarion/opensourcegames) | 开源游戏全景索引与元数据库 | `Awesome List` | 强烈推荐 | ⭐ 1.14k | 持续活跃维护的全球开源游戏与经典商业游戏重制版结构化索引元数据库，按游戏品类、开发语言、所用引擎、开源许可证及平台支持度系统梳理了数千款可编译完整游戏项目。 |
| [**VampireSurvivorsClone (Unity 幸存者完整实现)**](https://github.com/matthiasbroske/VampireSurvivorsClone) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 强烈推荐 | ⭐ 288 | 使用 Unity (C#) 从零构建的完整《吸血鬼幸存者》类（Bullet Heaven / 弹幕割草）跨 PC 与移动端开源项目，内置 20 余种可升级武器技能、多阶段 Boss 波次调度、经验宝石磁吸与多语言本地化系统。 |
| [**Space Station 14**](https://github.com/space-wizards/space-station-14) | 多人联机体素与商业模拟大作 | `GitHub Repo` | 前沿追踪 | ⭐ 3.95k | 邪典多人社交推理与太空站灾难模拟名作《Space Station 13》的现代 C# 开源重制版（MIT 协议），依托自研 Robust Toolbox ECS 引擎实现了多达数十名玩家同场交互的大气流体、电网、化学配药与社会职能涌现。 |
| [**react-tetris**](https://github.com/chvin/react-tetris) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 进阶扩展 | ⭐ 8.73k | GitHub 超 8.7k Star 的像素级复古掌机俄罗斯方块开源实现，完全采用 React、Redux 与 Immutable.js 构建，展现了如何用纯函数式不可变状态树与时间切片精确驱动实时街机游戏帧状态与持久化存档。 |
| [**Endless Sky**](https://github.com/endless-sky/endless-sky) | 硬核 Roguelike 与系统涌现模拟 | `GitHub Repo` | 进阶扩展 | ⭐ 7.83k | 采用 C++ 与 OpenGL 编写的 2D 太空贸易、舰队模块化改装与开放星系探索沙盒游戏（GPL-3.0），致敬经典《Escape Velocity》，拥有庞大的主线派系战争剧本与高度人类可读的纯文本数据架构。 |
| [**SurvivorsClone_Complete (Godot 4 幸存者完整源码)**](https://github.com/brannotaylor/SurvivorsClone_Complete) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 进阶扩展 | ⭐ 104 | 基于开源引擎 Godot 4 (GDScript) 编写的轻量级 2D 吸血鬼幸存者类完整开源项目，结构精炼直观，是快速掌握开源引擎开发 2D 弹幕割草与肉鸽词条构筑（Roguelite Build）玩法的极佳工程样板。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] Rust 与现代 ECS 生态在大型联机开源游戏中的全面渗透（以 Veloren 与 Bevy 生态完整游戏项目为代表，验证高并发无 GC 抖动的服务端世界模拟）
- [ ] “核心源码开源 + 官方发行版付费上架 Steam/移动端”的双轨独立游戏商业模式演进，以及 GPL/MPL/AGPL 与美术资产专有授权（Proprietary Assets）的标准化拆分实践
- [ ] LLM 与本地小模型在高度数据驱动开源游戏（如 Cataclysm-DDA、Unciv、Space Station 14）中的涌现式 NPC 叙事、动态派系外交与自动化 JSON Mod 生成工具链
- [ ] WebGPU 与 Wasm 驱动下的浏览器端免安装重度商业开源游戏复兴（从 shapez.io 的 Canvas 管线升级至百万级 3D 实例渲染与跨端云同步）
- [ ] 子弹天堂（Bullet Heaven / 类吸血鬼幸存者）与物理合成（Suika-like）等超休闲品类的模块化微内核模板库，结合程序化着色器（Zero-Asset Procedural Shader）实现极速换皮与玩法融合
- [ ] 开源多人复杂系统模拟游戏（如 Space Station 14、Barotrauma 社区分支）在多租户沙盒安全脚本（C# Roslyn 分析器 / LuaJIT 沙盒）与高密度物理化学同步上的工程突破

</details>

<a id="cat-08-level-editors-tilemaps"></a>

### 08. 关卡瓦片地图编辑器 (LDtk/Tiled)、波函数坍缩与程序化生成（20 条）

> 覆盖现代 2D/3D 关卡瓦片编辑器（LDtk、Tiled、TrenchBroom）、跨引擎自动化导入管线、波函数坍缩（WFC / DeBroglie / MarkovJunior）约束求解、高性能分形噪声（FastNoiseLite / FastNoise2）、图语法地牢生成（Edgar）及动态分支叙事引擎（Ink / Yarn Spinner）的完整开源生态图谱。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/08-level-editors-tilemaps.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**WaveFunctionCollapse (WFC)**](https://github.com/mxgmn/WaveFunctionCollapse) | 波函数坍缩与约束求解 | `GitHub Repo` | 必看核心 | ⭐ 25.7k | 引爆现代游戏程序化内容生成（PCG）浪潮的殿堂级开源仓库，受量子力学叠加态与局部约束传播启发，仅凭极少量示例图或邻接表即可合成局部风格高度自洽的无限瓦片地图与纹理。 |
| [**Tiled Map Editor**](https://github.com/mapeditor/tiled) | 关卡与瓦片地图编辑器 | `Tool` | 必看核心 | ⭐ 13.2k | 游戏工业界最通用、生态最庞大的跨平台开源 2D 瓦片地图编辑器，经过十余年实战演进，支持复杂多图层对象编排、动画瓦片与全引擎导出格式。 |
| [**LDtk (Level Designer Toolkit)**](https://github.com/deepnight/ldtk) | 关卡与瓦片地图编辑器 | `Tool` | 必看核心 | ⭐ 5.24k | 《死亡细胞》(Dead Cells) 主创 Sébastien Benard 打造的现代开源 2D 关卡编辑器，以极致的 UX 交互效率、自动化图层渲染规则和结构化 JSON 数据管线彻底革新了 2D 独立游戏关卡工作流。 |
| [**Ink (Narrative Scripting Language)**](https://github.com/inkle/ink) | 叙事脚本与动态对话引擎 | `SDK/Library` | 必看核心 | ⭐ 5.20k | 互动叙事名厂 inkle（《80 Days》《Heaven's Vault》开发商）开源的工业级叙事脚本语言与流式文本引擎，擅长将成千上万条微叙事片段（Storylets）与程序化关卡状态动态编织成高重玩度的涌现式故事。 |
| [**FastNoiseLite**](https://github.com/Auburn/FastNoiseLite) | 程序化噪声与世界拓扑 | `SDK/Library` | 必看核心 | ⭐ 3.71k | 游戏开发领域最轻量、移植性最强的跨语言高性能程序化噪声库，是构建 2D/3D 连续地形高度图、洞穴密度场、温度湿度生物群系分布的标配基础设施。 |
| [**Yarn Spinner**](https://github.com/YarnSpinnerTool/YarnSpinner) | 叙事脚本与动态对话引擎 | `SDK/Library` | 必看核心 | ⭐ 2.91k | 诞生于《林中之夜》(Night in the Woods) 并广泛应用于《潜水员戴夫》《渔帆暗涌》(DREDGE) 等名作的开源对话脚本引擎，以编剧友好度、强类型校验与无缝多语言本地化管线著称。 |
| [**MarkovJunior**](https://github.com/mxgmn/MarkovJunior) | 波函数坍缩与约束求解 | `GitHub Repo` | 强烈推荐 | ⭐ 8.70k | WFC 原作者 Maxim Gumin 研发的概率空间模式重写语言，将马尔可夫算法与波函数坍缩约束传播相结合，彻底突破纯局部 WFC 难以控制宏观拓扑与结构生长顺序的局限。 |
| [**TrenchBroom**](https://github.com/TrenchBroom/TrenchBroom) | 关卡与瓦片地图编辑器 | `Tool` | 强烈推荐 | ⭐ 2.96k | 现代跨平台开源 3D 画刷（CSG Brush-based）关卡编辑器，不仅是 Quake/idTech 复古 FPS 开发的绝对主力，更成为现代 Godot 与 Unity 独立开发者进行高速 3D 白盒关卡原型（Greyboxing）设计的秘密… |
| [**FastNoise2**](https://github.com/Auburn/FastNoise2) | 程序化噪声与世界拓扑 | `SDK/Library` | 强烈推荐 | ⭐ 1.72k | 基于现代 C++17 与全链路 SIMD 向量化指令集加速的模块化节点图程序化噪声引擎，专为大规模开放世界流式地形与高密度 3D 体素世界生成打造极致吞吐性能。 |
| [**mapgen4 (Red Blob Games)**](https://github.com/redblobgames/mapgen4) | 程序化噪声与世界拓扑 | `GitHub Repo` | 强烈推荐 | ⭐ 995 | 游戏算法权威 Red Blob Games (Amit Patel) 开源的交互式程序化荒野大陆地图生成器，将手绘宏观地理意图与物理水文气候实时仿真融为一体，是世界生成算法的教科书级工程典范。 |
| [**SuperTiled2Unity**](https://github.com/Seanba/SuperTiled2Unity) | 引擎导入与资产管线 | `SDK/Library` | 强烈推荐 | ⭐ 789 | 连接 Tiled Map Editor 与 Unity 引擎的工业级开源导入插件，完美解决正交、等距与六边形地图在 Unity 中的渲染层级排序与复合碰撞网格构建痛点。 |
| [**DeBroglie**](https://github.com/BorisTheBrave/DeBroglie) | 波函数坍缩与约束求解 | `SDK/Library` | 强烈推荐 | ⭐ 541 | 面向商业游戏生产环境深度强化的 C# 波函数坍缩（WFC）算法库，补齐了原版 WFC 缺乏回溯容错与全局路径连通性保证的关键工程短板。 |
| [**LDtkToUnity**](https://github.com/Cammin/LDtkToUnity) | 引擎导入与资产管线 | `SDK/Library` | 强烈推荐 | ⭐ 431 | Unity 生态中功能最完备的开源 LDtk 关卡自动化导入器，实现了从外部关卡编辑到 Unity Tilemap、碰撞体与实体 Prefab 实例化的零摩擦热更新管线。 |
| [**Edgar-DotNet (及 Edgar-Unity)**](https://github.com/OndrejNepozitek/Edgar-DotNet) | 程序化噪声与世界拓扑 | `SDK/Library` | 强烈推荐 | ⭐ 361 | 基于图语法（Graph-based）的开源 2D 程序化地牢与类银河恶魔城关卡生成器，完美复刻《挺进地牢》(Enter the Gungeon) 与《死亡细胞》“手工房间关卡感 + 宏观结构随机重组”的工业级混合生成架构。 |
| [**gym-pcgrl**](https://github.com/amidos2006/gym-pcgrl) | AI 与强化学习关卡生成 | `Paper/Dataset` | 前沿追踪 | ⭐ 135 | 纽约大学游戏创新实验室开源的强化学习程序化关卡生成（PCGRL）基准框架，将瓦片地图设计转化为序列决策马尔可夫过程，开创了“可解释、渐进式 AI 关卡协同设计”的学术与工程先河。 |
| [**Azgaar's Fantasy Map Generator**](https://github.com/Azgaar/Fantasy-Map-Generator) | 程序化噪声与世界拓扑 | `Platform` | 进阶扩展 | ⭐ 6.33k | 功能极其宏大的开源 Web 奇幻世界地图与文明模拟生成平台，在物理地形之上完整构建了社会学、政治版图与城邦路网的程序化演化体系。 |
| [**Twine (twinejs)**](https://github.com/klembot/twinejs) | 叙事脚本与动态对话引擎 | `Tool` | 进阶扩展 | ⭐ 3.00k | 非线性互动叙事（Interactive Fiction）与游戏任务分支原型设计的开源事实标准工具，被全球叙事设计师广泛用于早期剧情网推演与独立文字冒险游戏开发。 |
| [**rot.js**](https://github.com/ondras/rot.js) | 程序化噪声与世界拓扑 | `SDK/Library` | 进阶扩展 | ⭐ 2.74k | Web 与 TypeScript 生态最经典的开源 Roguelike 游戏核心算法工具箱，一站式封装了地牢洞穴拓扑生成、网格视野遮挡与路径搜索核心基元。 |
| [**bevy_ecs_ldtk**](https://github.com/Trouv/bevy_ecs_ldtk) | 引擎导入与资产管线 | `SDK/Library` | 进阶扩展 | ⭐ 910 | 专为 Rust 数据驱动游戏引擎 Bevy 打造的 ECS 友好型 LDtk 关卡插件，将现代关卡编辑器的可视化生产力无缝引入纯代码 ECS 游戏架构。 |
| [**Ogmo Editor 3 (Community Edition)**](https://github.com/Ogmo-Editor-3/OgmoEditor3-CE) | 关卡与瓦片地图编辑器 | `Tool` | 进阶扩展 | ⭐ 598 | 传承自《蔚蓝》(Celeste) 与《TowerFall》创作者团队传统的轻量级开源 2D 关卡编辑器社区版，极度契合自研引擎与轻量级框架的快速关卡搭建需求。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] Agentic PCG 与关卡编辑器 MCP 协同：通过 Model Context Protocol (MCP) 将 LLM 智能体接入 Tiled、LDtk 与 Godot/Unity 编辑器，实现“自然语言描述关卡节奏 -> 自动生成瓦片布局 -> A* 寻路可玩性仿真校验”的闭环辅助设计。
- [ ] 分层混合约束求解（Hierarchical WFC + Graph Grammar）：克服传统纯局部 WFC 缺乏全局目的性的缺陷，将宏观任务有向图（钥匙-锁拓扑）与微观波函数坍缩回溯求解器在底层统一。
- [ ] PCGRL 与扩散模型关卡合成：基于强化学习（如 gym-pcgrl 演进路线）与离散网格 Diffusion 模型，在保证 100% 可通关硬约束的前提下按玩家实时技能水平动态调节关卡难度曲线（DDA）。
- [ ] GPU Compute Shader 实时体素与噪声管线：将 FastNoise2 的 SIMD 节点图进一步向 WebGPU / Vulkan Compute Shader 迁移，支撑开放世界无缝流式地形与实时可破坏瓦片环境。
- [ ] 涌现式叙事（Storylets）与空间生成深度耦合：以 Ink / Yarn Spinner 状态机对接程序化地牢标签系统，结合本地轻量化小模型实现既严守世界观边界又具备无限台词变体的动态奇遇。
- [ ] Rust 与 ECS 原生关卡工具链崛起：围绕 Bevy 等数据驱动引擎，利用强类型 Schema 进一步打通 LDtk JSON 到内存连续 Tilemap 组件的零拷贝热重载管线。

</details>

<a id="cat-09-multiplayer-backends"></a>

### 09. 轻量多人联机服务器、帧同步/状态同步与排行榜后端（19 条）

> 聚焦 IO 实时对战小游戏、网页端及跨平台独立游戏的快速联机与全球排行榜架构，全面覆盖轻量房间权威服务端（Colyseus、PartyKit）、开源游戏社交与排行榜后端（Nakama、Talo、SpacetimeDB）、帧同步回滚与状态同步网络库（GGPO、GGRS、Lightyear）、WebRTC 低延迟传输层（Geckos.io、Matchbox）以及全球专用游戏服弹性编排平台（Hathora、Rivet、Agones）。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/09-multiplayer-backends.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Socket.IO**](https://github.com/socketio/socket.io) | 轻量房间联机与边缘实时服务端 | `SDK/Library` | 必看核心 | ⭐ 63.3k | Web 生态普及率最高的双向事件驱动实时通信库，凭借极简的事件订阅 API 与房间路由机制，成为独立开发者快速验证 IO 小游戏原型与轻度联机逻辑的基础组件。 |
| [**Nakama**](https://github.com/heroiclabs/nakama) | 游戏社交、全球排行榜与响应式数据库后端 | `GitHub Repo` | 必看核心 | ⭐ 14.0k | 开源游戏后端领域的工业级标杆（PlayFab 的开源自托管替代方案），单二进制文件结合关系型数据库即可支撑大规模玩家的账号认证、全球排行榜、竞技赛季与实时联机。 |
| [**GGPO (Good Game Peace Out)**](https://github.com/pond3r/ggpo) | 帧同步、回滚网络与权威状态同步库 | `SDK/Library` | 必看核心 | ⭐ 3.64k | 回滚帧同步网络代码（Rollback Netcode）的开山鼻祖开源库，奠定了现代格斗游戏、快节奏街机与高响应确定性 P2P 竞技对战的行业同步标准。 |
| [**PartyKit**](https://github.com/cloudflare/partykit) | 轻量房间联机与边缘实时服务端 | `GitHub Repo` | 必看核心 | ⭐ 1.34k | Serverless 边缘实时联机与多人协作开发框架，可在全球边缘节点就近按房间分配有状态实例，非常适合 Web 原生休闲对战小游戏、多玩家互动与轻度社交房间应用。 |
| [**Fast-Paced Multiplayer (Client-Server Game Architecture)**](https://www.gabrielgambetta.com/client-server-game-architecture.html) | 专用游戏服编排、匹配与网络架构指南 | `Guide` | 必看核心 | — | 全球多人游戏网络编程领域引用率最高的实战架构指南，是开发实时状态同步 IO 小游戏或竞技联机服务端工程师构建防作弊与抗延迟手感心智模型的必读经典。 |
| [**boardgame.io**](https://github.com/boardgameio/boardgame.io) | 帧同步、回滚网络与权威状态同步库 | `SDK/Library` | 强烈推荐 | ⭐ 12.5k | JavaScript/TypeScript 回合制策略、桌游与卡牌对战小游戏的首选状态同步引擎，开发者只需编写单机规则纯函数，框架即可自动接管权威联机防作弊校验与状态持久化。 |
| [**Geckos.io**](https://github.com/geckosio/geckos.io) | WebRTC 低延迟 UDP 传输层 | `SDK/Library` | 强烈推荐 | ⭐ 1.49k | 让 HTML5 网页动作、球类与竞速 IO 小游戏在浏览器沙盒内获得原生 UDP 级低延迟通信体验的客户端-服务端网络库，事件 API 类似 Socket.IO，迁移成本极低。 |
| [**Matchbox**](https://github.com/johanhelsing/matchbox) | WebRTC 低延迟 UDP 传输层 | `GitHub Repo` | 强烈推荐 | ⭐ 1.16k | 浏览器端与跨平台 WebAssembly P2P 联机小游戏的黄金信令与传输底座，完成房间握手穿透后让玩家间直接建立低延迟点对点网格连接，常与 GGRS 回滚帧同步搭配使用。 |
| [**GGRS**](https://github.com/gschup/ggrs) | 帧同步、回滚网络与权威状态同步库 | `SDK/Library` | 强烈推荐 | ⭐ 714 | 面向现代数据驱动游戏引擎（如 Bevy ECS 与 WebAssembly 网页游戏）的回滚帧同步核心库，让浏览器小游戏也能实现零输入延迟手感的确定性帧同步对战。 |
| [**Talo**](https://github.com/TaloDev/backend) | 游戏社交、全球排行榜与响应式数据库后端 | `GitHub Repo` | 强烈推荐 | ⭐ 111 | 专为独立游戏与轻量联机作品打造的极简自托管开源游戏后端，相比重型分布式框架部署门槛极低，非常适合快速给小游戏接入全球高分排行榜、成就统计与留存分析。 |
| [**Hathora**](https://hathora.dev) | 专用游戏服编排、匹配与网络架构指南 | `Platform` | 强烈推荐 | — | 专为实时多人对战游戏打造的 Serverless 专用游戏服（Dedicated Game Server）全球编排云平台，免除 Kubernetes 集群运维负担并按实际对局会话秒级计费。 |
| [**Playroom Kit**](https://joinplayroom.com) | 轻量房间联机与边缘实时服务端 | `Platform` | 强烈推荐 | — | 面向 Web 3D 与派对小游戏的零后端配置多人联机 SDK 与托管平台，前端仅需几行状态读写调用即可在数分钟内为单机网页游戏加上多人房间邀请与实时联机。 |
| [**SpacetimeDB**](https://github.com/clockworklabs/SpacetimeDB) | 游戏社交、全球排行榜与响应式数据库后端 | `GitHub Repo` | 前沿追踪 | ⭐ 25.6k | 颠覆传统“客户端-应用服-数据库”三层架构的响应式实时多人数据库引擎（沙盒 MMO《BitCraft》底层底座），让全球排行榜聚合、背包交易与世界状态同步告别网络胶水代码。 |
| [**Rivet**](https://github.com/rivet-dev/rivet) | 专用游戏服编排、匹配与网络架构指南 | `GitHub Repo` | 前沿追踪 | ⭐ 7.11k | 兼具 PartyKit 式轻量有状态 Actor 编程体验与 Hathora 式专用游戏容器调度的开源后端基础设施，支持云端托管与零厂商锁定的私有化集群部署。 |
| [**Lightyear**](https://github.com/cBournhonesque/lightyear) | 帧同步、回滚网络与权威状态同步库 | `SDK/Library` | 前沿追踪 | ⭐ 1.27k | Rust/Bevy 生态功能最完备的客户端-权威服务端状态同步网络库，支持一键编译至 WASM 浏览器端，大幅降低快节奏 IO 动作与射击游戏实现预测与抗抖动的工程复杂度。 |
| [**uWebSockets.js**](https://github.com/uNetworking/uWebSockets.js) | 轻量房间联机与边缘实时服务端 | `SDK/Library` | 进阶扩展 | ⭐ 9.21k | 专为单机承载数万至数十万并发连接打造的高性能 Node.js WebSocket 与 HTTP 服务端引擎，常被用作万人同服 IO 网页游戏及 Colyseus 高负载生产环境的底层传输层。 |
| [**Agones**](https://github.com/agones-dev/agones) | 专用游戏服编排、匹配与网络架构指南 | `GitHub Repo` | 进阶扩展 | ⭐ 7.13k | 由 Google 与育碧联合发起的云原生专用游戏服务器（DGS）Kubernetes 编排事实标准，适用于爆款多人对战游戏迈向全球大规模自建集群时的基础设施底座。 |
| [**Pitaya**](https://github.com/topfreegames/pitaya) | 游戏社交、全球排行榜与响应式数据库后端 | `GitHub Repo` | 进阶扩展 | ⭐ 2.87k | 经受大规模移动休闲竞技游戏生产验证的 Go 分布式游戏服务端框架，适合作品从单节点轻量房间平滑演进至水平扩展的大厅、聊天、排行榜与实时对战集群。 |
| [**Nengi.js**](https://github.com/timetocode/nengi) | 帧同步、回滚网络与权威状态同步库 | `SDK/Library` | 进阶扩展 | ⭐ 355 | 专为快节奏 HTML5 / .io 俯视角射击与大逃杀网页游戏设计的 Node.js 权威状态同步网络引擎，针对高频 Tick 带宽压缩与视野安全过滤进行了深度定制。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] WebTransport (HTTP/3 QUIC) 全面普及：在浏览器端原生取代复杂 WebRTC 信令握手，成为下一代 Web/IO 动作游戏不可靠低延迟数据报传输标准
- [ ] 数据库即游戏服（DB-as-Server）范式兴起：以 SpacetimeDB 为代表的内存关系库内嵌 WASM 事务与实时订阅架构，大幅消灭网络同步胶水代码
- [ ] 边缘有状态 Actor（Stateful Edge Actors）：基于 Cloudflare Durable Objects（PartyKit）与 Rivet Actors 的全球就近房间冷启动与按毫秒计费模式
- [ ] WASM 跨端确定性回滚帧同步：Rust + GGRS + Matchbox 工具链成熟，推动零延迟感格斗与快节奏街机对战直接在浏览器与移动端跨平台互联
- [ ] Serverless 专用游戏服（Serverless DGS）取代重运维 K8s：中小团队通过 Hathora 等容器秒级冷启动平台实现全球多区低 Ping 部署，免除空置主机成本
- [ ] AI 驱动的服务端权威反作弊与动态机器人补位：在轻量 IO 房间服中原生集成低开销行为异常检测与拟人化 Bot 填充冷启动对局

</details>

<a id="cat-10-wechat-douyin-minigames"></a>

### 10. 微信小游戏 / 抖音小游戏适配、首包优化与 IAA 流量主变现（16 条）

> 系统梳理微信与抖音双端小游戏从跨引擎导出适配（Unity/团结引擎官方快适配、抖音 TTSDK、Godot 4 双端导出、Cocos/Laya 原生管线）、4MB 首包瘦身与 CDN 流式分包优化，到个人开发者免版号纯 IAA（激励视频+插屏广告）流量主开通门槛、必接机审规范及熟人社交/短视频录屏裂变分享钩子的完整技术与商业化体系。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/10-wechat-douyin-minigames.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**minigame-tuanjie-transform-sdk (微信小游戏 Unity/团结引擎官方转换 SDK)**](https://github.com/wechat-miniprogram/minigame-tuanjie-transform-sdk) | 引擎导出与官方转换插件 | `SDK/Library` | 必看核心 | ⭐ 217 | 微信官方推出的 Unity 与团结引擎 WebGL 转微信小游戏核心转换 SDK（原快适配工具演进版），允许现有 Unity 项目无需重写核心业务逻辑即可编译为高性能 WebAssembly 小游戏包体。 |
| [**团结引擎 (Tuanjie Engine) 微信/抖音小游戏原生部署方案**](https://docs.unity.cn/cn/tuanjiemanual/Manual/WXminigame.html) | 引擎导出与官方转换插件 | `Game Engine` | 必看核心 | — | Unity 中国针对本土生态定制的游戏引擎小游戏解决方案，在标准 WebGL 基础上专门做了小游戏 WASM 内存减半优化、首包自动流式裁剪及双端一键打包集成。 |
| [**微信小游戏官方分包加载与独立分包技术指南**](https://developers.weixin.qq.com/minigame/dev/guide/base-ability/package.html) | 首包瘦身、分包加载与热更管线 | `Guide` | 必看核心 | — | 微信开放文档关于小游戏包体拆分、异步按需加载与独立分包免主包启动的官方权威规范，是解决“主包超 4MB 无法预览上传”的首要必读文档。 |
| [**微信小游戏官方激励视频与插屏广告接入指南**](https://developers.weixin.qq.com/minigame/dev/guide/open-ability/ad/rewarded-video-ad.html) | IAA 流量主变现与裂变分享钩子 | `Guide` | 必看核心 | — | 微信开放文档针对 IAA 小游戏最核心的激励视频（RewardedVideoAd）与插屏广告（InterstitialAd）提供的 API 规范、状态机流转及合规风控指南。 |
| [**抖音开放平台 - 抖音小游戏中心与 TTSDK / BGDT 官方工具链**](https://developer.open-douyin.com/) | IAA 流量主变现与裂变分享钩子 | `Platform` | 必看核心 | — | 字节跳动抖音小游戏唯一官方研发、审核与 IAA 变现阵地，整合了 WebGL 转换工具链、必接侧边栏复访留存机制、高光录屏挂载裂变 API 与短视频达人推广计划。 |
| [**YooAsset (Unity/团结引擎商业级小游戏 CDN 资源分包系统)**](https://github.com/tuyoogame/YooAsset) | 首包瘦身、分包加载与热更管线 | `GitHub Repo` | 强烈推荐 | ⭐ 3.43k | 国内主流商业小游戏广泛采用的开源 Unity 资源管理与分包热更框架，完美契合小游戏“4MB 极简首包 + 远端 CDN 按需缓存”的运行范式。 |
| [**HybridCLR (支持微信/抖音小游戏 WASM 的原生 C# 热更新框架)**](https://github.com/focus-creative-games/hybridclr_unity) | 首包瘦身、分包加载与热更管线 | `GitHub Repo` | 强烈推荐 | ⭐ 1.03k | 将 Unity IL2CPP 扩充为 AOT+Interpreter 混合运行时的开源零成本 C# 热更新方案，彻底解决小游戏无 JIT 权限无法动态热更新 C# 业务代码的核心痛点。 |
| [**minigame-canvas-engine (微信官方开放数据域与好友排行榜轻量渲染库)**](https://github.com/wechat-miniprogram/minigame-canvas-engine) | IAA 流量主变现与裂变分享钩子 | `GitHub Repo` | 强烈推荐 | ⭐ 319 | 微信官方专为小游戏开放数据域（OpenDataContext）打造的超轻量 XML+CSS 渲染引擎，是低成本实现熟人好友榜单攀比与微信群排行社交裂变钩子的标准利器。 |
| [**godot-minigame (Godot 4 微信小游戏 C++ 导出与 WASM 压缩工具)**](https://github.com/godothub/godot-minigame) | 引擎导出与官方转换插件 | `GitHub Repo` | 强烈推荐 | ⭐ 244 | 专为 Godot 4 移植微信小游戏打造的开源适配与导出插件，通过 WASM Brotli 压缩、虚拟文件系统映射和网络接口重写大幅降低独立开发者上架微信小游戏的技术门槛。 |
| [**godot_for_minigame (Godot 4 微信/抖音小游戏多端导出插件)**](https://github.com/AnranS/godot_for_minigame) | 引擎导出与官方转换插件 | `GitHub Repo` | 强烈推荐 | ⭐ 124 | 面向 Godot 4 开发者的编辑器原生多端小游戏导出插件，支持直接导出微信小游戏与抖音小游戏，解决了 Godot Web 导出产物在无 DOM 小游戏沙箱中的文件系统与音频适配痛点。 |
| [**微信广告流量主平台 (WeChat Traffic Master IAA 变现中台)**](https://ad.weixin.qq.com/) | IAA 流量主变现与裂变分享钩子 | `Platform` | 强烈推荐 | — | 微信小游戏官方广告商业化管理与收益结算平台，定义了个人开发者 500 UV 极低准入门槛、eCPM 数据分析报表及流量主分成激励政策。 |
| [**PuerTS (腾讯开源 Unity WebGL/小游戏 TypeScript 脚本方案)**](https://github.com/Tencent/puerts) | 首包瘦身、分包加载与热更管线 | `GitHub Repo` | 前沿追踪 | ⭐ 6.29k | 腾讯开源的高性能 TypeScript 游戏脚本绑定框架，在小游戏场景下可将大量 C# 逻辑剥离至宿主原生 JavaScript 虚拟机执行，实现极致 WASM 首包瘦身。 |
| [**Luban (小游戏高压缩二进制配置表生成管线)**](https://github.com/focus-creative-games/luban) | 首包瘦身、分包加载与热更管线 | `Tool` | 进阶扩展 | ⭐ 4.72k | 面向多引擎（Unity/Cocos/Laya/Godot）的高性能游戏配置表编译工具，通过紧凑二进制序列化与按需懒加载大幅降低小游戏包体负担与启动内存峰值。 |
| [**FairyGUI-unity (跨引擎超轻量图集与二进制 UI 框架)**](https://github.com/fairygui/FairyGUI-unity) | 首包瘦身、分包加载与热更管线 | `SDK/Library` | 进阶扩展 | ⭐ 2.98k | 在小游戏领域普及率极高的跨引擎 UI 编辑器与运行时库，解决了 Unity UGUI Prefab 序列化文件过大、频繁触发 Canvas 重建拖慢低端机帧率的问题。 |
| [**threejs-miniprogram (微信官方 Three.js 小游戏轻量 3D 适配版)**](https://github.com/wechat-miniprogram/threejs-miniprogram) | 小游戏原生引擎与底层沙箱适配 | `SDK/Library` | 进阶扩展 | ⭐ 803 | 微信官方适配的作用域定制版 Three.js 3D 渲染库，适合开发极速冷启动的超休闲 3D IAA 小游戏（如 3D 消除、3D 跑酷与物理益智类）。 |
| [**minigame-adaptor (微信小游戏官方 DOM/BOM 沙箱适配层)**](https://github.com/wechat-miniprogram/minigame-adaptor) | 小游戏原生引擎与底层沙箱适配 | `SDK/Library` | 进阶扩展 | ⭐ 134 | 微信官方维护的小游戏底层浏览器环境模拟适配工具链（weapp-adapter 演进版），用于弥合标准 HTML5 Web 游戏引擎与小游戏封闭 JS 沙箱之间的 API 差异。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 团结引擎（Tuanjie Engine）与微信小游戏 WebGPU / 多线程 WASM 渲染管线普及对中重度 3D IAA/混合变现小游戏帧率与发热的改善
- [ ] 抖音小游戏“侧边栏复访”之外的新增留存必接指标演进（如桌面快捷方式、订阅消息召回与直播间小玩法联动挂载）
- [ ] Godot 4.x WebAssembly 体积裁剪与 GDExtension 在微信/抖音双端小游戏无 JIT 沙箱中的兼容性成熟度
- [ ] IAA 向 IAP+IAA（混变）平滑升级路径：个人开发者爆款验证后通过主体迁移或发行联运补充版号切入内购市场
- [ ] 微信小游戏 PC 端（Windows/macOS 微信客户端）与鸿蒙原生（HarmonyOS NEXT）宿主多端自适应交互及大屏 eCPM 溢价红利
- [ ] AI 辅助生成高点击率裂变分享卡片、动态关卡参数调控与基于用户广告耐受度的智能激励视频频控策略

</details>

<a id="cat-11-web-portals-steam-publishing"></a>

### 11. 海外 Web 游戏平台 (Poki/CrazyGames/itch.io) 与 Steam 独立发行（21 条）

> 系统梳理独立游戏全球零买量美金变现与 PC 买断制发行全链路：涵盖 Poki 与 CrazyGames 免买量广告分成门户、Playgama 跨平台聚合 SDK、YouTube Playables 与 Discord Activities 新兴内嵌渠道、itch.io 随心付打赏与 Butler 增量热更工具、Newgrounds 社区破圈生态、跨引擎 Steamworks SDK 开源绑定（含 Web 转 Steam 桥梁 steamworks.js），以及 Chris Zukowski (How To Market A Game) 愿望单冷启动增长方法论与 SteamDB/Gamalytic 数据情报体系。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/11-web-portals-steam-publishing.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Butler (itch.io 开源增量打包与发布 CLI)**](https://github.com/itchio/butler) | 独立社区发行与自动化部署 | `Tool` | 必看核心 | ⭐ 1.03k | itch.io 官方用 Go 语言编写的开源命令行构建推送与增量补丁工具，底层基于 Wharf 签名差分协议，支持高可靠断点续传、多渠道版本管理与客户端静默差分更新。 |
| [**steamworks.js (Web/Electron 转 Steam 核心桥梁)**](https://github.com/ceifa/steamworks.js) | Steamworks 跨引擎接入套件 | `SDK/Library` | 必看核心 | ⭐ 647 | 现代 Node.js / Electron / NW.js 环境的开源 Steamworks SDK 原生绑定库（全面替代已停更的 Greenworks），是将经过 Poki/CrazyGames/itch.io 验证的 HTML5 网页游戏封装为… |
| [**Playgama Bridge (原 Instant Games Bridge)**](https://github.com/Playgama/bridge) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 必看核心 | ⭐ 99 | 开源跨平台 HTML5 游戏统一聚合 SDK，将 Poki、CrazyGames、itch.io、Yandex Games、GameDistribution、YouTube Playables 等各大门户差异化的广告、存档、社交与支付 API 抽象… |
| [**CrazyGames Developer Portal & HTML5 SDK v3**](https://docs.crazygames.com/) | 海外 Web 门户与广告分成 SDK | `Platform` | 必看核心 | — | 欧美主流非独占自助式 Web 游戏发行与美金变现门户，采用“Basic Launch（免 SDK 投放 7~21 天测次留与时长）→ Full Launch（接入 SDK v3 开启激励广告与 Xsolla 内购分成）”的两阶段科学验证机制。 |
| [**How To Market A Game (Steam 愿望单冷启动权威指南)**](https://howtomarketagame.com/) | 愿望单冷启动增长与情报分析 | `Guide` | 必看核心 | — | 全球公认最具实战价值的 Steam 独立游戏营销与愿望单（Wishlist）冷启动知识库，由知名独立游戏营销顾问 Chris Zukowski 主理，基于数千款真实独立游戏后台转化数据拆解 Steam 算法推荐逻辑。 |
| [**itch.io Creator Platform & Open Revenue Sharing**](https://itch.io/docs/creators) | 独立社区发行与自动化部署 | `Platform` | 必看核心 | — | 全球最具影响力的独立游戏自由发行、早期原型验证与付费打赏平台，首创开放式抽成（Open Revenue Sharing）与随心付（Pay-What-You-Want）商业模式，是无数独立爆款登陆 Steam 前的首发根据地。 |
| [**Poki for Developers & Poki SDK**](https://developers.poki.com/) | 海外 Web 门户与广告分成 SDK | `Platform` | 必看核心 | — | 全球头部精品策展型 Web 游戏发行平台，开发者无需承担任何买量（UA）成本即可直接参与全球广告美金分成（标准合作通常要求 Web 浏览器端独占，不影响 Steam 与移动端发行）。 |
| [**SteamDB (Steam 全量实时数据库与节庆日历)**](https://steamdb.info/) | 愿望单冷启动增长与情报分析 | `Tool` | 必看核心 | — | Steam 独立发行不可或缺的数据情报基础设施，全天候追踪 Steam 全库游戏的在线人数（CCU）、关注者曲线、多币种定价矩阵、Tag 权重变动与官方特卖排期。 |
| [**Steamworks Official Documentation & Partner Guide**](https://partner.steamgames.com/doc) | Steamworks 跨引擎接入套件 | `Guide` | 必看核心 | — | Valve 官方出品的 Steamworks 研发、商业运营与商店可见性权威文档库，涵盖从缴纳 Steam Direct 押金建页、愿望单归因分析到参加 Steam Next Fest（新品节）的全套官方规范。 |
| [**Steamworks.NET**](https://github.com/rlabrecque/Steamworks.NET) | Steamworks 跨引擎接入套件 | `SDK/Library` | 强烈推荐 | ⭐ 3.68k | Unity 与 .NET 游戏开发生态装机量最高的开源 C# Steamworks SDK 封装库，提供与 Valve 原生 C++ 接口近乎 1:1 对应的完整跨平台绑定。 |
| [**Game-CI Steam Deploy**](https://github.com/game-ci/steam-deploy) | 独立社区发行与自动化部署 | `Tool` | 强烈推荐 | ⭐ 352 | GameCI 开源组织维护的 GitHub Action 自动化 Steam 发版组件，内置封装 SteamCMD 与 SteamPipe 构建流水线，可与 Unity/Godot 云端构建及 Butler 串联实现 Steam + itch.io… |
| [**Defold Poki SDK Extension**](https://github.com/defold/extension-poki-sdk) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 强烈推荐 | ⭐ 39 | 轻量级跨平台引擎 Defold 官方维护的 Poki SDK 原生扩展（Defold 为 Poki 官方深度合作引擎），专为追求秒开级加载速度的高留存 Web 游戏打造。 |
| [**Gamalytic (Steam 销量估算与细分品类饱和度分析台)**](https://gamalytic.com/) | 愿望单冷启动增长与情报分析 | `Tool` | 强烈推荐 | — | 专为独立开发者与小型发行商设计的 Steam 市场情报与营收估算平台，融合改良版评论乘数、成就解锁率与受众重合度算法，直观呈现任意细分赛道的真实赚钱效应与竞争烈度。 |
| [**Newgrounds Portal & Creator Ecosystem**](https://www.newgrounds.com/wiki/creator-resources) | 独立社区发行与自动化部署 | `Platform` | 强烈推荐 | — | 拥有深厚欧美亚文化根基的老牌独立游戏、动画与原创音乐门户，对风格鲜明、音乐驱动与高话题度独立游戏极度友好，提供首页推荐免费流量、月度现金赛事奖池与创作者直接分账。 |
| [**Discord Embedded App SDK (Discord Activities)**](https://github.com/discord/embedded-app-sdk) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 前沿追踪 | ⭐ 1.41k | Discord 官方推出的嵌入式社交 Web 游戏（Activities）开发 SDK，允许开发者将 HTML5 多人游戏直接运行在 Discord 语音频道 iframe 内并通过官方应用内购（IAP）实现美金分成。 |
| [**Google Web Game Samples (YouTube Playables)**](https://github.com/google/web-game-samples) | 海外 Web 门户与广告分成 SDK | `GitHub Repo` | 前沿追踪 | ⭐ 140 | Google 官方开源的现代 Web 游戏与 YouTube Playables（YouTube 桌面端与 App 内置免安装秒玩游戏频道）技术参考示例库。 |
| [**Indie Game Marketing Skills (开源 Steam 营销审计工作流)**](https://github.com/GarrettPetersen/indie-game-marketing-skills) | 愿望单冷启动增长与情报分析 | `GitHub Repo` | 前沿追踪 | ⭐ 16 | 面向小型 Steam 独立游戏团队的开源端到端营销规划与商店页审计工作流集合，系统化封装了商店页转化率自检、Tag 相关性校准、预告片黄金前 5 秒评估与发售里程碑 SOP。 |
| [**Facepunch.Steamworks**](https://github.com/Facepunch/Facepunch.Steamworks) | Steamworks 跨引擎接入套件 | `SDK/Library` | 进阶扩展 | ⭐ 3.81k | 《Rust》与《Garry's Mod》开发商 Facepunch Studios 开源的现代面向对象 C# Steamworks 封装库，以符合直觉的现代 C# 异步与 LINQ 风格重构了繁琐的底层 Steam 接口。 |
| [**steamworks-rs**](https://github.com/Noxime/steamworks-rs) | Steamworks 跨引擎接入套件 | `SDK/Library` | 进阶扩展 | ⭐ 507 | 内存安全、符合 Rust 惯用法的开源 Steamworks SDK 绑定库，广泛服务于 Bevy 引擎原生游戏以及采用“Tauri (Rust 后端 + WebView 前端)”超轻量打包上架 Steam 的 Web 独立游戏。 |
| [**Newgrounds.io JavaScript/HTML5 SDK**](https://github.com/PsychoGoldfishNG/NewgroundsIO-JS) | 独立社区发行与自动化部署 | `SDK/Library` | 进阶扩展 | ⭐ 23 | 面向 HTML5/JavaScript 网页游戏的 Newgrounds.io v3 官方社区核心客户端库，为浏览器游戏补齐完整的勋章成就（Medals）、高分榜与云存档社交留存闭环。 |
| [**Defold CrazyGames SDK Extension**](https://github.com/defold/extension-crazygames) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 进阶扩展 | ⭐ 17 | Defold 官方维护的 CrazyGames HTML5 SDK 原生绑定扩展，便于开发者快速将轻量级 2D/3D Web 游戏一键编译分发至 CrazyGames 变现。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] WebGPU 与多线程 Wasm 驱动的重度 3D 网页游戏变现升级：随着现代浏览器普及 WebGPU，Unity 6、Godot 4 与 Defold 导出的 3D 联机游戏加速进入 Poki 与 CrazyGames，推动高 eCPM 激励广告与 Xsolla 网页内购（IAP）混合变现占比攀升。
- [ ] 超级社交与内容平台内嵌小游戏崛起：Discord Activities（语音房实时组队内购）、YouTube Playables 与 Telegram Mini Apps 正成为传统浏览器游戏门户之外的第二极美金分成与社交裂变阵地。
- [ ] “Web 免费切片（Web Slice）→ Steam 完整买断版”跨端发行常态化：在 itch.io 与 CrazyGames 部署免下载秒玩的网页序章作为永久在线的零摩擦可玩广告，已成为增量挂机、策略构筑与幸存者品类零成本撬动数万 Steam 愿望单的标准打法。
- [ ] Steam 愿望单通胀（Wishlist Inflation）与 Demo 深度参与度权重上调：随着线上游戏节泛滥稀释了浅层愿望单转化率，Valve 推荐算法愈发看重独立 Demo 商店页的平均游玩时长、留存率及首发真实购买转化速度。
- [ ] Tauri + Rust (steamworks-rs) 超轻量 Web-to-Steam 封装路线兴起：针对前端/Canvas 独立游戏上架 Steam 时 Electron 包体过大与内存占用偏高的痛点，基于原生 WebView 与 Rust Steamworks 绑定的数十 MB 级轻量桌面打包方案正快速普及。
- [ ] AI 驱动的商店页转化审计与全球多语种冷启动：利用开源营销审计工作流（Marketing Skills）与开发者门户自动化工具，在首发前完成胶囊图视觉诊断、Tag 相似度对齐及 10+ 核心语种商店页本地化已成为全球化独立团队标配。

</details>

<a id="cat-12-cc0-game-assets-awesome"></a>

### 12. 免费可商用游戏素材宝库 (Kenney CC0) 与 GameDev 精选合集（18 条）

> 系统盘点以 Kenney.nl、Quaternius、KayKit、Poly Haven、Freesound 为核心的零成本合法商用（CC0 公共领域及免版税）2D/3D/PBR/UI/音效资产宝库，以及 Calinou/awesome-gamedev、MagicTools 等权威开源游戏开发导航合集，助力团队构建法务零风险、风格高协同的敏捷资产管线。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/12-cc0-game-assets-awesome.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**MagicTools (ellisonleao/magictools)**](https://github.com/ellisonleao/magictools) | GameDev 权威精选合集 | `Awesome List` | 必看核心 | ⭐ 18.2k | 高星级全栈游戏开发工具与素材资源全景索引，系统梳理了涵盖美术资产、音频合成、引擎框架、着色器与关卡编辑在内的海量研发利器。 |
| [**Calinou/awesome-gamedev**](https://github.com/Calinou/awesome-gamedev) | GameDev 权威精选合集 | `Awesome List` | 必看核心 | ⭐ 3.30k | 由 Godot 核心开发者维护的自由软件与自由文化游戏开发权威精选合集，聚焦零专有锁定的开源引擎、创作工具链与开放许可商业可用素材库。 |
| [**Freesound (MTG/freesound)**](https://freesound.org) | 游戏音效与公共领域配乐 | `Platform` | 必看核心 | ⭐ 398 | 由巴塞罗那庞培法布拉大学音乐技术组（MTG）开源运营的全球最大协同声音采样数据库，内置规模庞大的 CC0 公共领域原始音效与环境录音池。 |
| [**KayKit (Kay Lousberg Game Assets)**](https://kaylousberg.com/game-assets) | 3D 模型与 PBR 材质库 | `Asset Pack` | 必看核心 | — | 由独立 3D 美术师 Kay Lousberg 打造的精品 CC0 模块化低多边形 3D 游戏资产系列，以圆润讨喜的风格化造型、共享图集高性能优化及高度模块化拼装体验著称。 |
| [**Kenney (Kenney.nl)**](https://kenney.nl) | 全品类 CC0 游戏素材库 | `Asset Pack` | 必看核心 | — | 被全球独立游戏开发者誉为“Asset Jesus”的殿堂级全品类免费游戏素材库，提供逾五万件风格高度统一、开箱即用的 CC0 公共领域 2D/3D/UI/音频游戏资产。 |
| [**OpenGameArt.org**](https://opengameart.org) | 全品类 CC0 游戏素材库 | `Platform` | 必看核心 | — | 历史最悠久、社区沉淀最深厚的自由文化游戏美术与音频资产托管平台，汇聚海量由全球创作者共享的 2D 精灵、Tilemap、3D 模型与游戏配乐。 |
| [**Poly Haven**](https://polyhaven.com) | 3D 模型与 PBR 材质库 | `Platform` | 必看核心 | — | 面向 3D 游戏开发与影视渲染的顶级 100% CC0 公共领域写实数字资产平台，免费提供超高清实拍 HDRI 环境贴图、无缝 PBR 材质与摄影测量扫描 3D 模型。 |
| [**Quaternius**](https://quaternius.com) | 3D 模型与 PBR 材质库 | `Asset Pack` | 必看核心 | — | 全球最受欢迎的 CC0 风格化低多边形（Low-Poly）3D 游戏模型库之一，专注于提供带骨骼绑定与成套动作的角色、怪物及模块化场景搭建套件。 |
| [**Game-icons.net (game-icons/icons)**](https://github.com/game-icons/icons) | 2D 像素与矢量 UI 素材 | `GitHub Repo` | 强烈推荐 | ⭐ 1.39k | 专为 RPG、策略、卡牌及独立游戏 UI 打造的大型开源 SVG 矢量游戏图标库，包含四千余枚风格统一的技能与物品图标，免费支持商业游戏使用。 |
| [**Kenney Godot 3D Platformer Starter Kit**](https://github.com/KenneyNL/Starter-Kit-3D-Platformer) | 全品类 CC0 游戏素材库 | `GitHub Repo` | 强烈推荐 | ⭐ 1.30k | Kenney 官方维护的开源 Godot 4 3D 平台跳跃游戏启动套件，将精选 CC0 低多边形 3D 资产、音效与工程级角色控制器深度整合为可直接商业演进的项目模板。 |
| [**ambientCG**](https://ambientcg.com) | 3D 模型与 PBR 材质库 | `Platform` | 强烈推荐 | — | 超大规模的 100% CC0 公共领域 PBR 物理渲染材质与贴花数据库，为 Unity、Unreal、Godot 与 Blender 开发者提供逾两千套零版权风险的高清材质贴图。 |
| [**itch.io CC0 Free Game Assets**](https://itch.io/game-assets/free/tag-cc0) | 2D 像素与矢量 UI 素材 | `Platform` | 强烈推荐 | — | 独立游戏大本营 itch.io 上的免费 CC0 游戏资产专区，汇集了极具创意与现代独立审美的海量像素美术、UI 套件、着色器及音效资源包。 |
| [**Poly Pizza**](https://poly.pizza) | 3D 模型与 PBR 材质库 | `Platform` | 强烈推荐 | — | 专为低多边形 3D 游戏资产打造的免费搜索引擎与在线模型库，提供数千件免登录直下、支持 Web 3D 实时预览的优化游戏模型。 |
| [**Sonniss #GameAudioGDC Archive**](https://sonniss.com/gameaudiogdc) | 游戏音效与公共领域配乐 | `Asset Pack` | 强烈推荐 | — | 专业音效商业发行商 Sonniss 历年面向全球游戏开发者免费释出的数百 GB 工业级无损 WAV 游戏音效合集，终身免版税且无需署名即可用于商业游戏发行。 |
| [**Poly Haven Assets Add-on for Blender**](https://github.com/Poly-Haven/polyhavenassets) | 3D 模型与 PBR 材质库 | `Tool` | 前沿追踪 | ⭐ 637 | Poly Haven 官方开源的 Blender 原生资产浏览器集成插件，打通了云端 CC0 写实 3D/PBR/HDRI 资产库与本地 3D 关卡美术制作管线的高速桥梁。 |
| [**madjin/awesome-cc0**](https://github.com/madjin/awesome-cc0) | GameDev 权威精选合集 | `Awesome List` | 前沿追踪 | ⭐ 588 | 专注于收编全网纯正 CC0 1.0 公共领域数字资产的垂直精选合集，覆盖 3D 模型、虚拟化身、PBR 纹理、体素、动捕数据及音效等零版权摩擦资源。 |
| [**TMHSDigital/Free-Game-Dev-Assets**](https://github.com/TMHSDigital/Free-Game-Dev-Assets) | GameDev 权威精选合集 | `Awesome List` | 进阶扩展 | ⭐ 100 | 聚焦商业发行合规核验的免费游戏资产与工具精选目录，针对收录的 3D 模型、PBR 纹理与 2D 音频站点逐一标注精确的许可证属性与商用边界。 |
| [**FreePD**](https://freepd.com) | 游戏音效与公共领域配乐 | `Platform` | 进阶扩展 | — | 完全采用 CC0 1.0 公共领域授权的免费商业游戏背景音乐（BGM）曲库，提供多流派免署名、零版权索赔风险的配乐资源。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 游戏发行平台（Steam 与主机商店）对生成式 AI 资产披露审查趋严背景下，纯人工制作且可溯源的 CC0 净室资产库（如 Poly Haven、Kenney）的商业价值与溯源认证演进
- [ ] glTF 2.0 与 OpenUSD 标准化材质及骨骼规范在开源 CC0 3D 资产库中的普及，推动跨 Godot、Blender、Unity 与 Unreal 引擎的零转换直连资产架生态
- [ ] 面向 AI 游戏研发智能体（GameDev Coding Agents）的结构化 CC0 资产语义索引与 MCP Server 自动检索导入协议的发展
- [ ] 程序化生成管线（Blender Geometry Nodes / 引擎端 PCG）与静态模块化 CC0 基础网格的融合，实现由小规模公共资产批量衍生差异化商业关卡
- [ ] 专业免版税音效厂商与开源音频社区（如 Sonniss、Freesound）针对 AI 模型训练增设的授权边界条款及其对商业游戏混音合规性的影响
- [ ] WebGPU 跨端与即时小游戏生态扩张驱动的超轻量级压缩纹理（KTX2 / Basis Universal）与共享渐变图集低面数 CC0 资产需求增长

</details>

## 🗓️ 未来更新留空区与定时自动更新机制

### 1. 预留重点扩充槽位（Reserved Slots）

| 槽位编号 | 所属分类 | 预留主题 | 状态 | 备注 |
| :--- | :--- | :--- | :-: | :--- |
| `GM-01` | `wechat-douyin-minigames` | 微信小游戏软著快速申请材料模板与首包体积压缩 (<4MB) 自动化脚本 | 🟡 待补充 | 解决个人开发者首次上架最常见的卡点 |
| `GM-02` | `ai-2d-sprites-pixelart` | 八方向角色行走图帧序列一致性 ComfyUI 像素画工作流 | 🟡 待补充 | 精准对齐调色板与透明通道切图 |

当前待审核自动发现候选数：**0** 条（详见 [BACKLOG.md](BACKLOG.md) 与 `data/pending_inbox.json`）。

### 2. GitHub Actions 定时自动更新流水线

本仓库内置完整的自动化巡检与文档重渲染管线，无需人工手动维护数据：

1. **定时触发**：`.github/workflows/scheduled-update.yml` 每周一 `02:00 UTC`（北京时间 `10:00`）自动运行，也可在 GitHub Actions 页面一键点击 **Run workflow** 手动触发。
2. **元数据保鲜**：`scripts/scheduled_update.py` 通过 GitHub GraphQL API 批量刷新 `data/catalog.json` 中全部开源仓库的最新 Stars、Forks、最近推送日期与归档状态。
3. **增量趋势发现**：按 `data/watch_queries.json` 中的关键词检索新晋高星项目，自动去重后写入 `data/pending_inbox.json` 留空候选池，绝不破坏已精选主表结构。
4. **文档与可视化同步**：自动调用 `scripts/render_docs.py` 重新渲染 `README.md`、`INDEX.md`、`BACKLOG.md`、`categories/*.md` 与 `docs/` 数据，并触发 GitHub Pages 自动部署。

```bash
# 本地一键重渲染全部 Markdown 文档与可视化门户数据
python scripts/render_docs.py
```

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或通过 [Issue 表单](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交优质新资源。
