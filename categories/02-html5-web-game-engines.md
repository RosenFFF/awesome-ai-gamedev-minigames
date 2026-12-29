# 02. HTML5 / WebGL / 小游戏轻量前端引擎 (Phaser / Pixi / KAPLAY)

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=html5-web-game-engines) · [📥 待补充留空区](../BACKLOG.md)

> 面向网页即点即玩（Instant Play）、可玩广告（Playable Ads）及微信/抖音/Telegram 小游戏生态的高效 JS/TS 开源游戏引擎、WebGL/WebGPU 渲染内核、跨端适配器与核心配套工具链图谱。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **221,929** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、赛道格局与技术演进
在“即点即玩（Instant Play）”的消费级分发浪潮下，HTML5 网页小游戏（Poki、CrazyGames、itch.io、Discord Activities、Telegram Mini Apps）与国内超级 App 小游戏（微信、抖音、支付宝小游戏）构成了当前全球买量转化最快、研发周期最短的游戏增量市场。前端轻量引擎生态目前已形成三大核心阵营：
1. **极速代码驱动的纯 Web 2D 引擎**：以 **Phaser**（全功能工业标准，v4 升级全新 WebGL 管线）、**KAPLAY**（原 Kaboom.js 社区继任者，函数式组件组合 API，AI Vibe Coding 与 Game Jam 首选）及 **Excalibur.js**（原生强类型 TypeScript 面向对象架构）为代表，主打零编辑器束缚与分钟级原型验证。
2. **极致渲染内核与超微无依赖引擎**：**PixiJS v8** 率先全面打通 WebGPU 与 WebGL2 高性能自动合批管线，成为海量 H5 游戏、可视化引擎（GDevelop、Ct.js）及互动营销页的底层渲染基座；而 **LittleJS** 与 **Kontra.js** 则以零依赖、KB 级包体统治了可玩广告（Playable Ads）与秒开首屏场景。
3. **微信小游戏与跨端可视化商业开源栈**：由于微信小游戏环境剥离了浏览器标准 DOM/BOM，**Cocos Engine（Cocos Creator）**、**LayaAir** 与蚂蚁开源的 **Galacean Engine** 凭借原生内置小游戏分包加载、适配器桥接与一键构建能力，占据国内商业小游戏绝对主力；海外跨端轻量分发则高度青睐包体极小且零版税的 **Defold** 与 **PlayCanvas**。

### 二、架构选型决策指南
- **追求最快原型开发与 AI 辅助编码**：首选 **KAPLAY** 或 **Phaser + Vite TS**，代码语义扁平直观，LLM 生成准确率极高。
- **主攻微信/抖音商业变现小游戏**：重度编辑器工作流与多端买量分发首选 **Cocos Engine** 或 **LayaAir**；互动营销与超轻量嵌入首选 **Galacean Engine** 或 **PixiJS + weapp-adapter**。
- **追求极致首包秒开与试玩广告**：首选零依赖的 **LittleJS**（配合 ZzFX 程序化音效）或 Wasm 超小包体的 **Defold**。

## ⚡ 实操落地路线

