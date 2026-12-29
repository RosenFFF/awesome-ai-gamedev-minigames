# 08. 关卡瓦片地图编辑器 (LDtk/Tiled)、波函数坍缩与程序化生成

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=level-editors-tilemaps) · [📥 待补充留空区](../BACKLOG.md)

> 覆盖现代 2D/3D 关卡瓦片编辑器（LDtk、Tiled、TrenchBroom）、跨引擎自动化导入管线、波函数坍缩（WFC / DeBroglie / MarkovJunior）约束求解、高性能分形噪声（FastNoiseLite / FastNoise2）、图语法地牢生成（Edgar）及动态分支叙事引擎（Ink / Yarn Spinner）的完整开源生态图谱。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **86,193** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 核心架构演进：从静态铺砖到“手工模板 + 算法涌现”的混合关卡工程

在现代独立游戏与商业重度游戏研发中，打造“高重玩度（Infinite Replayability）”且兼具精妙设计感的游戏世界，早已告别了纯粹依靠随机数的粗糙迷宫，演进为**现代瓦片编辑器、约束求解算法、多维程序化噪声与动态叙事状态机**深度协同的混合式内容管线（Hybrid PCG Pipeline）。

#### 1. 现代关卡编辑器的范式跃迁
传统 2D 关卡搭建以通用工业标准 **Tiled** 为基石，凭借正交、等距（2.5D）、六边形网格与 `.tmx` 开放生态覆盖全引擎；而《死亡细胞》主创开源的 **LDtk** 则定义了新一代工作流——设计师只需在逻辑碰撞网格（IntGrid）上涂抹地形语义，**Auto-layers 自动图层规则**即可实时渲染边缘转角、阴影与装饰瓦片，配合强类型实体与世界拓扑视图，将关卡迭代效率提升数倍。在 3D 复古与白盒原型领域，**TrenchBroom** 则将凸多面体画刷（CSG Brush）工作流推向极致。

#### 2. 波函数坍缩（WFC）、图语法与高性能噪声的分层协同
单一算法难以兼顾宏观可通关性与微观视觉丰富度，成熟商业项目普遍采用**三层生成架构**：
- **宏观拓扑层（Graph Grammar）**：以 **Edgar** 为代表，用有向图定义起始房、钥匙房、Boss 房与捷径回路，从拓扑结构上 100% 保证核心心流节奏与可通关性。
- **中观结构层（WFC 与概率重写）**：以 **WaveFunctionCollapse**、支持完整回溯与全局路径约束的 **DeBroglie** 及概率重写语言 **MarkovJunior** 为核心，根据局部邻接约束将手工预制块无缝拼接为千变万化的局部结构。
- **微观地貌层（SIMD 噪声场）**：利用单文件跨语言的 **FastNoiseLite** 或 SIMD 向量化加速节点图 **FastNoise2**，叠加 OpenSimplex2、Voronoi 与域扭曲（Domain Warp），辅以 **mapgen4** 的水文气候仿真，赋予生物群系自然的连续过渡。

#### 3. 空间生成与涌现式叙事（Narrative Scripting）的闭环
无限生成的空间若缺乏故事锚点极易沦为机械重复。以 **Ink** 与 **Yarn Spinner** 为代表的纯文本叙事引擎，通过状态变量、条件分支（Storylets）与事件标签，能与 LDtk/Edgar 生成的房间元数据动态绑定，在随机地牢中精准触发契合当前世界状态的 NPC 奇遇与多语言对话，真正实现空间拓扑与动态叙事的双重无限重玩。

## ⚡ 实操落地路线

