# 两分钟画一个迷宫：从克里特岛到《盗梦空间》，解谜游戏走过的路

> 2026-12-30 · 历元AI实验室 · AI游戏开发笔记 · 约 11 分钟阅读
>
> 说明：这是一篇基于公开资料的题材梳理，不是逐款实测。电影细节依据公开流传的拍摄剧本，与成片可能略有出入。Steam 价格与中文支持为 2026 年 12 月 30 日查询的国区数据，正值促销，现价会变。标注“我们的判断”的段落是分析，不是事实。

《盗梦空间》里有一场很短的戏。柯布要招一位“造梦师”，没有看简历，而是递过去纸笔，说：你有两分钟，画一个迷宫，要让我花一分钟才能走出来。

学生叫阿里阿德涅。第一张，柯布看着她的眼睛就画出了答案；第二张，也是瞬间解开。第三次，她一把抓过本子，**翻到背面，在没有格线的空白纸板上画起了同心圆**。这一次，柯布卡住了，点了点头。

这几十秒几乎讲完了解谜设计的要点。这篇就从它出发，看迷宫怎样一步步变成今天的解谜游戏。

---

## 一、这道考题考的是什么

**第一，考出题，不考解题。** 要难倒一个人很容易，画一个无解的迷宫就行。“让他花一分钟”才难：必须有解，而且难度要可控。

**第二，考能不能跳出格子。** 前两张都是沿着纸上的格线画的，解题的人对这种结构太熟了。翻到背面，等于换掉了默认的规则。后文会看到，解谜游戏每次大的进步，几乎都是这个动作。

**第三，名字本身就是谜底。** 希腊神话里，阿里阿德涅给了忒修斯一个线团，帮他走出关着米诺陶的迷宫。一个以“帮人走出迷宫”闻名的名字，在电影里负责造迷宫。

---

## 二、古代：最早的迷宫其实走不丢

英文里有两个词，很多研究者会区分使用：

| | labyrinth | maze |
|---|---|---|
| 结构 | 只有一条路，通向中心 | 有岔路，有死胡同 |
| 体验 | 走就行了 | 要做选择，会迷路 |
| 代表 | 克里特钱币上的七圈图案 | 树篱迷宫 |

有意思的是，按神话的描述，关米诺陶的应该是会让人迷路的 maze；可约公元前 430 年起，克里特钱币上刻的却是单一路径的 labyrinth。此后从罗马时代到文艺复兴，图像里的迷宫大多仍是只有一条路的。

有岔路的迷宫，是随着树篱园林重新流行起来的。英国**汉普顿宫迷宫**约建于 1690 年，是现存最古老的树篱迷宫之一，至今开放。从这时起，迷宫才算是一道给人玩的题。

---

## 三、1959—1981：迷宫进入电脑，但很快不再是谜题

### 1. 第一个电脑迷宫，玩家也是出题人

1959 年 1 月，MIT 的一份备忘录记录了 TX-0 计算机上的演示程序 MOUSE，也就是后来常说的 Mouse in the Maze。人们常以为玩家扮演老鼠，备忘录写的恰好相反：**人用光笔画墙、摆奶酪，老鼠自己走**。老鼠会记住哪条是死路，保留记忆再跑一次，就能走得更远。

也就是说，电脑迷宫的起点，和柯布的考题是同一件事：你画，它来解。

### 2. 然后迷宫变成了战场

- **Gotcha（1973，Atari）**：双人街机，一人追一人逃，迷宫还会不断变化。
- **Maze（1973，又名 Maze War）**：几名学生在 NASA 艾姆斯研究中心的学习项目中写成，被认为是最早的第一人称 3D 游戏；1974 年在 MIT 扩展成 8 人联机。
- **Pac-Man（1980，Namco）**：迷宫完全可见，难的是一边被追一边规划路线。
- **3D Monster Maze（1981，ZX81）**：第一人称迷宫里有一头霸王龙。

这一时期迷宫的作用是制造紧张，解谜反而退到了后面。

---

## 四、1981—1993：谜题不再等于找路

