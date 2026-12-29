# 05. AI 2D 游戏立绘、像素精灵图 (Pixel Art) 与骨骼动画工具

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=ai-2d-sprites-pixelart) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理独立游戏与商业 2D 研发的全链路美术工具生态，涵盖 Aseprite/LibreSprite/Pixelorama 等开源像素画工作站、ComfyUI 像素 LoRA 与八方向角色序列帧 AI 生成方案、伪像素网格还原算法、Spine/Rive/Inochi2D/DragonBones 2D 骨骼蒙皮与交互状态机，以及 Laigter 法线光照增强和 Free Texture Packer 图集打包管线。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **95,130** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、2D 游戏美术管线的范式跃迁：从手工逐帧到“AI 晶格生成 + 骨骼/状态机驱动”

在独立游戏与商业 2D 研发中，角色立绘、多方向像素精灵图（Sprite Sheet）与动作序列帧长期占据最高的人力工时成本。早期将通用扩散模型引入 2D 游戏管线时，普遍面临**“伪像素（Mixels）”网格错位、抗锯齿半透明杂色泛滥、多视角角色服装特征漂移**三大工程痛点。进入 2025—2026 年，行业工具链已完成向**原生像素晶格建模、八方向空间一致性控制、MCP 智能体协同及实时交互状态机**的系统性升级。

### 二、四大核心工具生态拆解

1. **像素绘制与 MCP 智能体底座**：**Aseprite** 凭借强大的时间轴、Lua 脚本与无头 CLI 稳居行业基准，并通过 **pixel-mcp** 等开源 MCP Server 让编码 Agent 能直接读写图层与动画帧；追求纯开源免付费方案的团队，可无缝采用 GPL 分支 **LibreSprite**，或选用基于 Godot 引擎构建、原生支持等距/六边形 Tilemap 与非破坏性特效的 **Pixelorama**。
2. **AI 像素 LoRA 与八方向帧序列生成**：在敏捷云端与 IDE 协同侧，**PixelLab** 提供了高一致性的 4/8 方向转身网格生成、骨骼引导序列帧与官方远程 MCP 接口；在本地私有化 ComfyUI 管线中，**Retro Diffusion (`rd-flow-64`)** 实现了在原生 64x64 离散晶格上直接采样，配合 **SDXL Pixel Art LoRA (`nerijs/pixel-art-xl`)**、**SpriteKiln** 八方向工作流套件以及 **unfake.py**（Rust 加速网格对齐与 Wu 色彩量化库），打通了从概念设计到纯净 1:1 游戏可用精灵的自动化闭环。
3. **2D 骨骼蒙皮与动态立绘状态机**：重度动作与换装需求仍由工业标准 **Spine Runtimes** 主导；**Rive Runtime** 以 MIT 开源 C++ 渲染内核与可视化状态机（State Machine）重塑了交互式 UI 与动态角色；而 **Inochi2D (`inochi-creator`)**、**DragonBones** 与 Blender **COA Tools** 则构建起完整的免版税开源立绘变形与剪纸骨骼生态。
4. **HD-2D 光照增强与图集优化**：定稿后的序列帧通过 **Laigter** 一键反推 2D 法线与高光贴图以赋能引擎动态光照，最终交由 **Free Texture Packer** 完成透明裁边、最优矩形排布与多引擎图集元数据导出。

## ⚡ 实操落地路线

