# 10. 微信小游戏 / 抖音小游戏适配、首包优化与 IAA 流量主变现

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=wechat-douyin-minigames) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理微信与抖音双端小游戏从跨引擎导出适配（Unity/团结引擎官方快适配、抖音 TTSDK、Godot 4 双端导出、Cocos/Laya 原生管线）、4MB 首包瘦身与 CDN 流式分包优化，到个人开发者免版号纯 IAA（激励视频+插屏广告）流量主开通门槛、必接机审规范及熟人社交/短视频录屏裂变分享钩子的完整技术与商业化体系。

**本专题统计**：收录 **16** 条精选资源 ｜ GitHub 累计 **20,297** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 跨引擎转译与沙箱适配架构
微信与抖音小游戏运行在无标准 DOM/BOM 的定制 JS/WebGL 沙箱中。**Cocos Creator** 与 **LayaAir** 依托引擎分离插件（免占主包配额）领跑轻量赛道；**Unity 与团结引擎**借助微信官方 `minigame-tuanjie-transform-sdk` 与抖音 **TTSDK（原 StarkSDK）** 实现 WebAssembly 快适配迁移；**Godot 4** 亦通过 `godot_for_minigame` 等插件打通了 `WXMEMFS` 文件系统与 `.wasm.br` 双端导出链路。

### 二、 首包 4MB 红线与分包加载优化
针对微信主包 ≤4MB（总分包 ≤30MB）的硬限制，需执行三层瘦身：**代码层**开启引擎模块剔除、IL2CPP 裁剪与 WASM 分包，或用 **PuerTS** 将逻辑迁至宿主 JS；**包体层**在 `game.json` 拆分普通分包与独立分包；**资源层**采用 ASTC 纹理压缩、**Luban** 二进制表与 **YooAsset** 远端 CDN 按需流式缓存，并配合 **HybridCLR** 实现 WebGL 端 C# 热更新。

### 三、 个人开发者 IAA 门槛与流量主变现
个人开发者虽不可接入内购（IAP），但纯广告变现（IAA）免游戏版号，仅需**软件著作权（软著）**与自审备案即可上架。微信端累计 **UV > 500** 即可开通流量主；抖音端需在提审前强制接入**侧边栏复访**（`tt.checkScene` / `tt.navigateToScene`）以通过机审。变现以高 eCPM **激励视频**（复活、双倍收益、试用皮肤）为核心，辅以频控**插屏广告**，严格依据 `res.isEnded` 完播发奖并杜绝诱导点击。

### 四、 双端差异化裂变分享钩子
微信端深耕**社交关系链**：通过 `wx.shareAppMessage` 与 `shareTicket` 群卡片，联动开放数据域（`OpenDataContext`）渲染好友/群排行与超越提醒；抖音端发力**短视频内容裂变**：利用 `tt.getGameRecorderManager()` 自动录制高光或搞笑失败片段，引导一键拍抖音挂载锚点，构建“短视频自然流 → 侧边栏复访留存 → 激励视频变现”增长闭环。

## ⚡ 实操落地路线

