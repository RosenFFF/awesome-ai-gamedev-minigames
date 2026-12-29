# 04. 游戏引擎 MCP Servers (Godot/Unity/Unreal) 与 AI 游戏编程

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=game-engine-mcp-coding) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖 Godot、Unity、Unreal Engine 5、Phaser、Three.js、PlayCanvas、Roblox 与 Bevy 等主流游戏引擎及 Blender/Aseprite/Blockbench 资产管线的开源 MCP Servers 与 AI 游戏编程 Agent Skills 深度情报库。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **99,193** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、范式跃迁：从“失明写脚本”到“引擎内闭环操控”
传统游戏开发中，大语言模型长期受困于“场景失明（Scene-Blind）”瓶颈：游戏项目的核心逻辑不仅在脚本文件中，更高度耦合在层级树（Hierarchy / Scene Tree）、组件序列化参数、预制体（Prefab）、蓝图节点连线与物理碰撞体中。**Model Context Protocol (MCP)** 与 **Agent Skills (`SKILL.md`)** 的融合彻底打破了 IDE 与游戏编辑器之间的隔离墙——让 Claude Code、Cursor 与 Antigravity 等编程智能体不仅掌握最新引擎架构规范，更能直接调用工具增删场景节点、绑定材质、触发编译、启动 PlayMode 并截取视口画面与控制台堆栈，形成**“搭场景—写逻辑—跑测试—看画面自愈”**的端到端智能闭环。

### 二、全谱系引擎 MCP 架构演进与选型格局
1. **三大桌面引擎生态**：**Godot** 已演化出从外部 CLI 无头操作（`Coding-Solo/godot-mcp`）向编辑器内置 Undo/Redo 插件（`ee0pdt/Godot-MCP`）及 150+ 工具运行态 TCP 注入（`tugcantopaloglu/godot-mcp`）递进的三层架构；**Unity** 呈现双强格局，`CoplayDev/unity-mcp`（原 `justinpbarnett/unity-mcp`）以一键自动配置向导与高易用性见长，而 `IvanMurzak/Unity-MCP` 凭借高 Token 效率的 RQL 查询语言、`[McpPluginTool]` 零侵入 C# 特性绑定及独立运行态支持树立了深度工程标杆；**Unreal Engine 5** 则依托 C++ 插件与 Python Remote Control（`chongdashu/unreal-mcp`、`flopperam/unreal-engine-mcp`），攻克了 Actor 编排、蓝图节点生成与白盒关卡自主搭建。
2. **官方原生下场与 Web/ECS 新势力**：**Roblox Studio**、**Phaser Editor v5** 与 **PlayCanvas** 均已由官方亲自推出或原生内置 MCP Server，标志着“AI Agent 可操控性（Agent Experience, AX）”正式成为现代游戏引擎的核心竞争力；Rust 生态的 **Bevy** 也借助原生 BRP 远程协议（`bevy_brp_mcp`）实现了对运行态 ECS 实体组件的毫秒级实时读写。

### 三、“资产 MCP + 引擎 MCP + 领域 Skills”协同工业管线
一线 AI 游戏开发者的最佳实践正在从单一工具走向多 MCP 协同编排：上游利用 **Blender MCP**、**Blockbench MCP** 与 **Aseprite MCP** 生成 3D 低模与 2D 精灵图集；中游装载 `CloudAI-X/threejs-skills` 或 `awesome-gamedev-agent-skills` 消除大模型语料滞后带来的废弃 API 幻觉（如现代 WebGPU 与 TSL 着色器）；下游通过游戏引擎 MCP 自动组装场景并执行视觉截图与报错日志双重验证，将独立游戏与商业玩法原型的验证周期从数周大幅压缩至数小时。

## ⚡ 实操落地路线