1. 步骤 1：建立房间模板与自动铺砖规范 —— 使用 LDtk 或 Tiled 制作手工精雕的房间块（Room Chunks），配置 IntGrid 逻辑碰撞层、Auto-layers 边缘装饰规则以及门连接点与敌人/宝箱刷新锚点（Entity Anchors）。
2. 步骤 2：规划宏观关卡拓扑与生物群系场 —— 利用 Edgar 定义关卡任务有向图（出生房 -> 战斗分支 -> 钥匙房 -> 锁定大门 -> Boss 房），并结合 FastNoiseLite / FastNoise2 生成连续的环境密度、湿度与群系过渡掩码。
3. 步骤 3：执行波函数坍缩（WFC）与连通性约束求解 —— 在需要高度随机变化的过渡区域或建筑内部，调用 DeBroglie 或 MarkovJunior 根据瓦片邻接约束与非局部路径连通约束合成局部地图，确保不存在死胡同封堵。
4. 步骤 4：接入自动化引擎导入管线 —— 通过 LDtkToUnity、SuperTiled2Unity 或 bevy_ecs_ldtk 将静态模板与动态求解网格批量组装为原生引擎 Tilemap、复合碰撞体网格（Composite Collider）及 ECS/Prefab 实体。
5. 步骤 5：挂载动态叙事片段（Storylets）与可玩性校验 —— 将 Ink 或 Yarn Spinner 编译的叙事脚本与房间语义标签绑定，根据玩家历史状态动态注入 NPC 对话与奇遇事件，并通过自动化寻路探针（A* / FOV）完成通关路径终检。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Design["1. 手工资产与叙事构建"]
        A["LDtk / Tiled 房间模板与自动图层"]
        B["Ink / Yarn Spinner 分支叙事脚本"]
    end
    subgraph Macro["2. 宏观拓扑与连续噪声场"]
        C["Edgar 图语法与房间连通拓扑"]
        D["FastNoiseLite / FastNoise2 分形噪声"]
    end
    subgraph Solver["3. 局部约束求解与地块合成"]
        E["WFC / DeBroglie / MarkovJunior 坍缩求解"]
    end
    subgraph Engine["4. 引擎导入与运行时涌现"]
        F["Unity / Godot / Bevy 自动化导入管线"]
        G["高重玩度关卡 (可通关空间 + 动态奇遇)"]
    end
    A --> C
    A --> E
    D --> C
    C --> E
    E --> F
    B --> F
    F --> G
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**WaveFunctionCollapse (WFC)**](https://github.com/mxgmn/WaveFunctionCollapse) | 波函数坍缩与约束求解 | `GitHub Repo` | 必看核心 | ⭐ 25.7k<br><sub>2026-10-15</sub> | 引爆现代游戏程序化内容生成（PCG）浪潮的殿堂级开源仓库，受量子力学叠加态与局部约束传播启发，仅凭极少量示例图或邻接表即可合成局部风格高度自洽的无限瓦片地图与纹理。<br><sub>💡 提供 Overlapping Model（从单张像素示例图自动提取 N×N 局部模式）与 Simple Tiled Model（基于显式瓦片邻接与旋转对称规则拼接）双引擎；采用最小香农熵（…</sub> | `克隆仓库后使用 `dotnet run` 直接运行 XML 配置的样本生成任务，或将其不到千行的核心 C# 约束传播算法移植至任意自定义引…` |
| 2 | [**Tiled Map Editor**](https://github.com/mapeditor/tiled) | 关卡与瓦片地图编辑器 | `Tool` | 必看核心 | ⭐ 13.2k<br><sub>2026-12-20</sub> | 游戏工业界最通用、生态最庞大的跨平台开源 2D 瓦片地图编辑器，经过十余年实战演进，支持复杂多图层对象编排、动画瓦片与全引擎导出格式。<br><sub>💡 全面支持正交、等距（Isometric 2.5D）、交错与六边形瓦片网格；内置 Automapping 自动映射规则与 Wang Tiles 地形平滑笔刷；支持无限大小地图（Infinit…</sub> | `通过 GitHub Releases、itch.io 或包管理器（winget/brew/flatpak）安装；导出 .tmx/.tsx…` |
| 3 | [**LDtk (Level Designer Toolkit)**](https://github.com/deepnight/ldtk) | 关卡与瓦片地图编辑器 | `Tool` | 必看核心 | ⭐ 5.24k<br><sub>2026-11-24</sub> | 《死亡细胞》(Dead Cells) 主创 Sébastien Benard 打造的现代开源 2D 关卡编辑器，以极致的 UX 交互效率、自动化图层渲染规则和结构化 JSON 数据管线彻底革新了 2D 独立游戏关卡工作流。<br><sub>💡 独创基于逻辑整数网格（IntGrid）的 Auto-layers 自动铺砖与转角修饰规则；内置银河恶魔城/开放世界多关卡世界视图（World Layout）；强类型实体属性与枚举校验；纯净…</sub> | `官网或 GitHub Releases 下载 Windows/macOS/Linux 安装包开箱即用；引擎端配合 LDtkToUnity、…` |
| 4 | [**Ink (Narrative Scripting Language)**](https://github.com/inkle/ink) | 叙事脚本与动态对话引擎 | `SDK/Library` | 必看核心 | ⭐ 5.20k<br><sub>2026-11-16</sub> | 互动叙事名厂 inkle（《80 Days》《Heaven's Vault》开发商）开源的工业级叙事脚本语言与流式文本引擎，擅长将成千上万条微叙事片段（Storylets）与程序化关卡状态动态编织成高重玩度的涌现式故事。<br><sub>💡 采用极简纯文本标记语法（Knots、Stitches、Weaves、Tunnels 与 Threads）处理超大规模非线性状态追踪与条件拼句；支持外部函数绑定与双向变量监听；搭配官方开源桌…</sub> | `编剧使用 Inky 撰写 `.ink` 脚本并导出 `.json`，程序端通过官方 `ink-unity-integration`、`in…` |
| 5 | [**FastNoiseLite**](https://github.com/Auburn/FastNoiseLite) | 程序化噪声与世界拓扑 | `SDK/Library` | 必看核心 | ⭐ 3.71k<br><sub>2026-10-17</sub> | 游戏开发领域最轻量、移植性最强的跨语言高性能程序化噪声库，是构建 2D/3D 连续地形高度图、洞穴密度场、温度湿度生物群系分布的标配基础设施。<br><sub>💡 单一源码文件零第三方依赖，官方同步维护 C++、C#、Rust、C、Java、JS/TS、HLSL/GLSL 着色器、Go、Zig、GDScript 等 15+ 语言实现；涵盖 OpenS…</sub> | `直接复制对应语言的单头文件/单源码文件（如 `FastNoiseLite.h` 或 `FastNoiseLite.cs`）进入工程，或通过…` |
| 6 | [**Yarn Spinner**](https://github.com/YarnSpinnerTool/YarnSpinner) | 叙事脚本与动态对话引擎 | `SDK/Library` | 必看核心 | ⭐ 2.91k<br><sub>2026-12-23</sub> | 诞生于《林中之夜》(Night in the Woods) 并广泛应用于《潜水员戴夫》《渔帆暗涌》(DREDGE) 等名作的开源对话脚本引擎，以编剧友好度、强类型校验与无缝多语言本地化管线著称。<br><sub>💡 类剧本式的 `.yarn` 纯文本语法极易上手且天然适配 Git 多人协作合并；官方 VS Code 扩展提供实时语法高亮、静态类型诊断与可视化对话节点关系图；内置业界标杆级自动 Line…</sub> | `在 VS Code 安装 Yarn Spinner 插件编写 `.yarn` 文件，通过官方 Unity Package、YarnSpin…` |
| 7 | [**MarkovJunior**](https://github.com/mxgmn/MarkovJunior) | 波函数坍缩与约束求解 | `GitHub Repo` | 强烈推荐 | ⭐ 8.70k<br><sub>2026-03-20</sub> | WFC 原作者 Maxim Gumin 研发的概率空间模式重写语言，将马尔可夫算法与波函数坍缩约束传播相结合，彻底突破纯局部 WFC 难以控制宏观拓扑与结构生长顺序的局限。<br><sub>💡 通过顺序与概率重写规则分阶段构造关卡（例如先生成骨架迷宫与寻路连通树，再嵌套 WFC 节点填充建筑细节）；支持 2D 像素网格与 3D 等距体素渲染输出；仓库内置超百个开箱即用的迷宫、城市…</sub> | `克隆仓库通过 .NET SDK (`dotnet run`) 执行 `models.xml` 中的概率重写程序，可作为独立关卡布局生成器输…` |
| 8 | [**TrenchBroom**](https://github.com/TrenchBroom/TrenchBroom) | 关卡与瓦片地图编辑器 | `Tool` | 强烈推荐 | ⭐ 2.96k<br><sub>2026-12-29</sub> | 现代跨平台开源 3D 画刷（CSG Brush-based）关卡编辑器，不仅是 Quake/idTech 复古 FPS 开发的绝对主力，更成为现代 Godot 与 Unity 独立开发者进行高速 3D 白盒关卡原型（Greyboxing）设计的秘密武器。<br><sub>💡 极致流畅的三维凸多面体画刷（Brush）切割、顶点编辑与 UV 纹理对齐；支持自定义 FGD 实体定义文件；结合 FuncGodot / Qodot 或 Unity 导入器可直接生成带自动…</sub> | `从 GitHub Releases 下载跨平台桌面端；导出标准 Quake .map 文本格式，在 Godot 中使用 FuncGodot…` |
| 9 | [**FastNoise2**](https://github.com/Auburn/FastNoise2) | 程序化噪声与世界拓扑 | `SDK/Library` | 强烈推荐 | ⭐ 1.72k<br><sub>2026-12-27</sub> | 基于现代 C++17 与全链路 SIMD 向量化指令集加速的模块化节点图程序化噪声引擎，专为大规模开放世界流式地形与高密度 3D 体素世界生成打造极致吞吐性能。<br><sub>💡 在运行时自动派发最优 CPU SIMD 指令集（AVX-512、AVX2、SSE4.1、ARM NEON、WASM SIMD）；采用无中间内存落盘的模块化节点图（Node Graph）流水…</sub> | `通过 CMake 编译集成至 C++17 引擎或使用官方 C# 绑定接入 Unity/Godot，在 NoiseTool 中调优地形公式后…` |
| 10 | [**mapgen4 (Red Blob Games)**](https://github.com/redblobgames/mapgen4) | 程序化噪声与世界拓扑 | `GitHub Repo` | 强烈推荐 | ⭐ 995<br><sub>2026-12-08</sub> | 游戏算法权威 Red Blob Games (Amit Patel) 开源的交互式程序化荒野大陆地图生成器，将手绘宏观地理意图与物理水文气候实时仿真融为一体，是世界生成算法的教科书级工程典范。<br><sub>💡 采用对偶 Delaunay 三角网与 Voronoi 多边形网格（Dual-Mesh）摆脱传统矩形网格伪影；实时仿真地形高度场、盛行风向阻挡、雨影效应、多级支流汇水盆地与生物群系着色；支持…</sub> | `克隆仓库通过 `npm install` 启动 WebGL 交互式地图工作台，或直接复用其模块化开源的 `dual-mesh` 与水文侵蚀…` |
| 11 | [**SuperTiled2Unity**](https://github.com/Seanba/SuperTiled2Unity) | 引擎导入与资产管线 | `SDK/Library` | 强烈推荐 | ⭐ 789<br><sub>2026-05-25</sub> | 连接 Tiled Map Editor 与 Unity 引擎的工业级开源导入插件，完美解决正交、等距与六边形地图在 Unity 中的渲染层级排序与复合碰撞网格构建痛点。<br><sub>💡 将 Tiled 图层、瓦片集与对象层无缝转换为原生 Unity Tilemap 预制体；支持多边形碰撞自动合并优化物理开销；支持通过 Custom Properties 自动挂载并配置自定…</sub> | `下载 .unitypackage 或通过 Git UPM 导入 Unity 工程，直接将 Tiled 的 .tmx 与 .tsx 资源保存…` |
| 12 | [**DeBroglie**](https://github.com/BorisTheBrave/DeBroglie) | 波函数坍缩与约束求解 | `SDK/Library` | 强烈推荐 | ⭐ 541<br><sub>2025-12-21</sub> | 面向商业游戏生产环境深度强化的 C# 波函数坍缩（WFC）算法库，补齐了原版 WFC 缺乏回溯容错与全局路径连通性保证的关键工程短板。<br><sub>💡 支持完整回溯（Backtracking）与冲突记忆机制，彻底解决复杂规则集下频繁坍缩失败重试的问题；原生支持非局部全局约束（Path 路径连通性约束、Count 瓦片数量限制、Mirror…</sub> | `通过 NuGet (`dotnet add package DeBroglie`) 引入 C#/.NET 或 Unity 工程（亦对应商业…` |
| 13 | [**LDtkToUnity**](https://github.com/Cammin/LDtkToUnity) | 引擎导入与资产管线 | `SDK/Library` | 强烈推荐 | ⭐ 431<br><sub>2026-12-28</sub> | Unity 生态中功能最完备的开源 LDtk 关卡自动化导入器，实现了从外部关卡编辑到 Unity Tilemap、碰撞体与实体 Prefab 实例化的零摩擦热更新管线。<br><sub>💡 基于 Unity 原生 ScriptedImporter 实现保存 .ldtk 文件即自动增量重导入；自动组装 TilemapCollider2D 与 CompositeCollider2…</sub> | `在 Unity Package Manager (UPM) 中通过 Git URL 或 OpenUPM (`com.cammin.ldtk…` |
| 14 | [**Edgar-DotNet (及 Edgar-Unity)**](https://github.com/OndrejNepozitek/Edgar-DotNet) | 程序化噪声与世界拓扑 | `SDK/Library` | 强烈推荐 | ⭐ 361<br><sub>2026-07-30</sub> | 基于图语法（Graph-based）的开源 2D 程序化地牢与类银河恶魔城关卡生成器，完美复刻《挺进地牢》(Enter the Gungeon) 与《死亡细胞》“手工房间关卡感 + 宏观结构随机重组”的工业级混合生成架构。<br><sub>💡 允许关卡策划用有向图精确定义房间逻辑拓扑（含非线性环路、锁钥依赖与隐藏分支）并用手工精心设计的房间瓦片模板填充节点；底层结合平面图分解与模拟退火算法自动求解无重叠紧凑空间排布。</sub> | `.NET 环境通过 NuGet 安装 `Edgar`，Unity 开发者可搭配同作者的 `OndrejNepozitek/Edgar-Un…` |
| 15 | [**gym-pcgrl**](https://github.com/amidos2006/gym-pcgrl) | AI 与强化学习关卡生成 | `Paper/Dataset` | 前沿追踪 | ⭐ 135<br><sub>2024-12-13</sub> | 纽约大学游戏创新实验室开源的强化学习程序化关卡生成（PCGRL）基准框架，将瓦片地图设计转化为序列决策马尔可夫过程，开创了“可解释、渐进式 AI 关卡协同设计”的学术与工程先河。<br><sub>💡 创新性地提出 Narrow（逐格扫描决策）、Turtle（海龟游走画笔）与 Wide（全局自由选格修改）三种动作空间表征；内置 Zelda、Sokoban（推箱子）、Binary 迷宫与…</sub> | `克隆仓库后通过 `pip install -e .` 安装 Python 环境，兼容标准强化学习训练库（如 Stable-Baseline…` |
| 16 | [**Azgaar's Fantasy Map Generator**](https://github.com/Azgaar/Fantasy-Map-Generator) | 程序化噪声与世界拓扑 | `Platform` | 进阶扩展 | ⭐ 6.33k<br><sub>2026-12-28</sub> | 功能极其宏大的开源 Web 奇幻世界地图与文明模拟生成平台，在物理地形之上完整构建了社会学、政治版图与城邦路网的程序化演化体系。<br><sub>💡 从板块高度场一路推导至洋流气温、生物群系、人口密度、国家政治疆域、宗教文化扩张、陆海贸易路线与军事编制；内置城镇微地图与纹章联动；支持导出分层 SVG、PNG、GeoJSON 及结构化世界…</sub> | `直接浏览器在线运行或克隆 GitHub 仓库本地离线部署，生成完整世界背景与地理图层数据后导出至开放世界 RPG、SLG 策略游戏或跑团工…` |
| 17 | [**Twine (twinejs)**](https://github.com/klembot/twinejs) | 叙事脚本与动态对话引擎 | `Tool` | 进阶扩展 | ⭐ 3.00k<br><sub>2026-12-06</sub> | 非线性互动叙事（Interactive Fiction）与游戏任务分支原型设计的开源事实标准工具，被全球叙事设计师广泛用于早期剧情网推演与独立文字冒险游戏开发。<br><sub>💡 直观的无限画布卡片连线视图，瞬间看清复杂多结局拓扑与死胡同分支；内置 Harlowe、SugarCube、Chapbook 等可扩展故事格式支持宏变量与条件逻辑；可一键导出单文件 HTML…</sub> | `通过官网 Web 端直接使用或安装 Windows/macOS/Linux 桌面客户端构建非线性任务网原型，定稿后导出至工程数据管线。` |
| 18 | [**rot.js**](https://github.com/ondras/rot.js) | 程序化噪声与世界拓扑 | `SDK/Library` | 进阶扩展 | ⭐ 2.74k<br><sub>2024-11-13</sub> | Web 与 TypeScript 生态最经典的开源 Roguelike 游戏核心算法工具箱，一站式封装了地牢洞穴拓扑生成、网格视野遮挡与路径搜索核心基元。<br><sub>💡 内置 Digger（掘进走廊地牢）、Uniform、Cellular（元胞自动机有机洞穴）、DividedMaze、EllerMaze 等全套经典地图生成器；同时集成精确阴影投射 FOV（…</sub> | `执行 `npm install rot-js` 即可在 TypeScript / JavaScript 游戏（如 Phaser、PixiJ…` |
| 19 | [**bevy_ecs_ldtk**](https://github.com/Trouv/bevy_ecs_ldtk) | 引擎导入与资产管线 | `SDK/Library` | 进阶扩展 | ⭐ 910<br><sub>2026-10-25</sub> | 专为 Rust 数据驱动游戏引擎 Bevy 打造的 ECS 友好型 LDtk 关卡插件，将现代关卡编辑器的可视化生产力无缝引入纯代码 ECS 游戏架构。<br><sub>💡 深度契合 ECS 架构，提供 `#[derive(LdtkEntity)]` 与 `#[derive(LdtkIntCell)]` 派生宏声明式绑定游戏逻辑组件；底层依托 `bevy_ec…</sub> | `在 Rust 项目执行 `cargo add bevy_ecs_ldtk`，在 Bevy `App` 中注册 `LdtkPlugin` 并…` |
| 20 | [**Ogmo Editor 3 (Community Edition)**](https://github.com/Ogmo-Editor-3/OgmoEditor3-CE) | 关卡与瓦片地图编辑器 | `Tool` | 进阶扩展 | ⭐ 598<br><sub>2024-06-19</sub> | 传承自《蔚蓝》(Celeste) 与《TowerFall》创作者团队传统的轻量级开源 2D 关卡编辑器社区版，极度契合自研引擎与轻量级框架的快速关卡搭建需求。<br><sub>💡 工程化模板与关卡数据严格分离；支持 Tile 图层、Grid 碰撞层、Entity 实体节点（含自定义路径多边形节点）与 Decal 自由贴花层；输出结构扁平直观的标准 JSON。</sub> | `下载桌面可执行程序创建 .ogmo 项目配置文件，在 MonoGame、HaxeFlixel、LÖVE 或自研 C++/Rust 引擎中直…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Agentic PCG 与关卡编辑器 MCP 协同：通过 Model Context Protocol (MCP) 将 LLM 智能体接入 Tiled、LDtk 与 Godot/Unity 编辑器，实现“自然语言描述关卡节奏 -> 自动生成瓦片布局 -> A* 寻路可玩性仿真校验”的闭环辅助设计。
- [ ] 分层混合约束求解（Hierarchical WFC + Graph Grammar）：克服传统纯局部 WFC 缺乏全局目的性的缺陷，将宏观任务有向图（钥匙-锁拓扑）与微观波函数坍缩回溯求解器在底层统一。
- [ ] PCGRL 与扩散模型关卡合成：基于强化学习（如 gym-pcgrl 演进路线）与离散网格 Diffusion 模型，在保证 100% 可通关硬约束的前提下按玩家实时技能水平动态调节关卡难度曲线（DDA）。
- [ ] GPU Compute Shader 实时体素与噪声管线：将 FastNoise2 的 SIMD 节点图进一步向 WebGPU / Vulkan Compute Shader 迁移，支撑开放世界无缝流式地形与实时可破坏瓦片环境。
- [ ] 涌现式叙事（Storylets）与空间生成深度耦合：以 Ink / Yarn Spinner 状态机对接程序化地牢标签系统，结合本地轻量化小模型实现既严守世界观边界又具备无限台词变体的动态奇遇。
- [ ] Rust 与 ECS 原生关卡工具链崛起：围绕 Bevy 等数据驱动引擎，利用强类型 Schema 进一步打通 LDtk JSON 到内存连续 Tilemap 组件的零拷贝热重载管线。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
