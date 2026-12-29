# 03. Web 3D 与高性能开源游戏引擎 (Three.js/PlayCanvas/Bevy)

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=3d-rust-game-engines) · [📥 待补充留空区](../BACKLOG.md)

> 深度覆盖 WebGPU 世代跨端 Web 3D 渲染底座（Three.js、PlayCanvas、Babylon.js）、React 声明式 3D 与 Rust/WASM 刚体物理生态（R3F + Rapier + Koota）、现代 Rust 数据驱动 ECS 游戏引擎（Bevy、Fyrox、Macroquad、wgpu）以及经商业爆款验证的代码优先轻量级游戏框架（raylib、LÖVE、Sokol）。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **366,874** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### Web 3D 与现代高性能开源游戏引擎技术格局综述

2025 至 2026 年，随着主流浏览器全面普及 **WebGPU** 标准以及 **Rust + WebAssembly (WASM)** 工具链走向成熟，开源实时图形与游戏引擎完成了从传统面向对象管线向“现代统一图形抽象 + 数据驱动架构”的代际跃迁，形成三大核心技术阵营：

#### 1. WebGPU 原生世代的 Web 3D 渲染底座
Web 端实时图形已彻底突破 WebGL2 算力与绘制调用瓶颈。**Three.js** 推出生产级 `WebGPURenderer` 与 **TSL (Three Shader Language)**，实现一套节点着色器自动编译至 WGSL 与 GLSL；**PlayCanvas Engine v2** 深化双后端与 Compute Shader 管线，并在 **3D Gaussian Splatting (3DGS)** 实时渲染及编辑工具链（SuperSplat）上确立行业标杆；**Babylon.js 9.x** 则依托全量原生 WGSL 内核、节点材质编辑器与工业级帧调试器，稳居重型 Web 游戏与企业数字孪生首选底座。

#### 2. 声明式场景编排与 WASM 物理加速耦合
在消费级 3D 交互产品与创意 Web 游戏中，**React Three Fiber (R3F)** 联合 **Drei** 将命令式场景树转化为高可维护的响应式组件树。为突破 JavaScript 主线程性能上限，主流架构全面转向“声明式视图层 + 数据驱动状态管理（**Koota** ECS）+ Rust 编译 WASM 刚体物理（**Rapier**）”的混合范式，并配合 **glTF-Transform** 实现 Meshopt/KTX2 极致资产压缩交付。

#### 3. Rust 模块化 ECS 与代码优先（Code-First）轻量引擎
在原生与多端编译赛道，**Bevy (v0.20+)** 基于高并发纯 ECS 架构与 **wgpu** 现代图形层领跑 Rust 游戏生态，联动 **Avian** 原生 ECS 物理库构建了高扩展性模块化技术栈；**Fyrox** 则满足了重度可视化场景编辑诉求。与此同时，反重型黑盒编辑器思潮推动了代码优先框架的商业爆发：**raylib v6** 以零依赖 C API 与新增的 `rlsw` 软光栅后端打通全平台乃至嵌入式设备，**Macroquad** 提供秒级增量编译的极简 Rust 原型流，而 **LÖVE (Love2D)** 更经《Balatro》等千万级商业爆款验证，证明了轻量级开源框架极高的商业回报比。

## ⚡ 实操落地路线

