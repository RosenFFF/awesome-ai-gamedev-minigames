# 11. 海外 Web 游戏平台 (Poki/CrazyGames/itch.io) 与 Steam 独立发行

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-gamedev-minigames/#cat=web-portals-steam-publishing) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理独立游戏全球零买量美金变现与 PC 买断制发行全链路：涵盖 Poki 与 CrazyGames 免买量广告分成门户、Playgama 跨平台聚合 SDK、YouTube Playables 与 Discord Activities 新兴内嵌渠道、itch.io 随心付打赏与 Butler 增量热更工具、Newgrounds 社区破圈生态、跨引擎 Steamworks SDK 开源绑定（含 Web 转 Steam 桥梁 steamworks.js），以及 Chris Zukowski (How To Market A Game) 愿望单冷启动增长方法论与 SteamDB/Gamalytic 数据情报体系。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **11,778** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、全球独立游戏“Web 验证 + Steam 买断”双轮美金变现范式
在移动买量成本（CPI）高企的当下，海外浏览器游戏门户已演变为独立团队**零买量成本（Zero-UA）赚取美金现金流并冷启动 Steam 愿望单**的黄金漏斗。成熟独立开发者不再局限于“闭门研发两年直接赌 Steam 首发”，而是先输出 10~20MB 级轻量 HTML5/WebAssembly 切片投放到自然流量充沛的海外 Web 平台，快速验证核心循环的次日留存与平均游玩时长，在赚取早期广告与打赏美金的同时沉淀核心种子玩家，随后通过桌面原生编译或 Web 封装进军 Steam 买断制市场。

### 二、四大海外 Web 渠道定位与分成矩阵
1. **Poki（精品策展型广告分成）**：全球流量头部精品门户，采用人工审核与 Player/Web Fit 漏斗测试；平台自然流量按 **50/50** 分成广告美金，开发者自有引流享受 **100%** 收益，但标准合作通常要求 Web 浏览器端独占（不影响 Steam 与移动端上架）。
2. **CrazyGames（自助非独占测试与多元变现）**：采取完全非独占策略，首创 **Basic Launch**（免接 SDK 快速投放 7~21 天测留存与时长）与 **Full Launch**（达标后接入 SDK v3 开启激励视频、插屏广告与 Xsolla 内购分成）两阶段模型，可借助 `Playgama Bridge` 一套代码跨多端分发，并在未来正式版发售时联动引流。
3. **itch.io 与 Newgrounds（社区打赏、文化破圈与原型试验田）**：itch.io 支持 0%~100% 开放式抽成设定、随心付打赏（PWYW）及 `Butler` 命令行增量热更；Newgrounds 则凭借无算法黑盒的首页编辑精选（Frontpage）与 `Newgrounds.io` 勋章高分榜，成为强风格化视听作品引爆欧美主播圈的跳板。

### 三、Steam 愿望单（Wishlist）算法冷启动与工程管线
从 Web 验证迈向 Steam 商业化需打通**技术封装**与**算法增长**双闭环：工程侧，原生 Web 技术栈可通过 `steamworks.js` + Electron 或 `steamworks-rs` + Tauri 零障碍接入成就、云存档与 Steam Overlay，Unity/Godot 则依托 `Steamworks.NET`、`GodotSteam` 与 `game-ci/steam-deploy` 构建自动化双端发版管线；增长侧，遵循 Chris Zukowski（*How To Market A Game*）核心方法论——立项期用 `Gamalytic` 与 `SteamDB` 验算细分品类供需比，以高点击率胶囊图与前 5 个精准 Tag 喂养探索队列算法，借力 itch.io/Web 免费序章、欧美垂类主播实况、第三方主题特卖与 **Steam Next Fest（新品节）** 将愿望单推过 7,000~10,000+ 关键阈值，最终触发“热门即将推出”官方算法自然曝光飞轮。

## ⚡ 实操落地路线

