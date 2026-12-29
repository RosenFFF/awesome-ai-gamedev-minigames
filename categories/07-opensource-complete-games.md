# 07. 高星完整开源商业级游戏源码库（可直接学习架构与玩法）

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=opensource-complete-games) · [📥 待补充留空区](../BACKLOG.md)

> 收录 GitHub 上星数领先、经过百万玩家检验的完整开源商业级游戏与现象级轻量小游戏源码库，覆盖自动化工厂、RTS、4X 策略、硬核 Roguelike、多人模拟与休闲爆款六大赛道，可直接用于研读工业级 ECS、确定性帧同步、JSON 数据驱动规则引擎及开源双轨商业化架构。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **184,516** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、开源商业级游戏的双重价值：从架构教科书到“源码开源+发行变现”
在商业游戏引擎高度普及的今天，GitHub 上高星完整开源游戏（Complete Open-Source Commercial-Grade Games）是极其稀缺的“全栈系统工程活体标本”。与仅演示单一渲染或物理特性的引擎 Demo 不同，诸如 **Mindustry**、**shapez.io**、**Shattered Pixel Dungeon**、**osu!** 与 **Barotrauma** 等经过百万玩家长线检验的项目，完整呈现了从底层帧循环、内存池管理、大规模历史存档兼容到跨平台 UI 适配与 Steam 创意工坊生态的工业级闭环。同时，它们验证了独立游戏领域极具生命力的**“双轨商业模式”**：核心代码采用 GPL/MPL/MIT 开源以凝聚全球贡献者与 Mod 社区，同时通过在 Steam、iOS App Store 提供一键更新、云存档与官方联机服务的付费发行版实现百万美元级商业营收。

### 二、四大核心游戏架构范式拆解
1. **极致数据驱动与可组合规则引擎**：以 **Cataclysm-DDA**、**Unciv** 和 **OpenRA** 为代表，核心代码仅负责通用调度与规则求值，将单位属性、科技词条（Uniques）、合成配方乃至子组件行为（Actor-Trait）彻底外置为 JSON/YAML 配置，无需重编译即可支撑数万种内容涌现。
2. **高并发实体调度与 ECS 演进**：面对同屏数万传送带物品（**Mindustry** / **shapez.io**）或复杂太空站多系统耦合（**Space Station 14** / **Veloren**），优秀项目普遍抛弃深层面向对象继承树，转向基于连续内存布局的 ECS（实体-组件-系统）或紧凑结构体数组，配合空间哈希网格与高频对象池消除 GC 抖动。
3. **确定性联机与分层脚本沙盒**：RTS 品类（**OpenRA** / **0 A.D.**）展示了跨平台定点数运算与确定性帧同步（Lockstep）的标准实现；而 **Luanti** 与 **0 A.D.** 则通过“C++ 高性能宿主 + Lua/JS 逻辑脚本层”实现性能与热扩展性的平衡。
4. **轻量爆款小游戏的微内核设计**：从 **2048** 的纯矩阵状态机、**合成大西瓜**的 2D 刚体接触合并链，到**吸血鬼幸存者类**的波次曲线与 Hitbox/Hurtbox 解耦，轻量级源码以千行级体量浓缩了核心爽感循环（Core Loop）与即时反馈调优精髓。

## ⚡ 实操落地路线