- **Sokoban（推箱子）**：今林宏行 1981 年创作，1982 年发售。墙和路都看得清清楚楚，难的是顺序：箱子只能推不能拉，一步推错就可能再也解不开。这个结构影响极大，四十多年后仍有人在上面做新东西。
- **Tetris（俄罗斯方块，1984—1985）**：帕基特诺夫受五格骨牌拼图启发。它没有“答案”，只有越来越短的思考时间。
- **Lemmings（百战小旅鼠，1991）**：不直接控制角色，而是给一群小旅鼠分配工作，让它们活着走到出口。
- **Myst（神秘岛，1993）**：谜题嵌在一座岛里，玩家靠观察来理解机关。它卖出超过 600 万份，长期是最畅销的 PC 游戏，也证明了解谜可以是大众产品。

从“路在哪”，变成了“这套规则会推出什么”。

---

## 五、2000 年代：走向大众，也走出屏幕

一条线是**消除类**。1994 年的 Shariki 提出交换相邻元素的玩法，2000 年 PopCap 的 Bejeweled（宝石迷阵）把它带火，2012 年的 Candy Crush Saga 又把它变成了手机上的国民游戏。

另一条线是**密室逃脱**：

1. 1988 年的文字冒险 Behind Closed Doors 常被视为最早的房间逃脱游戏；
2. 2004 年，高木敏光的网页游戏 **Crimson Room** 让这个类型流行起来；
3. 2007 年，京都的 SCRAP 公司由加藤隆生推出线下的 **Real Escape Game**，网页上的密室变成了可以走进去的真房间；
4. 2010 年代扩散到全球。此前也有类似的线下活动，例如 2003 年西班牙的 Négone，所以“谁是第一个”没有定论。

---

## 六、2007 年以后：换掉一条规则，做透一个游戏

- **Portal（传送门，2007）**：前身是几位学生的作品 Narbacular Drop，Valve 看中后把团队招了进去。一把枪，两个洞，空间不再连续。
- **Braid（时空幻境，2008）**：时间可以倒流。
- **The Witness（见证者，2016）**：650 多道谜题，操作只有一种：在面板上画一条线。很多题本质上就是迷宫。全程没有文字教学，规则全靠前面的题教会你。作者 Jonathan Blow 说自己深受 Myst 影响。
- **Baba Is You（2019）**：规则就是关卡里可以推动的方块。推开“墙 是 障碍”中的一个词，墙就能穿过去。

Baba Is You 正是阿里阿德涅翻过本子的那个动作，只不过这次由玩家来做。

### 知识成了钥匙

- **Return of the Obra Dinn（奥伯拉丁的回归，2018）**：在一艘空船上推断每个人的身份与下落。
- **Outer Wilds（星际拓荒，2019）**：每 22 分钟，太阳爆炸，一切重来。能带走的只有你知道的事。
- **Blue Prince（蓝途王子，2025）**：每开一扇门，从三个房间里选一个放下去，在天天重置的宅邸中寻找第 46 号房间。玩家一边走迷宫，一边画迷宫。

### 三次提问

| 阶段 | 谜题在问什么 | 代表 |
|---|---|---|
| 迷宫 | 路在哪？ | 树篱迷宫 |
| 规则 | 这套规则能推出什么？ | 推箱子、传送门 |
| 认知 | 我以为的规则，真是规则吗？ | Baba Is You、星际拓荒 |

---

## 七、想找《盗梦空间》的感觉，玩这几款

电影里还有一段：亚瑟带阿里阿德涅走上一段永远走不完的楼梯，告诉她在梦里可以“把建筑骗成不可能的形状”，用闭合的回路掩盖梦的边界。这就是**彭罗斯阶梯**：彭罗斯父子 1958 年发表，埃舍尔看到后在 1960 年画成《上升与下降》；瑞典艺术家雷乌特斯韦德更早就画过，只是当时彼此并不知情。

这条线在游戏里枝繁叶茂：

