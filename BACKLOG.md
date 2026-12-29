# 📥 未来更新留空区与定时发现池 — Awesome AI GameDev, WeChat/Web Mini-Games & Indie Game Monetization

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `GM-01` | `wechat-douyin-minigames` | 微信小游戏软著快速申请材料模板与首包体积压缩 (<4MB) 自动化脚本 | 🟡 待补充 | 解决个人开发者首次上架最常见的卡点 |
| `GM-02` | `ai-2d-sprites-pixelart` | 八方向角色行走图帧序列一致性 ComfyUI 像素画工作流 | 🟡 待补充 | 精准对齐调色板与透明通道切图 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "godot-engine-ecosystem",
  "category_title": "Godot 开源游戏引擎生态、核心插件与着色器库",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. Godot 开源游戏引擎生态、核心插件与着色器库

- [ ] LibGodot 嵌入式引擎形态：Godot 4.6 引入的 LibGodot 支持将引擎作为原生库嵌入宿主应用与自定义工业软件，持续追踪其在跨端混合应用与专业编辑器工具链中的落地。
- [ ] 官方新一代 Godot Asset Store 商业化闭环：追踪官方新资产商店从免费开源插件库（Asset Library）向支持付费商用资产、自动版本兼容校验与一键依赖管理的生态升级。
- [ ] MCP 驱动的 AI 场景编排与实时调优：关注 godot-mcp 等 MCP Server 与多模态编码 Agent 的深度融合，实现从场景树（.tscn）构建、着色器实时预览到报错自修复的闭环开发。
- [ ] 渲染管线现代化（Shader Baker、Stencil Buffer 与 WebGPU）：追踪预编译着色器烘焙在移动端与主机端的启动提速表现，以及 WebGPU 后端成熟后对网页端 3D 独立游戏分发的破局。
- [ ] GDExtension 多语言高性能生态扩张：关注 godot-rust (gdext)、SwiftGodot 与 C++ GDExtension 在零引擎重编译前提下承接大规模体素计算、流体模拟与复杂 ECS 系统的工程实践。
- [ ] Jolt Physics 转正后的 3D 物理与角色动画管线：随着 Jolt 成为 Godot 4.6 默认 3D 物理后端并配合全新重构的逆向动力学（IK）框架，追踪中小团队在硬核 3D 动作与物理沙盒品类上的商业突破。

### 02. HTML5 / WebGL / 小游戏轻量前端引擎 (Phaser / Pixi / KAPLAY)

- [ ] WebGPU 2D/3D 统一渲染管线普及：追踪 PixiJS v8、Phaser v4、PlayCanvas 与 Cocos/LayaAir 新一代 WebGPU 后端及 Compute Shader 在移动端浏览器与小游戏高性能模式下的渲染吞吐红利。
- [ ] AI Vibe Coding 与扁平化引擎 DSL 耦合：以 KAPLAY 函数式组件组合语法与 Phaser 模块化场景为代表的轻量 JS/TS 引擎，正成为大模型直出可玩小游戏（Text-to-Minigame）与引擎专用 MCP Server 的首选目标运行时。
- [ ] 全球超级 App 即时小游戏新渠道扩张：Telegram Mini Apps、Discord Activities、YouTube Playables 与 TikTok 互动小游戏快速崛起，持续放大免安装、首屏秒开轻量 H5 引擎的商业变现价值。
- [ ] 微信小游戏高性能模式与 WebAssembly 加速：随着移动端小游戏宿主对 Wasm 内存与 JIT 限制的优化，Defold 等超小包体 Wasm 运行时及 Rust/Wasm 高性能物理库在小游戏端的渗透率稳步提升。
- [ ] 零资产程序化合成技术（Procedural Assets）升温：受买量试玩广告（Playable Ads）单 HTML 文件体积（<2MB）严苛约束推动，LittleJS + ZzFX + Shader 纯代码生成视听资产的工作流成为高转化买量团队标配。
- [ ] 边缘 Serverless 实时联机小游戏架构：追踪 Colyseus 等轻量状态增量同步框架与边缘有状态计算节点的融合，大幅降低 .io 类多人休闲竞技网页小游戏的全球同步延迟与运维成本。