1. 技术栈与目标终端选型：纯 Web/消费级 3D 交互优先选择 Three.js (R3F) 或 PlayCanvas；重型工业孪生采用 Babylon.js；追求多线程原生性能与跨端同源编译选择 Bevy；极速独立游戏原型采用 raylib、Macroquad 或 Love2D。
2. 3D 资产清洗与传输管线构建：使用 glTF-Transform 执行网格合并、Meshopt/Draco 几何压缩与 KTX2 GPU 纹理转码；若涉及实景重建资产，通过 PlayCanvas SuperSplat 完成 3DGS 点云裁剪与体积优化。
3. 数据驱动状态与物理内核集成：将高频变换的游戏实体抽离出 UI 渲染状态，基于 Bevy ECS 或 Koota 组织连续内存组件，并接入 Rapier (Rust/WASM) 或 Avian 实现固定时间步长的确定性刚体碰撞与角色控制。
4. 跨后端着色器与 WebGPU 渲染调优：优先基于 Three TSL 或原生 WGSL 编写材质与 Compute Shader 粒子/后处理管线，利用 GPU Instancing 与间接绘制压降 Draw Call，同时保留 WebGL2 自动降级路径保障长尾设备兼容。
5. 多端打包、WASM 体积裁剪与性能剖析：针对 Web 端启用 WASM SIMD 与 Brotli 流式资源预加载；针对原生桌面、移动端与掌机通过 wgpu / raylib 构建多平台二进制产物，并执行帧耗时与显存占用基线回归。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    subgraph AppLayer["应用编排与游戏逻辑层"]
        R3F["声明式组件生态 (React Three Fiber / Drei / Threlte)"]
        WebEngine["全栈 Web 3D 引擎 (PlayCanvas / Babylon.js)"]
        RustECS["Rust 数据驱动引擎 (Bevy ECS / Fyrox)"]
        CodeFirst["代码优先轻量框架 (raylib / Macroquad / Love2D)"]
    end
    subgraph SimAsset["物理仿真、ECS 状态与资产管线"]
        Physics["高性能刚体物理 (Rapier Rust+WASM / Avian ECS)"]
        ECSState["数据驱动状态层 (Koota ECS / SoA 内存布局)"]
        Assets["3D 资产优化与高斯泼溅 (glTF-Transform / SuperSplat)"]
    end
    subgraph GfxBackend["跨端图形与计算抽象层"]
        WebGfx["Web 双栈渲染管线 (Three TSL / WebGPU & WebGL2)"]
        NativeGfx["原生现代图形底座 (gfx-rs wgpu / Sokol / rlsw)"]
    end
    subgraph Targets["多端编译与商业分发目标"]
        Browser["现代浏览器与 WebXR 空间计算终端"]
        DesktopMobile["桌面主机与移动端 (Vulkan / Metal / DX12)"]
        EmbeddedWASM["WASM 轻量小游戏与开源掌机/嵌入式设备"]
    end
    R3F --> Physics
    R3F --> ECSState
    R3F --> WebGfx
    WebEngine --> Assets
    WebEngine --> WebGfx
    RustECS --> Physics
    RustECS --> NativeGfx
    CodeFirst --> NativeGfx
    Assets --> WebGfx
    WebGfx --> Browser
    NativeGfx --> DesktopMobile
    NativeGfx --> Browser
    NativeGfx --> EmbeddedWASM
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Three.js**](https://github.com/mrdoob/three.js) | Web 3D 核心引擎与资产管线 | `SDK/Library` | 必看核心 | ⭐ 123.3k<br><sub>2026-12-29</sub> | 全球生态最庞大的开源 JavaScript/TypeScript 3D 图形库，提供场景图、PBR 材质、光影管线及跨 WebGPU/WebGL2 的现代实时渲染能力。<br><sub>💡 r171+ 正式将 WebGPURenderer 推向生产可用并内置零配置 WebGL2 回退；独创 TSL (Three Shader Language) 实现单套节点着色器跨 WGSL…</sub> | `npm install three && import { WebGPURenderer } from 'three/webgpu'` |
| 2 | [**Bevy**](https://github.com/bevyengine/bevy) | Rust 数据驱动引擎与图形底座 | `Game Engine` | 必看核心 | ⭐ 51.0k<br><sub>2026-12-29</sub> | 采用模块化插件与纯正数据驱动 ECS（实体组件系统）架构构建的现代高性能开源 Rust 2D/3D 游戏引擎。<br><sub>💡 基于人体工学极佳的纯 Rust ECS 构建全套渲染、动画、音频、UI 与资产热重载插件体系；2026 年演进至 v0.20 系列，具备多线程自动并行调度与全平台（桌面/移动/WebGPU…</sub> | `cargo add bevy` |
| 3 | [**raylib**](https://github.com/raysan5/raylib) | 代码优先轻量级跨端引擎 (C / Lua) | `SDK/Library` | 必看核心 | ⭐ 36.2k<br><sub>2026-12-28</sub> | 极度简洁易用的跨平台 C 语言游戏编程库，提供硬件加速 2D/3D 图形、音频、数学库与 VR 模拟，是全球最受欢迎的代码优先（Code-First）开源游戏开发底座之一。<br><sub>💡 纯 C99 编写且零外部依赖，拥有 60+ 编程语言绑定（Rust/Go/Zig/Python/C# 等）；2026 年发布的 v6.0~v6.2 新增嵌入式/RISC-V 友好的 CPU…</sub> | `git clone https://github.com/raysan5/raylib.git 或通过 vcpkg / brew / ca…` |
| 4 | [**React Three Fiber (R3F)**](https://github.com/pmndrs/react-three-fiber) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 必看核心 | ⭐ 34.8k<br><sub>2026-12-08</sub> | 基于 React 自定义调和器构建的 Three.js 声明式渲染器，让前端团队能以可复用组件树构建复杂交互式 3D 应用与游戏。<br><sub>💡 零额外运行时渲染损耗地将 Three.js 对象映射为声明式 JSX 组件，天然打通 React 状态管理、Suspense 异步资产加载与组件热更新生态。</sub> | `npm install three @react-three/fiber` |
| 5 | [**Babylon.js**](https://github.com/BabylonJS/Babylon.js) | Web 3D 核心引擎与资产管线 | `Game Engine` | 必看核心 | ⭐ 26.9k<br><sub>2026-12-29</sub> | 微软主导支持的工业级全功能开源 Web 3D 渲染与游戏引擎，开箱集成物理插件架构、GUI 系统、音频引擎、节点材质与企业级数字孪生工具链。<br><sub>💡 核心着色器全量采用原生 WGSL 重写以消除转译开销；9.x 系列新增高级面光源、体积雾、GPU 间接子网格绘制与命令流回放调试器，配备业界最完备的 Node Material Edito…</sub> | `npm install @babylonjs/core @babylonjs/loaders` |
| 6 | [**wgpu**](https://github.com/gfx-rs/wgpu) | Rust 数据驱动引擎与图形底座 | `SDK/Library` | 必看核心 | ⭐ 19.0k<br><sub>2026-12-28</sub> | 基于 WebGPU 标准用 Rust 实现的安全、可移植、现代跨平台图形与通用 GPU 计算抽象层。<br><sub>💡 统一封装 Vulkan、Metal、DirectX 12、OpenGL ES 及浏览器 WebGPU/WebGL2 后端，内置 Naga 着色器编译器实现 WGSL/SPIR-V/MSL/…</sub> | `cargo add wgpu` |
| 7 | [**Rapier**](https://github.com/dimforge/rapier) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 必看核心 | ⭐ 6.62k<br><sub>2026-11-01</sub> | 由 Dimforge 使用 Rust 打造的超高速跨平台 2D 与 3D 刚体动力学、碰撞检测、关节约束与角色控制器物理引擎。<br><sub>💡 纯 Rust 编写并支持 SIMD 加速与跨平台确定性仿真，官方维护高性能 WebAssembly (JS/TS) 绑定，已成为 Rust 与 Web 3D 生态取代 Ammo.js/Ca…</sub> | `npm install @dimforge/rapier3d-compat 或 cargo add rapier3d` |
| 8 | [**PlayCanvas SuperSplat**](https://github.com/playcanvas/supersplat) | Web 3D 核心引擎与资产管线 | `Tool` | 强烈推荐 | ⭐ 10.9k<br><sub>2026-12-07</sub> | PlayCanvas 开源的浏览器端 3D Gaussian Splatting（3D 高斯泼溅）可视化检查、编辑、清洗、优化与发布工具。<br><sub>💡 纯浏览器端零安装运行，基于 WebGPU/WebGL2 硬件加速支持大规模 3DGS 点云裁剪、变换、噪点清理、体积压缩及一键 Web 发布。</sub> | `git clone https://github.com/playcanvas/supersplat && npm install &&…` |
| 9 | [**@react-three/drei**](https://github.com/pmndrs/drei) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 强烈推荐 | ⭐ 10.4k<br><sub>2026-12-08</sub> | React Three Fiber 官方配套的高阶辅助组件与 Hooks 标准库，大幅消除相机、光照、加载器与交互控制的样板代码。<br><sub>💡 封装了相机控制器、环境贴图、SDF 文本、实例化渲染（Instances）、着色器材质、Html 混合投影与模型加载缓存等上百个生产级组件。</sub> | `npm install @react-three/drei` |
| 10 | [**Fyrox**](https://github.com/FyroxEngine/Fyrox) | Rust 数据驱动引擎与图形底座 | `Game Engine` | 强烈推荐 | ⭐ 9.81k<br><sub>2026-12-27</sub> | 配备全功能可视化场景编辑器与原生代码热重载能力的生产级开源 Rust 3D/2D 通用游戏引擎。<br><sub>💡 自带媲美 Unity/Godot 体验的原生可视化编辑器（FyroxEd），支持复杂场景层级编排、骨骼动画状态机、PBR 光照贴图烘焙、脚本热重载及 PC/Android/WASM 导出。</sub> | `cargo install fyrox-template && fyrox-template init --name my_game` |
| 11 | [**LÖVE (Love2D)**](https://github.com/love2d/love) | 代码优先轻量级跨端引擎 (C / Lua) | `Game Engine` | 强烈推荐 | ⭐ 9.11k<br><sub>2026-12-26</sub> | 极速、轻量且久经商业考验的跨平台开源 2D Lua 游戏引擎框架，支持桌面端、iOS 与 Android 高效分发。<br><sub>💡 基于 LuaJIT 与 SDL2/OpenGL 提供极低延迟的渲染、音频、GLSL 着色器与 Box2D 物理接口；支撑了《Balatro（小丑牌）》等全球千万级销量的现象级商业独立游戏，…</sub> | `下载官方运行时执行 love ./my_game_folder 或打包为独立跨平台可执行文件` |
| 12 | [**Macroquad**](https://github.com/not-fl3/macroquad) | Rust 数据驱动引擎与图形底座 | `Game Engine` | 强烈推荐 | ⭐ 4.80k<br><sub>2026-08-18</sub> | 极简、极速编译且零系统级复杂依赖的跨平台 Rust 代码优先 2D/轻量 3D 游戏库，非常适合独立原型开发与 Game Jam。<br><sub>💡 深受 raylib 启发，剔除繁琐生命周期与重度编译依赖，增量编译仅需数秒，几乎零配置即可一键构建 Windows、Linux、macOS、HTML5/WASM、Android 与 iOS…</sub> | `cargo add macroquad` |
| 13 | [**Avian**](https://github.com/avianphysics/avian) | Rust 数据驱动引擎与图形底座 | `SDK/Library` | 强烈推荐 | ⭐ 3.35k<br><sub>2026-11-30</sub> | 专为 Bevy 游戏引擎原生构建的模块化、ECS 驱动型 2D 与 3D 实时物理仿真与碰撞检测引擎。<br><sub>💡 前身为 bevy_xpbd，摒弃外部物理世界同步开销，所有刚体、碰撞体与关节直接作为原生 Bevy ECS 组件存储与调度，支持确定性仿真与空间查询。</sub> | `cargo add avian3d 或 cargo add avian2d` |
| 14 | [**@react-three/rapier**](https://github.com/pmndrs/react-three-rapier) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 强烈推荐 | ⭐ 2.56k<br><sub>2026-10-12</sub> | 专为 React Three Fiber 设计的 Rapier WASM 3D 物理引擎封装库，通过 `<Physics>` 与 `<RigidBody>` 组件实现即插即用的声明式物理仿真。<br><sub>💡 支持基于网格自动推导凸包/三角网格碰撞体（Cuboid/Ball/Trimesh）、物理调试线框、关节系统、实例化刚体与帧率无关的固定步长物理循环。</sub> | `npm install @react-three/rapier` |
| 15 | [**glTF-Transform**](https://github.com/donmccurdy/glTF-Transform) | Web 3D 核心引擎与资产管线 | `Tool` | 强烈推荐 | ⭐ 2.25k<br><sub>2026-12-18</sub> | 运行于 Node.js 与 Web 端的模块化 glTF 2.0 3D 模型底层处理、优化与自动化资产管线 SDK 及 CLI 工具。<br><sub>💡 脱离 Blender 等重型 DCC 软件，通过代码或 CLI 无损批处理网格合并、纹理 KTX2/BasisU 转码、Draco 与 Meshopt 几何压缩，显著降低 Web 3D 首…</sub> | `npm install --global @gltf-transform/cli && gltf-transform optimize i…` |
| 16 | [**Koota**](https://github.com/pmndrs/koota) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 前沿追踪 | ⭐ 783<br><sub>2026-12-29</sub> | Poimandres 推出的基于 ECS（实体-组件-系统）架构的高性能状态管理库，专为 Web 3D 游戏、实时仿真与空间计算应用打造。<br><sub>💡 针对实时高帧率游戏与 XR 场景采用面向数据的 SoA 内存布局优化查询性能，同时提供细粒度 React Hooks 桥接，兼顾 60/120fps 游戏循环与 UI 响应式同步。</sub> | `npm install koota` |
| 17 | [**@playcanvas/react**](https://github.com/playcanvas/react) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 前沿追踪 | ⭐ 560<br><sub>2026-12-24</sub> | PlayCanvas 官方推出的 React 声明式 3D 场景开发套件，内置完整的资产流式加载、物理与渲染管线集成。<br><sub>💡 将 PlayCanvas v2 引擎的实体组件模型、资产注册表、物理碰撞与高斯泼溅渲染无缝暴露为声明式 React 组件，兼得引擎级性能与现代前端开发体验。</sub> | `npm install @playcanvas/react playcanvas` |
| 18 | [**Sokol**](https://github.com/floooh/sokol) | 代码优先轻量级跨端引擎 (C / Lua) | `SDK/Library` | 进阶扩展 | ⭐ 10.6k<br><sub>2026-12-27</sub> | 采用 STB 风格单头文件设计的极简跨平台 C 图形、窗口、输入与音频抽象库，是自研超轻量跨端 3D/2D 引擎与 WebAssembly 原生渲染器的黄金底座。<br><sub>💡 仅由数个零依赖单文件头文件（`sokol_gfx.h`、`sokol_app.h`、`sokol_audio.h`）组成，原生对接 Metal、D3D11、OpenGL 与 WebGPU，…</sub> | `直接将 sokol_gfx.h 与 sokol_app.h 单头文件引入 C/C++/Zig/Rust 工程编译` |
| 19 | [**Threlte**](https://github.com/threlte/threlte) | 声明式 3D 框架与 WASM 物理生态 | `SDK/Library` | 进阶扩展 | ⭐ 3.38k<br><sub>2026-12-29</sub> | 面向 Svelte 生态的声明式、响应式 Three.js 3D Web 应用与游戏开发框架。<br><sub>💡 充分发挥 Svelte 编译期响应式与无虚拟 DOM 优势，官方内置 `@threlte/gltf` 模型转组件工具、`@threlte/rapier` 物理集成以及 `@threlte/…</sub> | `npm install three @threlte/core @threlte/extras` |
| 20 | [**Are We Game Yet?**](https://arewegameyet.rs/) ([GitHub](https://github.com/rust-gamedev/arewegameyet)) | Rust 数据驱动引擎与图形底座 | `Guide` | 进阶扩展 | ⭐ 776<br><sub>2026-12-28</sub> | 由 Rust 游戏开发工作组维护的权威生态追踪门户与选型指南，全景索引 Rust 游戏引擎、中间件与工具链。<br><sub>💡 系统分类追踪 Rust 生态下的 2D/3D 引擎、ECS 框架、图形渲染、物理仿真、音频、网络同步与 GUI 库成熟度，沉淀大量开源商业游戏案例。</sub> | `直接通过浏览器访问 https://arewegameyet.rs 按技术栈维度检索 Crates` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Bevy 官方可视化编辑器与下一代场景系统（BSN / Next-Gen Scene）落地进程，评估其向主流商业团队渗透的工程成熟度
- [ ] WebGPU Compute Shader 在浏览器端百万级粒子仿真、GPU 驱动间接绘制（Indirect Drawing）与实时物理求解中的规模化应用
- [ ] 3D Gaussian Splatting (3DGS) 与传统多边形 glTF 网格在 PlayCanvas / Three.js 管线中的混合光照及压缩传输标准演进
- [ ] Three Shader Language (TSL) 与原生 WGSL 结合大模型程序化着色器生成（AI-Assisted Shader Authoring）的标准化工作流
- [ ] Rust 游戏生态基于 WebAssembly Component Model 与 WebGPU 实现的“单代码库原生 + 浏览器零损耗同源分发”架构实践
- [ ] Poimandres 生态（R3F + Koota ECS + pmndrs/uikit）在 Apple Vision Pro / Android XR 等空间计算 WebXR 消费级应用中的交互范式演进
- [ ] raylib v6 CPU 软光栅后端（rlsw）与轻量级代码优先框架在 RISC-V 开源掌机、嵌入式终端及高创意独立游戏爆款中的商业表现

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
