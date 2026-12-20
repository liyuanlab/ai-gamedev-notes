# 中小团队怎么做游戏素材：工具链全景，以及 Blender 的能力边界

> 2026-12-20 · 历元AI实验室 · AI游戏开发笔记 · 约 9 分钟阅读
>
> 说明：这是一篇基于公开资料与行业通行做法的梳理，不是实测。Blender 版本信息截至 2026 年 12 月；软件价格变化快，文中只写授权方式，不写具体金额，以各家官网为准。

做游戏素材，Blender 是不是唯一选择？答案是否定的，但它确实是中小团队最常见的"主力软件"。成熟团队的做法通常是：**Blender 打底 + 几个专业工具补短板 + 买现成素材 + 外包 + AI**。这篇把整条工具链摊开，再讲清楚 Blender 能做到哪里、做不到哪里。

---

## 一、中小团队怎么做素材和场景

### 1. 一件 3D 道具或角色的典型流程

```
2D 原画/概念 → 引擎内搭灰盒（定尺寸与玩法）→ 建模 → 雕刻细节 → 重拓扑、展 UV
→ 烘焙（把高模细节"拓印"到低模贴图）→ 绘制贴图材质 → 绑定骨骼、制作动画 → 导入引擎、生成 LOD → 引擎内拼装场景
```

### 2. 各环节常用工具

| 环节 | 常用工具 | 说明 |
|---|---|---|
| 原画、概念 | Photoshop、Krita（免费）、Clip Studio、Procreate；AI 出图（Midjourney、Stable Diffusion / ComfyUI） | AI 已大量用于概念阶段 |
| 像素风 / 2D 动画 | Aseprite（像素）、**Spine**（2D 骨骼动画，手游中非常普遍）、Live2D（立绘动态化） | 2D 游戏基本不碰 3D 软件 |
| 建模 | **Blender**、Maya、3ds Max | 中小团队以 Blender 为主，大厂以 Maya / 3ds Max 为主 |
| 雕刻 | **ZBrush**、Blender 雕刻、3DCoat | 角色与高精度道具多用 ZBrush |
| 重拓扑、UV | Blender、RizomUV、3DCoat，以及自动拓扑插件（如 Quad Remesher） | 最费工时、最考验经验的一步 |
| 烘焙、贴图 | **Adobe Substance 3D Painter**（行业标准）、Substance Designer（程序化材质）、Marmoset Toolbag（烘焙与展示）、ArmorPaint（开源替代） | 贴图环节基本是 Substance 的天下 |
| 程序化生成 | **Houdini**（有独立开发者版）、Blender 几何节点；地形用 Gaea、World Machine；植被用 SpeedTree | 开放世界、大场景、批量变体时使用 |
| 角色快速生成 | Character Creator、MetaHuman（Unreal 专用）、VRoid（二次元风格） | 省去从零制作人物 |
| 动画 | Maya（行业标准）、Blender、Cascadeur（物理辅助摆姿势）、Mixamo（免费自动绑骨与动作库）；动捕用惯性动捕服或视频提取动作 | 小团队常见做法：Mixamo 加视频动捕，再人工精修 |
| 特效 | 引擎自带粒子系统（Unreal Niagara、Unity VFX Graph）、EmberGen、Houdini | |
| 场景搭建 | **直接在引擎内完成**：模块化套件拼装、引擎地形工具、Unity ProBuilder | 场景大多不在建模软件里完成 |

### 3. 小团队最省钱的三件事：买素材、外包、AI

- **买现成素材**：Fab（Epic 整合的素材商店，含 Quixel Megascans 扫描素材）、Unity 资源商店、Poly Haven（CC0 协议，免费可商用）、Synty（低多边形素材包，独立游戏常用）、Sketchfab、CGTrader 等。不少小团队的场景，大部分来自购买的素材，再统一风格、调色。
- **外包**：角色、高精度道具、大批量杂项素材常外包给美术外包公司，或通过 ArtStation、米画师、站酷等平台找个人画师。团队自己保留主美与技术美术（TA），负责定风格、把质量关、对接引擎。
- **AI**：概念图与贴图已经很普遍；图片生成 3D 的工具（Tripo、Meshy、Rodin、混元 3D 等）能产出初模，但**拓扑和 UV 基本需要重做**，适合背景道具，不适合主角。同时要注意版权，以及 Steam 等平台对 AI 内容的披露要求。详见本系列《[用 AI 做游戏美术：一条能落地的流程，和要注意的坑](2026-12-14-ai-game-art-pipeline.md)》。

---

## 二、Blender 是唯一选择吗？

不是。大致有三种组合：