1. 数据驱动立项与赛道验算：写代码前使用 Gamalytic 与 SteamDB 分析目标交叉 Tag 近 24 个月新品的营收中位数、评论转化比与饱和度，优先锁定主播友好且高重玩度的机制驱动品类（如策略构筑、肉鸽、物理沙盒、增量模拟）。
2. 轻量 Web 切片构建与跨门户 SDK 预埋：将首屏核心玩法包体优化至秒开级（10~20MB 内），通过 Playgama Bridge 或平台原生 SDK（Poki SDK / CrazyGames SDK v3 / Newgrounds.io）统一接入加载完成埋点、广告自动静音挂起钩子与云端存档。
3. 零买量留存测试与早期美金现金流回血：先用 Butler 一键推送至 itch.io 开启随心付打赏收集早期死忠反馈，同步提交 CrazyGames Basic Launch（免 SDK 测真实留存）或申请 Poki 策展测试；数据达标后开启广告分成赚取美金，并在非独占网页版显眼位置植入 Steam 愿望单跳转引导。
4. Steam 商店页高转化基建与增速监控：尽早上线正式 Steam 商店页，依据 How To Market A Game 标准打磨欧美审美胶囊图（Capsule Art）、前 5 秒直奔核心爽点的实机宣传片与前 5 个高相关度 Tag，配置 UTM 参数追踪外部渠道转化并定期导出 CSV 诊断愿望单日增速。
5. Steamworks 桌面封装与双端自动化 CI/CD：将 Web 验证成功的核心原型扩展为高完成度桌面正式版（Web 技术栈采用 Electron + steamworks.js 或 Tauri + steamworks-rs，引擎采用 Steamworks.NET / GodotSteam），补齐成就、云存档与 Steam Deck 手柄适配，并用 game-ci/steam-deploy 串联 Butler 实现自动化发版。
6. 节庆阶梯冲刺引爆 Steam 算法飞轮：利用 Steam Playtest 打磨高质量独立 Demo，批量联络欧美中腰部 YouTuber/Twitch 主播并密集参展线上垂直主题游戏节（Themed Festivals）；在发售前压轴参加一次 Steam Next Fest（新品节），全力跨越 7,000~10,000+ 愿望单门槛以激活“热门即将推出”自然流量推荐池。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["立项验证: Gamalytic / SteamDB 评估品类饱和度与营收中位数"] --> B["快速原型: HTML5 / WebGL / Defold / Godot / Unity 轻量构建"]
    B --> C{"海外 Web 渠道冷启动与零买量变现"}
    C -->|"非独占多端分发"| D["CrazyGames Basic Launch 测留存 -> Full Launch 接 SDK 分成美金"]
    C -->|"精品 Web 独占分成"| E["Poki SDK + Inspector 联调 -> 50/50 广告分成与千万级自然曝光"]
    C -->|"社区验证与打赏"| F["itch.io (Butler 增量推送 + 随心付打赏) & Newgrounds 首页破圈"]
    D --> G["种子流量转化: 网页版验证核心留存并向 Steam 商店页与社群引流"]
    E --> G
    F --> G
    G --> H["Steam 商店页基建: 高点击胶囊图 + 精准 Tag + HTMAG 愿望单增速追踪"]
    H --> I["桌面封装与 CI/CD: steamworks.js / Steamworks.NET / GodotSteam + game-ci"]
    I --> J["增长放大器: 主播实况发码 -> 垂直主题特卖 -> Steam Next Fest 新品节冲刺"]
    J --> K["Steam 正式发售: 跨越 7000+ 愿望单阈值触发热门即将推出算法飞轮"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Butler (itch.io 开源增量打包与发布 CLI)**](https://github.com/itchio/butler) | 独立社区发行与自动化部署 | `Tool` | 必看核心 | ⭐ 1.03k<br><sub>2026-12-15</sub> | itch.io 官方用 Go 语言编写的开源命令行构建推送与增量补丁工具，底层基于 Wharf 签名差分协议，支持高可靠断点续传、多渠道版本管理与客户端静默差分更新。<br><sub>💡 单次热更仅上传数 KB~MB 级二进制差异块而非整包重传；自动识别并校验解压目录结构；完美兼容 GitHub Actions 实现多平台包体无人值守发版，并支持从 Steam 渠道同步构建。</sub> | `下载可执行文件后运行 butler login 完成鉴权（CI 环境注入 BUTLER_API_KEY），执行 butler push .…` |
| 2 | [**steamworks.js (Web/Electron 转 Steam 核心桥梁)**](https://github.com/ceifa/steamworks.js) | Steamworks 跨引擎接入套件 | `SDK/Library` | 必看核心 | ⭐ 647<br><sub>2026-12-20</sub> | 现代 Node.js / Electron / NW.js 环境的开源 Steamworks SDK 原生绑定库（全面替代已停更的 Greenworks），是将经过 Poki/CrazyGames/itch.io 验证的 HTML5 网页游戏封装为 Steam 正式买断版的首选…<br><sub>💡 基于 Rust (napi-rs) 构建并自带 Windows/macOS/Linux (含 Steam Deck ARM/x64) 预编译二进制，彻底告别传统 Greenworks 繁琐…</sub> | `执行 npm install steamworks.js，在 Electron 主进程调用 steamworks.init(APP_ID)…` |
| 3 | [**Playgama Bridge (原 Instant Games Bridge)**](https://github.com/Playgama/bridge) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 必看核心 | ⭐ 99<br><sub>2026-12-29</sub> | 开源跨平台 HTML5 游戏统一聚合 SDK，将 Poki、CrazyGames、itch.io、Yandex Games、GameDistribution、YouTube Playables 等各大门户差异化的广告、存档、社交与支付 API 抽象为同一套标准化接口。<br><sub>💡 单套代码兼容 15+ 海外 Web 与即时游戏渠道；统一处理广告播放期间的音频自动挂起、云端存档降级回退（LocalStorage/平台云）、设备类型探测与排行榜调用，并提供 Unity、…</sub> | `通过 npm 安装或引入 CDN 脚本 playgama-bridge.js，初始化 bridge.initialize() 后即可用统一…` |
| 4 | [**CrazyGames Developer Portal & HTML5 SDK v3**](https://docs.crazygames.com/) | 海外 Web 门户与广告分成 SDK | `Platform` | 必看核心 | —<br><sub>SDK v3 稳定运行 / 活跃演进</sub> | 欧美主流非独占自助式 Web 游戏发行与美金变现门户，采用“Basic Launch（免 SDK 投放 7~21 天测次留与时长）→ Full Launch（接入 SDK v3 开启激励广告与 Xsolla 内购分成）”的两阶段科学验证机制。<br><sub>💡 完全非独占（可同步上架 itch.io 与 Steam）；Basic Launch 阶段无需写一行 SDK 代码即可免费测留存；Full Launch 支持视频广告、横幅广告、云端数据同步…</sub> | `在 developer.crazygames.com 直接上传 WebGL/HTML5 ZIP 包开启 Basic Launch 测试；指…` |
| 5 | [**How To Market A Game (Steam 愿望单冷启动权威指南)**](https://howtomarketagame.com/) | 愿望单冷启动增长与情报分析 | `Guide` | 必看核心 | —<br><sub>2026 持续更新行业基准数据</sub> | 全球公认最具实战价值的 Steam 独立游戏营销与愿望单（Wishlist）冷启动知识库，由知名独立游戏营销顾问 Chris Zukowski 主理，基于数千款真实独立游戏后台转化数据拆解 Steam 算法推荐逻辑。<br><sub>💡 提出“90% 的营销成败取决于品类与题材选择”、“阶梯式节庆与主播曝光漏斗”以及冲刺 Steam Next Fest 前累积高意向愿望单的实证法则；免费提供 Steamworks 愿望单…</sub> | `研读博客中的 Steam Page Checklist、Genre Research 与 Next Fest 专题指南，并将 Steamw…` |
| 6 | [**itch.io Creator Platform & Open Revenue Sharing**](https://itch.io/docs/creators) | 独立社区发行与自动化部署 | `Platform` | 必看核心 | —<br><sub>2026 独立游戏核心基础设施</sub> | 全球最具影响力的独立游戏自由发行、早期原型验证与付费打赏平台，首创开放式抽成（Open Revenue Sharing）与随心付（Pay-What-You-Want）商业模式，是无数独立爆款登陆 Steam 前的首发根据地。<br><sub>💡 支持 0%~100% 自由设定平台分成比例；支持网页内嵌免安装试玩直引 Steam 商店页；内置全球最大规模的 Game Jam 举办系统、众筹预售阶梯定价及向购买者自动派发 Steam…</sub> | `注册创作者账号并配置 Stripe/PayPal 美金收款与税务表，创建项目页上传 HTML5 ZIP 包（勾选 This file wi…` |
| 7 | [**Poki for Developers & Poki SDK**](https://developers.poki.com/) | 海外 Web 门户与广告分成 SDK | `Platform` | 必看核心 | —<br><sub>2026 持续活跃 / 全球顶流 We…</sub> | 全球头部精品策展型 Web 游戏发行平台，开发者无需承担任何买量（UA）成本即可直接参与全球广告美金分成（标准合作通常要求 Web 浏览器端独占，不影响 Steam 与移动端发行）。<br><sub>💡 平台自然流量 50/50 广告美金分成，开发者自有引流 100% 归开发者；内置 Poki Inspector 自动化调试台；通过人工策展与漏斗测试后可获千万级欧美月活曝光。</sub> | `在 developers.poki.com 提交 HTML5 原型通过 Player/Web Fit 审核后，引入官方 JS 脚本或引擎专…` |
| 8 | [**SteamDB (Steam 全量实时数据库与节庆日历)**](https://steamdb.info/) | 愿望单冷启动增长与情报分析 | `Tool` | 必看核心 | —<br><sub>2026 实时在线服务</sub> | Steam 独立发行不可或缺的数据情报基础设施，全天候追踪 Steam 全库游戏的在线人数（CCU）、关注者曲线、多币种定价矩阵、Tag 权重变动与官方特卖排期。<br><sub>💡 实时监控竞品 Followers 增长斜率（通常乘以 7~12 倍可估算愿望单存量）、在线峰值（CCU）、全球各国定价购买力对比以及全年官方/第三方 Steam 主题游戏节报名倒计时日历。</sub> | `直接访问 steamdb.info 搜索同类 Tag 标杆竞品，查阅 Charts、Price History 与 Upcoming Sa…` |
| 9 | [**Steamworks Official Documentation & Partner Guide**](https://partner.steamgames.com/doc) | Steamworks 跨引擎接入套件 | `Guide` | 必看核心 | —<br><sub>2026 官方持续更新</sub> | Valve 官方出品的 Steamworks 研发、商业运营与商店可见性权威文档库，涵盖从缴纳 Steam Direct 押金建页、愿望单归因分析到参加 Steam Next Fest（新品节）的全套官方规范。<br><sub>💡 权威详解 Steam 探索队列与推荐算法公开机制、UTM 外部引流转化漏斗统计、独立 Demo 商店页配置、Steam Playtest 万人级内测发放及全球区域定价建议与特卖冷却规则。</sub> | `在线免费查阅全部公开技术与商业指南；缴纳 100 美元 Steam Direct 费（销售额满 1000 美元可退还）开通 AppID 后…` |
| 10 | [**Steamworks.NET**](https://github.com/rlabrecque/Steamworks.NET) | Steamworks 跨引擎接入套件 | `SDK/Library` | 强烈推荐 | ⭐ 3.68k<br><sub>2026-10-29</sub> | Unity 与 .NET 游戏开发生态装机量最高的开源 C# Steamworks SDK 封装库，提供与 Valve 原生 C++ 接口近乎 1:1 对应的完整跨平台绑定。<br><sub>💡 严格遵循 Valve 官方 C++ 文档命名规范，迁移与查错成本极低；100% 覆盖最新 Steamworks SDK 接口（包括 Steam Input、Steam Networking…</sub> | `通过 Unity Package Manager (Git URL) 导入包体，在工程根目录放置 steam_appid.txt 即可在…` |
| 11 | [**Game-CI Steam Deploy**](https://github.com/game-ci/steam-deploy) | 独立社区发行与自动化部署 | `Tool` | 强烈推荐 | ⭐ 352<br><sub>2026-12-21</sub> | GameCI 开源组织维护的 GitHub Action 自动化 Steam 发版组件，内置封装 SteamCMD 与 SteamPipe 构建流水线，可与 Unity/Godot 云端构建及 Butler 串联实现 Steam + itch.io 双平台一键同步发版。<br><sub>💡 零手工编写复杂 VDF 脚本即可自动映射多操作系统 Depot（Windows/macOS/Linux）；支持 Steam Guard 令牌/配置注入与指定测试分支（如 staging/b…</sub> | `在 .github/workflows/deploy.yml 中引用 uses: game-ci/steam-deploy@v3，传入 a…` |
| 12 | [**Defold Poki SDK Extension**](https://github.com/defold/extension-poki-sdk) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 强烈推荐 | ⭐ 39<br><sub>2026-12-26</sub> | 轻量级跨平台引擎 Defold 官方维护的 Poki SDK 原生扩展（Defold 为 Poki 官方深度合作引擎），专为追求秒开级加载速度的高留存 Web 游戏打造。<br><sub>💡 C++/JS 原生桥接零性能损耗；极小 HTML5 首包体积带来超高首屏加载转化率；完整覆盖商业广告中断、激励视频回调、URL 参数读取与分析埋点接口。</sub> | `在 Defold 项目的 game.project 依赖项中添加该仓库归档 ZIP URL，重新拉取依赖后即可在 Lua 脚本中直接调用…` |
| 13 | [**Gamalytic (Steam 销量估算与细分品类饱和度分析台)**](https://gamalytic.com/) | 愿望单冷启动增长与情报分析 | `Tool` | 强烈推荐 | —<br><sub>2026 活跃商业情报平台</sub> | 专为独立开发者与小型发行商设计的 Steam 市场情报与营收估算平台，融合改良版评论乘数、成就解锁率与受众重合度算法，直观呈现任意细分赛道的真实赚钱效应与竞争烈度。<br><sub>💡 支持按多维交叉 Tag 筛选特定年份发布的独立游戏营收中位数与长尾分布（避免被头部幸存者偏差误导），并提供玩家国家分布与共同拥有游戏（Audience Overlap）画像分析。</sub> | `在 gamalytic.com 使用高级筛选器输入目标游戏的 3~5 个核心 Tag，对比近 24 个月内新品的销量中位数、定价区间与首月…` |
| 14 | [**Newgrounds Portal & Creator Ecosystem**](https://www.newgrounds.com/wiki/creator-resources) | 独立社区发行与自动化部署 | `Platform` | 强烈推荐 | —<br><sub>持续活跃 / 欧美亚文化重镇</sub> | 拥有深厚欧美亚文化根基的老牌独立游戏、动画与原创音乐门户，对风格鲜明、音乐驱动与高话题度独立游戏极度友好，提供首页推荐免费流量、月度现金赛事奖池与创作者直接分账。<br><sub>💡 无算法黑盒的人工与社区投票首页精选（Frontpage）曝光机制；曾孕育《Friday Night Funkin'》《Super Meat Boy》等现象级 IP；内置跨界音乐人/画师协作…</sub> | `在 Newgrounds Project System 上传 HTML5 游戏压缩包，配置合适的分账比例与年龄分级，通过社区评分进入 Un…` |
| 15 | [**Discord Embedded App SDK (Discord Activities)**](https://github.com/discord/embedded-app-sdk) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 前沿追踪 | ⭐ 1.41k<br><sub>2026-10-30</sub> | Discord 官方推出的嵌入式社交 Web 游戏（Activities）开发 SDK，允许开发者将 HTML5 多人游戏直接运行在 Discord 语音频道 iframe 内并通过官方应用内购（IAP）实现美金分成。<br><sub>💡 免下载在语音频道一键拉起多人同屏或联机对战；原生打通 Discord OAuth2 身份、频道成员列表及官方内购订阅与一次性道具（SKU）美金结算体系。</sub> | `执行 npm install @discord/embedded-app-sdk，在前端初始化 DiscordSDK(CLIENT_ID)…` |
| 16 | [**Google Web Game Samples (YouTube Playables)**](https://github.com/google/web-game-samples) | 海外 Web 门户与广告分成 SDK | `GitHub Repo` | 前沿追踪 | ⭐ 140<br><sub>2026-11-23</sub> | Google 官方开源的现代 Web 游戏与 YouTube Playables（YouTube 桌面端与 App 内置免安装秒玩游戏频道）技术参考示例库。<br><sub>💡 提供 YouTube Playables SDK 集成范例、WebAudio 焦点切换合规静音处理、首屏资源分包压缩技巧以及多分辨率触控/键鼠自适应最佳实践。</sub> | `克隆仓库参考其中各引擎与原生 WebGL 的示例工程，对照 Google Developers 的 YouTube Playables 技…` |
| 17 | [**Indie Game Marketing Skills (开源 Steam 营销审计工作流)**](https://github.com/GarrettPetersen/indie-game-marketing-skills) | 愿望单冷启动增长与情报分析 | `GitHub Repo` | 前沿追踪 | ⭐ 16<br><sub>2026-11-04</sub> | 面向小型 Steam 独立游戏团队的开源端到端营销规划与商店页审计工作流集合，系统化封装了商店页转化率自检、Tag 相关性校准、预告片黄金前 5 秒评估与发售里程碑 SOP。<br><sub>💡 将碎片化营销经验沉淀为可执行、可由 AI Agent 辅助逐项核查的模块化清单，覆盖头图可读性、短描述钩子、截图动图排布、前 5 个核心 Tag 精准匹配及定价梯度审计。</sub> | `克隆或在线查阅各阶段 Markdown 技能规范（亦可挂载为 AI Agent Skills 对自家商店页文案、Tag 组合与发售排期执行…` |
| 18 | [**Facepunch.Steamworks**](https://github.com/Facepunch/Facepunch.Steamworks) | Steamworks 跨引擎接入套件 | `SDK/Library` | 进阶扩展 | ⭐ 3.81k<br><sub>2026-12-17</sub> | 《Rust》与《Garry's Mod》开发商 Facepunch Studios 开源的现代面向对象 C# Steamworks 封装库，以符合直觉的现代 C# 异步与 LINQ 风格重构了繁琐的底层 Steam 接口。<br><sub>💡 原生支持 C# async/await 异步查询排行榜、下载创意工坊 Mod 与创建多人联机房间，提供强类型属性与事件订阅，大幅精简业务层胶水代码。</sub> | `从 GitHub Releases 下载预构建的 Unity/DotNet DLL 包引入工程，使用 SteamClient.Init(a…` |
| 19 | [**steamworks-rs**](https://github.com/Noxime/steamworks-rs) | Steamworks 跨引擎接入套件 | `SDK/Library` | 进阶扩展 | ⭐ 507<br><sub>2026-12-04</sub> | 内存安全、符合 Rust 惯用法的开源 Steamworks SDK 绑定库，广泛服务于 Bevy 引擎原生游戏以及采用“Tauri (Rust 后端 + WebView 前端)”超轻量打包上架 Steam 的 Web 独立游戏。<br><sub>💡 利用 Rust 所有权机制消除回调生命周期悬垂指针隐患；不仅是 Bevy 引擎游戏发布 Steam 的标配，更是使用 Tauri 2.0 替代臃肿 Electron 将 HTML5 游戏超…</sub> | `在 Cargo.toml 中添加 steamworks 依赖项，调用 Client::init_app(app_id) 获取客户端句柄并通…` |
| 20 | [**Newgrounds.io JavaScript/HTML5 SDK**](https://github.com/PsychoGoldfishNG/NewgroundsIO-JS) | 独立社区发行与自动化部署 | `SDK/Library` | 进阶扩展 | ⭐ 23<br><sub>2025-09-29</sub> | 面向 HTML5/JavaScript 网页游戏的 Newgrounds.io v3 官方社区核心客户端库，为浏览器游戏补齐完整的勋章成就（Medals）、高分榜与云存档社交留存闭环。<br><sub>💡 原生支持勋章弹窗解锁反馈、多周期全球积分排行榜、云端存档槽读写、远程事件日志统计与防盗版外部站点域名白名单控制。</sub> | `在 HTML5 项目中引入 newgroundsio.min.js，传入后台生成的 App ID 与 AES 加密密钥即可调用 Medal…` |
| 21 | [**Defold CrazyGames SDK Extension**](https://github.com/defold/extension-crazygames) | 海外 Web 门户与广告分成 SDK | `SDK/Library` | 进阶扩展 | ⭐ 17<br><sub>2026-09-07</sub> | Defold 官方维护的 CrazyGames HTML5 SDK 原生绑定扩展，便于开发者快速将轻量级 2D/3D Web 游戏一键编译分发至 CrazyGames 变现。<br><sub>💡 支持激励与插屏视频广告状态监听、响应式横幅广告挂载、用户登录态获取与跨设备游戏进度保存，在网页环境下可自动安全降级防止本地调试报错。</sub> | `将仓库 Release 链接加入 Defold 的 game.project dependencies，在 Lua 代码中通过 crazy…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] WebGPU 与多线程 Wasm 驱动的重度 3D 网页游戏变现升级：随着现代浏览器普及 WebGPU，Unity 6、Godot 4 与 Defold 导出的 3D 联机游戏加速进入 Poki 与 CrazyGames，推动高 eCPM 激励广告与 Xsolla 网页内购（IAP）混合变现占比攀升。
- [ ] 超级社交与内容平台内嵌小游戏崛起：Discord Activities（语音房实时组队内购）、YouTube Playables 与 Telegram Mini Apps 正成为传统浏览器游戏门户之外的第二极美金分成与社交裂变阵地。
- [ ] “Web 免费切片（Web Slice）→ Steam 完整买断版”跨端发行常态化：在 itch.io 与 CrazyGames 部署免下载秒玩的网页序章作为永久在线的零摩擦可玩广告，已成为增量挂机、策略构筑与幸存者品类零成本撬动数万 Steam 愿望单的标准打法。
- [ ] Steam 愿望单通胀（Wishlist Inflation）与 Demo 深度参与度权重上调：随着线上游戏节泛滥稀释了浅层愿望单转化率，Valve 推荐算法愈发看重独立 Demo 商店页的平均游玩时长、留存率及首发真实购买转化速度。
- [ ] Tauri + Rust (steamworks-rs) 超轻量 Web-to-Steam 封装路线兴起：针对前端/Canvas 独立游戏上架 Steam 时 Electron 包体过大与内存占用偏高的痛点，基于原生 WebView 与 Rust Steamworks 绑定的数十 MB 级轻量桌面打包方案正快速普及。
- [ ] AI 驱动的商店页转化审计与全球多语种冷启动：利用开源营销审计工作流（Marketing Skills）与开发者门户自动化工具，在首发前完成胶囊图视觉诊断、Tag 相似度对齐及 10+ 核心语种商店页本地化已成为全球化独立团队标配。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