### 03. Web 3D 与高性能开源游戏引擎 (Three.js/PlayCanvas/Bevy)

- [ ] Bevy 官方可视化编辑器与下一代场景系统（BSN / Next-Gen Scene）落地进程，评估其向主流商业团队渗透的工程成熟度
- [ ] WebGPU Compute Shader 在浏览器端百万级粒子仿真、GPU 驱动间接绘制（Indirect Drawing）与实时物理求解中的规模化应用
- [ ] 3D Gaussian Splatting (3DGS) 与传统多边形 glTF 网格在 PlayCanvas / Three.js 管线中的混合光照及压缩传输标准演进
- [ ] Three Shader Language (TSL) 与原生 WGSL 结合大模型程序化着色器生成（AI-Assisted Shader Authoring）的标准化工作流
- [ ] Rust 游戏生态基于 WebAssembly Component Model 与 WebGPU 实现的“单代码库原生 + 浏览器零损耗同源分发”架构实践
- [ ] Poimandres 生态（R3F + Koota ECS + pmndrs/uikit）在 Apple Vision Pro / Android XR 等空间计算 WebXR 消费级应用中的交互范式演进
- [ ] raylib v6 CPU 软光栅后端（rlsw）与轻量级代码优先框架在 RISC-V 开源掌机、嵌入式终端及高创意独立游戏爆款中的商业表现

### 04. 游戏引擎 MCP Servers (Godot/Unity/Unreal) 与 AI 游戏编程

- [ ] 游戏引擎官方原生内置 MCP 标配化：继 Roblox Studio、Phaser Editor v5 与 PlayCanvas 官方推出原生 MCP 后，追踪 Unity Editor、Godot 官方核心仓库与 Epic Unreal Engine 原生内置官方 MCP Host/Server 的路线图。
- [ ] 高 Token 效率的场景图查询 DSL（如 RQL）：针对大型 3D 关卡动辄数万节点易撑爆上下文窗口的痛点，追踪类似 IvanMurzak/Unity-MCP 中 Resource Query Language 的紧凑场景检索与局部 Diff 协议标准化。
- [ ] 多模态视觉闭环自动试玩（VLM Live Playtesting）：从当前的静态视口截图（Screenshot Tool）升级为低延迟视频流采样 + 自动化输入模拟（Input Simulation），让 AI Agent 能自主测试跳跃手感、碰撞穿模与帧率掉帧。
- [ ] 可视化节点图（Blueprint / Shader Graph）双向语义编译：追踪 UE5 蓝图、材质节点与 Godot/Unity Shader Graph 的高可靠文本序列化表示，彻底解决大模型直接操作二进制资产易损坏的问题。
- [ ] 跨 DCC 与游戏引擎的多 MCP 协同管线（Blender/Aseprite -> Engine）：关注在单一 Claude Code / Antigravity 会话中同时挂载建模、像素画、音效生成与游戏引擎 MCP 的自动化资产导入、骨骼重定向与 Prefab 组装工作流。
- [ ] 打包后运行态（Runtime / Standalone Build）AI 接入架构：追踪将 MCP 桥接层编译进开发版游戏包体以支持实时联机压测、动态数值平衡调优及智能 QA 机器人的前沿实践。

### 05. AI 2D 游戏立绘、像素精灵图 (Pixel Art) 与骨骼动画工具

