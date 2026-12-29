# 01. Godot 开源游戏引擎生态、核心插件与着色器库

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=godot-engine-ecosystem) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖一人独立游戏（Solo Indie）首选开源引擎 Godot 4.x 核心底座、着色器资产平台及高成熟度开源插件矩阵，涵盖叙事对话（Dialogic 2 / Dialogue Manager）、智能相机与输入（Phantom Camera / G.U.I.D.E）、行为树与状态机 AI（LimboAI / Beehave）、3D/2D 世界构建（Terrain3D / ProtonScatter / SmartShape2D）、自动化测试（GdUnit4 / GUT）、Steam 商业化集成与 MCP AI 协同工具链。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **197,247** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、引擎底座跃迁：一人独立游戏首选架构
依托 MIT 零版税开源协议、百兆级轻量编辑器与高内聚的“节点与场景树”组合哲学，Godot Engine 已成为一人独立开发者（Solo Indie）的首选底座。在 Godot 4.4 至 4.6 演进周期中，引擎完成了 3D 工业管线的关键质变：**Jolt Physics** 由社区插件正式转正为 4.6 默认 3D 物理引擎；**Shader Baker** 预编译大幅消除着色器卡顿；模板缓冲（Stencil Buffer）、重构版逆向动力学（IK）与屏幕空间反射（SSR）显著拉升了画面上限。配合 **GDScript** 极速原型迭代与 **GDExtension**（C++/Rust/C#）原生高性能扩展，单兵开发者得以兼顾敏捷验证与底层算力。

### 二、核心插件与着色器选型矩阵
Godot 保持内核精简，通过高成熟度开源插件构建“乐高式”生产管线：
- **叙事与镜头输入**：重演出视觉小说与 RPG 首选内置角色与时间轴工作流的 **Dialogic 2**，轻量文本驱动分支对话推荐 **Dialogue Manager**；镜头调度标配类 Cinemachine 的 **Phantom Camera**，辅以 **G.U.I.D.E** 实现跨键鼠手柄的上下文输入映射。
- **游戏 AI 决策层**：纯 GDScript 场景节点流推荐 **Beehave**；追求 C++ 原生性能、黑板系统与“行为树+状态机”混合编排首选 **LimboAI**，角色复合动作控制可搭配 **Godot State Charts**。
- **世界构建与着色器**：2D 矢量地形依赖 **SmartShape2D**，3D 开放地形采用 **Terrain3D** 配合 **ProtonScatter** 程序化散布，再接入 **Godot Shaders** 平台的开源 CanvasItem/Spatial 着色器即可快速成型独特美术风格。

### 三、自动化测试、商业发行与 AI 协同
商业化交付阶段，**GdUnit4** 与 **GUT** 提供场景级自动化测试与无头 CI 管线；**GodotSteam** 无缝衔接 Steamworks 成就、云存档与 P2P 联机；而 **godot-mcp** 等 MCP Server 已支持 AI 智能体直接读写场景树与捕获调试日志，重塑一人游戏研发效率边界。

## ⚡ 实操落地路线

