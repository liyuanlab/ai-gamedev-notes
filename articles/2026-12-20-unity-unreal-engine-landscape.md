# Unity 二十年、对比 Unreal，以及游戏引擎行业的格局

> 2026-12-20 · 历元AI实验室 · AI游戏开发笔记 · 约 12 分钟阅读
>
> 说明：这是一篇基于公开资料的行业梳理，不是实测。2026 年的财务与版本信息截至 2026 年 12 月；只有单一来源、未能与官方核对的信息，文中单独标注。

做游戏绕不开"用哪个引擎"。这篇先把 Unity 二十年的路走一遍，再和 Unreal Engine 逐项对比，最后把视野拉到整个引擎行业：谁在用什么、钱从哪里来、接下来往哪走。

---

## 一、Unity 发展史

### 1. 一个失败的游戏，变成了引擎（2004–2008）

- 2004 年在丹麦哥本哈根创立，创始人是 David Helgason、Joachim Ante、Nicholas Francis。本来想做游戏，第一款作品 GooBall 卖得很差，于是转去卖自己做的开发工具。
- 2005 年在苹果开发者大会（WWDC）发布 Unity 1.0，当时只支持 Mac。
- 2008 年最早一批支持 iPhone，正好赶上 App Store 起步。这是 Unity 最关键的一步。

### 2. "游戏开发民主化"，统治移动端（2009–2015）

- 2009 年推出免费版。Unity 3（2010）支持 Android，Unity 4（2012）增加 Linux 与新动画系统，Unity 5（2015）引入基于物理的渲染，免费的个人版也开放全部引擎功能。
- 核心卖点是：C# 好学、一次开发多平台发布、资源商店（Asset Store）生态。独立开发者和手游厂商大量采用，《纪念碑谷》《炉石传说》《王者荣耀》《原神》《崩坏：星穹铁道》都是 Unity 做的。

### 3. 上市与扩张（2014–2022）

- 2014 年前 EA 首席执行官 John Riccitiello 出任 CEO；2016 年起版本号改为按年份命名（Unity 2017 等）。
- 渲染管线拆成三条：可编程渲染管线（SRP）、通用管线（URP，主打移动与中低端）、高清管线（HDRP，主打画面）；同时推出数据导向架构（DOTS/ECS）。管线割裂、新旧两套架构并存，至今仍是开发者常提的痛点。
- 2020 年 9 月在纽交所上市（代码 U）；2021 年以 16.25 亿美元收购维塔数码（Weta Digital）的工具部门；2022 年与广告公司 ironSource 合并（约 44 亿美元）。从此 Unity 的收入大头变成**广告变现**，而不是引擎订阅。
- 2022 年成立 Unity 中国合资公司，2023 年推出面向国内市场的"团结引擎"。

### 4. 信任危机（2023）

- 2023 年 9 月宣布"安装费"（Runtime Fee）：按游戏安装次数向开发者收费，而且对已上线的游戏也生效。
- 全行业强烈反弹，大量开发者公开表示改用 Godot 或 Unreal。10 月 Riccitiello 辞职，公司随后多轮裁员。

### 5. 修复与重组（2024–2026）

- 2024 年 5 月 Matt Bromberg 出任 CEO；9 月**彻底取消安装费**，改为调整订阅价格，并把个人版的免费门槛提高到年收入 20 万美元。
- 2024 年 10 月发布 **Unity 6**，版本号回到数字序列。
- 2025–2026 年业务重组：广告网络 ironSource Ads 关停，旗下游戏发行商 Supersonic 于 2026 年 8 月出售，资源集中到 AI 广告产品 **Vector**。
- 2026 年第三季度：营收 6.22 亿美元，同比增长 32%；Vector 同比增长 126%；这是 Unity 上市以来**首次按会计准则（GAAP）盈利**。
- 有媒体报道 Unity 7 测试版 2026 年 12 月推出、2027 年一季度正式发布，定位为 Unity 6 的直接延续。这一点**我们未能在 Unity 官方公告中核实**。

一句话：Unity 靠"便宜、好上手、跨平台、移动端"起家，后来变成一家"引擎 + 广告"的公司；2023 年收费风波伤了开发者信任，2024 年起逐步修复，2026 年靠 AI 广告实现盈利。

---

## 二、Unity 与 Unreal Engine 对比

### 先补一段 Unreal 简史