- [ ] 原生像素晶格扩散/流匹配模型（如 Retro Diffusion rd-flow 架构向 128x128 及多帧时序一致性扩展，彻底淘汰高清图下采样路线）
- [ ] MCP 驱动的 IDE 内置 2D 美术自动化（通过 PixelLab MCP 与 Aseprite MCP 实现代码提交时同步按需生成和热更新角色动作图集）
- [ ] AI 自动分层拆件与一键 2D 骨骼蒙皮（从单张扁平角色立绘利用分割与重绘大模型自动补全遮挡部位并直出 Spine / Inochi2D 网格权重）
- [ ] Rive 状态机与游戏逻辑层的深度融合（以事件驱动的矢量/骨骼混合 .riv 状态机替代传统硬编码动画状态树与复杂游戏 HUD）
- [ ] 3D-to-2D 像素化实时渲染与预烘焙混合管线（利用 Blender/Godot 正交像素着色器结合 AI 风格迁移快速量产全八方向战斗动作帧）
- [ ] 端侧轻量化 ComfyUI 游戏资产工作流（基于 FLUX / SDXL 蒸馏加速的本地低显存八方向旋转与无缝 Wang Tileset 实时生成插件）

### 06. 8-bit 游戏音效合成器、动态配乐与智能 NPC 对话系统

- [ ] WebGPU 与端侧 NPU 加速的游戏内超小语言模型（Sub-2B SLMs）：追踪端侧量化模型在浏览器 WebGPU 及消费级显卡/掌机上与 60FPS 渲染管线零显存抢占的异步推理调度方案。
- [ ] 完全可商用的零版权争议神经音效与动态配乐模型：关注基于纯 CC0/公有领域数据集训练、权重采用 Apache-2.0/MIT 协议且支持实时游戏状态参数控制的开源音频基础模型。
- [ ] 大规模多智能体并行认知与群体文明涌现架构（如 Project Sid / PIANO 演进）：追踪百人至千人级 NPC 异步认知模块在沙盒模拟游戏中自发形成分工、经济与派系的低成本工程落地。
- [ ] 声明式代码编曲（Strudel / TidalCycles 范式）与游戏引擎原生融合：关注轻量级算法音乐 DSL 直接嵌入 Godot、Unity 与 Web 游戏运行时以替代大体量静态音频切片的趋势。
- [ ] 百兆级高表现力端侧情感语音合成（Expressive Local TTS）与实时口型同步：追踪如 Kokoro 等极轻量开源 TTS 在耳语、咆哮、紧张等戏剧化游戏角色情绪控制上的突破。
- [ ] 主流游戏发行平台（Steam / 主机商店）对生成式 AI 与程序化资产的合规审查演进：持续区分算法参数合成、端侧实时对话推理与预训练模型生成资产的版权披露边界。

### 07. 高星完整开源商业级游戏源码库（可直接学习架构与玩法）

- [ ] Rust 与现代 ECS 生态在大型联机开源游戏中的全面渗透（以 Veloren 与 Bevy 生态完整游戏项目为代表，验证高并发无 GC 抖动的服务端世界模拟）
- [ ] “核心源码开源 + 官方发行版付费上架 Steam/移动端”的双轨独立游戏商业模式演进，以及 GPL/MPL/AGPL 与美术资产专有授权（Proprietary Assets）的标准化拆分实践
- [ ] LLM 与本地小模型在高度数据驱动开源游戏（如 Cataclysm-DDA、Unciv、Space Station 14）中的涌现式 NPC 叙事、动态派系外交与自动化 JSON Mod 生成工具链
- [ ] WebGPU 与 Wasm 驱动下的浏览器端免安装重度商业开源游戏复兴（从 shapez.io 的 Canvas 管线升级至百万级 3D 实例渲染与跨端云同步）
- [ ] 子弹天堂（Bullet Heaven / 类吸血鬼幸存者）与物理合成（Suika-like）等超休闲品类的模块化微内核模板库，结合程序化着色器（Zero-Asset Procedural Shader）实现极速换皮与玩法融合
- [ ] 开源多人复杂系统模拟游戏（如 Space Station 14、Barotrauma 社区分支）在多租户沙盒安全脚本（C# Roslyn 分析器 / LuaJIT 沙盒）与高密度物理化学同步上的工程突破