| 组合 | 典型用户 | 成本结构 |
|---|---|---|
| **大厂标准**：Maya / 3ds Max + ZBrush + Substance + Houdini | 3A 与大型手游公司，数十至上百人的美术团队 | 商业软件按席位订阅，另有管线开发成本 |
| **中小团队主流**：Blender + Substance Painter（视需要加 ZBrush / Marmoset）+ 买素材 + 外包 | 独立与中小团队 | 主要是 Substance 订阅（也有买断版），Blender 免费 |
| **零预算**：Blender + Krita + ArmorPaint / Material Maker + Poly Haven | 个人、学生、原型阶段 | 几乎为零 |

Blender 能成为中小团队首选，原因是：

- 免费、开源，没有授权和审计风险；
- 一个软件覆盖建模、雕刻、UV、绑定、动画、渲染、2D 动画（蜡笔工具）乃至视频剪辑；
- 社区和教程极多，插件生态活跃；
- 大公司也在资助它，Epic、育碧等都向 Blender 开发基金捐款。

**最新版本**：Blender 5.1 于 2026 年 3 月 17 日发布，以打磨和性能为主。与游戏开发相关的改进有：实时渲染器 Eevee 新增光线投射节点，可用于卡通着色、贴花投射等效果；AMD 显卡默认开启硬件光追；Python 升级到 3.13，与影视行业参考平台对齐。官方路线图计划 5.2、5.3 于 2026 年 7 月、11 月发布。

---

## 三、Blender 的能力边界

**强项**（对游戏而言够用甚至很好）：多边形与硬表面建模、中等精度雕刻、UV、几何节点（程序化建模与批量变体）、中小体量的绑定与动画、风格化与卡通渲染、导出 glTF / FBX、Python 自动化。

**明显短板**：

| 方面 | 短板 | 业内通常怎么补 |
|---|---|---|
| **贴图绘制** | 自带贴图绘制缺少图层、智能材质、遮罩等完整流程 | 几乎都配 **Substance Painter** |
| **烘焙** | 能做，但操作繁琐、出错难排查 | Substance、Marmoset |
| **超高精度雕刻** | 数千万面以上明显卡顿，缺少 ZBrush 那样成熟的自动重新布线工具 | 角色与写实道具用 **ZBrush** |
| **自动重拓扑** | 自带能力弱 | Quad Remesher 等付费插件、ZBrush |
| **特效、模拟、大规模程序化** | 流体与破碎模拟器较老旧，程序化能力远不及 Houdini | **Houdini** |
| **3A 级动画管线** | 动画层、动捕清理、动作重定向、大型绑定工具链不如 Maya / MotionBuilder | 大团队用 Maya |
| **超大场景与多人协作** | 巨型场景视口变慢；没有原生多人同时编辑；对 USD 等大型管线格式的支持不如 Maya / Houdini 深 | 场景在引擎里拼；资产按模块拆分 |
| **FBX 兼容** | 导出时缩放、坐标轴、平滑组等细节常出问题 | 团队统一导出预设，或改用 glTF |
| **招聘与商业支持** | 大厂招聘普遍要求 Maya；没有厂商服务保障 | 对中小团队影响不大；开源也意味着可以自行修改 |

**一句话**：Blender 能覆盖中小团队七八成的 3D 工作量。剩下的贴图、超高精度雕刻、特效模拟、3A 动画管线四块，分别由 Substance、ZBrush、Houdini、Maya 来补。至于场景，无论用哪个软件，最终都是在**引擎里**拼起来的。

---

## 四、给中小团队的建议

- **3D 项目**：Blender + Substance Painter 是基本盘；有写实角色再加 ZBrush；需要大场景或批量变体时，再考虑 Houdini 独立版。
- **2D 项目**：Photoshop 或 Krita + Spine 或 Aseprite，基本用不到 Blender。
- **省工时的优先顺序**：先买素材（统一风格）→ AI 出初稿加人工精修 → 高峰期外包 → 最后才是从零自制。

---

## 参考

- [Blender 官方：最新版本](https://www.blender.org/new)
- [CG Channel：Blender 5.1 五个关键功能](https://www.cgchannel.com/2026/03/discover-5-key-features-in-blender-5-1)
- [Phoronix：Blender 5.1 发布](https://phoronix.com/news/blender-5.1-released)
- [80.lv：Blender 5.1 发布](https://80.lv/articles/blender-5-1-now-available)
- [Digital Production：Blender 5.1](https://digitalproduction.com/2026/03/19/blender-5-1-is-here/)
- [GameFromScratch：Blender 5.1 Beta 功能](https://gamefromscratch.com/blender-5-1-beta-feature-highlight/)
- [CG Channel：Blender 发布路线图（2026 年 2 月）](https://www.cgchannel.com/?p=173834)

<sub>文中提及的软件、平台与公司名称及商标归各自所有者所有。</sub>