- 1998 年，Epic 创始人 Tim Sweeney 为射击游戏《Unreal》自研引擎，即 UE1。
- UE3（2006，代表作《战争机器》）统治了 PS3/Xbox 360 时代的 3A 游戏。
- UE4（2014）先是订阅制，2015 年改为"免费使用 + 收入分成 5%"。
- 2017 年《堡垒之夜》爆红，给 Epic 带来巨额现金流；2018 年开设 Epic 游戏商店。
- UE5 在 2021 年开放抢先体验、2022 年正式发布，主要新技术有 Nanite（海量几何细节）、Lumen（实时全局光照）、MetaHuman（数字人）。2023 年推出面向《堡垒之夜》创作者的编辑器 UEFN。
- 2026 年 6 月发布 **UE 5.8**，官方称是 UE5 最后一个计划内的大版本。**UE6** 将把 UE5 与 UEFN 合并为一个产品，计划 2027 年底开放抢先体验；正式版时间各方说法不一（2028 年至 2029 年年中）。

### 对比

| 维度 | Unity | Unreal Engine |
|---|---|---|
| 出身 | 工具公司，从独立开发与移动端起家 | 3A 游戏公司自研引擎，从高端画面起家 |
| 编程语言 | C#，上手快 | C++ 加可视化脚本 Blueprint，上限高、学习曲线陡 |
| 画面 | 默认中等；用高清管线也能做得很好，但需要投入 | 开箱即是顶级写实画面（Nanite、Lumen） |
| 性能口碑 | 轻量，移动端、低配设备友好 | 较重；UE5 游戏的着色器编译卡顿、穿越场景卡顿常被诟病 |
| 移动端 / 小游戏 | **强项**，手游主流选择之一 | 能做，但包体大、门槛高，多见于高端手游 |
| 2D | 成熟 | 较弱 |
| 源码 | 仅对企业级客户开放 | 注册即可在 GitHub 获取完整源码并修改 |
| 收费 | 按席位订阅；个人版年收入 20 万美元以下免费；不按游戏收入分成 | 引擎免费；单个产品终身收入超过 100 万美元的部分收 5% 分成；非游戏行业按席位收费 |
| 母公司怎么赚钱 | 以广告变现为主（Vector） | 《堡垒之夜》、Epic 商店、引擎分成形成生态 |
| Steam 新游戏数量占比（2024） | 约 51% | 约 28% |
| Steam 收入与销量 | 销量占比约 26%，低于数量占比 | 收入占比约 31%，高于数量占比（大作多） |
| 典型作品 | 《原神》《崩坏：星穹铁道》《王者荣耀》《空洞骑士》《茶杯头》 | 《黑神话：悟空》《堡垒之夜》《最终幻想 7 重制版》、在开发的《巫师 4》 |
| 主要风险 | 收费风波后的信任修复；新旧架构割裂 | 优化难、团队成本高；分成模式对爆款大作较贵 |

另据 GDC 2026 开发者调查的二手摘要：以 Unreal 为主力引擎的开发者占 42%，Unity 占 30%。这是开发者问卷，和 Steam 上实际发行的游戏数量是两回事，两者差距反映了"大团队偏 Unreal、海量小团队偏 Unity"。

### 怎么选

- 写实 3A、高画面要求、PC 与主机：Unreal。
- 手游、2D、中小团队、快速迭代、风格化画面：Unity。
- 国内微信与抖音小游戏、需要符合国内合规要求的项目：可以看团结引擎或 Cocos。

---

## 三、整个游戏引擎行业

### 1. 四类引擎

| 类型 | 代表 | 现状 |
|---|---|---|
| 商业通用引擎 | Unity、Unreal | 两强格局；3A 向 Unreal 集中，海量中小游戏靠 Unity |
| 开源引擎 | **Godot**（MIT 协议）、O3DE（亚马逊 Lumberyard 转开源）、Bevy（Rust）、Stride | Godot 是最大受益者：2023 年 Unity 收费风波后增长很快，2024 年 Steam 新游戏占约 5%，但销量占比很低 |
| 大厂自研引擎 | EA 的 Frostbite、卡普空的 RE Engine、Kojima Productions 的 Decima、id Software 的 id Tech、育碧的 Snowdrop 与 Anvil、Valve 的 Source 2、网易的 Messiah | 数量在减少：CD Projekt Red 放弃自研 REDengine、改用 UE5 开发《巫师 4》；Halo 工作室也转向 UE5。2024 年 Steam 新游戏中使用自研引擎的不到一成 |
| 细分与平台型 | GameMaker、RPG Maker（2D）；Cocos、Laya（国内 H5 与小游戏）；Roblox、UEFN（引擎与发行渠道合一的创作平台） | 小游戏与用户创作平台是增长最快的部分 |