### 08. 关卡瓦片地图编辑器 (LDtk/Tiled)、波函数坍缩与程序化生成

- [ ] Agentic PCG 与关卡编辑器 MCP 协同：通过 Model Context Protocol (MCP) 将 LLM 智能体接入 Tiled、LDtk 与 Godot/Unity 编辑器，实现“自然语言描述关卡节奏 -> 自动生成瓦片布局 -> A* 寻路可玩性仿真校验”的闭环辅助设计。
- [ ] 分层混合约束求解（Hierarchical WFC + Graph Grammar）：克服传统纯局部 WFC 缺乏全局目的性的缺陷，将宏观任务有向图（钥匙-锁拓扑）与微观波函数坍缩回溯求解器在底层统一。
- [ ] PCGRL 与扩散模型关卡合成：基于强化学习（如 gym-pcgrl 演进路线）与离散网格 Diffusion 模型，在保证 100% 可通关硬约束的前提下按玩家实时技能水平动态调节关卡难度曲线（DDA）。
- [ ] GPU Compute Shader 实时体素与噪声管线：将 FastNoise2 的 SIMD 节点图进一步向 WebGPU / Vulkan Compute Shader 迁移，支撑开放世界无缝流式地形与实时可破坏瓦片环境。
- [ ] 涌现式叙事（Storylets）与空间生成深度耦合：以 Ink / Yarn Spinner 状态机对接程序化地牢标签系统，结合本地轻量化小模型实现既严守世界观边界又具备无限台词变体的动态奇遇。
- [ ] Rust 与 ECS 原生关卡工具链崛起：围绕 Bevy 等数据驱动引擎，利用强类型 Schema 进一步打通 LDtk JSON 到内存连续 Tilemap 组件的零拷贝热重载管线。

### 09. 轻量多人联机服务器、帧同步/状态同步与排行榜后端

- [ ] WebTransport (HTTP/3 QUIC) 全面普及：在浏览器端原生取代复杂 WebRTC 信令握手，成为下一代 Web/IO 动作游戏不可靠低延迟数据报传输标准
- [ ] 数据库即游戏服（DB-as-Server）范式兴起：以 SpacetimeDB 为代表的内存关系库内嵌 WASM 事务与实时订阅架构，大幅消灭网络同步胶水代码
- [ ] 边缘有状态 Actor（Stateful Edge Actors）：基于 Cloudflare Durable Objects（PartyKit）与 Rivet Actors 的全球就近房间冷启动与按毫秒计费模式
- [ ] WASM 跨端确定性回滚帧同步：Rust + GGRS + Matchbox 工具链成熟，推动零延迟感格斗与快节奏街机对战直接在浏览器与移动端跨平台互联
- [ ] Serverless 专用游戏服（Serverless DGS）取代重运维 K8s：中小团队通过 Hathora 等容器秒级冷启动平台实现全球多区低 Ping 部署，免除空置主机成本
- [ ] AI 驱动的服务端权威反作弊与动态机器人补位：在轻量 IO 房间服中原生集成低开销行为异常检测与拟人化 Bot 填充冷启动对局

### 10. 微信小游戏 / 抖音小游戏适配、首包优化与 IAA 流量主变现