| 游戏 | 像电影的哪里 | Steam 国区（现价 / 原价） | 简体中文 |
|---|---|---|---|
| **超阈限空间** Superliminal | 参加梦境治疗，被困在一层套一层的梦里；东西看着多大就是多大 | ¥27.2 / ¥68 | 有 |
| **Manifold Garden** | 改变重力，墙变成地；建筑无限重复，掉下去会落回原处 | ¥19 / ¥76 | 有 |
| **纪念碑谷 2** | 转动建筑，让断开的路“看起来”连上 | ¥11.55 / ¥33 | 有 |
| **纪念碑谷 3** | 同上 | ¥34.45 / ¥53 | 有 |
| **Viewfinder** | 把照片放进世界，照片就成了真的空间 | ¥23 / ¥92 | 有 |
| **Antichamber** | 走廊会绕回自身，回头路不再是来时路 | ¥17 / ¥68 | 无 |
| **Patrick's Parabox** | 箱子套箱子，还能套自己，对应“梦中梦” | ¥53.2 / ¥76 | 有 |
| **COCOON** | 把一个世界背在身上，走进另一个世界 | ¥38 / ¥95 | 有 |

- **Manifold Garden** 的关系最直接：它最初以埃舍尔的版画《相对性》命名，作者的灵感来源里就有《盗梦空间》。
- **纪念碑谷** 初代 2014 年在手机上推出，设计师 Ken Wong 说项目最初就是从《上升与下降》开始的。
- 更早的 **echochrome（无限回廊，2008，PSP 与 PS3）** 是这条线的先行者：转动视角，断桥只要看上去接上了，就真的能走。

---

## 八、2026 年：推箱子还没推完

- **沉星之序（Order of the Sinking Star）**：10 月 8 日发售，Jonathan Blow 继《见证者》之后的新作，以推箱子为底子，1,000 多道谜题，¥78.4 / ¥98，有简体中文。Shacknews 评为年度最佳解谜；也有评测认为剧情没能立住，玩久了难以保持兴趣。
- **He Who Watches**：9 月 2 日发售，单人开发者 Bobby Vanden 的第一人称解谜，可以走上墙和天花板，¥61.6 / ¥77，有简体中文。获 Thinky Awards 2026 年度游戏，这是专门面向动脑类游戏的奖项。
- 同一届的最佳免费游戏叫 **20 More, Somehow Even Smaller, Mazes**，还是迷宫。

---

## 九、开发者视角：怎么画出“一分钟的迷宫”

以下是我们的判断。

### 1. 难度不等于规模

把迷宫放大十倍，多半只会更烦，不会更有趣。推箱子只有几十个格子也能难住人，因为难在规则之间的牵制。先问“玩家需要想通哪一件事”，再决定地图多大。

### 2. 好谜题有一次“翻到背面”

玩家卡住，常常是因为带着一个没说出口的假设。好谜题让这个假设自然形成，再让玩家自己发现它不成立。前提是规则公平：信息要一直摆在明处，只是没被注意到。

### 3. 先教后考

The Witness 不写一个字也能教会规则，靠的是题目排序：先给几乎不可能做错的，再给只有理解了才能做对的。这比弹一个说明框难做，但玩家会记得更牢。

### 4. 用 AI 和程序能做到哪一步

- **适合交给程序**：生成迷宫、验证有没有解、计算最短步数、找出作者没想到的捷径。推箱子这类规则明确的谜题，写一个求解器就能查出大部分硬伤。
- **适合用 AI 辅助**：提出规则变体，批量产出草稿关卡，再由求解器筛选。
- **还得靠人**：判断一道题解开时会不会让人“啊”一声。求解器知道最短要几步，不知道哪一步让人惊喜。步数多也不代表难。

柯布的考法放到今天依然好用：找一个没见过这关的人，掐表看他用多久。这一段是思路，我们没有实测。

---

## 十、小结：先玩哪一款

- 想重温《盗梦空间》：**超阈限空间**。
- 从没玩过解谜：**Portal 2**，¥7 / ¥35，有简体中文，还能双人合作。
- 想看“规则”能玩出什么花样：**Baba Is You**，¥35 / ¥50，有简体中文。
- 喜欢慢慢观察：**The Witness**，¥28 / ¥112，有简体中文。
- 英文好、喜欢做笔记：**Blue Prince**，¥54 / ¥108，没有简体中文，谜题又很依赖英文。

从克里特的钱币到今天，变的是格子，没变的是那道考题：给你两分钟，画一个迷宫，让我花一分钟走出来。

---

## 相关阅读

- 《[越狱题材游戏全景：从 1986 年的战俘营，到 2026 年的联机挖地道](2026-12-30-prison-escape-games.md)》
- 《[Unity 二十年、对比 Unreal，以及游戏引擎行业的格局](2026-12-20-unity-unreal-engine-landscape.md)》

