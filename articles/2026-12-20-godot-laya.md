# Godot 与 LayaAir：一个开源全球化，一个深耕国内小游戏

> 2026-12-20 · 历元AI实验室 · AI游戏开发笔记 · 约 9 分钟阅读
>
> 说明：这是一篇基于公开资料的引擎梳理，不是实测。版本信息截至 2026 年 12 月；查不到或各来源说法不一致的地方，文中单独标注。本文是引擎系列的第三篇，前两篇见文末。

前两篇讲了两家商业巨头 Unity、Unreal，以及放弃自研引擎的 CD Projekt Red。这一篇讲两个"非主流但很重要"的引擎：全球最成功的开源游戏引擎 **Godot**，和国内 H5、小游戏赛道的 **LayaAir**。

---

## 一、Godot：最成功的开源游戏引擎

### 1. 来历

- 起源于阿根廷：Juan Linietsky 和 Ariel Manzur 在 2000 年代初为工作室外包项目写的内部引擎。
- **2014 年 2 月以 MIT 协议开源**，同年 12 月发布 1.0。MIT 是最宽松的开源协议之一：免费、不收分成、可以修改、可以闭源商用。
- 版本里程碑：
  - 3.0（2018）：引入基于物理的渲染，开始支持 C#；
  - **4.0（2023 年 3 月）**：大规模重写，换上 Vulkan 渲染与 GDScript 2.0；之后大约每半年一个大版本；
  - **4.6（2026 年 1 月）**：以打磨和性能为主——Jolt 物理引擎成为默认，Windows 默认改用 Direct3D 12，新增 LibGodot（可把引擎当作库嵌入其他程序）；之后发布了 4.6.1 至 4.6.3 维护版本。

### 2. 谁在维护、钱从哪来

- **Godot 基金会**：2022 年在荷兰成立的非营利组织，依靠社区捐款与企业赞助雇用全职开发者。早年还获得过 Epic 的 25 万美元开发资助。
- **W4 Games**：Godot 核心成员创办的商业公司，做开源协议做不了的事，最主要的是**主机移植**——主机厂的开发工具包是保密的，代码不能进入 MIT 开源仓库，因此要上 Switch、PlayStation、Xbox，需要通过 W4 等第三方付费移植。此外也提供企业支持；2025 年 11 月与基金会一同宣布支持 Android XR。
- **转折点**：2023 年 9 月 Unity 宣布"安装费"后，大批开发者转向 Godot，捐款与用户量明显增长。最有代表性的是《杀戮尖塔》开发商 Mega Crit：公开放弃 Unity，续作《杀戮尖塔 2》改用 Godot 开发。

### 3. 技术特点

- **场景树与节点**：一切都是节点，节点组合成场景，场景可以嵌套。概念简单、上手快。
- **语言**：自带的 GDScript 语法类似 Python，最常用；也支持 C#（4.x 的 C# 项目导出为网页版长期是短板）；性能敏感的部分可以用 C++ 写扩展（GDExtension）。
- **编辑器轻量**：体积在百 MB 量级，下载解压即可使用，编辑器本身也能在浏览器中运行。
- **2D 是强项**：像素风、平台跳跃、肉鸽类都非常顺手。
- **3D 在追赶**：有三套渲染器（高画质、移动端、兼容模式），能做中小体量 3D，但离写实 3A 还有明显差距。
- **发布平台**：电脑、手机、网页可直接导出；主机需第三方移植。

### 4. 代表作

《土豆兄弟》（Brotato）、《穹顶守护者》（Dome Keeper）、《磁带妖怪》（Cassette Beasts）、《恶魔轮盘》（Buckshot Roulette）、《折磨之厅》（Halls of Torment），以及开发中的《杀戮尖塔 2》。共同点：独立游戏、以 2D 为主、靠玩法而不是画面。

### 5. 市场位置与局限

- **份额**：按 2024 年数据，Steam 新游戏中约 5% 使用 Godot，但销量占比只有 1%–2%——使用者多，爆款还少。
- **局限**：高端 3D 能力不足；上主机需付费给第三方；资源商店与插件生态远小于 Unity；网页导出受浏览器多线程限制，包体与兼容性需要单独调优；大型团队会顾虑"没有一家商业公司兜底"。
- **趋势**：在独立游戏与 2D 领域继续增长，短期内进不了 3A；在教育、工具、仿真等非游戏场景也越来越常见。

---

## 二、LayaAir：国内 H5 与小游戏引擎

### 1. 来历

- 开发商是北京的 **Layabox（蓝亚盒子）**，2014 年前后成立，创始人兼 CEO 为谢成鸿。
- 产品 **LayaAir** 的演进：
  - 1.x：主打 HTML5 网页游戏，可用 TypeScript、JavaScript 或 ActionScript 3 开发；Flash 退场后，承接了一批从 Flash 页游转来的团队。
  - 2.x（2018 年前后）：加强 3D，正好赶上 2018 年起微信小游戏、后来抖音小游戏的爆发。
  - **3.x（2022 年起）**：重写引擎与编辑器，支持 WebGL 与 WebGPU，原生端支持 OpenGL 与 Vulkan；3.1 宣传内置 AI 生成内容（AIGC）功能。
