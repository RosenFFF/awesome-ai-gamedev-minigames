# 12. 免费可商用游戏素材宝库 (Kenney CC0) 与 GameDev 精选合集

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=cc0-game-assets-awesome) · [📥 待补充留空区](../BACKLOG.md)

> 系统盘点以 Kenney.nl、Quaternius、KayKit、Poly Haven、Freesound 为核心的零成本合法商用（CC0 公共领域及免版税）2D/3D/PBR/UI/音效资产宝库，以及 Calinou/awesome-gamedev、MagicTools 等权威开源游戏开发导航合集，助力团队构建法务零风险、风格高协同的敏捷资产管线。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **25,861** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 零成本商用游戏资产的架构价值与合规工程体系

在独立游戏研发、Game Jam 快速验证及商业项目早期孵化中，美术与音频资产往往占据半数以上的前期成本。以 **CC0 1.0（公共领域贡献）** 为核心的免费可商用素材生态，通过豁免著作权限制（无需署名、允许任意二创与商业发行且零版税），为团队构建了兼顾**法务安全性**与**敏捷交付效率**的资产底座。

#### 1. 四大核心资产矩阵与风格协同
- **2D/UI 与低多边形 3D 黄金组合**：**Kenney.nl**（逾 5 万件全品类资产）、**Quaternius**（带骨骼动画的角色与怪物）与 **KayKit**（共享渐变贴图的模块化场景套件）在几何比例与色彩语言上高度互补，配合 **Poly Pizza** 的实时 3D 检索与 **Game-icons.net** 矢量图标，可快速搭建视觉统一的商业级原型与成品关卡。
- **写实级 PBR 与环境光照管线**：**Poly Haven** 与 **ambientCG** 提供最高 8K/16K 的实拍 HDRI 与全通道无缝 PBR 材质，原生适配 Unreal、Unity、Godot 与 Blender 现代物理渲染流程。
- **无版权负担的音频工程链**：**Freesound**（过滤 CC0 子集）、**Sonniss GDC 年度无损音效包**、**FreePD** 公共领域配乐及 **jsfxr** 程序化音效合成器，完整覆盖写实拟音（Foley）、UI 反馈与循环背景音乐。
- **权威 GameDev 导航索引**：**Calinou/awesome-gamedev**、**MagicTools** 与 **awesome-cc0** 将海量自由文化资产与开源引擎工具链整合为系统化选型图谱。

#### 2. 商业化落地与法务风控准则
在混合许可平台（如 OpenGameArt、Freesound、itch.io）采买免费资产时，必须建立**资产溯源清单（Asset SBOM）**：严格区分 `CC0`（零署名义务）、`CC-BY`（须在 Credits 规范署名）、`CC-BY-SA / GPL`（具传染性，闭源商业包体慎用）及专项免版税条款（如 Sonniss 允许商用但禁止原样转售与 AI 训练）；同时建议在引擎端通过统一调色板映射、自定义光照烘焙与 Shader 风格化后处理，消除公共资产的同质化观感。

## ⚡ 实操落地路线