## 参考

- 电影：[《盗梦空间》拍摄剧本（Script Slug）](https://assets.scriptslug.com/live/pdf/scripts/inception-2010.pdf)、[SYFY：阿里阿德涅的迷宫](https://www.syfy.com/syfy-wire/the-lure-of-ariadnes-maze-in-dark-russian-doll-and-inception)
- 迷宫史：[维基百科：Labyrinth](https://en.wikipedia.org/wiki/Labyrinth)、[W. H. Matthews《Mazes and Labyrinths》（1922）](https://gutenberg.org/files/46238/46238-h/46238-h.htm)、[Historic Royal Palaces：汉普顿宫迷宫](https://www.hrp.org.uk/hampton-court-palace/explore/the-maze/)
- 早期电脑迷宫：[MIT 备忘录：MOUSE（1959 年 1 月）](https://bitsavers.mirrorservice.org/pdf/mit/tx-0/memos/Ward_MOUSE_Jan59.txt)、[Maze（1973）](https://en.wikipedia.org/wiki/Maze_(1973_video_game))、[Gotcha](https://en.wikipedia.org/wiki/Gotcha_(video_game))、[Pac-Man](https://en.wikipedia.org/wiki/Pac-Man)、[3D Monster Maze](https://en.wikipedia.org/wiki/3D_Monster_Maze)
- 解谜游戏史：[Puzzle video game](https://en.wikipedia.org/wiki/Puzzle_video_game)、[Sokoban](https://en.wikipedia.org/wiki/Sokoban)、[Tetris](https://en.wikipedia.org/wiki/Tetris)、[Myst](https://en.wikipedia.org/wiki/Myst)、[Portal](https://en.wikipedia.org/wiki/Portal_(video_game))、[The Witness](https://en.wikipedia.org/wiki/The_Witness_(2016_video_game))、[Outer Wilds](https://en.wikipedia.org/wiki/Outer_Wilds)、[Blue Prince](https://en.wikipedia.org/wiki/Blue_Prince_(video_game))
- 密室逃脱：[Crimson Room](https://en.wikipedia.org/wiki/Crimson_Room)、[Escape room](https://en.wikipedia.org/wiki/Escape_room)、[Japan Times：Real Escape Game（2009）](https://www.japantimes.co.jp/life/2009/12/20/general/real-escape-game-brings-its-creators-wonderment-to-life)
- 不可能的建筑：[Penrose stairs](https://en.wikipedia.org/wiki/Penrose_stairs)、[Superliminal](https://en.wikipedia.org/wiki/Superliminal_(video_game))、[Manifold Garden](https://en.wikipedia.org/wiki/Manifold_Garden)、[Echochrome](https://en.wikipedia.org/wiki/Echochrome)、[Monument Valley](https://en.wikipedia.org/wiki/Monument_Valley_(video_game))
- 2026 年：[Thinky Awards 2026 获奖名单（OutRun Gaming）](https://outrungaming.com/all-winners-announced-at-thinky-games-thinky-awards-2026/)、[Shacknews 2026 年度奖](https://www.shacknews.com/article/151740/shacknews-awards-2026-winners)、[Push Square：沉星之序评测](https://www.pushsquare.com/reviews/ps5/order-of-the-sinking-star)
- Steam 商店页：[沉星之序](https://store.steampowered.com/app/499170)、[He Who Watches](https://store.steampowered.com/app/1070500)、[超阈限空间](https://store.steampowered.com/app/1049410)、[Manifold Garden](https://store.steampowered.com/app/473950)、[纪念碑谷 2](https://store.steampowered.com/app/1927740)、[纪念碑谷 3](https://store.steampowered.com/app/3132930)、[Viewfinder](https://store.steampowered.com/app/1382070)、[Antichamber](https://store.steampowered.com/app/219890)、[Patrick's Parabox](https://store.steampowered.com/app/1260520)、[COCOON](https://store.steampowered.com/app/1497440)、[Portal 2](https://store.steampowered.com/app/620)、[Baba Is You](https://store.steampowered.com/app/736260)

<sub>文中提及的影片、游戏与公司名称及商标归各自所有者所有。本文与上述厂商没有合作关系。</sub>