1. 资质前置与引擎选型：提前办理计算机软件著作权（软著）满足纯 IAA 免版号合规要求；轻量 2D/3D 优选 Cocos/LayaAir，存量项目或独立开发选用 Unity/团结引擎（minigame-tuanjie-transform-sdk / TTSDK）或 Godot 4 双端导出插件。
2. 首包 4MB 极限裁剪：剔除无用物理/UI 引擎模块，开启 IL2CPP 高级别代码裁剪与 .wasm.br Brotli 压缩，纹理统一启用 ASTC 格式，首包仅保留启动闪屏、加载进度条与主包必需的开放数据域（minigame-canvas-engine）。
3. 分包规划与 CDN 流式缓存：在 game.json 中拆分核心玩法分包（总和 ≤30MB），重度美术与音频资源通过 YooAsset 或引擎远程 Bundle 托管至对象存储 CDN，实现首屏秒开与边玩边下缓存管理。
4. 双端必接底座与合规机审：接入中宣部防沉迷实名校验；抖音端必须在启动入口监听 tt.onShow 并完整实现“侧边栏复访领奖 UI”（tt.checkScene + tt.navigateToScene），确保一次性通过自动化机审。
5. 社交与内容裂变钩子埋点：微信端设计复活/求助动态文案卡片（wx.shareAppMessage + shareTicket）与“即将超越好友”排行榜钩子；抖音端使用 tt.getGameRecorderManager 自动截取通关/搞笑失败 15 秒高光视频引导一键拍抖音挂载。
6. 流量主开通与 IAA 频控调优：微信端突破 500 累计 UV 后立即开通流量主，围绕核心痛点（危急复活、离线双倍、稀有道具试用）部署全局单例预加载激励视频（严格校验 res.isEnded 发奖），并在关卡结算间歇叠加带冷却时间的插屏广告最大化 ARPU。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["多引擎研发 (Unity/团结/Godot 4/Cocos)"] --> B["首包极限瘦身 (<4MB) & WASM/ASTC 压缩"]
    B --> C["分包架构 (普通/独立分包 + YooAsset CDN 流式加载)"]
    C --> D{"双端宿主沙箱与合规适配"}
    D -->|"微信 WXSDK (软著备案)"| E["累计 >500 UV 开通流量主 + 开放数据域群排行裂变"]
    D -->|"抖音 TTSDK (软著备案)"| F["必接侧边栏复访过机审 + 高光录屏拍抖音挂载裂变"]
    E --> G["纯 IAA 变现飞轮 (激励视频完播发奖 + 插屏冷却频控)"]
    F --> G