1. 按品类与技术栈精准锚定对标仓：需要攻克百万级实体批处理看 Mindustry / shapez.io，做 RTS 帧同步看 OpenRA，做复杂规则与 Mod 生态看 Unciv / Cataclysm-DDA，做微信/Web 爆款原型看 2048 / 合成大西瓜 / 幸存者开源实现。
2. 本地编译跑通并开启 Debug 可视化：优先从入口主循环（Game Loop / Application Listener）切入，开启项目内置的寻路网格、碰撞包围盒、ECS 系统耗时面板或网络延迟监控器，建立运行时动态体感。
3. 逆向拆解“数据层—规则层—表现层”边界：重点精读项目的 assets/data（JSON/YAML/ScriptableObject）目录如何被反序列化为内存中的 Trait、Unique 或 Component，学习将玩法内容与底层渲染彻底解耦。
4. 专项提取高价值核心算法与工程设施：针对性地剖析对象池（弹幕/伤害跳字）、空间分区索引、地图拓扑过程式生成器（如 Shattered PD 房间回路生成）、跨版本存档迁移器及跨端输入抽象层。
5. 严守开源许可证边界进行架构自研重构：严格区分 MIT/MPL-2.0（允许商业闭源复用模块或文件级隔离）与强传染性 GPL-2.0/3.0 及专有美术资产条款，借鉴架构思想与设计模式开展洁净室（Clean-Room）自研落地。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["明确玩法原型与架构痛点"] --> B{"选择核心技术路线"}
    B -->|"自动化工厂与高密图元"| C["紧凑内存与 ECS 批处理: Mindustry / shapez.io"]
    B -->|"即时战略与大规模寻路"| D["确定性帧同步与 Trait 组合: OpenRA / 0 A.D. / OpenTTD"]
    B -->|"开放生存与 4X 策略涌现"| E["JSON 数据驱动与规则引擎: CDDA / Unciv / Shattered PD"]
    B -->|"高帧率交互与多人系统模拟"| F["自研框架与多系统同步: osu! / Barotrauma / Veloren / SS14"]
    B -->|"超休闲爆款与小游戏变现"| G["微内核状态机与对象池: 2048 / 合成大西瓜 / Survivors"]
    C --> H["拆解核心循环 Core Loop 与数据管线"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["开源许可证合规审计与自研架构迁移"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Mindustry**](https://github.com/Anuken/Mindustry) | 自动化工厂与沙盒塔防 | `GitHub Repo` | 必看核心 | ⭐ 30.3k<br><sub>2026-12-22</sub> | GitHub 超 30k Star 的现象级沙盒自动化工厂结合塔防与 RTS 的完整商业级开源游戏（GPL-3.0），基于 Java 与自研 Arc 框架实现了同屏数万传送带物流、电力流体网络与大规模兵团战斗。<br><sub>💡 自研轻量高性能 Arc 框架避免重型引擎开销；超大规模传送带流体/物品物流批处理与空间分区寻路；内置完整多人跨平台联机、地图编辑器及 JavaScript/JSON 双模组系统；开源代码与…</sub> | `需 JDK 17，克隆仓库后在根目录执行 `./gradlew desktop:run` 即可直接编译启动桌面版，执行 `./gradle…` |
| 2 | [**osu! (osu!lazer)**](https://github.com/ppy/osu) | 音乐节奏与竞技客户端 | `GitHub Repo` | 必看核心 | ⭐ 19.8k<br><sub>2026-12-27</sub> | 全球最具影响力的开源音乐节奏游戏次世代客户端（MIT 协议，~20k Stars），使用 C# 与 .NET 构建，在低延迟音频时钟同步、复杂声明式硬件加速 UI 动效与跨平台谱面生态上代表了开源客户端最高工业水准。<br><sub>💡 基于自研开源 `osu-framework` 的异步多线程渲染/输入/音频分离管线，实现亚毫秒级判定精度；强大的依赖注入（Bindable 响应式状态绑定）UI 树；支持标准模式、太鼓、接…</sub> | `需安装 .NET 8.0+ SDK，克隆后执行 `dotnet run --project osu.Desktop` 或使用 Visual…` |
| 3 | [**OpenRA**](https://github.com/OpenRA/OpenRA) | 即时战略与历史交通模拟 | `Game Engine` | 必看核心 | ⭐ 18.0k<br><sub>2026-12-20</sub> | 使用 C# 构建的现代化经典即时战略（RTS）开源引擎与完整游戏套件（GPL-3.0，~18k Stars），内置《红色警戒》《命令与征服：泰伯利亚黎明》《沙丘 2000》三大现代化重制版及联机对战大厅。<br><sub>💡 教科书级的 Actor-Trait 细粒度组合架构，每个单位功能由数十个独立 C# Trait 拼装并在 MiniYAML 中声明；跨平台整数定点数运算保证严格的确定性帧同步（Lockst…</sub> | `需 .NET SDK，克隆后执行 `make`（Linux/macOS）或 `make.cmd`（Windows），通过 `./launc…` |
| 4 | [**Cataclysm: Dark Days Ahead (CDDA)**](https://github.com/CleverRaven/Cataclysm-DDA) | 硬核 Roguelike 与系统涌现模拟 | `GitHub Repo` | 必看核心 | ⭐ 13.7k<br><sub>2026-12-29</sub> | GitHub 超 13.7k Star 的开放世界末日生存硬核 Roguelike 巅峰之作（CC BY-SA 3.0），使用 C++ 构建底层模拟内核，将数以万计的枪械改装、载具拼装、人体伤病、生化变异与合成配方彻底解耦至外部 JSON。<br><sub>💡 游戏界最庞大的 JSON 数据驱动工程之一（data/json 目录下数万个独立定义文件）；支持逐格拼装的可移动载具物理模拟、人体分部位温湿度/疼痛/感染生理系统、三维 Z 轴建筑视野投射…</sub> | `支持 CMake 或 Makefile 编译（提供 Curses 终端版与 SDL2 图形瓦片版），在 Windows 下亦可用 Visu…` |
| 5 | [**2048**](https://github.com/gabrielecirulli/2048) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 必看核心 | ⭐ 13.6k<br><sub>2024-10-24</sub> | 席卷全球的现象级数字滑块合成益智游戏官方原版开源仓库（MIT 协议，~13.6k Stars），仅用纯原生 HTML5、CSS3 与不到两千行零依赖 JavaScript 便构建出极度丝滑的跨端微内核小游戏架构范本。<br><sub>💡 面向对象模块化职责极其分明（`GameManager`、`Grid`、`Tile`、`KeyboardInputManager`、`HTMLActuator`、`LocalStorageM…</sub> | `零构建依赖，克隆仓库后直接用任意浏览器打开根目录 `index.html` 即可运行与断点调试。` |
| 6 | [**Unciv**](https://github.com/yairm210/Unciv) | 4X 策略与回合制战棋 | `GitHub Repo` | 必看核心 | ⭐ 11.8k<br><sub>2026-12-28</sub> | 采用 Kotlin 与 LibGDX 编写的《文明 5》跨平台（Android / Desktop）轻量级开源重制版（MPL-2.0，~11.8k Stars），仅数十 MB 体积即完整复刻了庞大的 4X 帝国建设、科技文化树、外交战争与海量社区 Mod 生态。<br><sub>💡 独创自然语言风格的“Uniques”词条规则解析器，让文明特性、政策树、宗教信条与建筑增益完全通过 JSON 字符串组合生效而无需硬编码；极佳的移动端低功耗内存优化与回合制战术/外交效用…</sub> | `需 JDK 与 Android/Desktop Gradle 环境，克隆后执行 `./gradlew desktop:run` 即可在桌面…` |
| 7 | [**Veloren**](https://github.com/veloren/veloren) | 多人联机体素与商业模拟大作 | `GitHub Repo` | 必看核心 | ⭐ 7.79k<br><sub>2026-12-29</sub> | 完全使用 Rust 语言从零构建的开源多人联机体素动作 RPG（GPL-3.0），融合《Cube World》《塞尔达传说》与《矮人要塞》设计灵感，具备无缝大世界过程式地形生成、滑翔攀爬动作战斗与动态生态模拟。<br><sub>💡 完整展示 Rust 在大型实时联机 3D 游戏中的工程落地：Specs ECS 并行系统调度、wgpu 跨平台现代图形渲染管线、QUIC/TCP 多通道区块流式网络同步，以及离线运行的世界…</sub> | `需安装 Rust Nightly/指定工具链与 Git LFS，克隆后执行 `cargo run --bin veloren-voxyge…` |
| 8 | [**shapez.io**](https://github.com/tobspr-games/shapez.io) | 自动化工厂与沙盒塔防 | `GitHub Repo` | 必看核心 | ⭐ 7.03k<br><sub>2026-09-07</sub> | Steam 好评如潮的极简几何自动化工厂游戏完整开源仓库（GPL-3.0，~7k Stars），采用 JavaScript/HTML5 Canvas 与自研轻量 ECS 架构，专注几何图形的开采、切割、旋转、混色与流水线组合。<br><sub>💡 纯 Web 技术栈在浏览器与 Electron 中流畅驱动超大规模工厂图元渲染；极简但极其清晰的自定义 JavaScript ECS 架构；公开展示了免费试玩版与 Steam 完整版的构建…</sub> | `需 Node.js 与 Yarn，克隆仓库后依次在根目录及 `gulp/` 目录安装依赖并执行 `yarn gulp` 启动本地热重载开发…` |
| 9 | [**Shattered Pixel Dungeon (破碎的像素地牢)**](https://github.com/00-Evan/shattered-pixel-dungeon) | 硬核 Roguelike 与系统涌现模拟 | `GitHub Repo` | 必看核心 | ⭐ 7.03k<br><sub>2026-12-19</sub> | 基于 Java 与 LibGDX 开发的商业级传统像素风 Roguelike 地牢探险标杆（GPL-3.0），衍生自 Watabou 原版并历经十年深度重构，在 Steam 与 App Store 取得极高付费销量与好评率，代码整洁度极高。<br><sub>💡 精妙的基于图拓扑回路（Loop & Branch）的地牢房间程序化生成算法，确保钥匙、陷阱与 Boss 动线节奏紧凑；优雅的基于时间消耗优先队列的 Actor 回合调度轮；单套核心代码无缝…</sub> | `需 JDK 11+，使用 Gradle 构建：`./gradlew desktop:debug` 直接启动桌面窗口调试，`./gradle…` |
| 10 | [**Luanti (原 Minetest)**](https://github.com/luanti-org/luanti) | 多人联机体素与商业模拟大作 | `Game Engine` | 强烈推荐 | ⭐ 14.0k<br><sub>2026-12-27</sub> | GitHub 超 14k Star 的老牌跨平台开源体素游戏引擎与游戏创作平台（LGPL-2.1），采用高性能 C++ 区块渲染/网络底层配合全功能 Lua 游戏逻辑层，是学习类 Minecraft 体素流式世界架构的首选开源工程。<br><sub>💡 清晰的客户端-服务端天生联机架构，客户端无需预装即可从服务端动态流式同步资源与方块定义；极其成熟的 Lua Modding API，已孕育出 VoxeLibre、Mineclonia、No…</sub> | `通过 CMake 编译 C++ 宿主引擎后，在内置 ContentDB 中心一键下载并加载任意开源体素子游戏源码进行二次开发。` |
| 11 | [**OpenTTD**](https://github.com/OpenTTD/OpenTTD) | 即时战略与历史交通模拟 | `GitHub Repo` | 强烈推荐 | ⭐ 8.64k<br><sub>2026-12-28</sub> | 经典模拟经营名作《运输大亨豪华版》的开源重制与全面扩展版（GPL-2.0，~8.6k Stars），采用 C++ 构建，支持超大规模铁路信号联锁、航运航空网络、最多 255 人联机公司竞争与内置插件下载中心。<br><sub>💡 内置高性能 YAPF（Yet Another Path Finder）A* 变体寻路器，可同时调度数千辆列车与闭塞铁路信号灯；基于图网络的客货运多跳换乘分配算法（CargoDist）；严苛…</sub> | `使用标准 CMake 工具链：`cmake -B build && cmake --build build`，搭配免费开源美术音效集 Op…` |
| 12 | [**The Battle for Wesnoth (韦诺之战)**](https://github.com/wesnoth/wesnoth) | 4X 策略与回合制战棋 | `GitHub Repo` | 强烈推荐 | ⭐ 7.05k<br><sub>2026-12-29</sub> | 开源游戏史上最成功、内容最丰满的奇幻六边形回合制战棋策略游戏（GPL-2.0+），采用 C++ 核心与 WML/Lua 剧本驱动，拥有十余部史诗级单人战役、200+ 兵种晋升树与跨平台在线多人对战。<br><sub>💡 自研声明式领域特定语言 WML（Wesnoth Markup Language）配合内嵌 Lua 脚本引擎，使非程序员也能编写极具深度的分支战役、地形昼夜克制与动态事件触发器；成熟的六边形…</sub> | `支持 CMake 或 SCons 构建系统（需 Boost、SDL2、Cairo 依赖），编译后直接运行客户端并可连接官方战役扩展插件服。` |
| 13 | [**Barotrauma (潜渊症)**](https://github.com/FakeFishGames/Barotrauma) | 多人联机体素与商业模拟大作 | `GitHub Repo` | 强烈推荐 | ⭐ 2.33k<br><sub>2026-12-21</sub> | Steam 百万销量商业级 2D 多人合作科幻潜艇生存模拟大作《潜渊症》官方公开源码库，使用 C# 与 MonoGame 构建，完整呈现了复杂物理舱压、电路接线、医疗毒理与多人角色分工的高耦合商业工程架构。<br><sub>💡 罕见的真正百万级营收在售商业独立大作公开完整工程源码；包含 2D 舱室破损进水流体静力学模拟、游戏内玩家可编程逻辑门与传感器电路布线系统、反向动力学（IK）布娃娃肢体物理以及复杂权限网络同…</sub> | `基于 C# 与 .NET / MonoGame 构建（注意美术音视资产受专有商业版权保护，源码仅供学习架构、调试与开发深度 Steam 创…` |
| 14 | [**daxigua (合成大西瓜开源定制工程)**](https://github.com/liyupi/daxigua) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 强烈推荐 | ⭐ 1.43k<br><sub>2026-11-23</sub> | 现象级病毒传播 H5 物理下落合成小游戏（合成大西瓜 / Suika-like 玩法）的高星开源魔改与快速部署工程（~1.4k Stars），基于 Cocos 2D Web 物理管线展示圆形刚体堆叠挤压、碰撞同级合体触发链与警戒线判定机制。<br><sub>💡 清晰拆解“合成大西瓜 / Suika Game”类玩法的核心循环：顶部横移投放预览、2D 圆形刚体重力碰撞与弹性推挤、同等级接触瞬间销毁并原地生成高一级水果的级联计分逻辑，以及高度抽离的零…</sub> | `克隆后使用 `npx serve` 或任意静态 HTTP 服务器托管根目录即可在手机与桌面浏览器畅玩并实时修改 `extraSetting…` |
| 15 | [**Open Source Games List (OSGL)**](https://github.com/Trilarion/opensourcegames) | 开源游戏全景索引与元数据库 | `Awesome List` | 强烈推荐 | ⭐ 1.14k<br><sub>2026-12-08</sub> | 持续活跃维护的全球开源游戏与经典商业游戏重制版结构化索引元数据库，按游戏品类、开发语言、所用引擎、开源许可证及平台支持度系统梳理了数千款可编译完整游戏项目。<br><sub>💡 每款收录项目均经过结构化 YAML 元数据校验，清晰标注源码仓库活跃度、代码与美术资产是否分别开源、对原版商业游戏的重制对应关系（如 Civilization、Diablo、Theme H…</sub> | `直接浏览仓库分类目录或访问其自动构建的在线检索门户，按目标商业游戏原型或目标编程语言（C++/C#/Rust/Java/JS）筛选对标源码。` |
| 16 | [**VampireSurvivorsClone (Unity 幸存者完整实现)**](https://github.com/matthiasbroske/VampireSurvivorsClone) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 强烈推荐 | ⭐ 288<br><sub>2024-04-29</sub> | 使用 Unity (C#) 从零构建的完整《吸血鬼幸存者》类（Bullet Heaven / 弹幕割草）跨 PC 与移动端开源项目，内置 20 余种可升级武器技能、多阶段 Boss 波次调度、经验宝石磁吸与多语言本地化系统。<br><sub>💡 完整复现幸存者品类核心工程要点：针对海量同屏怪物、高频弹道投射物与浮动伤害数字的统一对象池（Object Pooling）防卡顿设计；基于 Unity ScriptableObject 的…</sub> | `使用 Unity Hub（Unity 2021.3 LTS 及以上版本）直接打开项目目录，加载主场景即可在编辑器或打包至 Android/…` |
| 17 | [**Space Station 14**](https://github.com/space-wizards/space-station-14) | 多人联机体素与商业模拟大作 | `GitHub Repo` | 前沿追踪 | ⭐ 3.95k<br><sub>2026-12-29</sub> | 邪典多人社交推理与太空站灾难模拟名作《Space Station 13》的现代 C# 开源重制版（MIT 协议），依托自研 Robust Toolbox ECS 引擎实现了多达数十名玩家同场交互的大气流体、电网、化学配药与社会职能涌现。<br><sub>💡 基于自研开源引擎 `RobustToolbox` 构建严格的纯 ECS 架构（Entity-Component-System），彻底禁止组件内写业务逻辑；支持多网格移动飞船物理拼接、实时气…</sub> | `需 .NET 8+ SDK 与 Python 3，克隆并拉取子模块（`git submodule update --init --recu…` |
| 18 | [**react-tetris**](https://github.com/chvin/react-tetris) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 进阶扩展 | ⭐ 8.73k<br><sub>2024-08-04</sub> | GitHub 超 8.7k Star 的像素级复古掌机俄罗斯方块开源实现，完全采用 React、Redux 与 Immutable.js 构建，展现了如何用纯函数式不可变状态树与时间切片精确驱动实时街机游戏帧状态与持久化存档。<br><sub>💡 打破“DOM/前端框架不适合做实时游戏”的刻板印象，利用 Redux 单向数据流与 Immutable 不可变矩阵优雅处理方块旋转碰撞检测、消行动画帧锁定、Web Audio API 音效…</sub> | `需 Node.js 环境，克隆仓库后执行 `npm install && npm start` 即可在本地启动开发预览。` |
| 19 | [**Endless Sky**](https://github.com/endless-sky/endless-sky) | 硬核 Roguelike 与系统涌现模拟 | `GitHub Repo` | 进阶扩展 | ⭐ 7.83k<br><sub>2026-12-29</sub> | 采用 C++ 与 OpenGL 编写的 2D 太空贸易、舰队模块化改装与开放星系探索沙盒游戏（GPL-3.0），致敬经典《Escape Velocity》，拥有庞大的主线派系战争剧本与高度人类可读的纯文本数据架构。<br><sub>💡 极简零脚本依赖的纯缩进文本数据格式定义全宇宙星图、武器挂载槽位、散热功率配平与带条件分支的剧情对话树；轻快的 2D 惯性飞行制导物理与舰队编队行为控制。</sub> | `采用 CMake 跨平台构建：`cmake --preset linux && cmake --build --preset linux-…` |
| 20 | [**SurvivorsClone_Complete (Godot 4 幸存者完整源码)**](https://github.com/brannotaylor/SurvivorsClone_Complete) | 经典爆款轻量小游戏（2048/幸存者/大西瓜） | `GitHub Repo` | 进阶扩展 | ⭐ 104<br><sub>2024-06-09</sub> | 基于开源引擎 Godot 4 (GDScript) 编写的轻量级 2D 吸血鬼幸存者类完整开源项目，结构精炼直观，是快速掌握开源引擎开发 2D 弹幕割草与肉鸽词条构筑（Roguelite Build）玩法的极佳工程样板。<br><sub>💡 充分运用 Godot 4 现代节点组合模式，将生命值（HealthComponent）、受击框（Hurtbox）与伤害框（Hitbox）解耦为可复用自定义组件；清晰实现环视屏幕外环形刷怪器…</sub> | `下载 Godot Engine 4.x 导入项目根目录 `project.godot` 文件，按下 F5 即可直接运行并检视完整节点树与信…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Rust 与现代 ECS 生态在大型联机开源游戏中的全面渗透（以 Veloren 与 Bevy 生态完整游戏项目为代表，验证高并发无 GC 抖动的服务端世界模拟）
- [ ] “核心源码开源 + 官方发行版付费上架 Steam/移动端”的双轨独立游戏商业模式演进，以及 GPL/MPL/AGPL 与美术资产专有授权（Proprietary Assets）的标准化拆分实践
- [ ] LLM 与本地小模型在高度数据驱动开源游戏（如 Cataclysm-DDA、Unciv、Space Station 14）中的涌现式 NPC 叙事、动态派系外交与自动化 JSON Mod 生成工具链
- [ ] WebGPU 与 Wasm 驱动下的浏览器端免安装重度商业开源游戏复兴（从 shapez.io 的 Canvas 管线升级至百万级 3D 实例渲染与跨端云同步）
- [ ] 子弹天堂（Bullet Heaven / 类吸血鬼幸存者）与物理合成（Suika-like）等超休闲品类的模块化微内核模板库，结合程序化着色器（Zero-Asset Procedural Shader）实现极速换皮与玩法融合
- [ ] 开源多人复杂系统模拟游戏（如 Space Station 14、Barotrauma 社区分支）在多租户沙盒安全脚本（C# Roslyn 分析器 / LuaJIT 沙盒）与高密度物理化学同步上的工程突破

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