- **开源**：引擎源码在 GitHub（layabox/LayaAir）以 **MIT 协议**开源，主要用 TypeScript 编写，编辑器免费。
- **版本**：GitHub 发布页可确认到 3.1.5，官方文档中已出现 3.4 标识；最新稳定版以官网下载页为准。

### 2. 定位与特点

- **主战场是小游戏**：一套 TypeScript 代码可发布到微信、抖音、支付宝等小游戏平台与网页；配合原生运行时 LayaNative，还能出 iOS、Android、鸿蒙与电脑版。
- **小游戏里的 3D 是卖点**：相比以 2D 见长的竞品，LayaAir 更早主打小游戏 3D，在包体与手机浏览器性能上做了专门优化。
- **近况**：2026 年微信小游戏开发者大会上，Layabox CEO 将下一阶段方向概括为"WebGPU 与 AI"，强调一套代码覆盖小游戏、iOS、Android、鸿蒙、网页、Linux、Windows。
- **局限**：生态与社区主要在国内，英文资料和海外社区较少；美术工具链、插件与人才池小于 Unity、Cocos；另有一个具体问题——3.1.3 版本因苹果审核会拒绝依赖 WebView 的应用，移除了原生端默认的 WebView 支持，打包上架 App Store 前需留意。

### 3. 国内小游戏引擎格局

| 引擎 | 在小游戏领域的位置 |
|---|---|
| **Cocos Creator** | 2D 小游戏的主流，案例与人才最多，3D 也在补强 |
| **LayaAir** | 主打小游戏 3D 与 WebGPU，TypeScript 开发 |
| **Unity / 团结引擎** | 有官方"WebGL 转微信小游戏"方案，中重度 App 游戏移植小游戏时常用；首包较大，对低端机不够友好 |
| 白鹭（Egret） | 早期 H5 引擎，现已边缘化 |

---

## 三、对比一览

| 维度 | Godot | LayaAir |
|---|---|---|
| 性质 | 开源社区引擎，基金会维护 | 商业公司主导的开源引擎 |
| 协议 | MIT | MIT（引擎源码） |
| 语言 | GDScript、C#、C++ | TypeScript、JavaScript |
| 强项 | 2D、独立游戏、电脑与手机原生 | H5、小游戏、手机浏览器 3D |
| 弱项 | 高端 3D、主机、网页导出 | 海外生态、高端 3D、人才池 |
| 主要市场 | 全球独立开发者（Steam） | 国内小游戏（微信、抖音、支付宝） |
| 商业支持 | W4 Games 等第三方 | Layabox 官方 |

### 怎么选

- **国内小游戏或 3D H5**：LayaAir 与 Cocos Creator 值得在同一场景下对比实测。Cocos 胜在案例多、人才好招（见本系列《[用 Cocos Creator 做 3D H5 游戏](2026-12-14-cocos-3d-h5-performance.md)》）；LayaAir 在小游戏 3D 与 WebGPU 上可能更积极。
- **海外 Steam 独立游戏，或"AI 辅助出原型"的工具链底座**：Godot 最合适——开源可改、编辑器轻量、方便接入 AI 生成的素材与代码，也不必担心收费规则被单方面修改。

---

## 本系列

- 《[Unity 二十年、对比 Unreal，以及游戏引擎行业的格局](2026-12-20-unity-unreal-engine-landscape.md)》
- 《[CD Projekt Red：从游戏代理商到《巫师》《赛博朋克》，以及换引擎这一步](2026-12-20-cd-projekt-red.md)》

## 参考

- [Godot 4.6 官方发布说明](https://godotengine.org/releases/4.6/)
- [Phoronix：Godot 4.6 发布](https://phoronix.com/news/godot-4.6-released)
- [Godot 4.6.3 维护版本](https://godotengine.org/article/maintenance-release-godot-4-6-3/)
- [gamedev.net：Godot 4.6.3](https://gamedev.net/news/3473-maintenance-release-godot-463/)
- [GameFromScratch：Godot 2026 年的热度](https://gamefromscratch.com/godot-popularity-in-2026/)
- [Video Game Insights：2025 年游戏引擎报告](https://vginsights.com/assets/reports/The_Big_Game_Engines_Report_of_2025.pdf)
- [LayaAir GitHub 发布页](https://www.github.com/layabox/LayaAir/releases)
- [LayaAir 3.1.3 发布说明](https://www.github.com/layabox/LayaAir/releases/tag/v3.1.3)
- [LayaAir 3.0 功能概览（官方文档）](https://www.layaair.com/3.x/doc-en/basics/readme.html)
- [itch.io：LayaAir 3.1 内置 AIGC 功能](https://itch.io/t/3656055/layaair-engine-released-version-31-with-built-in-aigc-features)

<sub>文中提及的引擎、游戏与公司名称及商标归各自所有者所有。</sub>