1. 需求拆解与导航定位：借助 Calinou/awesome-gamedev、MagicTools 与 awesome-cc0 确定目标画风（像素 2D、风格化 Low-Poly 3D 或写实 PBR），锁定风格兼容的核心资产源。
2. 严格许可证过滤与台账登记：在 OpenGameArt、Freesound 与 itch.io 检索时优先启用 CC0 过滤器；每引入一项外部素材即同步记录来源 URL、许可证快照与作者信息至项目 Asset SBOM 台账。
3. 跨库美术风格对齐：将 Kenney、Quaternius 与 KayKit 的低多边形 glTF/FBX 资产导入 Blender，统一缩放单位、骨骼命名与共享渐变色板（Texture Atlas），或通过 Poly Haven 插件拉取匹配分辨率的 PBR 贴图。
4. 音频分层构建与随机化调制：结合 Sonniss GDC 高品质拟音、FreePD 循环背景乐与 jsfxr 合成音效，在引擎音频总线中施加细微的音高（Pitch）与滤波器随机偏移以增强听觉辨识度。
5. 视觉去同质化与发行前法务终审：在 Godot/Unity/Unreal 中叠加自定义光照、描边或后处理 LUT 消除公共素材模板感，并在上架 Steam 或移动端商店前复核 CC-BY 致谢名单与免版税条款边界。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["精选索引导航 (awesome-gamedev / MagicTools / awesome-cc0)"] --> B["按模态检索免费素材池"]
    B --> C1["2D 与 UI 图标 (Kenney / OpenGameArt / Game-icons)"]
    B --> C2["Low-Poly 3D 模型 (Quaternius / KayKit / Poly Pizza)"]
    B --> C3["写实 PBR 与 HDRI (Poly Haven / ambientCG)"]
    B --> C4["音效与配乐 (Freesound CC0 / Sonniss GDC / FreePD)"]
    C1 & C2 & C3 & C4 --> D{"商业许可证合规审计"}
    D -->|"CC0 公共领域"| E["直接入库 (零署名义务 / 自由二创)"]
    D -->|"CC-BY / 专项免版税"| F["登记资产 SBOM 台账 (配置 Credits 署名或禁转售约束)"]
    E & F --> G["美术与音频管线统一化 (Blender / 调色板重映射 / Shader 后处理)"]
    G --> H["游戏引擎集成与商业发行 (Godot / Unity / Unreal)"]
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**MagicTools (ellisonleao/magictools)**](https://github.com/ellisonleao/magictools) | GameDev 权威精选合集 | `Awesome List` | 必看核心 | ⭐ 18.2k<br><sub>2026-12-11</sub> | 高星级全栈游戏开发工具与素材资源全景索引，系统梳理了涵盖美术资产、音频合成、引擎框架、着色器与关卡编辑在内的海量研发利器。<br><sub>💡 GitHub 游戏开发领域星标最高的综合性百科目录之一，覆盖 2D/3D 图形、动画、音频、关卡编辑器、网络同步、AI、物理引擎及平台发行工具，并通过直观符号区分免费/开源（FOSS）与商…</sub> | `在仓库目录树中定位 Graphics、Audio 与 Game Assets 分区，配合浏览器页内搜索快速比对各类免费资产生成器与引擎中间…` |
| 2 | [**Calinou/awesome-gamedev**](https://github.com/Calinou/awesome-gamedev) | GameDev 权威精选合集 | `Awesome List` | 必看核心 | ⭐ 3.30k<br><sub>2026-08-25</sub> | 由 Godot 核心开发者维护的自由软件与自由文化游戏开发权威精选合集，聚焦零专有锁定的开源引擎、创作工具链与开放许可商业可用素材库。<br><sub>💡 坚守自由软件与自由文化准入标准，系统化分类收录开源 2D/3D 游戏引擎、像素与建模工具、音频工作站，以及严格遵循 CC0、CC-BY、CC-BY-SA 等开放许可的高质量美术、纹理、字体…</sub> | `直接查阅仓库 README 的 Assets（Graphics / Textures / 3D Models / Audio / Font…` |
| 3 | [**Freesound (MTG/freesound)**](https://freesound.org) ([GitHub](https://github.com/MTG/freesound)) | 游戏音效与公共领域配乐 | `Platform` | 必看核心 | ⭐ 398<br><sub>2026-12-23</sub> | 由巴塞罗那庞培法布拉大学音乐技术组（MTG）开源运营的全球最大协同声音采样数据库，内置规模庞大的 CC0 公共领域原始音效与环境录音池。<br><sub>💡 收录超过 60 万条由全球声学研究者与录音师上传的环境声、机械拟音（Foley）、人声与合成音效；平台后端基于 Django 完全开源，并提供功能强大的 Freesound REST AP…</sub> | `在网页检索或调用 API 时务必勾选 Licenses -> Creative Commons 0 过滤器，即可精准获取免署名、可自由剪辑…` |
| 4 | [**KayKit (Kay Lousberg Game Assets)**](https://kaylousberg.com/game-assets) | 3D 模型与 PBR 材质库 | `Asset Pack` | 必看核心 | —<br><sub>持续活跃更新 (2026)</sub> | 由独立 3D 美术师 Kay Lousberg 打造的精品 CC0 模块化低多边形 3D 游戏资产系列，以圆润讨喜的风格化造型、共享图集高性能优化及高度模块化拼装体验著称。<br><sub>💡 包含 Dungeon Remastered、Adventurers 角色包、Medieval Hexagon 六边形地块与 Space Base 等高口碑系列；所有模型共享极轻量的 102…</sub> | `可通过官网、itch.io 或官方 GitHub 组织（KayKit-Game-Assets）免费下载包含 FBX、glTF、OBJ 格式…` |
| 5 | [**Kenney (Kenney.nl)**](https://kenney.nl) | 全品类 CC0 游戏素材库 | `Asset Pack` | 必看核心 | —<br><sub>持续活跃更新 (2026)</sub> | 被全球独立游戏开发者誉为“Asset Jesus”的殿堂级全品类免费游戏素材库，提供逾五万件风格高度统一、开箱即用的 CC0 公共领域 2D/3D/UI/音频游戏资产。<br><sub>💡 超过 50,000+ 件横跨 2D 精灵、等距瓦片、低多边形 3D 模型、UI 控件、手柄按键图标与音效的统一美学资产，100% 采用 CC0 1.0 公共领域授权，无需署名即可直接用于任…</sub> | `访问官网分类目录按需免登录直下 ZIP 资产包（内含 PNG、SVG、FBX、glTF、OBJ、OGG 等多引擎通用格式），或购入 All…` |
| 6 | [**OpenGameArt.org**](https://opengameart.org) | 全品类 CC0 游戏素材库 | `Platform` | 必看核心 | —<br><sub>长期稳定运营</sub> | 历史最悠久、社区沉淀最深厚的自由文化游戏美术与音频资产托管平台，汇聚海量由全球创作者共享的 2D 精灵、Tilemap、3D 模型与游戏配乐。<br><sub>💡 拥有极其丰富的复古像素画、LPC 角色图集、无缝环境贴图及管弦/芯片音乐，支持按许可证维度精确检索 CC0 公共领域资产。</sub> | `在站内高级搜索（Search Art）中将 License 筛选项勾选为 CC0，下载前务必核验单页右侧的 License 标签以区分 C…` |
| 7 | [**Poly Haven**](https://polyhaven.com) | 3D 模型与 PBR 材质库 | `Platform` | 必看核心 | —<br><sub>持续活跃更新 (2026)</sub> | 面向 3D 游戏开发与影视渲染的顶级 100% CC0 公共领域写实数字资产平台，免费提供超高清实拍 HDRI 环境贴图、无缝 PBR 材质与摄影测量扫描 3D 模型。<br><sub>💡 坚持 100% CC0 公共领域授权、无注册墙、拒绝低质生成式 AI 灌水；所有 HDRI（最高达 16K+ EXR）、无缝 PBR 材质与高精度摄影测量 3D 模型均经严格人工校准，是写…</sub> | `直接在网页端选择所需分辨率（1K~16K）及引擎格式（Blender / glTF / FBX）下载，或通过官方 Blender 插件一键…` |
| 8 | [**Quaternius**](https://quaternius.com) | 3D 模型与 PBR 材质库 | `Asset Pack` | 必看核心 | —<br><sub>持续活跃更新</sub> | 全球最受欢迎的 CC0 风格化低多边形（Low-Poly）3D 游戏模型库之一，专注于提供带骨骼绑定与成套动作的角色、怪物及模块化场景搭建套件。<br><sub>💡 绝大多数角色、怪物、机甲与动物资产包均已预置完整的骨骼绑定（Rigged）与待机、奔跑、攻击、受击等常用游戏动画，提供 FBX、OBJ 与 glTF 格式且全站严格采用 CC0 授权。</sub> | `访问官网按主题分类（如 Ultimate Modular Characters、 Monsters、Medieval Village、Sc…` |
| 9 | [**Game-icons.net (game-icons/icons)**](https://github.com/game-icons/icons) | 2D 像素与矢量 UI 素材 | `GitHub Repo` | 强烈推荐 | ⭐ 1.39k<br><sub>2026-04-23</sub> | 专为 RPG、策略、卡牌及独立游戏 UI 打造的大型开源 SVG 矢量游戏图标库，包含四千余枚风格统一的技能与物品图标，免费支持商业游戏使用。<br><sub>💡 提供超过 4,000+ 枚高辨识度单色 SVG 矢量图标，覆盖技能树、武器护甲、状态 Buff、科幻控制面板与桌游标记，支持在线自定义前景色、背景渐变、阴影及边框并批量导出。</sub> | `可通过网页端定制配色后导出 PNG/SVG，或直接克隆 GitHub 仓库 game-icons/icons 获取全量原始 SVG 矢量源…` |
| 10 | [**Kenney Godot 3D Platformer Starter Kit**](https://github.com/KenneyNL/Starter-Kit-3D-Platformer) | 全品类 CC0 游戏素材库 | `GitHub Repo` | 强烈推荐 | ⭐ 1.30k<br><sub>2026-03-12</sub> | Kenney 官方维护的开源 Godot 4 3D 平台跳跃游戏启动套件，将精选 CC0 低多边形 3D 资产、音效与工程级角色控制器深度整合为可直接商业演进的项目模板。<br><sub>💡 内置完备的二段跳 3D 角色控制器、平滑相机跟随、金币收集、坠落平台、手柄输入映射及全套 CC0 3D 模型与音效，代码与美术均采用 MIT/CC0 宽松许可。</sub> | `通过 git clone 克隆仓库后使用 Godot Engine 4.x 直接打开 project.godot 即可运行与二次扩展，亦可…` |
| 11 | [**ambientCG**](https://ambientcg.com) | 3D 模型与 PBR 材质库 | `Platform` | 强烈推荐 | —<br><sub>持续活跃更新</sub> | 超大规模的 100% CC0 公共领域 PBR 物理渲染材质与贴花数据库，为 Unity、Unreal、Godot 与 Blender 开发者提供逾两千套零版权风险的高清材质贴图。<br><sub>💡 前身为知名站点 CC0 Textures，拥有 2,000+ 套高一致性写实 PBR 材质、贴花（Decals）、地形与图集，完整包含 Albedo、Normal（DX/GL）、Rough…</sub> | `无需注册账号，直接在网站检索分类（如砖墙、金属、土壤、织物、路面）并选择 1K/2K/4K/8K ZIP 或 SBSAR 程序化材质文件下…` |
| 12 | [**itch.io CC0 Free Game Assets**](https://itch.io/game-assets/free/tag-cc0) | 2D 像素与矢量 UI 素材 | `Platform` | 强烈推荐 | —<br><sub>高频更新 (2026)</sub> | 独立游戏大本营 itch.io 上的免费 CC0 游戏资产专区，汇集了极具创意与现代独立审美的海量像素美术、UI 套件、着色器及音效资源包。<br><sub>💡 聚合全球数千名独立美术师发布的 CC0 像素瓦片集、复古 PSX 低多边形道具、UI 边框、位图字体与视觉小说背景，审美趋势紧贴当代独立游戏潮流。</sub> | `通过 tag-cc0 与 Free 筛选路由浏览资产包，下载时建议同步保存创作者页面中的 CC0 许可声明截图以备商业上架合规核查。` |
| 13 | [**Poly Pizza**](https://poly.pizza) | 3D 模型与 PBR 材质库 | `Platform` | 强烈推荐 | —<br><sub>活跃运营</sub> | 专为低多边形 3D 游戏资产打造的免费搜索引擎与在线模型库，提供数千件免登录直下、支持 Web 3D 实时预览的优化游戏模型。<br><sub>💡 继承原 Google Poly 极简理念，收录近万件低面数 3D 模型（聚合了 Quaternius、Kay Lousberg、 Kenney 及大量独立创作者作品），支持浏览器端 3D…</sub> | `在搜索栏按关键词检索并切换许可证过滤器为 CC0（Public Domain），一键下载 glTF、FBX 或 OBJ 单体模型用于快速白…` |
| 14 | [**Sonniss #GameAudioGDC Archive**](https://sonniss.com/gameaudiogdc) | 游戏音效与公共领域配乐 | `Asset Pack` | 强烈推荐 | —<br><sub>年度持续扩充 (GDC Archive)</sub> | 专业音效商业发行商 Sonniss 历年面向全球游戏开发者免费释出的数百 GB 工业级无损 WAV 游戏音效合集，终身免版税且无需署名即可用于商业游戏发行。<br><sub>💡 汇集历年 GDC（游戏开发者大会）官方赠送的数百 GB 高规格 24-bit/96kHz 无损 WAV 专业商业音效，涵盖武器射击、魔法技能、载具引擎、界面点击与奇幻生物拟音，授予终身免版…</sub> | `通过官方归档页面获取直链或官方 Torrent 种子分卷下载；注意遵守其 EULA 边界：可无限次用于商业游戏成品，但严禁将原始音频文件打…` |
| 15 | [**Poly Haven Assets Add-on for Blender**](https://github.com/Poly-Haven/polyhavenassets) | 3D 模型与 PBR 材质库 | `Tool` | 前沿追踪 | ⭐ 637<br><sub>2026-12-01</sub> | Poly Haven 官方开源的 Blender 原生资产浏览器集成插件，打通了云端 CC0 写实 3D/PBR/HDRI 资产库与本地 3D 关卡美术制作管线的高速桥梁。<br><sub>💡 无缝接入 Blender 原生 Asset Browser（资产浏览器），支持拖拽式导入全站 CC0 材质、模型与 HDRI 环境光，并可在侧边栏动态升降贴图分辨率以平衡视口性能与烘焙画质。</sub> | `从 GitHub Releases 或 Blender Extensions 平台安装插件，指定本地缓存目录后即可在 Blender 资产…` |
| 16 | [**madjin/awesome-cc0**](https://github.com/madjin/awesome-cc0) | GameDev 权威精选合集 | `Awesome List` | 前沿追踪 | ⭐ 588<br><sub>2024-09-22</sub> | 专注于收编全网纯正 CC0 1.0 公共领域数字资产的垂直精选合集，覆盖 3D 模型、虚拟化身、PBR 纹理、体素、动捕数据及音效等零版权摩擦资源。<br><sub>💡 唯一专注于跨模态 CC0 1.0 公共领域资产的垂直精选索引，除常规 2D/3D 游戏素材外，还深度整合了 VRM 虚拟化身、摄影测量点云、体素建筑、材质贴图、动作捕捉与环境音效资源。</sub> | `按仓库内的 3D、Avatars、Textures、Audio、Voxels、Fonts 等细分维度检索，用于需要 100% 公共领域净室…` |
| 17 | [**TMHSDigital/Free-Game-Dev-Assets**](https://github.com/TMHSDigital/Free-Game-Dev-Assets) | GameDev 权威精选合集 | `Awesome List` | 进阶扩展 | ⭐ 100<br><sub>2026-12-26</sub> | 聚焦商业发行合规核验的免费游戏资产与工具精选目录，针对收录的 3D 模型、PBR 纹理与 2D 音频站点逐一标注精确的许可证属性与商用边界。<br><sub>💡 以“能否真正安全用于商业游戏发布”为筛选准绳，为每个收录的 3D 模型库、PBR 材质站、2D 图集与音频源附带清晰的许可证类型批注（突出纯 CC0 站点并警示附加限制条款）。</sub> | `查阅仓库 README 分类表格核对目标素材站的授权等级（如 True CC0 vs Custom Royalty-Free），作为中小研…` |
| 18 | [**FreePD**](https://freepd.com) | 游戏音效与公共领域配乐 | `Platform` | 进阶扩展 | —<br><sub>稳定运营</sub> | 完全采用 CC0 1.0 公共领域授权的免费商业游戏背景音乐（BGM）曲库，提供多流派免署名、零版权索赔风险的配乐资源。<br><sub>💡 由传奇配乐大师 Kevin MacLeod 携手多位作曲家打造，全站曲目均彻底放弃著作权进入 CC0 1.0 公共领域，规避了游戏主播实况直播或发行商多渠道投放时因漏写 CC-BY 署名而…</sub> | `按流派分类（Epic、Horror、Electronic、Comedy、Romantic 等）在线试听并直接免费下载高码率 MP3，在引擎…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 游戏发行平台（Steam 与主机商店）对生成式 AI 资产披露审查趋严背景下，纯人工制作且可溯源的 CC0 净室资产库（如 Poly Haven、Kenney）的商业价值与溯源认证演进
- [ ] glTF 2.0 与 OpenUSD 标准化材质及骨骼规范在开源 CC0 3D 资产库中的普及，推动跨 Godot、Blender、Unity 与 Unreal 引擎的零转换直连资产架生态
- [ ] 面向 AI 游戏研发智能体（GameDev Coding Agents）的结构化 CC0 资产语义索引与 MCP Server 自动检索导入协议的发展
- [ ] 程序化生成管线（Blender Geometry Nodes / 引擎端 PCG）与静态模块化 CC0 基础网格的融合，实现由小规模公共资产批量衍生差异化商业关卡
- [ ] 专业免版税音效厂商与开源音频社区（如 Sonniss、Freesound）针对 AI 模型训练增设的授权边界条款及其对商业游戏混音合规性的影响
- [ ] WebGPU 跨端与即时小游戏生态扩张驱动的超轻量级压缩纹理（KTX2 / Basis Universal）与共享渐变图集低面数 CC0 资产需求增长

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