### 2. 六个趋势

1. **3A 向 Unreal 集中**。自研引擎维护成本高、人才难招，越来越多工作室把引擎"外包"给 Epic；代价是对 Epic 的依赖加深，Unreal 的性能问题也变成了全行业的问题。
2. **开源上升**。Unity 收费风波说明：引擎是基础设施，被单方面改规则的风险是真实存在的。Godot 在 2D 与中小型 3D 项目中的占比会继续上升，短期内还进不了 3A。
3. **引擎本身不是利润中心，生态才是**。Unity 靠广告与 AI 投放（Vector），Epic 靠《堡垒之夜》、商店和创作者平台（UEFN 并入 UE6，意味着引擎直接接上发行渠道），Roblox 本身就是"引擎 + 平台"。
4. **AI 进入工作流**。素材生成、代码助手、关卡与 NPC 行为生成，各家引擎都在做 AI 助手；目前主要用于原型和素材环节，还替代不了核心工程开发。
5. **小游戏与跨端**。国内微信、抖音小游戏市场让 Cocos、Laya、团结引擎这类轻量引擎持续有需求；Web 图形技术成熟后，浏览器里也能跑 3D。
6. **国产化**。网易、腾讯等大厂自研引擎，加上团结引擎、Cocos；在自主可控的政策背景下，国产引擎在政企与教育类项目中有稳定需求。

---

## 小结

- Unity 的故事是"工具公司 → 广告公司 → 重新赢回开发者"；Unreal 的故事是"3A 引擎 → 平台生态"。
- 选引擎先看三件事：目标平台（移动 / PC / 主机 / 小游戏）、画面要求、团队规模与语言栈；其次才是价格。
- 行业整体在"集中"（3A 向 Unreal）与"分散"（开源、小游戏、创作平台）两个方向同时发生。

---

## 参考

- [Unity 2026 年第三季度财报](https://www.morningstar.com/news/business-wire/20261105010192/unity-reports-third-quarter-2026-financial-results)
- [Unity 2026 年第二季度财报](https://investors.unity.com/news/news-details/2026/Unity-Reports-Second-Quarter-2026-Financial-Results/default.aspx)
- [Unity 2025 年第四季度及全年财报](https://investors.unity.com/news/news-details/2026/Unity-Reports-Fourth-Quarter-and-Fiscal-Year-2025-Financial-Results/default.aspx)
- [gamedev.net：Unity 7 时间表（媒体报道）](https://gamedev.net/news/4953/)
- [Epic 官方：通往 UE6 之路](https://www.unrealengine.com/en-US/news/the-road-to-ue-6)
- [State of Unreal 2026 要点](https://www.unrealengine.com/news/state-of-unreal-2026-top-news-from-the-show)
- [PC Gamer：UE5 与 UEFN 合并为 UE6](https://www.pcgamer.com/software/it-is-going-to-change-a-lot-about-how-games-are-made-epic-merges-unreal-engine-5-with-unreal-engine-for-fortnite-to-give-game-devs-around-the-world-unreal-engine-6/)
- [Lowyat：UE6 抢先体验 2027 年底](https://www.lowyat.net/2026/396170/unreal-engine-6-early-access-release-end-2027-full-release-by-mid-2029/)
- [Video Game Insights：2025 年游戏引擎报告](https://vginsights.com/assets/reports/The_Big_Game_Engines_Report_of_2025.pdf)
- [GameDev Reports：Steam 上的游戏引擎（2025）](https://gamedevreports.substack.com/p/video-game-insights-game-engines)
- [80.lv：2024 年 Steam 新游戏使用自研引擎的不到 10%](https://80.lv/articles/less-than-10-of-games-released-on-steam-in-2024-were-made-with-proprierary-engines)
- [Game Developer：Steam 游戏引擎全面拆解](https://gamedeveloper.com/business/game-engines-on-steam-the-definitive-breakdown)
- [GameFromScratch：Godot 2026 年的热度](https://gamefromscratch.com/godot-popularity-in-2026/)

<sub>文中提及的引擎、游戏与公司名称及商标归各自所有者所有。</sub>