1. 底座初始化与 AI 协同挂载：选用 Godot 4.6+ 稳定版（默认启用 Jolt 3D 物理与 UID 资源追踪），接入 godot-mcp 打通 AI 编码助手对场景树与控制台日志的双向感知。
2. 操控手感与核心循环原型化：引入 G.U.I.D.E 构建跨键鼠与手柄的上下文输入映射，搭配 Phantom Camera 调优镜头跟随阻尼、转场插值与震动反馈，快速打磨可玩最小闭环（MVP）。
3. AI 决策与叙事系统装配：使用 Godot State Charts 管控主角复合动作状态，按复杂度选用 Beehave 或 LimboAI 搭建敌人行为树，并依据品类接入 Dialogic 2（重演出）或 Dialogue Manager（轻分支）驱动剧情交互。
4. 关卡构建与风格化着色器打磨：2D 项目利用 SmartShape2D 绘制矢量地形，3D 项目通过 Terrain3D 与 ProtonScatter 构建自然地貌，并从 Godot Shaders 与 GDQuest 着色器库引入风格化材质与后处理滤镜。
5. 自动化回归与 Steam 商业化交付：通过 GdUnit4 编写核心数值与 SceneRunner 场景回归测试接入 GitHub Actions 无头 CI，最后集成 GodotSteam 打通成就、云存档与 Steam Deck 手柄兼容认证后打包发布。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    Core["Godot 4.x 核心引擎 (GDScript / C# / Jolt Physics)"] --> Ext["GDExtension 原生扩展层 (C++ / godot-rust)"]
    Core --> Gameplay["核心玩法与交互系统"]
    Core --> World["视觉渲染与关卡构建"]
    Core --> Eng["工程质量、发行与 AI 协同"]
    Gameplay --> Cam["镜头与输入: Phantom Camera / G.U.I.D.E"]
    Gameplay --> Narrative["叙事对话: Dialogic 2 / Dialogue Manager"]
    Gameplay --> AI["游戏 AI: LimboAI / Beehave / State Charts"]
    Gameplay --> VScript["可视化逻辑: Orchestrator"]
    World --> Shaders["着色器生态: Godot Shaders / GDQuest Shaders"]
    World --> Level2D["2D 关卡造型: SmartShape2D"]
    World --> Level3D["3D 世界构建: Terrain3D / ProtonScatter"]
    Eng --> Test["自动化测试与 CI: GdUnit4 / GUT"]
    Eng --> Steam["商业化发行: GodotSteam (Steamworks SDK)"]
    Eng --> MCP["AI 智能体协同: godot-mcp (MCP Server)"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Godot Engine**](https://github.com/godotengine/godot) | 引擎核心与生态导航 | `Game Engine` | 必看核心 | ⭐ 123.1k<br><sub>2026-12-27</sub> | 全球增长最快的跨平台 2D 与 3D 开源游戏引擎，凭借直观的节点与场景树架构、极速原型迭代能力及无任何商业分成条款，成为一人独立游戏开发者与中小型工作室的首选研发底座。<br><sub>💡 MIT 协议零版税开源；百兆级轻量单文件启动；2D 与 3D 独立渲染管线；4.4~4.6 版本已原生吸纳 Jolt Physics 为默认 3D 物理引擎，并新增 Shader Bake…</sub> | `从官网 godotengine.org、Steam 或 GitHub Releases 直接下载免安装可执行文件，支持 GDScript、…` |
| 2 | [**Awesome Godot**](https://github.com/Calinou/awesome-godot) | 引擎核心与生态导航 | `Awesome List` | 必看核心 | ⭐ 11.2k<br><sub>2026-11-09</sub> | 官方维护的 Godot 开源生态权威精选清单，系统汇集了经过社区验证的开源游戏案例、核心编辑器插件、模块扩展、着色器方案与学习指南，是技术选型的第一站。<br><sub>💡 由 Godot 官方组织托管维护；严格要求收录自由/开源许可（FOSS）资源；按 2D/3D 游戏、插件、脚本、着色器、主题、CI 工具及 Godot 3/4 版本兼容性进行系统分层归档。</sub> | `直接在线按分类检索，确认对应插件支持的 Godot 主版本（4.x）后，通过 GitHub 或编辑器内置 AssetLib 安装。` |
| 3 | [**Dialogic 2**](https://github.com/dialogic-godot/dialogic) | 叙事对话与视觉小说 | `GitHub Repo` | 必看核心 | ⭐ 6.28k<br><sub>2026-12-19</sub> | Godot 生态最具代表性的全功能视觉小说与角色对话系统插件，为独立开发者提供开箱即用的剧情演出、角色立绘调度、分支叙事与存档管理一站式工作流。<br><sub>💡 专为 Godot 4 重构的 Dialogic 2 架构；内置可视化时间轴与纯文本双模编辑器、角色多表情立绘插槽、分支选项、变量状态读写、语音同步、自动存档集成与高度可定制的对话框样式主题。</sub> | `下载 Release 包或通过 Godot AssetLib 将 `addons/dialogic` 放入项目并启用插件，在顶部专属 Di…` |
| 4 | [**Phantom Camera**](https://github.com/ramokz/phantom-camera) | 相机控制与输入管理 | `GitHub Repo` | 必看核心 | ⭐ 3.75k<br><sub>2026-12-06</sub> | Godot 4 标杆级动态虚拟相机系统插件，将复杂的跟随阻尼、多目标同屏缩放、过场机位平滑切镜与震动反馈封装为声明式节点，大幅提升游戏手感与电影化镜头表现力。<br><sub>💡 深度借鉴 Unity Cinemachine 设计理念；同时支持 2D (`Camera2D`) 与 3D (`Camera3D`)；提供基于优先级的平滑机位插值过渡（Tweening）、…</sub> | `通过 AssetLib 安装 `addons/phantom_camera` 并启用插件，在原生 Camera 节点下挂载 `Phanto…` |
| 5 | [**Beehave**](https://github.com/bitbrain/beehave) | 游戏 AI、行为树与状态机 | `GitHub Repo` | 必看核心 | ⭐ 3.36k<br><sub>2026-09-20</sub> | 轻量直观的纯 GDScript 行为树 AI 框架，完美契合 Godot 原生“一切皆节点”的场景树直觉，让独立开发者无需学习外部 DSL 即可构建模块化且可实时可视化调试的 NPC 行为逻辑。<br><sub>💡 纯 GDScript 编写，零外部二进制编译依赖，全平台导出无忧；直接复用 Godot 原生场景树节点构建行为树（Selector、Sequence、Decorator、Action/Co…</sub> | `从 AssetLib 安装 `addons/beehave`，在 AI 角色下添加 `BeehaveTree` 节点，并以子节点层级组合条…` |
| 6 | [**LimboAI**](https://github.com/limbonaut/limboai) | 游戏 AI、行为树与状态机 | `GitHub Repo` | 必看核心 | ⭐ 3.25k<br><sub>2026-12-21</sub> | 面向 Godot 4 的高性能 C++ 行为树与状态机混合 AI 框架，兼顾大规模单位同屏寻路决策的原生算力与专属可视化编辑调试体验，是复杂动作游戏与策略游戏 AI 的旗舰方案。<br><sub>💡 底层基于 C++ (GDExtension / Engine Module) 实现超高执行性能，上层全面支持使用 GDScript 编写自定义 Task 与 State；创新融合行为树（B…</sub> | `从 GitHub Releases 或 AssetLib 下载预编译 GDExtension 插件包解压至 `addons/limboai…` |
| 7 | [**GdUnit4**](https://github.com/godot-gdunit-labs/gdUnit4) | 自动化测试与工程质量 | `Tool` | 必看核心 | ⭐ 1.36k<br><sub>2026-12-28</sub> | 专为 Godot 4 打造的现代化嵌入式单元测试与场景端到端（E2E）测试框架，为独立游戏长线迭代中的核心战斗数值、存档兼容性与 UI 交互重构提供坚实工程护栏。<br><sub>💡 同时支持 GDScript 与 C# (`GdUnit4Net`) 测试用例编写；深度嵌入 Godot 4 编辑器的测试检查器面板；提供强大的 `SceneRunner` 模拟真实帧循环、…</sub> | `从 AssetLib 安装 `addons/gdUnit4` 并启用插件，右键任意脚本即可一键生成对应测试套件，或在命令行无头模式执行 C…` |
| 8 | [**Godot Shaders**](https://godotshaders.com/) | 着色器库与视觉特效 | `Platform` | 必看核心 | —<br><sub>活跃运营 (CC0 / MIT 为主)</sub> | Godot 生态规模最大的社区驱动着色器共享平台，提供水体、卡通渲染（Toon/Cel Shading）、CRT 复古滤镜、溶解描边、全息投影等即插即用的免费着色器资产。<br><sub>💡 收录数千款针对 Godot 着色器语言（类 GLSL ES 3.0）编写的 Spatial (3D)、CanvasItem (2D)、Sky、Fog 与 Particles 特效；提供实时…</sub> | `访问网站检索特效并复制 `.gdshader` 代码至项目材质，或在编辑器中配合 Shader Library 插件一键拉取安装。` |
| 9 | [**Terrain3D**](https://github.com/TokisanGames/Terrain3D) | 3D 地形、物理与关卡构建 | `GitHub Repo` | 强烈推荐 | ⭐ 5.75k<br><sub>2026-12-28</sub> | Godot 4 生产级高性能可编辑 3D 大地形系统，弥补了引擎核心不含原生地形编辑器的空白，让一人或小团队也能流畅搭建高帧率开放世界与自然地貌场景。<br><sub>💡 采用 C++ GDExtension 编写；基于类似《巫师 3》的 GPU 几何裁剪贴图（Geometric Clipmaps）架构，支持最高 10 级 LOD 与 65.5km × 65…</sub> | `下载预编译 GDExtension 包解压至 `addons/terrain_3d` 并启用插件，在 3D 场景中添加 `Terrain3…` |
| 10 | [**GDQuest Godot Shaders**](https://github.com/gdquest-demos/godot-shaders) | 着色器库与视觉特效 | `GitHub Repo` | 强烈推荐 | ⭐ 4.28k<br><sub>2026-11-19</sub> | 知名开源游戏教育团队 GDQuest 出品的着色器代码库与可玩演示合集，兼具高品质视觉特效复用价值与系统的 Godot 着色器编程教学参考意义。<br><sub>💡 包含丰富的 2D 与 3D 生产级着色器及完整可交互演示场景（Demo Scenes），代码注释详尽，涵盖次表面散射、风吹植被、水面折射、像素化与屏幕后处理管线。</sub> | `克隆仓库并用 Godot 编辑器直接打开项目运行交互式演示场景，按需提取 `.gdshader` 与材质资源至自有工程。` |
| 11 | [**Godot Dialogue Manager**](https://github.com/nathanhoad/godot_dialogue_manager) | 叙事对话与视觉小说 | `GitHub Repo` | 强烈推荐 | ⭐ 4.07k<br><sub>2026-12-29</sub> | 轻量高效的非线性文本驱动对话管理插件，专注于解耦叙事脚本与游戏自定义 UI，极度契合 RPG、冒险解谜及需要高频读写游戏状态的叙事驱动型独立游戏。<br><sub>💡 采用极简清晰的缩进脚本语法编写非线性分支对话；支持直接调用游戏内 GDScript/C# 状态与方法、导出 CSV/PO 国际化多语言翻译表，并提供一键测试气球对话框（Balloon UI…</sub> | `通过 Godot AssetLib 安装 `Dialogue Manager` 并启用插件，创建 `.dialogue` 资源文件并在代码…` |
| 12 | [**GodotSteam**](https://github.com/GodotSteam/GodotSteam) | 跨语言绑定、商业发行与 AI 协同 | `SDK/Library` | 强烈推荐 | ⭐ 3.78k<br><sub>2026-11-08</sub> | 独立游戏上架 Steam 平台的事实标准商业化集成方案，打通了从成就解锁、创意工坊 Mod 生态到基于 Steam 中继网络的零服务器成本多人联机全链路。<br><sub>💡 完整封装 Valve Steamworks SDK 接口；同时提供免编译 GDExtension 插件版与深度集成预编译引擎模板版；全面覆盖 Steam 成就、统计排行榜、云存档、创意工坊…</sub> | `优先推荐使用 GDExtension 版本放入项目 `addons/godotsteam` 目录，配置 `steam_appid.txt`…` |
| 13 | [**ProtonScatter**](https://github.com/HungryProton/scatter) | 3D 地形、物理与关卡构建 | `Tool` | 强烈推荐 | ⭐ 3.07k<br><sub>2026-09-27</sub> | 非破坏性 3D 场景物件与植被程序化散布插件，通过直观的修改器堆栈与 GPU MultiMesh 合批技术，帮助独立开发者在数分钟内完成高细节自然场景填充且不牺牲帧率。<br><sub>💡 采用类似 Blender 修改器堆栈（Modifier Stack）的非破坏性程序化工作流；支持沿闭合曲线与多边形区域随机散布树木、岩石、草丛与建筑构件，具备物理投射贴合地面、碰撞排斥防穿…</sub> | `通过 AssetLib 安装 `addons/proton_scatter` 并启用插件，添加 `ProtonScatter` 与 `Sc…` |
| 14 | [**GUT (Godot Unit Test)**](https://github.com/bitwes/Gut) | 自动化测试与工程质量 | `Tool` | 强烈推荐 | ⭐ 2.83k<br><sub>2026-08-18</sub> | 成熟稳健的 Godot 单元测试与 TDD 工具，以简洁的测试语法和精准的孤儿节点泄漏排查能力广受好评，适合对游戏背包数据层、状态机逻辑与工具插件进行自动化验证。<br><sub>💡 Godot 社区历史最悠久、生态采用率极高的测试框架；提供丰富的断言库、Double/Stub/Spy 替身模拟、参数化测试、孤儿节点内存泄漏检测（Orphan Node Detectio…</sub> | `通过 AssetLib 安装 `addons/gut`，在编辑器底部 GUT 面板运行测试脚本，或通过 `godot --headless…` |
| 15 | [**SmartShape2D**](https://github.com/SirRamEsq/SmartShape2D) | 2D 关卡造型与可视化脚本 | `Tool` | 强烈推荐 | ⭐ 1.77k<br><sub>2026-08-07</sub> | 2D 横版平台跳跃与俯视角游戏必备的矢量有机地形构建神器，彻底告别繁琐的手动异形瓦片拼接，让一人开发者以极高效率绘制出富有手绘曲线美感的 2D 关卡。<br><sub>💡 类似《雷曼：传奇》与 Unity SpriteShape 的矢量多边形地形绘制工具；在视口中拖拽贝塞尔控制点即可自动沿法线方向拼接顶部草皮、侧面岩壁、转角过渡贴图与中心填充纹理，并自动同步…</sub> | `通过 AssetLib 安装 `addons/rmsmartshape` 并启用插件，配置边角材质规则资源（Shape Material）…` |
| 16 | [**Godot State Charts**](https://github.com/derkork/godot-statecharts) | 游戏 AI、行为树与状态机 | `GitHub Repo` | 强烈推荐 | ⭐ 1.64k<br><sub>2026-06-26</sub> | 专为消除传统有限状态机“状态爆炸”而生的层级与并行状态图插件，特别适合管控横版动作游戏复杂角色连招、移动并发状态、Boss 阶段转换及 UI 交互流。<br><sub>💡 基于 Harel Statecharts 理论；原生支持复合嵌套状态（Compound States）、并行正交状态（Parallel States，如“边跑边瞄准射击”）、历史状态恢复（…</sub> | `通过 AssetLib 安装 `addons/godot_state_charts`，在角色节点树中组合 `StateChart`、`Co…` |
| 17 | [**G.U.I.D.E (Godot Unified Input Detection Engine)**](https://github.com/godotneers/G.U.I.D.E) | 相机控制与输入管理 | `GitHub Repo` | 强烈推荐 | ⭐ 446<br><sub>2026-12-23</sub> | 现代化统一输入检测与上下文映射插件，彻底解决原生 InputMap 在菜单/驾驶/战斗多模态切换、跨平台手柄键位图标适配与玩家自定义改键时的工程痛点。<br><sub>💡 灵感源自 Unreal Enhanced Input；以 Godot Resource 定义输入动作与上下文（Mapping Contexts），原生支持组合键、长按蓄力（Hold）、双击…</sub> | `通过 AssetLib 安装 `addons/guide` 并启用插件，创建 `GUIDEMappingContext` 与 `GUIDE…` |
| 18 | [**Godot MCP Server (Coding-Solo)**](https://github.com/Coding-Solo/godot-mcp) | 跨语言绑定、商业发行与 AI 协同 | `MCP Server` | 前沿追踪 | ⭐ 7.43k<br><sub>2026-04-16</sub> | 连接大语言模型智能体与 Godot 4 编辑器的核心 MCP 服务端，突破纯代码补全局限，让 AI 能够直接感知并操控场景树结构、验证游戏运行日志并协助一人开发者自动化装配关卡。<br><sub>💡 基于 Model Context Protocol (MCP) 标准协议桥接 AI 编程助手（Claude Code、Cursor、Windsurf、Cline）与本地 Godot 4 引…</sub> | `克隆仓库执行 `npm install && npm run build`，在 AI 客户端的 `mcpServers` 配置中指向编译产…` |
| 19 | [**godot-rust (gdext)**](https://github.com/godot-rust/gdext) | 跨语言绑定、商业发行与 AI 协同 | `SDK/Library` | 进阶扩展 | ⭐ 5.54k<br><sub>2026-12-28</sub> | Godot 4 官方社区级的 Rust 语言绑定库，适用于将重度程序化地图生成、高并发弹幕结算、确定性帧同步模拟等算力瓶颈模块下沉至 Rust 原生代码执行。<br><sub>💡 基于 Godot 4 GDExtension C API 构建的符合人体工学的安全 Rust 绑定；通过过程宏 `#[derive(GodotClass)]` 与 `#[func]` 极简…</sub> | `在 Rust Cargo 项目中添加 `godot` crate 依赖并编译为 `cdylib` 动态库，通过项目内 `.gdextens…` |
| 20 | [**Godot Jolt**](https://github.com/godot-jolt/godot-jolt) | 3D 地形、物理与关卡构建 | `SDK/Library` | 进阶扩展 | ⭐ 2.62k<br><sub>2026-03-16</sub> | 将工业级 Jolt 3D 物理引擎引入 Godot 4 的里程碑级扩展项目，彻底扭转了早期 GodotPhysics 在复杂 3D 碰撞与刚体模拟上的短板，并成功推动了引擎官方物理底座的代际升级。<br><sub>💡 封装业界顶尖的 Jolt Physics 引擎（《地平线：西之绝境》同款物理内核）；无缝对接 Godot 原生 `RigidBody3D` / `CharacterBody3D` 节点体系…</sub> | `在 Godot 4.4/4.5 中可直接在项目设置切换内置 Jolt Physics 后端，4.6+ 新建项目已默认启用；Godot 4.…` |
| 21 | [**Orchestrator**](https://github.com/CraterCrash/godot-orchestrator) | 2D 关卡造型与可视化脚本 | `Tool` | 进阶扩展 | ⭐ 1.70k<br><sub>2026-12-23</sub> | 填补 Godot 4 移除官方旧版 VisualScript 后空白的新一代节点图可视化编程扩展，赋能美术主导的独立创作者与关卡策划通过连线流程图快速编写交互机关与技能逻辑。<br><sub>💡 采用 C++ GDExtension 构建的高性能可视化蓝图脚本系统（类似 Unreal Blueprints）；内置数百个流程控制、数学运算、信号监听、场景实例化与对话分支节点，并可与…</sub> | `从 GitHub Releases 或 AssetLib 下载安装 `addons/orchestrator`，可直接创建 `.os` 可…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] LibGodot 嵌入式引擎形态：Godot 4.6 引入的 LibGodot 支持将引擎作为原生库嵌入宿主应用与自定义工业软件，持续追踪其在跨端混合应用与专业编辑器工具链中的落地。
- [ ] 官方新一代 Godot Asset Store 商业化闭环：追踪官方新资产商店从免费开源插件库（Asset Library）向支持付费商用资产、自动版本兼容校验与一键依赖管理的生态升级。
- [ ] MCP 驱动的 AI 场景编排与实时调优：关注 godot-mcp 等 MCP Server 与多模态编码 Agent 的深度融合，实现从场景树（.tscn）构建、着色器实时预览到报错自修复的闭环开发。
- [ ] 渲染管线现代化（Shader Baker、Stencil Buffer 与 WebGPU）：追踪预编译着色器烘焙在移动端与主机端的启动提速表现，以及 WebGPU 后端成熟后对网页端 3D 独立游戏分发的破局。
- [ ] GDExtension 多语言高性能生态扩张：关注 godot-rust (gdext)、SwiftGodot 与 C++ GDExtension 在零引擎重编译前提下承接大规模体素计算、流体模拟与复杂 ECS 系统的工程实践。
- [ ] Jolt Physics 转正后的 3D 物理与角色动画管线：随着 Jolt 成为 Godot 4.6 默认 3D 物理后端并配合全新重构的逆向动力学（IK）框架，追踪中小团队在硬核 3D 动作与物理沙盒品类上的商业突破。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