```

## 📚 精选索引表（共 16 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**minigame-tuanjie-transform-sdk (微信小游戏 Unity/团结引擎官方转换 SDK)**](https://github.com/wechat-miniprogram/minigame-tuanjie-transform-sdk) | 引擎导出与官方转换插件 | `SDK/Library` | 必看核心 | ⭐ 217<br><sub>2026-12-28</sub> | 微信官方推出的 Unity 与团结引擎 WebGL 转微信小游戏核心转换 SDK（原快适配工具演进版），允许现有 Unity 项目无需重写核心业务逻辑即可编译为高性能 WebAssembly 小游戏包体。<br><sub>💡 微信官方持续维护的最新 UPM 转换包；支持一键生成小游戏工程、AutoStreaming 首包资源剥离、WASM 代码分包、WXAssetBundle 缓存淘汰及激励视频/分享/开放数据…</sub> | `在 Unity 或团结引擎 Package Manager 中通过 Git URL 添加 https://github.com/wecha…` |
| 2 | [**团结引擎 (Tuanjie Engine) 微信/抖音小游戏原生部署方案**](https://docs.unity.cn/cn/tuanjiemanual/Manual/WXminigame.html) | 引擎导出与官方转换插件 | `Game Engine` | 必看核心 | —<br><sub>Active / Commercial…</sub> | Unity 中国针对本土生态定制的游戏引擎小游戏解决方案，在标准 WebGL 基础上专门做了小游戏 WASM 内存减半优化、首包自动流式裁剪及双端一键打包集成。<br><sub>💡 针对国内小游戏沙箱深度重写底层内存分配器，显著压降 WebGL 运行时内存占用；原生整合小游戏宿主构建面板与无线真机 Profile 性能诊断。</sub> | `下载团结引擎 Hub 安装微信小游戏 Target Support 模块，在 Build Settings 中直接切换至 WeChat M…` |
| 3 | [**微信小游戏官方分包加载与独立分包技术指南**](https://developers.weixin.qq.com/minigame/dev/guide/base-ability/package.html) | 首包瘦身、分包加载与热更管线 | `Guide` | 必看核心 | —<br><sub>Official Docs</sub> | 微信开放文档关于小游戏包体拆分、异步按需加载与独立分包免主包启动的官方权威规范，是解决“主包超 4MB 无法预览上传”的首要必读文档。<br><sub>💡 明确界定主包 ≤4MB、全部分包总和 ≤30MB、单个独立分包 ≤4MB 的审核硬指标，以及开放数据域（openDataContext）目录必须置于主包不可分包的防踩坑约束。</sub> | `在工程根目录 game.json 中声明 subpackages 数组（指定 name 与 root），在启动页渲染后调用 wx.load…` |
| 4 | [**微信小游戏官方激励视频与插屏广告接入指南**](https://developers.weixin.qq.com/minigame/dev/guide/open-ability/ad/rewarded-video-ad.html) | IAA 流量主变现与裂变分享钩子 | `Guide` | 必看核心 | —<br><sub>Official Docs</sub> | 微信开放文档针对 IAA 小游戏最核心的激励视频（RewardedVideoAd）与插屏广告（InterstitialAd）提供的 API 规范、状态机流转及合规风控指南。<br><sub>💡 详述激励视频全局单例预加载复用机制、onError 降级兜底策略、onClose 回调中严格校验 res.isEnded === true 再发放复活/双倍奖励的逻辑，以及防诱导点击封禁的…</sub> | `在流量主后台创建广告单元获取 adUnitId，游戏初始化时调用 wx.createRewardedVideoAd 预加载，在玩家主动点击…` |
| 5 | [**抖音开放平台 - 抖音小游戏中心与 TTSDK / BGDT 官方工具链**](https://developer.open-douyin.com/) | IAA 流量主变现与裂变分享钩子 | `Platform` | 必看核心 | —<br><sub>Official Platform</sub> | 字节跳动抖音小游戏唯一官方研发、审核与 IAA 变现阵地，整合了 WebGL 转换工具链、必接侧边栏复访留存机制、高光录屏挂载裂变 API 与短视频达人推广计划。<br><sub>💡 提供 Unity 专用 BGDT 与 TTSDK（原 StarkSDK）Wasm 打包工具及 IDE WebGL 模拟器；纯 IAA 个人开发者仅凭软著与自审备案免版号入驻；强制要求接入“…</sub> | `注册 developer.open-douyin.com 创建小游戏获取 AppID，在 Unity 中安装 ByteGame Devel…` |
| 6 | [**YooAsset (Unity/团结引擎商业级小游戏 CDN 资源分包系统)**](https://github.com/tuyoogame/YooAsset) | 首包瘦身、分包加载与热更管线 | `GitHub Repo` | 强烈推荐 | ⭐ 3.43k<br><sub>2026-10-30</sub> | 国内主流商业小游戏广泛采用的开源 Unity 资源管理与分包热更框架，完美契合小游戏“4MB 极简首包 + 远端 CDN 按需缓存”的运行范式。<br><sub>💡 原生内置 WebGL 与微信/抖音小游戏虚拟文件系统支持，支持构建“零首包内置资源”工程、边玩边下按标签异步拉取 CDN AssetBundle、精准引用计数卸载与断点重试。</sub> | `通过 Unity UPM 导入 YooAsset，初始化时选择 WebPlayMode（或针对小游戏定制的 WebFileSystem 参…` |
| 7 | [**HybridCLR (支持微信/抖音小游戏 WASM 的原生 C# 热更新框架)**](https://github.com/focus-creative-games/hybridclr_unity) | 首包瘦身、分包加载与热更管线 | `GitHub Repo` | 强烈推荐 | ⭐ 1.03k<br><sub>2026-12-21</sub> | 将 Unity IL2CPP 扩充为 AOT+Interpreter 混合运行时的开源零成本 C# 热更新方案，彻底解决小游戏无 JIT 权限无法动态热更新 C# 业务代码的核心痛点。<br><sub>💡 支持 WebGL / WASM 平台，允许将庞大业务逻辑代码拆分为远端热更 DLL 按需下载解释执行，既实现免重审快速修复数值与活动，又帮助缩减初始主 WASM 包大小。</sub> | `在 Unity 中通过 UPM 安装 hybridclr_unity，开启 WebGL 目标支持后将热更程序集打包进 YooAsset 远…` |
| 8 | [**minigame-canvas-engine (微信官方开放数据域与好友排行榜轻量渲染库)**](https://github.com/wechat-miniprogram/minigame-canvas-engine) | IAA 流量主变现与裂变分享钩子 | `GitHub Repo` | 强烈推荐 | ⭐ 319<br><sub>2026-12-09</sub> | 微信官方专为小游戏开放数据域（OpenDataContext）打造的超轻量 XML+CSS 渲染引擎，是低成本实现熟人好友榜单攀比与微信群排行社交裂变钩子的标准利器。<br><sub>💡 无需在封闭的开放数据域再塞入一套庞大的游戏引擎（避免挤占珍贵的 4MB 主包空间），仅用几十 KB 代码即可在 SharedCanvas 上流畅绘制带滚动列表的好友排行榜、群排行（配合 s…</sub> | `在小游戏主包 openDataContext 目录引入 minigame-canvas-engine，使用类 HTML/CSS 模板编排排…` |
| 9 | [**godot-minigame (Godot 4 微信小游戏 C++ 导出与 WASM 压缩工具)**](https://github.com/godothub/godot-minigame) | 引擎导出与官方转换插件 | `GitHub Repo` | 强烈推荐 | ⭐ 244<br><sub>2026-09-15</sub> | 专为 Godot 4 移植微信小游戏打造的开源适配与导出插件，通过 WASM Brotli 压缩、虚拟文件系统映射和网络接口重写大幅降低独立开发者上架微信小游戏的技术门槛。<br><sub>💡 自动化匹配并缓存定制导出模板，支持 .wasm.br (Brotli) 原生高比例压缩以适配微信首包与分包体积上限，完整适配 WXMEMFS 本地文件持久化与 wx.request 网络通…</sub> | `在 Godot 4 项目中安装插件后添加微信小游戏导出预设，开启 WASM Brotli 压缩选项导出目录并用微信开发者工具打开预览。` |
| 10 | [**godot_for_minigame (Godot 4 微信/抖音小游戏多端导出插件)**](https://github.com/AnranS/godot_for_minigame) | 引擎导出与官方转换插件 | `GitHub Repo` | 强烈推荐 | ⭐ 124<br><sub>2026-12-06</sub> | 面向 Godot 4 开发者的编辑器原生多端小游戏导出插件，支持直接导出微信小游戏与抖音小游戏，解决了 Godot Web 导出产物在无 DOM 小游戏沙箱中的文件系统与音频适配痛点。<br><sub>💡 一套插件同时打通微信小游戏与抖音小游戏双端导出；内置编辑器可视化导出面板、引擎模板自动下载以及封装了登录、本地存储与广告交互的统一 MiniGameSDK。</sub> | `将插件放入 Godot 4 工程的 addons 目录并在项目设置中启用，通过编辑器底部或侧边专用导出面板配置微信/抖音 AppID 一键…` |
| 11 | [**微信广告流量主平台 (WeChat Traffic Master IAA 变现中台)**](https://ad.weixin.qq.com/) | IAA 流量主变现与裂变分享钩子 | `Platform` | 强烈推荐 | —<br><sub>Official Platform</sub> | 微信小游戏官方广告商业化管理与收益结算平台，定义了个人开发者 500 UV 极低准入门槛、eCPM 数据分析报表及流量主分成激励政策。<br><sub>💡 个人开发者无需企业营业执照与广电版号（需软著及平台备案），小游戏累计独立访客（UV）满 500 且无违规刷量即可申请开通流量主，支持绑定个人银行卡结算广告分成，并提供商业化激励金与买量 R…</sub> | `小游戏上线并通过自然分享或种子群积累满 500 UV 后，在微信公众平台左侧“流量主”菜单一键开通激励视频、插屏及原生模板广告位并完成财务…` |
| 12 | [**PuerTS (腾讯开源 Unity WebGL/小游戏 TypeScript 脚本方案)**](https://github.com/Tencent/puerts) | 首包瘦身、分包加载与热更管线 | `GitHub Repo` | 前沿追踪 | ⭐ 6.29k<br><sub>2026-12-29</sub> | 腾讯开源的高性能 TypeScript 游戏脚本绑定框架，在小游戏场景下可将大量 C# 逻辑剥离至宿主原生 JavaScript 虚拟机执行，实现极致 WASM 首包瘦身。<br><sub>💡 支持 WebGL 与微信小游戏宿主 JS 引擎直连执行，把业务逻辑写成 TypeScript 编译为轻量 JS 分包，避免 C# 泛型膨胀导致 IL2CPP WASM 文件突破体积上限。</sub> | `在 Unity 工程中集成 PuerTS 及其 WebGL 支持包，将高频迭代的 UI、广告调度与关卡脚本置于 TS 层编译为小游戏 JS…` |
| 13 | [**Luban (小游戏高压缩二进制配置表生成管线)**](https://github.com/focus-creative-games/luban) | 首包瘦身、分包加载与热更管线 | `Tool` | 进阶扩展 | ⭐ 4.72k<br><sub>2026-12-26</sub> | 面向多引擎（Unity/Cocos/Laya/Godot）的高性能游戏配置表编译工具，通过紧凑二进制序列化与按需懒加载大幅降低小游戏包体负担与启动内存峰值。<br><sub>💡 相比在首包中塞入数兆纯文本 JSON 配置表，Luban 生成的紧凑二进制 ByteBuf 数据体积可缩减 60% 以上，且消除了小游戏启动瞬间解析大 JSON 导致的卡顿掉帧。</sub> | `使用 Luban CLI 将 Excel 数据表导出为二进制 .bytes 与对应的 C# / TypeScript 读取代码，随首屏分包…` |
| 14 | [**FairyGUI-unity (跨引擎超轻量图集与二进制 UI 框架)**](https://github.com/fairygui/FairyGUI-unity) | 首包瘦身、分包加载与热更管线 | `SDK/Library` | 进阶扩展 | ⭐ 2.98k<br><sub>2026-02-03</sub> | 在小游戏领域普及率极高的跨引擎 UI 编辑器与运行时库，解决了 Unity UGUI Prefab 序列化文件过大、频繁触发 Canvas 重建拖慢低端机帧率的问题。<br><sub>💡 二进制 UI 包体极其小巧，天然隔离美术 UI 与程序代码；一套 UI 工程可跨 Unity、Cocos Creator、LayaAir 复用，非常适合多引擎矩阵化研发 IAA 小游戏。</sub> | `使用 FairyGUI Editor 导出高压缩图集与二进制描述包，首包仅放入 Loading 界面包，主界面与玩法 UI 包通过分包异步…` |
| 15 | [**threejs-miniprogram (微信官方 Three.js 小游戏轻量 3D 适配版)**](https://github.com/wechat-miniprogram/threejs-miniprogram) | 小游戏原生引擎与底层沙箱适配 | `SDK/Library` | 进阶扩展 | ⭐ 803<br><sub>2023-05-22</sub> | 微信官方适配的作用域定制版 Three.js 3D 渲染库，适合开发极速冷启动的超休闲 3D IAA 小游戏（如 3D 消除、3D 跑酷与物理益智类）。<br><sub>💡 移除了标准 Three.js 对浏览器全局 DOM 的硬编码依赖，打包体积轻巧，使个人开发者不借助重型商业引擎即可把整个 3D 休闲游戏直接塞进 4MB 主包秒开。</sub> | `通过 npm install threejs-miniprogram 安装并在小游戏开发者工具中执行“构建 npm”，传入小游戏 WebG…` |
| 16 | [**minigame-adaptor (微信小游戏官方 DOM/BOM 沙箱适配层)**](https://github.com/wechat-miniprogram/minigame-adaptor) | 小游戏原生引擎与底层沙箱适配 | `SDK/Library` | 进阶扩展 | ⭐ 134<br><sub>2021-11-15</sub> | 微信官方维护的小游戏底层浏览器环境模拟适配工具链（weapp-adapter 演进版），用于弥合标准 HTML5 Web 游戏引擎与小游戏封闭 JS 沙箱之间的 API 差异。<br><sub>💡 在无 DOM 的小游戏运行时中模拟 Canvas、Image、Audio、TouchEvent 与 XMLHttpRequest 对象，是自研 WebGL 引擎或移植 PixiJS/Pha…</sub> | `在自定义 H5 游戏迁移工程入口 game.js 顶部引入适配层模块，完成全局 window/canvas 上下文注入后再初始化渲染引擎。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 团结引擎（Tuanjie Engine）与微信小游戏 WebGPU / 多线程 WASM 渲染管线普及对中重度 3D IAA/混合变现小游戏帧率与发热的改善
- [ ] 抖音小游戏“侧边栏复访”之外的新增留存必接指标演进（如桌面快捷方式、订阅消息召回与直播间小玩法联动挂载）
- [ ] Godot 4.x WebAssembly 体积裁剪与 GDExtension 在微信/抖音双端小游戏无 JIT 沙箱中的兼容性成熟度
- [ ] IAA 向 IAP+IAA（混变）平滑升级路径：个人开发者爆款验证后通过主体迁移或发行联运补充版号切入内购市场
- [ ] 微信小游戏 PC 端（Windows/macOS 微信客户端）与鸿蒙原生（HarmonyOS NEXT）宿主多端自适应交互及大屏 eCPM 溢价红利
- [ ] AI 辅助生成高点击率裂变分享卡片、动态关卡参数调控与基于用户广告耐受度的智能激励视频频控策略

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