1. 阶段一：装载领域 Agent Skills 锁定架构规范 —— 在项目根目录配置 awesome-gamedev-agent-skills 或 CloudAI-X/threejs-skills，向 Claude Code / Cursor / Antigravity 注入目标引擎最新 API 版本约束（如 Godot 4.x、Unity 6、Three.js WebGPU），防止生成过时代码。
2. 阶段二：上游 DCC 资产管线生成与导出 —— 连接 ahujasid/mcp-for-blender（3D 建模材质）、blockbench-mcp（低模体素）或 aseprite-mcp（2D 像素动画），让 AI 生成白盒或风格化美术资产并自动导出为 glTF / FBX / Sprite Sheet 放入引擎资源目录。
3. 阶段三：连接引擎 MCP 自动化搭建场景树 —— 启动目标引擎对应的 MCP Server（如 CoplayDev/unity-mcp、Coding-Solo/godot-mcp、chongdashu/unreal-mcp 或 phaserjs/editor-mcp-server），由 Agent 自动读取资产并拼装场景层级、灯光相机、物理碰撞体与 Prefab/Blueprint。
4. 阶段四：核心玩法循环编码与自定义工具扩展 —— 由 Agent 编写 GDScript / C# / C++ / TypeScript 游戏逻辑并挂载到对应节点；在复杂 Unity 项目中可通过 IvanMurzak/Unity-MCP 的 [McpPluginTool] 特性将项目内部关卡生成器或数值表接口即时暴露为专属 AI 工具。
5. 阶段五：运行态试玩、视口截图与报错闭环自愈 —— Agent 调用 MCP 触发编译检查并启动 PlayMode / PIE，自动拉取 Console 编译或运行时异常堆栈，同时调用视口截图工具（Viewport Screenshot）利用多模态视觉能力巡检 UI 错位、穿模与光照异常，迭代修复直至交付可玩版本。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    Agent["AI 编程智能体 (Claude Code / Cursor / Antigravity)"]
    Skills["游戏领域 Agent Skills (threejs-skills / gamedev-skills)"]
    DCC_MCP["3D 与 2D 资产 MCP (Blender / Blockbench / Aseprite MCP)"]
    Assets["标准化游戏资产 (glTF / FBX / Sprite Sheet)"]
    Engine_MCP["游戏引擎 MCP Servers (Godot / Unity / UE5 / Phaser / PlayCanvas / Roblox / Bevy)"]
    Scene["编辑器场景与逻辑层 (Scene Graph / Prefab / Blueprint / GDScript & C#)"]
    Feedback["运行态多模态闭环 (PlayMode 测试 / 视口截图回传 / Console 报错堆栈)"]
    Skills -->|"注入最新引擎 API 与架构约束"| Agent
    Agent -->|"自然语言建模与像素绘制调用"| DCC_MCP
    DCC_MCP -->|"导出资产文件"| Assets
    Assets -->|"自动导入资源库"| Scene
    Agent -->|"MCP 工具调用 (建节点/挂组件/编脚本)"| Engine_MCP
    Engine_MCP -->|"WebSocket / TCP / BRP / CLI 桥接"| Scene
    Scene -->|"启动试玩与状态采样"| Feedback
    Feedback -->|"视觉画面校验与日志自愈"| Agent
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**ahujasid/mcp-for-blender (Blender MCP)**](https://github.com/ahujasid/mcp-for-blender) | 3D/2D 游戏资产管线 MCP | `MCP Server` | 必看核心 | ⭐ 42.3k<br><sub>2026-12-29</sub> | 原名 blender-mcp 的顶级开源 3D 资产创作 MCP Server。通过 Blender 本地 Socket 插件与 Python MCP 服务连接 Claude Code、Cursor 等客户端，使 AI 能够用自然语言直接创建与修改 3D 模型网格、设置 PBR…<br><sub>💡 3D AI 建模领域最具统治力的现象级开源 MCP（原名 ahujasid/blender-mcp）；支持自然语言驱动 bpy Python 脚本执行、网格/材质/灯光全控及外部 3D 资…</sub> | `一行命令自动配置：uvx mcp-for-blender setup（或使用官方安装脚本 curl -LsSf https://www.m…` |
| 2 | [**gamedev-skills/awesome-gamedev-agent-skills**](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Web / HTML5 游戏 MCP & Skills | `Awesome List` | 必看核心 | ⭐ 19.1k<br><sub>2026-12-27</sub> | 面向现代 AI CLI 与 IDE 编程智能体的跨引擎游戏开发 Agent Skills 综合精选仓库与技能集。包含数十个可移植的标准化技能模块及主控路由机制（Master Router），系统覆盖 Phaser、Three.js、Godot、Unity、Unreal、Bevy…<br><sub>💡 一站式跨引擎游戏开发 Agent Skills 百科全书；自带智能 Skill Router 按需动态加载对应引擎上下文，避免污染全局 Token 预算。</sub> | `克隆仓库或按需安装其中的引擎专项 SKILL.md 模块至 Claude Code、Cursor、Codex 或 Antigravity…` |
| 3 | [**CoplayDev/unity-mcp (MCP for Unity)**](https://github.com/CoplayDev/unity-mcp) | Unity Engine MCP | `MCP Server` | 必看核心 | ⭐ 17.2k<br><sub>2026-12-29</sub> | 最初由 Justin Barnett（justinpbarnett/unity-mcp）创建、现由 CoplayDev 社区持续维护的主流 Unity Editor MCP 桥接插件。采用 Python FastMCP + WebSocket Hub 与 C# 编辑器插件通信，…<br><sub>💡 社区装机量极高的标杆级 Unity MCP（兼容 Unity 2021.3 LTS+）；提供约 50 个核心工具与 25 类只读资源；内置编辑器一键自动检测并写入主流 AI IDE 配置文…</sub> | `在 Unity Package Manager 选择 Add package from git URL 输入 https://github…` |
| 4 | [**CloudAI-X/threejs-skills**](https://github.com/CloudAI-X/threejs-skills) | Web / HTML5 游戏 MCP & Skills | `GitHub Repo` | 必看核心 | ⭐ 5.83k<br><sub>2026-12-23</sub> | 遵循标准 SKILL.md 规范的高质量现代 Three.js AI 编程技能集（Agent Skills）。专门针对大模型预训练语料滞后问题，为 Claude Code、Cursor、Antigravity 等智能体注入最新验证的 Three.js 架构知识，涵盖现代 Web…<br><sub>💡 精准解决 LLM 编写 Three.js 时混用旧版 r120-r150 废弃 API 的核心痛点；全面覆盖最新 WebGPU 与 TSL 着色器范式，即插即用兼容主流 AI IDE。</sub> | `在项目目录执行 npx skills add cloudai-x/threejs-skills（或将 SKILL.md 目录复制至 .cl…` |
| 5 | [**IvanMurzak/Unity-MCP (AI Game Developer)**](https://github.com/IvanMurzak/Unity-MCP) | Unity Engine MCP | `MCP Server` | 必看核心 | ⭐ 4.91k<br><sub>2026-12-29</sub> | 面向工业级 AI 游戏开发闭环的高性能 Unity MCP 工具链与 CLI。内置 RQL（Resource Query Language）、Roslyn 动态编译校验及 EditMode/PlayMode 自动化测试执行器，并支持开发者通过 C# Attribute 快速将项…<br><sub>💡 独创高 Token 效率的 RQL 资源查询语言大幅降低大型场景上下文消耗；一行 [McpPluginTool] 特性即可把任意自定义项目代码变成 AI 工具；同时支持编辑器态与打包后独立…</sub> | `通过 OpenUPM 安装包 com.ivanmurzak.unity.mcp，或使用命令行工具 unity-mcp-cli 快速初始化并…` |
| 6 | [**chongdashu/unreal-mcp**](https://github.com/chongdashu/unreal-mcp) | Unreal Engine MCP | `MCP Server` | 必看核心 | ⭐ 2.21k<br><sub>2025-04-22</sub> | Unreal Engine 5 社区最具代表性的高星开源 MCP Server 与编辑器插件。通过本地 C++ 插件与 Python FastMCP 服务通信，赋予 Claude、Cursor、Windsurf 等客户端通过自然语言在 UE5 中生成与变换 Actor、配置静态…<br><sub>💡 GitHub 超 2,200+ Stars 的高人气 UE5 MCP 标杆；支持自然语言直接生成和连接 Unreal Blueprint 蓝图逻辑节点与场景 Actor 组件。</sub> | `将 C++ 插件放入 Unreal Engine 5 项目的 Plugins/ 目录编译启用，随后通过 uv 运行 Python 端 MC…` |
| 7 | [**phaserjs/editor-mcp-server**](https://github.com/phaserjs/editor-mcp-server) | Web / HTML5 游戏 MCP & Skills | `MCP Server` | 必看核心 | ⭐ 38<br><sub>2025-09-19</sub> | Phaser 官方团队为 Phaser Editor v5 打造的原厂 MCP Server。将本地运行中的 Phaser Editor v5 可视化编辑器暴露给 Claude Code、Cursor 等编程智能体，允许 AI 在编写 TypeScript 游戏逻辑的同时直接操…<br><sub>💡 Phaser 官方出品，彻底打通 HTML5 2D 游戏的代码编辑器与可视化场景编辑器双端状态，杜绝手写坐标盲调。</sub> | `启动 Phaser Editor v5 项目，在 Claude Code / Cursor 的 MCP 配置中添加官方 editor-mc…` |
| 8 | [**CoderGamester/mcp-unity**](https://github.com/CoderGamester/mcp-unity) | Unity Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 2.02k<br><sub>2026-10-11</sub> | 基于 Node.js 与 WebSocket 架构的轻量级 Unity Editor MCP 插件。专为连接 Cursor、Claude Code、Codex 与 Windsurf 设计，支持场景节点树检视、组件属性编辑、Prefab 实例化、菜单命令触发、Package Ma…<br><sub>💡 纯 Node.js + WebSocket 轻量技术栈免 Python 环境依赖；支持直接通过 AI Agent 调用 Unity Package Manager 安装依赖包及读取完整 C…</sub> | `在 Unity Package Manager 中通过 Git URL 导入 https://github.com/CoderGamest…` |
| 9 | [**flopperam/unreal-engine-mcp**](https://github.com/flopperam/unreal-engine-mcp) | Unreal Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 1.13k<br><sub>2026-06-26</sub> | 专注于自主世界构建（Autonomous World-Building）与关卡原型搭建的 Unreal Engine 5.5+ MCP Server 及 C++ 插件套件。除常规 Actor 控制与蓝图脚本编辑外，特别强化了大型建筑结构预设、地形环境布局与复杂空间拼装能力。<br><sub>💡 GitHub 1,100+ Stars；针对 UE 5.5+ 深度优化，内置丰富的几何结构与建筑空间预设能力，极大提升 AI 自主白盒关卡设计（Greyboxing）效率。</sub> | `将 C++ 插件编译集成至 Unreal Engine 5.5+ 工程，启动配套 MCP Server 并连接支持 MCP 的 AI ID…` |
| 10 | [**ee0pdt/Godot-MCP**](https://github.com/ee0pdt/Godot-MCP) | Godot Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 623<br><sub>2025-03-19</sub> | 采用“编辑器内置插件（Addon）+ 本地桥接服务”架构的 Godot 4.x 深度集成 MCP Server。支持在活跃编辑器会话中安全读写场景、节点、资源与脚本，内置 GDScript/C# 编译诊断与视口截图反馈能力。<br><sub>💡 深度接入 Godot Editor Undo/Redo 撤销栈保证 AI 修改可随时安全回滚；支持实时截取编辑器 2D/3D 视口画面直接回传给多模态 Agent 审视布局。</sub> | `将仓库中的 Godot Addon 插件目录复制至项目 addons/ 并在编辑器启用插件，随后在 Claude Code / Curso…` |
| 11 | [**Roblox/studio-rust-mcp-server (及 Roblox Studio 原生内置 MCP)**](https://github.com/Roblox/studio-rust-mcp-server) | 沙盒与新兴原生引擎 MCP | `MCP Server` | 强烈推荐 | ⭐ 518<br><sub>2026-04-03</sub> | Roblox 官方开源的 Rust 版 Roblox Studio MCP 参考实现（目前已升级为直接原生内置于 Roblox Studio 客户端中的官方 StudioMCP 服务）。使外部 AI 编码工具能够与活跃的 Studio 会话安全交互，读取并批量编辑 Luau 脚…<br><sub>💡 大型商业 UGC 游戏平台率先由官方开源并最终原生内置入编辑器本体的标杆案例；支持安全本地连接与完整 DataModel 树操控。</sub> | `现代用法直接打开 Roblox Studio -> Assistant -> Settings / Manage MCP Servers…` |
| 12 | [**playcanvas/editor-mcp-server**](https://github.com/playcanvas/editor-mcp-server) | Web / HTML5 游戏 MCP & Skills | `MCP Server` | 强烈推荐 | ⭐ 159<br><sub>2026-12-15</sub> | WebGL / WebGPU 3D 游戏引擎 PlayCanvas 官方开源的编辑器 MCP Server（@playcanvas/editor-mcp-server）。允许 AI 编码智能体直接自动化操控浏览器端 PlayCanvas Editor，涵盖 3D 实体组件树增删…<br><sub>💡 知名商业开源 Web 3D 引擎官方出品；支持版本分支与 Checkpoint 管理及实时 3D 视口截图，无需复杂本地编译即可构建高品质 Web 3D 游戏。</sub> | `在 MCP 客户端配置 npx -y @playcanvas/editor-mcp-server 并按官方文档授权关联活跃的 PlayCa…` |
| 13 | [**IvanMurzak/Unreal-MCP**](https://github.com/IvanMurzak/Unreal-MCP) | Unreal Engine MCP | `MCP Server` | 强烈推荐 | ⭐ 75<br><sub>2026-12-29</sub> | 由 Unity-MCP 作者 Ivan Murzak 打造的姊妹篇 Unreal Editor MCP 集成方案。采用原生 C++ 编辑器插件结合 .NET 桥接层架构，支持 AI 智能体在虚幻引擎中生成 Actor、编辑关卡属性、编译蓝图与 C++ 代码并截取编辑器视口画面。<br><sub>💡 原生 C++ 插件搭配高性能 .NET 桥接架构；支持触发蓝图与 C++ 热编译检查并捕获视口截图供多模态模型验证场景效果。</sub> | `在 UE5 项目中安装 Unreal-MCP C++ 编辑器插件，配置本地 .NET 桥接进程至 Claude Code / Cursor…` |
| 14 | [**phaserjs/phaser-game-agent**](https://github.com/phaserjs/phaser-game-agent) | Web / HTML5 游戏 MCP & Skills | `Tool` | 强烈推荐 | ⭐ 11<br><sub>2026-07-01</sub> | Phaser 官方推出的 AI 游戏开发 CLI 与托管云沙盒 MCP 集成套件（@phaserjs/game-agent）。支持将本地主流 AI 编码 Agent 一键接入受管游戏开发沙盒，提供自动编译构建、无头浏览器运行校验、实时画面截图巡检与一键发布上线可玩 Web 游戏…<br><sub>💡 官方原厂端到端 Web 游戏 Agent 工作台桥接器；内置运行验证与画面截图能力，让 AI 从零生成可直接分享 URL 试玩的 Phaser 游戏。</sub> | `通过 npx @phaserjs/game-agent 初始化并将生成的远程 HTTP 或本地 stdio MCP 配置注入 Claude…` |
| 15 | [**enfp-dev-studio/blockbench-mcp**](https://github.com/enfp-dev-studio/blockbench-mcp) | 3D/2D 游戏资产管线 MCP | `MCP Server` | 前沿追踪 | ⭐ 34<br><sub>2026-11-25</sub> | 让 AI Agent 直接操控轻量级低多边形（Low-Poly）与体素 3D 建模工具 Blockbench 的 MCP Server。支持程序化生成几何块（Cuboids）、UV 纹理映射绘制、层级骨骼绑定（Rigging）与关键帧动画制作，输出 glTF 或通用低模格式。<br><sub>💡 填补复古 Low-Poly 3D、WebGL 小游戏与体素风游戏资产 AI 直控建模空白；几何体块结构天然契合 LLM 空间坐标推理优势。</sub> | `在 Blockbench 桌面端加载配套插件并启动本地 MCP Server 连接 Claude Code 或 Cursor。` |
| 16 | [**natepiano/bevy_brp_mcp**](https://github.com/natepiano/bevy_brp_mcp-ARCHIVED) | 沙盒与新兴原生引擎 MCP | `MCP Server` | 前沿追踪 | ⭐ 1<br><sub>2025-06-27</sub> | 基于 Rust 数据驱动游戏引擎 Bevy 官方内置远程协议（Bevy Remote Protocol, BRP）打造的 MCP Server。允许 Claude Code、Cursor 等 AI 助手直接连接运行中的 Bevy 应用程序，实时查询、生成与动态修改 ECS（实体…<br><sub>💡 充分利用 Bevy 0.15+ 原生内置的 Bevy Remote Protocol JSON-RPC 接口，零侵入实现 AI 对运行态 Rust ECS 世界数据的毫秒级检视与热调优。</sub> | `通过 cargo install bevy_brp_mcp 安装，在 Bevy 游戏代码中添加 RemotePlugin 与 Remote…` |
| 17 | [**diivi/aseprite-mcp**](https://github.com/diivi/aseprite-mcp) | 3D/2D 游戏资产管线 MCP | `MCP Server` | 进阶扩展 | ⭐ 1.31k<br><sub>2026-12-21</sub> | 专为 2D 像素游戏开发者打造的 Aseprite MCP Server。将大语言模型与像素画工业标准软件 Aseprite 桥接，支持通过工具调用创建画布、管理图层与调色板、程序化绘制像素图形与逐帧动画，并一键导出供 Godot、Phaser、Unity 使用的 Sprite…<br><sub>💡 打通 2D 独立游戏像素美术全自动生产闭环；支持按精确调色板像素级绘图并直接导出游戏引擎可用的序列帧图集与元数据。</sub> | `本地需安装 Aseprite 可执行程序，克隆或通过 Python uv 配置 diivi/aseprite-mcp 并传入 ASEPRI…` |
| 18 | [**ChiR24/Unreal_mcp (EngineWire)**](https://github.com/ChiR24/Unreal_mcp) | Unreal Engine MCP | `MCP Server` | 进阶扩展 | ⭐ 1.19k<br><sub>2026-12-29</sub> | 代号 EngineWire 的全能型开源 Unreal Engine MCP Server 与编辑器插件，广泛兼容 UE 5.0 至最新 5.x 版本。将关卡场景、蓝图系统、材质编辑器、骨骼动画与项目自动化构建管线统一暴露给外部 MCP 编程智能体。<br><sub>💡 超宽版本跨度兼容（UE 5.0 至最新 5.x 分支）；罕见地将材质节点、动画系统与工程打包构建工具统一纳入同一套 MCP 接口。</sub> | `安装 EngineWire UE 编辑器插件并在本地配置对应 MCP Server 终端命令即可连接 Claude Code 或 Curs…` |
| 19 | [**tugcantopaloglu/godot-mcp**](https://github.com/tugcantopaloglu/godot-mcp) | Godot Engine MCP | `MCP Server` | 进阶扩展 | ⭐ 584<br><sub>2026-12-11</sub> | 面向 Godot 4.x 全栈自主游戏开发的大规模扩展版 MCP Server。提供超过 150 个细分专用工具，全面覆盖 2D/3D 物理刚体与关节、TileMap 铺设、AnimationTree 动画状态机、Shader 参数、寻路导航、音频总线及运行态实时调试。<br><sub>💡 超大规模工具覆盖（150+ Tools）；内置基于 TCP 的 McpInteractionServer Autoload 支持游戏运行态实时指令执行（game_eval）与虚拟按键输入模…</sub> | `克隆仓库编译或按文档配置 MCP 客户端，并在 Godot 4 项目中挂载配套交互插件/Autoload 即可开启编辑器与运行态双通道操控。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 游戏引擎官方原生内置 MCP 标配化：继 Roblox Studio、Phaser Editor v5 与 PlayCanvas 官方推出原生 MCP 后，追踪 Unity Editor、Godot 官方核心仓库与 Epic Unreal Engine 原生内置官方 MCP Host/Server 的路线图。
- [ ] 高 Token 效率的场景图查询 DSL（如 RQL）：针对大型 3D 关卡动辄数万节点易撑爆上下文窗口的痛点，追踪类似 IvanMurzak/Unity-MCP 中 Resource Query Language 的紧凑场景检索与局部 Diff 协议标准化。
- [ ] 多模态视觉闭环自动试玩（VLM Live Playtesting）：从当前的静态视口截图（Screenshot Tool）升级为低延迟视频流采样 + 自动化输入模拟（Input Simulation），让 AI Agent 能自主测试跳跃手感、碰撞穿模与帧率掉帧。
- [ ] 可视化节点图（Blueprint / Shader Graph）双向语义编译：追踪 UE5 蓝图、材质节点与 Godot/Unity Shader Graph 的高可靠文本序列化表示，彻底解决大模型直接操作二进制资产易损坏的问题。
- [ ] 跨 DCC 与游戏引擎的多 MCP 协同管线（Blender/Aseprite -> Engine）：关注在单一 Claude Code / Antigravity 会话中同时挂载建模、像素画、音效生成与游戏引擎 MCP 的自动化资产导入、骨骼重定向与 Prefab 组装工作流。
- [ ] 打包后运行态（Runtime / Standalone Build）AI 接入架构：追踪将 MCP 桥接层编译进开发版游戏包体以支持实时联机压测、动态数值平衡调优及智能 QA 机器人的前沿实践。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