- [ ] 团结引擎（Tuanjie Engine）与微信小游戏 WebGPU / 多线程 WASM 渲染管线普及对中重度 3D IAA/混合变现小游戏帧率与发热的改善
- [ ] 抖音小游戏“侧边栏复访”之外的新增留存必接指标演进（如桌面快捷方式、订阅消息召回与直播间小玩法联动挂载）
- [ ] Godot 4.x WebAssembly 体积裁剪与 GDExtension 在微信/抖音双端小游戏无 JIT 沙箱中的兼容性成熟度
- [ ] IAA 向 IAP+IAA（混变）平滑升级路径：个人开发者爆款验证后通过主体迁移或发行联运补充版号切入内购市场
- [ ] 微信小游戏 PC 端（Windows/macOS 微信客户端）与鸿蒙原生（HarmonyOS NEXT）宿主多端自适应交互及大屏 eCPM 溢价红利
- [ ] AI 辅助生成高点击率裂变分享卡片、动态关卡参数调控与基于用户广告耐受度的智能激励视频频控策略

### 11. 海外 Web 游戏平台 (Poki/CrazyGames/itch.io) 与 Steam 独立发行

- [ ] WebGPU 与多线程 Wasm 驱动的重度 3D 网页游戏变现升级：随着现代浏览器普及 WebGPU，Unity 6、Godot 4 与 Defold 导出的 3D 联机游戏加速进入 Poki 与 CrazyGames，推动高 eCPM 激励广告与 Xsolla 网页内购（IAP）混合变现占比攀升。
- [ ] 超级社交与内容平台内嵌小游戏崛起：Discord Activities（语音房实时组队内购）、YouTube Playables 与 Telegram Mini Apps 正成为传统浏览器游戏门户之外的第二极美金分成与社交裂变阵地。
- [ ] “Web 免费切片（Web Slice）→ Steam 完整买断版”跨端发行常态化：在 itch.io 与 CrazyGames 部署免下载秒玩的网页序章作为永久在线的零摩擦可玩广告，已成为增量挂机、策略构筑与幸存者品类零成本撬动数万 Steam 愿望单的标准打法。
- [ ] Steam 愿望单通胀（Wishlist Inflation）与 Demo 深度参与度权重上调：随着线上游戏节泛滥稀释了浅层愿望单转化率，Valve 推荐算法愈发看重独立 Demo 商店页的平均游玩时长、留存率及首发真实购买转化速度。
- [ ] Tauri + Rust (steamworks-rs) 超轻量 Web-to-Steam 封装路线兴起：针对前端/Canvas 独立游戏上架 Steam 时 Electron 包体过大与内存占用偏高的痛点，基于原生 WebView 与 Rust Steamworks 绑定的数十 MB 级轻量桌面打包方案正快速普及。
- [ ] AI 驱动的商店页转化审计与全球多语种冷启动：利用开源营销审计工作流（Marketing Skills）与开发者门户自动化工具，在首发前完成胶囊图视觉诊断、Tag 相似度对齐及 10+ 核心语种商店页本地化已成为全球化独立团队标配。

### 12. 免费可商用游戏素材宝库 (Kenney CC0) 与 GameDev 精选合集

- [ ] 游戏发行平台（Steam 与主机商店）对生成式 AI 资产披露审查趋严背景下，纯人工制作且可溯源的 CC0 净室资产库（如 Poly Haven、Kenney）的商业价值与溯源认证演进
- [ ] glTF 2.0 与 OpenUSD 标准化材质及骨骼规范在开源 CC0 3D 资产库中的普及，推动跨 Godot、Blender、Unity 与 Unreal 引擎的零转换直连资产架生态
- [ ] 面向 AI 游戏研发智能体（GameDev Coding Agents）的结构化 CC0 资产语义索引与 MCP Server 自动检索导入协议的发展
- [ ] 程序化生成管线（Blender Geometry Nodes / 引擎端 PCG）与静态模块化 CC0 基础网格的融合，实现由小规模公共资产批量衍生差异化商业关卡
- [ ] 专业免版税音效厂商与开源音频社区（如 Sonniss、Freesound）针对 AI 模型训练增设的授权边界条款及其对商业游戏混音合规性的影响
- [ ] WebGPU 跨端与即时小游戏生态扩张驱动的超轻量级压缩纹理（KTX2 / Basis Universal）与共享渐变图集低面数 CC0 资产需求增长