1. 1. 渠道约束与技术栈定型：明确首发阵地（海外 Web 门户/Telegram Mini Apps 选 Phaser、KAPLAY 或 Defold；微信/抖音小游戏选 Cocos Engine、Galacean 或 PixiJS + Adapter；可玩广告选 LittleJS），锁定首包体积预算（首屏通常严格控制在 2MB~4MB 以内）。
2. 2. 现代前端脚手架初始化：基于 Vite + TypeScript 官方工程模板搭建毫秒级 HMR 热更新开发环境，按需接入 Planck.js（高精度 Box2D 刚体物理）、Howler.js（音频精灵池）与 Colyseus（多人实时状态增量同步）。
3. 3. 资产管线压缩与渲染合批：将散碎 PNG 贴图打包为 WebP/KTX2 纹理图集（Sprite Atlas）以压降 WebGL/WebGPU DrawCall，将高频短音效合并为单文件 Audio Sprite 或直接采用 ZzFX 程序化零资产合成。
4. 4. 跨端宿主适配与分包懒加载：针对微信小游戏无 DOM/BOM 环境接入 Adapter 桥接层或使用引擎原生小游戏构建管线，切分首屏主包与远程 CDN 按需加载子包，妥善处理移动端屏幕安全区（Safe Area）与首次触控 Web Audio 解锁。
5. 5. 真机性能剖析与多渠道发布：使用浏览器性能面板或微信真机调试工具排查显存峰值与高频对象创建引发的 GC 掉帧，启用对象池（Object Pooling）与 ES Module Tree-shaking 混淆压缩后一键打包上线。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    Start["H5 / 小游戏立项选型"] --> Target{"核心首发阵地?"}
    Target -->|"Web 门户 / TG / Discord"| WebMode{"研发范式偏好?"}
    Target -->|"微信 / 抖音 / 支付宝小游戏"| MiniMode{"项目体量与形态?"}
    Target -->|"试玩广告 / 13KB 极小包体"| MicroMode["超微零依赖栈"]
    WebMode -->|"AI 辅助极速原型 / Game Jam"| Kaplay["KAPLAY / Phaser"]
    WebMode -->|"强类型 TS 工程化"| Excalibur["Excalibur.js / melonJS"]
    WebMode -->|"极致自定义渲染 / 可视化 IDE"| Pixi["PixiJS v8 / GDevelop / Ct.js"]
    MiniMode -->|"商业重度 2D & 3D / 多端买量"| Cocos["Cocos Engine / LayaAir"]
    MiniMode -->|"互动营销 / 轻量高帧率嵌入"| Galacean["Galacean Engine / PixiJS + weapp-adapter"]
    MiniMode -->|"海外跨端超小 Wasm 包体"| Defold["Defold / PlayCanvas"]
    MicroMode --> Little["LittleJS + ZzFX / Kontra.js"]
    Kaplay --> Ecosystem["配套增效层: Planck.js 物理 + Howler.js 音频 + Colyseus 联机"]
    Excalibur --> Ecosystem
    Pixi --> Ecosystem
    Cocos --> Ecosystem
    Galacean --> Ecosystem
    Defold --> Ecosystem
    Little --> Ecosystem
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**PixiJS**](https://github.com/pixijs/pixijs) | 高性能 WebGL/WebGPU 渲染内核与生态 | `SDK/Library` | 必看核心 | ⭐ 49.4k<br><sub>2026-12-23</sub> | 业界最快、最灵活的开源 2D WebGPU / WebGL 图形渲染引擎。专注极致渲染吞吐与现代前端交互，广泛用于高帧率 H5 小游戏、互动营销页、老虎机/卡牌游戏及通过 Adapter 运行的微信小游戏。<br><sub>💡 v8 全面重构支持 WebGPU 与 WebGL2 无缝切换及极致自动合批（Auto-Batching）；提供场景图（Scene Graph）、精灵图集、遮罩滤镜、骨骼动画（Spine）与…</sub> | `npm install pixi.js（使用 npm create @pixi/app@latest 可一键初始化现代工程模板）` |
| 2 | [**Phaser**](https://github.com/phaserjs/phaser) | 全栈轻量 2D H5 引擎 | `Game Engine` | 必看核心 | ⭐ 41.2k<br><sub>2026-12-10</sub> | 全球生态最成熟、社区规模最大的开源 HTML5 2D 全功能游戏框架（涵盖成熟的 v3 生态与采用全新高性能 WebGL 渲染管线的 v4 Arrakis 系列），开箱即用即可开发桌面与移动端浏览器小游戏。<br><sub>💡 内置 Arcade 极速轴对齐碰撞与 Matter.js 刚体物理双引擎；完整覆盖精灵动画、Tilemap 瓦片地图、相机特效、粒子系统、时间轴与响应式缩放；拥有极其庞大的官方示例库与 V…</sub> | `npm install phaser（快速工程化推荐官方脚手架：npx degit phaserjs/template-vite-ts m…` |
| 3 | [**Cocos Engine (Cocos Creator 核心运行时)**](https://github.com/cocos/cocos-engine) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 必看核心 | ⭐ 10.0k<br><sub>2026-12-17</sub> | Cocos Creator 游戏编辑器的官方开源核心运行时框架，针对移动端 Web 与小游戏深度定制，原生支持一键构建发布至微信小游戏、抖音小游戏、支付宝小游戏及 H5 Web，在亚太商业小游戏市场占有率稳居第一梯队。<br><sub>💡 采用 TypeScript 脚本层 + C++ 原生高性能内核架构，支持 WebGL/WebGPU 渲染；深度集成微信/抖音小游戏分包加载、纹理压缩、首屏启动优化与开放数据域好友排行榜支持。</sub> | `配合可视化编辑器 Cocos Creator 使用，或直接克隆开源引擎仓库进行定制编译与裁剪。` |
| 4 | [**KAPLAY**](https://github.com/kaplayjs/kaplay) | 全栈轻量 2D H5 引擎 | `Game Engine` | 必看核心 | ⭐ 1.86k<br><sub>2026-12-25</sub> | 原人气引擎 Kaboom.js 的官方社区继任者（稳定版 v3001 及高速迭代的 v4000 系列），主打趣味、扁平的函数式组件组合（ECS 风格）API，是目前开发网页 2D 小游戏原型、Game Jam 与 AI Vibe Coding 速度最快的 JS/TS 引擎之一。<br><sub>💡 独创声明式组件拼装语法（如 add([sprite('bean'), pos(100, 200), area(), body()])），几行代码即可实现平台跳跃、碰撞响应与关卡地图生成；无…</sub> | `npx create-kaplay my-game 或 npm install kaplay` |
| 5 | [**Howler.js**](https://github.com/goldfire/howler.js) | 物理、音频、联机与生态索引配套 | `SDK/Library` | 强烈推荐 | ⭐ 25.5k<br><sub>2025-11-23</sub> | HTML5 网页与移动端小游戏领域事实标准的开源音频引擎库，默认采用高性能 Web Audio API 并支持平滑回退至 HTML5 Audio，可与 PixiJS、LittleJS、Kontra 等无重度音频模块的渲染引擎无缝搭档。<br><sub>💡 原生支持音频精灵（Audio Sprites，将数十个短促游戏音效打包进单个音频文件按时间戳精准切片播放，大幅削减网络请求）、3D 空间音效、淡入淡出、并发音频池管理及 iOS/Andro…</sub> | `npm install howler` |
| 6 | [**PlayCanvas Engine**](https://github.com/playcanvas/engine) | 高性能 WebGL/WebGPU 渲染内核与生态 | `Game Engine` | 强烈推荐 | ⭐ 17.6k<br><sub>2026-12-25</sub> | 专为浏览器即时加载设计的开源高性能 Web 3D/2D 游戏与图形引擎，以超小运行时体积与卓越的移动端渲染帧率著称，广泛用于轻量 3D 网页小游戏、微信 3D 小游戏及互动试玩广告。<br><sub>💡 原生支持 WebGPU（含 Compute Shaders）与 WebGL2 双图形后端，支持全量 ES Module Tree-shaking 与 Basis/Draco 极致资产压缩；…</sub> | `npm install playcanvas` |
| 7 | [**melonJS**](https://github.com/melonjs/melonJS) | 全栈轻量 2D H5 引擎 | `Game Engine` | 强烈推荐 | ⭐ 6.59k<br><sub>2026-12-29</sub> | 历经十余年演进并完成现代化重构（melonJS 2）的轻量级开源 HTML5 2D 游戏引擎，无外部运行时依赖，对 Tiled 地图工作流支持极为深入，适合横版过关、RPG 与复古像素类网页小游戏。<br><sub>💡 全面转向现代 ES6 模块化与 Tree-shaking 架构；支持 WebGL 与 Canvas 渲染回退、多边形碰撞检测、对象池内存优化以及业界口碑极佳的原生 Tiled Map Ed…</sub> | `npm install melonjs` |
| 8 | [**Defold**](https://github.com/defold/defold) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 强烈推荐 | ⭐ 6.57k<br><sub>2026-12-29</sub> | 最初由《糖果传奇》开发商 King 打造并移交基金会开源的跨平台高效率 2D/3D 游戏引擎，凭借极致精简的 WebAssembly/WebGL 导出包体与零版税许可，成为 Poki、CrazyGames、Yandex Games 等海外网页秒开小游戏门户的主力商业引擎。<br><sub>💡 HTML5/WebAssembly 导出空包体积可低至数百 KB，首屏加载速度在跨平台带编辑器引擎中遥遥领先；内置完整可视化场景/动画/粒子编辑器，采用 Lua 脚本与确定性消息传递架构，…</sub> | `从官网或 GitHub Releases 下载免费跨平台 Defold Editor，一键切换 HTML5 构建目标导出。` |
| 9 | [**Galacean Engine**](https://github.com/galacean/engine) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 强烈推荐 | ⭐ 5.94k<br><sub>2026-12-29</sub> | 蚂蚁集团开源的移动优先 WebGL 2D/3D 互动图形与小游戏引擎（原 Oasis Engine），针对移动端低功耗、小包体高帧率渲染深度调优，广泛应用于支付宝/微信互动营销小游戏与消费级 App 内嵌玩法。<br><sub>💡 原生采用 TypeScript 组件系统架构（Entity-Component），支持 PBR 材质、2D 精灵/Spine/Lottie 动画与物理系统；提供官方小游戏平台适配层，可在标…</sub> | `npm install @galacean/engine` |
| 10 | [**LittleJS**](https://github.com/KilledByAPixel/LittleJS) | 全栈轻量 2D H5 引擎 | `Game Engine` | 强烈推荐 | ⭐ 4.45k<br><sub>2026-12-29</sub> | 超轻量、零外部依赖的高性能 HTML5 2D 游戏引擎（兼具拓展 3D 渲染能力），专为秒开网页小游戏、买量试玩广告（Playable Ads）与 js13kGames 等极致包体场景打造。<br><sub>💡 零第三方依赖、压缩后体积极小；混合高速 WebGL 精灵批处理渲染（单帧同屏可流畅渲染数万个动态精灵）与 Canvas2D，原生内置街机级物理碰撞、粒子发射器、手柄输入以及 ZzFX 程序…</sub> | `npm install littlejsengine 或直接单文件 ES Module 引入 littlejs.esm.min.js` |
| 11 | [**Excalibur.js**](https://github.com/excaliburjs/Excalibur) | 全栈轻量 2D H5 引擎 | `Game Engine` | 强烈推荐 | ⭐ 2.40k<br><sub>2026-12-28</sub> | 原生采用 TypeScript 从零构建的面向对象开源 2D Web 游戏引擎，兼顾清晰优雅的软件工程架构、详尽的官方文档与内置物理相机系统，非常适合中大型前端团队以标准 TS 工程规范研发 H5 游戏。<br><sub>💡 从底层以严格 TypeScript 编写，IDE 智能提示与重构体验极佳；内置刚体/触发器物理、状态机动画、瓦片地图插件（Tiled/LDtk）、屏幕过渡与完善的浏览器调试扩展工具。</sub> | `npm install excalibur（支持 npx excalibur init 快速脚手架）` |
| 12 | [**LayaAir**](https://github.com/layabox/LayaAir) | 微信小游戏与跨端商业开源引擎 | `Game Engine` | 强烈推荐 | ⭐ 2.29k<br><sub>2026-12-28</sub> | 国内小游戏与重度 H5 游戏赛道的核心开源全平台 2D/3D 引擎，底层支持 WebGL/WebGPU 渲染管线，在微信小游戏买量畅销榜（如放置卡牌、塔防、SLG 与休闲副玩法）中拥有庞大的商业验证案例。<br><sub>💡 支持 TypeScript 开发与组件化场景编排，兼顾高性能 2D UI/骨骼渲染与轻量 3D 场景；原生打通微信、抖音（字节跳动）、支付宝、OPPO、vivo、快手等全渠道小游戏一键适配…</sub> | `配合 LayaAir IDE 可视化编辑器开发，或从 GitHub 克隆引擎源码编译调试。` |
| 13 | [**PixiJS Open Games**](https://github.com/pixijs/open-games) | 高性能 WebGL/WebGPU 渲染内核与生态 | `GitHub Repo` | 强烈推荐 | ⭐ 473<br><sub>2026-11-26</sub> | PixiJS 官方团队出品的商业级品质开源 HTML5 休闲小游戏源码合集，是学习如何从单一 2D 渲染引擎搭建起完整商业小游戏工程架构（屏幕路由、资源分包、对象池、UI 弹窗）的最佳实战参考。<br><sub>💡 收录《Puzzling Potions》（三消）与《Bubbo Bubbo》（泡泡龙）等高完成度项目，完整示范 Vite 构建管线、@pixi/ui 界面交互、@pixi/sound 音效…</sub> | `git clone https://github.com/pixijs/open-games.git && npm install &&…` |
| 14 | [**Colyseus**](https://github.com/colyseus/colyseus) | 物理、音频、联机与生态索引配套 | `SDK/Library` | 前沿追踪 | ⭐ 7.75k<br><sub>2026-12-28</sub> | 专为 Node.js 与 HTML5/TypeScript 生态量身打造的开源权威多人联机游戏服务器框架与跨引擎客户端 SDK，是快速构建 .io 类网页休闲竞技对战、派对联机小游戏与社交同屏互动游戏的行业首选方案。<br><sub>💡 内置房间生命周期管理、断线重连、匹配机制及基于 Schema 的高效二进制状态增量压缩（Delta-compression，仅同步变化的字段字节）；官方提供原生 JS/TS、Phaser、…</sub> | `npm create colyseus-app@latest（客户端安装：npm install colyseus.js）` |
| 15 | [**ZzFX**](https://github.com/KilledByAPixel/ZzFX) | 物理、音频、联机与生态索引配套 | `Tool` | 前沿追踪 | ⭐ 867<br><sub>2026-12-18</sub> | 压缩后体积不足 1KB 的微型开源程序化 JavaScript 音效合成器与设计工具，彻底免去加载外部 MP3/OGG 音频文件的网络开销，在买量试玩广告（Playable Ads）、超微 H5 游戏与 AI 自动生成小游戏中极具实用价值。<br><sub>💡 提供可视化网页在线调音台，调出的跳跃、射击、爆炸、拾取金币音效可直接复制为一串简短 JS 数字数组（如 zzfx(...[1.2,,428,.02,.08,...])）在运行时通过 Web…</sub> | `npm install zzfx 或直接将不足 1KB 的核心合成函数内联粘贴至游戏代码中。` |
| 16 | [**GDevelop**](https://github.com/4ian/GDevelop) | 可视化 H5 游戏编辑器 | `Game Engine` | 进阶扩展 | ⭐ 30.7k<br><sub>2026-12-28</sub> | 底层基于 PixiJS 与现代 Web 技术栈构建的开源跨平台事件驱动/无代码 2D & 3D 游戏引擎，让游戏策划、独立开发者与美术人员能够以极低门槛快速产出并发布商业级 HTML5 小游戏。<br><sub>💡 无需手写底层渲染循环即可通过可视化事件表与预设行为（平台跳跃、寻路、物理、联机）快速拼装完整游戏，同时支持嵌入原生 JavaScript 代码块扩展复杂逻辑，一键导出标准 HTML5 We…</sub> | `下载桌面端/Web 端开源编辑器直接使用，或克隆仓库构建自定义扩展。` |
| 17 | [**Planck.js**](https://github.com/piqnt/planck.js) | 物理、音频、联机与生态索引配套 | `SDK/Library` | 进阶扩展 | ⭐ 5.34k<br><sub>2026-12-12</sub> | 传奇 C++ 2D 物理引擎 Box2D 的纯 JavaScript/TypeScript 原生重写版（非晦涩 Emscripten 转译），针对 Web 与移动端小游戏高度调优，是研发《合成大西瓜》《愤怒的小鸟》等重物理交互小游戏的首选物理内核。<br><sub>💡 完整保留 Box2D 工业级刚体动力学、连续碰撞检测（CCD，防止高速子弹穿透）、复合关节约束与极高的多物体堆叠稳定性，无任何 Wasm 加载开销且完美契合微信小游戏纯 JS 环境。</sub> | `npm install planck` |
| 18 | [**Kontra.js**](https://github.com/straker/kontra) | 全栈轻量 2D H5 引擎 | `SDK/Library` | 进阶扩展 | ⭐ 1.08k<br><sub>2026-01-30</sub> | 专为 js13kGames（13KB ZIP 包体极限挑战赛）设计的超微型模块化 JavaScript 游戏微库，舍弃一切臃肿抽象，适合嵌入式品牌彩蛋小游戏、离线落地页游戏与极致窄带分发场景。<br><sub>💡 极致支持 Rollup/Vite/Webpack 按需 Tree-shaking，只打包实际调用的游戏循环、精灵、瓦片地图、对象池或指针输入函数；零外部依赖，API 直观简洁。</sub> | `npm install kontra` |
| 19 | [**Awesome JSGames**](https://github.com/proyecto26/awesome-jsgames) | 物理、音频、联机与生态索引配套 | `Awesome List` | 进阶扩展 | ⭐ 1.02k<br><sub>2026-10-25</sub> | GitHub 上高星权威的开源 JavaScript / HTML5 网页游戏与轻量引擎实战案例全景索引库，为小游戏开发者提供数百款完整可运行、可阅读源码的玩法原型参考。<br><sub>💡 按街机、平台跳跃、解谜、射击、策略及引擎技术栈分类整理了大量非混淆可读源码项目，涵盖 Phaser、PixiJS、Three.js、原生 Canvas 及历届 js13kGames 获奖开…</sub> | `直接在 GitHub 仓库按游戏品类或引擎标签检索开源项目源码与在线试玩链接。` |
| 20 | [**weapp-adapter (ES6 Enhanced)**](https://github.com/finscn/weapp-adapter) | 微信小游戏与跨端商业开源引擎 | `SDK/Library` | 进阶扩展 | ⭐ 438<br><sub>2019-02-21</sub> | 专为微信小游戏无 DOM/BOM 封闭运行环境打造的 ES6 开源浏览器环境模拟适配器，重点针对 PixiJS、Phaser、Three.js 等纯 Web 游戏引擎做了深度 API 补齐与兼容性修复。<br><sub>💡 在微信官方基础 weapp-adapter 之上补全了 HTMLCanvasElement、HTMLImageElement、XMLHttpRequest、WebGL 上下文扩展及多点 T…</sub> | `克隆源码构建出 weapp-adapter.js，在微信小游戏入口 game.js 首行优先 import 引入。` |
| 21 | [**Ct.js**](https://github.com/ct-js/ct-js) | 可视化 H5 游戏编辑器 | `Tool` | 进阶扩展 | ⭐ 357<br><sub>2026-05-23</sub> | 基于 PixiJS 渲染内核的开源 2D HTML5 可视化游戏 IDE 与引擎，精准填补了纯代码 JS 库（如原生 PixiJS）缺乏可视化关卡/UI/动画编排工具的空白，开发轻量 2D 网页小游戏效率极高。<br><sub>💡 提供直观的房间/关卡地图摆件编辑器、碰撞形状可视化勾勒、纹理图集打包器及丰富的 Catmods 功能模块，编写标准 JS/TS（及 CoffeeScript/Catnip）即可驱动高帧率…</sub> | `下载跨平台 Ct.js 桌面 IDE 创建项目，一键导出桌面或移动端自适应 HTML5 包。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] WebGPU 2D/3D 统一渲染管线普及：追踪 PixiJS v8、Phaser v4、PlayCanvas 与 Cocos/LayaAir 新一代 WebGPU 后端及 Compute Shader 在移动端浏览器与小游戏高性能模式下的渲染吞吐红利。
- [ ] AI Vibe Coding 与扁平化引擎 DSL 耦合：以 KAPLAY 函数式组件组合语法与 Phaser 模块化场景为代表的轻量 JS/TS 引擎，正成为大模型直出可玩小游戏（Text-to-Minigame）与引擎专用 MCP Server 的首选目标运行时。
- [ ] 全球超级 App 即时小游戏新渠道扩张：Telegram Mini Apps、Discord Activities、YouTube Playables 与 TikTok 互动小游戏快速崛起，持续放大免安装、首屏秒开轻量 H5 引擎的商业变现价值。
- [ ] 微信小游戏高性能模式与 WebAssembly 加速：随着移动端小游戏宿主对 Wasm 内存与 JIT 限制的优化，Defold 等超小包体 Wasm 运行时及 Rust/Wasm 高性能物理库在小游戏端的渗透率稳步提升。
- [ ] 零资产程序化合成技术（Procedural Assets）升温：受买量试玩广告（Playable Ads）单 HTML 文件体积（<2MB）严苛约束推动，LittleJS + ZzFX + Shader 纯代码生成视听资产的工作流成为高转化买量团队标配。
- [ ] 边缘 Serverless 实时联机小游戏架构：追踪 Colyseus 等轻量状态增量同步框架与边缘有状态计算节点的融合，大幅降低 .io 类多人休闲竞技网页小游戏的全球同步延迟与运维成本。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