1. 步骤 1【视觉定调与基准立绘】：锁定项目分辨率网格（如 32x32 或 64x64）与全局受限调色板（Lospec），使用 ComfyUI + Pixel Art XL LoRA 或原生晶格模型 rd-flow-64 产出角色正面设定基准图。
2. 步骤 2【八方向扩展与动作帧生成】：将单张基准角色输入 PixelLab（支持 MCP 直接调用）或本地 ComfyUI SpriteKiln 工作流，生成空间一致的 4/8 方向转身视图及行走、待机、攻击序列帧初稿。
3. 步骤 3【伪像素网格清洗与量化】：通过 unfake.py 脚本或 ComfyUI Pixel Art Nodes 批量执行像素步长检测、Wu 算法调色板强制收敛、孤立锯齿消除与 Alpha 透明通道剥离，确保严格 1:1 像素晶格对齐。
4. 步骤 4【帧动画精修或 2D 骨骼绑定】：像素路线导入 Aseprite（可配合 pixel-mcp）/ Pixelorama / LibreSprite 补齐打击感拖影帧（Smear Frames）；高清立绘路线则拆分 PSD 图层导入 Spine、Rive 或开源 Inochi Creator 完成网格蒙皮、物理摆动与交互状态机连线。
5. 步骤 5【HD-2D 法线烘焙与图集打包】：将像素序列帧送入 Free Texture Packer 执行透明像素裁边与 MaxRects 紧密排布导出引擎图集，再用 Laigter 同步生成配套法线与高光贴图，最终接入 Godot / Unity / Phaser 渲染管线。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["角色设定与单图参考"] --> B{"2D 美术管线分支"}
    B -->|"像素帧动画路线"| C["AI 八方向与序列帧生成: PixelLab / SpriteKiln / rd-flow-64"]
    C --> D["网格对齐与调色板量化: unfake.py / Pixel Art Nodes"]
    D --> E["逐帧精修与 MCP 控制: Aseprite / Pixelorama / LibreSprite"]
    B -->|"高清立绘与矢量路线"| F["分层图层拆解与三角网格划分"]
    F --> G["2D 骨骼蒙皮与状态机: Spine / Rive / Inochi2D / COA Tools"]
    E --> H["2D 法线与高光贴图生成: Laigter"]
    H --> I["透明裁边与图集打包: Free Texture Packer"]
    G --> J["游戏引擎运行时接入: Godot / Unity / PixiJS / Phaser"]
    I --> J
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Aseprite**](https://github.com/aseprite/aseprite) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 必看核心 | ⭐ 41.9k<br><sub>2026-12-28</sub> | 2D 独立游戏行业公认的像素画与逐帧精灵动画标杆编辑器，源码公开托管于 GitHub，拥有极丰富的调色板、Lua 扩展与 AI/MCP 插件生态。<br><sub>💡 像素画与逐帧精灵动画行业黄金标准；支持洋葱皮、图层组、Tilemap 模式、色轮和谐规则、Lua 脚本批处理及强大的无头 CLI 自动化导出管线。</sub> | `可从官网/Steam 购买预编译版，或克隆 https://github.com/aseprite/aseprite 使用 CMake +…` |
| 2 | [**Pixelorama**](https://github.com/Orama-Interactive/Pixelorama) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 必看核心 | ⭐ 11.6k<br><sub>2026-12-27</sub> | 采用 GDScript 基于 Godot 引擎研发的高颜值开源像素美术与瓦片动画多面手，对 Godot 独立游戏管线具有极佳的亲和度。<br><sub>💡 基于 Godot Engine 构建的全功能现代开源像素工作站；内置矩形/等距(Isometric)/六边形瓦片地图图层、非破坏性图层特效、3D 辅助参考层与命令录制器。</sub> | `支持通过 GitHub Releases 或 itch.io 免费下载跨平台桌面版，亦可在官网直接在浏览器 Web 端运行；支持导出 Go…` |
| 3 | [**LibreSprite**](https://github.com/LibreSprite/LibreSprite) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 必看核心 | ⭐ 9.12k<br><sub>2026-12-25</sub> | 完全免费开源（GPLv2）的像素精灵绘制与帧动画编辑器，为预算有限的独立开发者与开源游戏项目提供无商业限制的经典 Aseprite 体验。<br><sub>💡 源自 Aseprite 最后一个 GPLv2 开源提交的完全免费开源分支；保留经典像素绘制、调色板索引、多图层时间轴与精灵图集导出工作流。</sub> | `直接从 GitHub Releases 下载 Windows / macOS / Linux / Flatpak 免费安装包开箱即用，无需…` |
| 4 | [**Spine Runtimes**](https://github.com/EsotericSoftware/spine-runtimes) | 2D 骨骼动画与动态立绘绑定 | `SDK/Library` | 必看核心 | ⭐ 5.42k<br><sub>2026-12-24</sub> | 商业与精品独立 2D 游戏骨骼动画领域的绝对工业标准运行时库，以极高的内存效率实现丝滑角色动作混合、局部换装与程序化视线追踪。<br><sub>💡 涵盖 Unity、Unreal、Godot、PixiJS、Phaser、Cocos、Flutter 及原生 C/C++/C# 的全平台官方运行时；完整支持自由网格变形(FFD)、IK/变换…</sub> | `按目标游戏引擎引入对应子目录包（如 spine-unity、spine-godot 或 @esotericsoftware/spine-p…` |
| 5 | [**Rive Runtime**](https://github.com/rive-app/rive-runtime) | 2D 骨骼动画与动态立绘绑定 | `SDK/Library` | 必看核心 | ⭐ 1.31k<br><sub>2026-12-29</sub> | 新一代实时交互设计与 2D 骨骼状态机动画开源运行时，在现代游戏动态 HUD、卡牌交互特效及事件驱动角色立绘中正快速普及。<br><sub>💡 MIT 协议开源的高性能 C++ 核心运行时与渲染管线；首创将矢量/位图骨骼变形动画与可视化交互状态机（State Machine）及数据绑定封装在超轻量的 .riv 二进制格式中。</sub> | `在 Rive 编辑器中完成骨骼绑定与布尔/数值状态机连线并导出 .riv，随后集成 rive-unity、rive-flutter、riv…` |
| 6 | [**Free Texture Packer**](https://github.com/odrick/free-tex-packer) | 精灵图集打包与 2D 光照增强管线 | `Tool` | 必看核心 | ⭐ 1.30k<br><sub>2026-11-24</sub> | 集跨平台桌面 GUI、Web 在线端与 Node.js CLI 构建插件于一体的全能开源精灵图集打包器，显著降低游戏引擎 Draw Call 与显存占用。<br><sub>💡 商业软件 TexturePacker 最强 MIT 开源替代方案：支持 MaxRects 最优矩形排布、透明像素自动裁边(Trim)、重复帧合并、90 度旋转、多图集自动分包及既有图集反向…</sub> | `可直接使用桌面客户端或 Web 版拖拽文件夹打包；CI/CD 自动化构建可安装 free-tex-packer-core 或 free-t…` |
| 7 | [**PixelLab (AI Pixel Art & MCP Platform)**](https://www.pixellab.ai) | AI 像素生成与八方向序列工具 | `Platform` | 必看核心 | —<br><sub>商业平台 / 2025-2026 高速…</sub> | 面向 2D 游戏开发的专业级 AI 像素美术平台，彻底攻克了角色 4/8 方向一致性旋转、多帧骨骼动画驱动与无缝地图块生成的行业难题。<br><sub>💡 专精游戏级像素资产生成：支持从单张角色参考图一键生成 4/8 方向转身图（3x3 网格）、骨骼引导行走/攻击帧动画、无缝 Wang Tileset，并提供官方远程 MCP Server 与…</sub> | `在 Web 端或 Aseprite 扩展中使用；在 Cursor / Claude Code 中配置远程 MCP：{"mcpServers…` |
| 8 | [**Universal LPC Spritesheet Character Generator**](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator) | 精灵图集打包与 2D 光照增强管线 | `Asset Pack` | 强烈推荐 | ⭐ 2.34k<br><sub>2026-12-23</sub> | 开源社区规模最大的模块化 2D RPG 角色精灵动作图集生成器，既是俯视角游戏原型开发的宝库，也是 AI 多方向像素角色训练的重要参考标准。<br><sub>💡 基于开源 LPC 美术标准的在线与离线模块化像素角色组装器；内置数百种身体、肤色、发型、铠甲与武器图层，一键合成包含四方向行走、奔跑、挥砍、刺击、弓箭、施法完整帧的标准大图集。</sub> | `可直接克隆仓库在本地浏览器打开 index.html 零配置离线组合导出 PNG 图集与制作者署名清单（CC-BY-SA 3.0 / GP…` |
| 9 | [**Laigter**](https://github.com/azagaya/laigter) | 精灵图集打包与 2D 光照增强管线 | `Tool` | 强烈推荐 | ⭐ 1.46k<br><sub>2026-12-24</sub> | 让扁平 2D 像素精灵瞬间获得现代 HD-2D 动态点光源体积感与金属高光反射的开源法线/视差贴图自动烘焙神器。<br><sub>💡 专为 2D 精灵与像素画定制的光照贴图生成器；输入扁平 2D 角色或瓦片图集，即可一键生成法线贴图(Normal)、高光贴图(Specular)、视差(Parallax)与环境光遮蔽(AO…</sub> | `从 GitHub Releases 下载独立桌面程序，导入打包好的 Sprite Atlas 或单帧 PNG，调节边缘斜面软硬度与凸起高度…` |
| 10 | [**Inochi Creator (Inochi2D)**](https://github.com/Inochi2D/inochi-creator) | 2D 骨骼动画与动态立绘绑定 | `Tool` | 强烈推荐 | ⭐ 1.30k<br><sub>2025-06-16</sub> | 面向二次元动态角色立绘、AVG 视觉小说与虚拟化身的开源实时 2D 网格变形绑定软件，打破了商业 Live2D 闭源授权限制。<br><sub>💡 完全免费开源的 Live2D 强力替代工具；支持导入 PSD / Krita ORA 分层立绘、自定义三角网格蒙皮变形、2.5D 头部与躯干视差参数矩阵绑定以及头发服饰实时物理模拟。</sub> | `从 GitHub Releases 下载跨平台 Inochi Creator 完成立绘网格绑定并导出 .inp / .inx 格式，可通过…` |
| 11 | [**unfake.py**](https://github.com/painebenjamin/unfake.py) | AI 像素生成与八方向序列工具 | `SDK/Library` | 强烈推荐 | ⭐ 67<br><sub>2026-07-30</sub> | 专为治愈通用 AI 模型“伪像素（Mixels）”顽疾而生的 Rust 加速 Python 像素网格自动对齐与色彩量化清洗库。<br><sub>💡 内置 Rust 高性能扩展，自动估算 AI 伪像素图像的隐藏网格步长，结合 Wu 色彩量化算法、边缘孤立杂点剔除与背景抠图，将模糊 AI 图还原为严格的 1:1 整数倍像素图。</sub> | `通过 pip install unfake.py 安装 CLI 或 Python SDK，在资产入库脚本中批量调用即可自动清洗 Midjo…` |
| 12 | [**ComfyUI Pixel Art Nodes**](https://github.com/thalismind/comfyui-pixel-art-nodes) | AI 像素生成与八方向序列工具 | `GitHub Repo` | 强烈推荐 | ⭐ 28<br><sub>2026-12-28</sub> | ComfyUI 像素游戏美术管线的核心后处理与图集编排节点包，解决了扩散模型输出色彩数超标与精灵帧切片对齐问题。<br><sub>💡 提供像素网格智能下采样、自定义调色板（Lospec 兼容）色彩映射量化、抖动算法处理、Sprite Sheet 行列自动切片与重组等 ComfyUI 专用节点。</sub> | `在 ComfyUI Manager 中搜索 comfyui-pixel-art-nodes 一键安装，串联在 VAE Decode 节点之…` |
| 13 | [**Pixel Art XL (nerijs/pixel-art-xl)**](https://huggingface.co/nerijs/pixel-art-xl) | AI 像素生成与八方向序列工具 | `Model` | 强烈推荐 | —<br><sub>社区标杆开源权重</sub> | Hugging Face 与 ComfyUI 社区广泛采用的基准级 SDXL Pixel Art LoRA 权重模型，兼容 ControlNet OpenPose/Depth 约束进行可控游戏资产生产。<br><sub>💡 适配 Stable Diffusion XL (SDXL 1.0) 的高人气像素风 LoRA；无需生僻触发词即可稳定输出平涂色块干净、轮廓锐利的像素道具、等距场景与角色立绘。</sub> | `下载 safetensors 权重放入 ComfyUI/models/loras/，搭配 SDXL Base 模型（建议 CFG 7.0，…` |
| 14 | [**pixel-mcp (Aseprite MCP Server)**](https://github.com/willibrandon/pixel-mcp) | AI 像素生成与八方向序列工具 | `MCP Server` | 前沿追踪 | ⭐ 171<br><sub>2025-10-18</sub> | 连接大模型 Agent 与 Aseprite 原生像素编辑引擎的开源 MCP 服务器，实现了代码逻辑与像素精灵工程文件的双向可编程协同。<br><sub>💡 将 Aseprite 的画布创建、调色板管理、几何阴影抖动（Dithering）、图层编辑与多帧动画导出能力封装为标准化 MCP 工具集，供 Claude / Cursor 等编码 Age…</sub> | `克隆仓库构建并将 pixel-mcp 注册至支持 MCP 的客户端配置中，指向本地 Aseprite 可执行文件路径，即可让 AI 助手以…` |
| 15 | [**Retro Diffusion rd-flow-64**](https://github.com/Retro-Diffusion/rd-flow-64) | AI 像素生成与八方向序列工具 | `Model` | 前沿追踪 | ⭐ 121<br><sub>2026-11-25</sub> | 由 Retro Diffusion 团队开源的原生 64x64 像素网格流匹配文生图模型，代表了“原生晶格推理”替代“高清扩散+降采样”的新一代 AI 像素美术技术路线。<br><sub>💡 271M 参数量的原生像素晶格生成模型，直接在 64x64 离散像素空间采样而非对高分辨率图像做后处理下采样，从底层架构消除混色模糊与错位伪像素。</sub> | `git clone https://github.com/Retro-Diffusion/rd-flow-64 && pip instal…` |
| 16 | [**SpriteKiln (ComfyUI 2D Game Art Suite)**](https://github.com/brunocpf/spritekiln) | AI 像素生成与八方向序列工具 | `GitHub Repo` | 前沿追踪 | ⭐ 91<br><sub>2026-12-25</sub> | 聚焦本地私有化 2D 游戏资产管线的 ComfyUI 综合扩展套件，打通了八方向角色转身、帧动画图集与骨骼切分部件生成的完整工作流。<br><sub>💡 专为本地 2D 游戏美术量产设计的 ComfyUI 节点与工作流全家桶，涵盖 32-bit 角色 8 方向旋转视图生成、动作帧序列图集拼合、无缝瓦片以及 2D 骨骼切分部件（Cut-out…</sub> | `进入 ComfyUI/custom_nodes/ 目录执行 git clone https://github.com/brunocpf/s…` |
| 17 | [**Piskel**](https://github.com/piskelapp/piskel) | 像素精灵与帧动画编辑器 | `GitHub Repo` | 进阶扩展 | ⭐ 13.1k<br><sub>2026-12-22</sub> | 轻量级开源 Web 与桌面像素精灵动画绘制工具，学习成本极低，非常适合 Game Jam 敏捷资产创作与教学演示。<br><sub>💡 极简直观的逐帧像素动画界面，支持实时 FPS 动画预览、对称画笔、抖动笔刷及一键拼合导出 ZIP 帧序列、PNG Spritesheet 或动态 GIF。</sub> | `克隆仓库执行 npm install && grunt 构建本地 Web 服务，或直接下载官方离线桌面客户端用于 Game Jam 快速原…` |
| 18 | [**Synfig Studio**](https://github.com/synfig/synfig) | 2D 骨骼动画与动态立绘绑定 | `Tool` | 进阶扩展 | ⭐ 2.59k<br><sub>2026-12-27</sub> | 功能深厚的开源跨平台 2D 矢量补间与骨骼扭曲动画软件，适用于独立游戏 2D 过场动画及高分辨率手绘风横版动作序列生产。<br><sub>💡 工业级开源 2D 矢量补间与位图骨骼变形（Skeleton Distortion）动画系统，支持非线性时间曲线、图层遮罩合成、口型同步及高清 PNG 序列帧批量渲染导出。</sub> | `从官网或 GitHub Releases 下载 Windows / macOS / Linux 安装包，适合导入高清手绘角色绘制骨骼变形关…` |
| 19 | [**Awesome Pixel Art**](https://github.com/Siilwyn/awesome-pixel-art) | 精灵图集打包与 2D 光照增强管线 | `Awesome List` | 进阶扩展 | ⭐ 1.31k<br><sub>2026-12-03</sub> | GitHub 上结构最清晰的像素艺术技法教程、调色板规范与工具生态精选指南，助力技术美术建立正统像素审美与工程标准。<br><sub>💡 系统汇编像素美术核心知识体系：涵盖抗锯齿取舍、色彩理论、抖动(Dithering)阴影、八方向行走与攻击关键帧拆解教程、调色板社区索引及经典像素游戏视觉工程复盘。</sub> | `在线阅读 GitHub README 作为团队像素美术风格规范制定（Art Bible）及 AI 像素后处理 Prompt/色彩约束设计的…` |
| 20 | [**COA Tools (Blender 2D Cutout Animation)**](https://github.com/ndee85/coa_tools) | 2D 骨骼动画与动态立绘绑定 | `Tool` | 进阶扩展 | ⭐ 981<br><sub>2024-05-02</sub> | 将开源 3D 巨头 Blender 转化为专业 2D 骨骼蒙皮与剪纸动画工作站的经典插件，为熟悉 Blender 的团队提供零成本 Spine 替代管线。<br><sub>💡 在 Blender 内构建完整的 2D 剪纸骨骼动画（Cutout Animation）工作流：支持 PSD/GIMP 图层脚本导出、轮廓自动三角化网格生成、骨骼权重绘制、IK 拉伸约束及…</sub> | `在 Blender 插件偏好设置中安装 COA Tools ZIP 包（Blender 4.x 用户可选用社区兼容分支），开启 2D 正交…` |
| 21 | [**DragonBonesJS**](https://github.com/DragonBones/DragonBonesJS) | 2D 骨骼动画与动态立绘绑定 | `SDK/Library` | 进阶扩展 | ⭐ 870<br><sub>2026-12-12</sub> | 国内与海外独立开发者广泛使用的零授权费 2D 骨骼动画开源运行时生态，适合轻量级 Web 游戏、微信小游戏与独立 2D 项目。<br><sub>💡 免费 2D 骨骼与网格蒙皮动画方案 DragonBones（龙骨）的核心 TypeScript/JS 运行时，支持骨骼层级、IK 约束、时间轴事件回调与纹理集动态替换。</sub> | `可直接配合 PixiJS / Phaser / Egret 在 Web 与小游戏端加载 DragonBones JSON/二进制骨骼文件；…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 原生像素晶格扩散/流匹配模型（如 Retro Diffusion rd-flow 架构向 128x128 及多帧时序一致性扩展，彻底淘汰高清图下采样路线）
- [ ] MCP 驱动的 IDE 内置 2D 美术自动化（通过 PixelLab MCP 与 Aseprite MCP 实现代码提交时同步按需生成和热更新角色动作图集）
- [ ] AI 自动分层拆件与一键 2D 骨骼蒙皮（从单张扁平角色立绘利用分割与重绘大模型自动补全遮挡部位并直出 Spine / Inochi2D 网格权重）
- [ ] Rive 状态机与游戏逻辑层的深度融合（以事件驱动的矢量/骨骼混合 .riv 状态机替代传统硬编码动画状态树与复杂游戏 HUD）
- [ ] 3D-to-2D 像素化实时渲染与预烘焙混合管线（利用 Blender/Godot 正交像素着色器结合 AI 风格迁移快速量产全八方向战斗动作帧）
- [ ] 端侧轻量化 ComfyUI 游戏资产工作流（基于 FLUX / SDXL 蒸馏加速的本地低显存八方向旋转与无缝 Wang Tileset 实时生成插件）

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
