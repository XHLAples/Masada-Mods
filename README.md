# Masada Mods

Windows 版 **Masada Playtest** 的 Mod 下载与投稿仓库。当前适配 Steam Build `27304004`。

**[浏览并下载 Mod](仓库清单.md)**　·　[下载管理器](https://github.com/nvbinbin/Masada-Mod-Manager/releases/latest)　·　[全部版本](https://github.com/nvbinbin/Masada-Mods/releases)　·　[投稿指南](CONTRIBUTING.md)

> [!WARNING]
> **建议暂不启用宇宙行商、自律、周围仓库、该死的空间站和我要进货。** 这五款 Mod 的 DLL 各有一条 Cynet 恶意判定，原因尚未确认。首次安装默认停用，已启用的模块可在「我的 Mod」中停用。
>
> [7 份 DLL 报告](#dll-扫描报告) · [23 个 Lua 文件的报告](#lua-扫描报告) · [管理器菜单与 UE4SS](#管理器菜单与-ue4ss)

## [r20 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r20)

### 周围仓库 1.1.3

同时安装「舰船装配」1.1.0 时，点装配窗右栏的「周围仓库」，从物品行拖到右侧货舱的指定格，或拖到中间匹配的空槽。收起货舱后不能向隐藏的货格投放。未安装「舰船装配」时，仍可从「货舱」→「附近的货物」使用原界面。

管理器可单独更新「周围仓库」。此次仅更新 Lua，沿用 1.1.2 的 DLL。该文件有一条 Cynet 告警，建议暂不启用。[查看文件扫描记录](#文件扫描)

[单独下载周围仓库 1.1.3](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r20/MasadaCargo-1.1.3-b27304004.zip)

## [r19 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r19)

### 舰船装配 1.1.0

选中一艘船，点舰船图下的「装配」。左侧查看常规、导航和防御，中间调整装配，右侧管理本船货舱。点标题栏的「数据」或「货舱」可单独收起，再点一次展开。换船时三个区域跟随切换。

从本船货舱拖一件模块到匹配的空槽，或从槽位拖回货舱空格。右侧「周围仓库」按钮可直接打开游戏的附近货物窗口。

退出游戏，在管理器 1.5.1 及以上版本打开「在线 Mod」→「检查 Mod 更新」，安装并启用「舰船装配」。纯 Lua，仅客户端使用，需 UE4SS 4.0.0。无需另装仓库 Mod。

[单独下载舰船装配 1.1.0](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r19/MasadaFitting-1.1.0-b27304004.zip)

## [r18 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r18)

### 舰船提示汉化 0.1.0

选中舰船，打开「数据 → 防御」，将鼠标移到属性名或数值上。舰船数据、状态栏和货舱共补全 120 项中文提示，20 项随面板数值更新。

| 面板示例 | 悬浮提示说明 |
| --- | --- |
| 引擎 65（62） | 耐久上限 65，基础值 62。引擎受损会削弱推力，加速和转向都会变慢。 |
| 有效耐久 1031 | 满耐久时预计能承受 1031 点伤害。按动能、热能和爆炸伤害各占三分之一估算，计入护盾、装甲、子系统和船体的抗性。 |
| 装甲热能抗性 1.7% | 100 点热能伤害命中装甲，约扣 98.3 点耐久。换船后示例也会更新。 |

退出游戏，在管理器 1.5.1 及以上版本的「在线 Mod」中点「检查 Mod 更新」，安装并启用「舰船提示汉化」。游戏语言选简体中文，保持悬浮提示开启。只需客户端安装，不改变舰船属性。

[单独下载舰船提示汉化 0.1.0](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r18/MasadaShipTips-0.1.0-b27304004.zip) · 纯 Lua，需 UE4SS 4.0.0。其余 13 个安装包和 CN NVCX 订阅保持不变。

## [r17 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r17)

### 自律 1.1.1

「舰队 → 飞船 → 自律」里的自动加油每 5 秒现实时间检查一次。剩余燃料**低于 25%** 就寻找补给。以容量 4,500 的战机为例，剩 1,125 时继续原任务，降到 1,124 时就会在下一轮找母舰。

- 燃料耗尽时不等下一轮。空油且货舱有可用燃料电池时，先给原版最多 1.5 游戏秒自行补给。紧急维修优先，其余缺油船按剩余比例从低到高依次出发。
- 战机和护航艇寻找兼容母舰。能从货船取油的舰船优先找有燃料的己方货船。找不到补给时 5 秒后再找。巡航中不接管，补满后尝试恢复原任务。
- 重复收到当前指令的回执时继续补给。玩家改令后先让出控制，至少等 5 秒，船回到待命且仍然缺油时再找油。持续跟随、采矿或手动停靠期间不抢回控制。

[下载自律 1.1.1](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r17/MasadaAutonomy-1.1.1-b27304004.zip) · 仅客户端更新。退出游戏，在管理器「在线 Mod」中点「检查 Mod 更新」，单独更新「自律」。升级保留原开关。**DLL 的 Cynet 告警仍待复核，建议暂不启用。** [查看检测记录](#文件扫描)

## [r16 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r16)

### 小队工业 1.0.5

按 <kbd>F8</kbd> 下单，符合条件的空闲船同时各领一份，先交付的船先领下一份。例如下单 100 份中型燃料电池，队内有 10 艘船能开工，首轮备齐 50 个冰矿后，订单显示「未派 90、执行 10」。

- 选「全部舰型」时，只有能做这份配方、船台空闲且能装下材料和成品的船才接单。停靠中、缺舰长或缺燃料的船等条件恢复后再接。
- 缺料的份数留在「未派」。多艘船共用一个货舱时依次取料，拿齐就开工。取料和等待船台确认时显示「备料」，确认后计入「执行」。
- 单船取料或交付异常时，其他不受影响的船继续生产。如果提示指令未确认，请先核对船台和两船货舱，再暂停并恢复订单，让暂时跳过的船重新参与。

退出游戏，在管理器「在线 Mod」中点「检查 Mod 更新」，单独更新「小队工业」。升级保留原启用状态。[单独下载小队工业 1.0.5](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r16/MasadaSquad-1.0.5-b27304004.zip) · [管理订单和选船](#小队工业-104)

## [r15 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r15)

### 势力界面优化 1.0.0

打开「舰队 → 势力」，右下角默认显示 Hijin 的俯视图。调整船体颜色或图案，预览会跟着变化。保存主题前就能看清侧面和底部的涂装。

- 在「预览」下拉框里切换 31 种原版船型，换船时保留角度。
- 在模型上按住鼠标左键拖动旋转，松开停在当前角度。点「俯视」回到正上方。
- 只预览船体，单舰装配、炮塔和飞行尾迹不显示。选择船型不会切换当前操控的舰船。

退出游戏，在管理器的「在线 Mod」中点「检查 Mod 更新」。在「UE4SS 模块」下找到「势力界面优化」，先点「安装」，再点「启用」。首次安装默认停用。

[单独下载势力界面优化 1.0.0](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r15/MasadaFactionPreview-1.0.0-b27304004.zip) · 纯 Lua，仅需客户端安装。其余 12 个包和 CN NVCX 订阅保持不变。

## [r14 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r14)

### 宇宙行商 1.1.0

原「蓝图商人」现已更名为「宇宙行商」。打开「舰队 → 声望」，在「次要势力」里查看关系。点商店标记选中货船，抵达后点击右下角「装配」「数据」旁的「商店」。选中商品，确认价格和交付位置后点击「购买」。

**升级前请停用旧版并备份存档。** 管理器沿用原有条目，升级保留开关。新 DLL 仍有一条 Cynet 告警，建议暂不启用。旧存档里正在来访的蓝图商队保留原货单和售出记录。联机需房主、服务端和所有玩家启用同一版本。回退请恢复升级前的存档，移除模块请恢复首次启用前的存档。

四类商队共用来访计时。每次只来一类，**各占 25%**。每队有 120 艘舰船，包括 4 艘 Nashak 主力舰和 1 艘 Zamila 商船。

| 商队 | 每次提供 22 种商品 | 交付方式 |
| --- | --- | --- |
| 蓝图 | 跨势力抽取，约为大型空间站蓝图种类的两倍。可能出现主力舰蓝图。 | 放入己方船的货舱。 |
| 舰船 | 提供不同规模的舰船，有 2% 的机会带来 Nashak 主力舰。 | 新船带舰长，直接在买方舰船附近加入舰队。装备自行装配。 |
| 炮塔 | 提供可直接装配的成品，稀有款最高 T6。 | 放入有足够空间和载重的货舱。 |
| 模块 | 提供可直接装配的成品，稀有款最高 T6。 | 放入有足够空间和载重的货舱。 |

- **交易**　无需停靠。货船 10 km 内、未停在空间站的己方船按距离由近到远合并付款。货物交给最近能装下的船。所有玩家共享同一份货单，每种仅 1 份。货单和价格在商队生成时确定，不补货，读档不刷新。
- **价格**　按对应商品的原版基准价浮动。普通品为 65%～90%，高级品为 80%～95%，稀有品为 110%～135%，主力舰和主力舰蓝图为 120%～145%。
- **来访**　每 10 个游戏分钟判定一次。初始概率 10%，没来则下次增加 10 个百分点。出现后概率重置，冷却 10～30 个游戏分钟。抵达后营业 10 个游戏分钟，再编队巡航离开。
- **关系**　从中立 0.00 开始，每个游戏分钟自然恢复 1 点，最高恢复到 +50。每买一件另加 2 点，最高 +100。达到 +50 后冷却固定 10 分钟，达到 +100 后基础概率升至 20%。
- **敌对**　攻击商队会让攻击方的关系降至 −100，商队反击并拒绝交易。无法付费和解，关系自然恢复到 0 后重新计时。

[宇宙行商 1.1.0 安装包](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r14/MasadaBlueprintMerchant-1.1.0-b27304004.zip) · [DLL 扫描报告](#dll-扫描报告) · 其余 11 个包和 CN NVCX 订阅未变，正式服未部署此 Mod。

## [r13 更新](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r13)

### 小队工业 1.0.4

按 <kbd>F8</kbd> 打开小队工业。订单行的数字显示还要做多少份，包含等待交付的成品。在船台手动暂停、恢复或删除任务，列表会跟着更新。手动删除的份数不会补派，全部完成后订单自动消失。

| 操作 | 效果 |
| --- | --- |
| 右键订单，选「暂停」或「恢复」 | 同时控制这一单的派发和已开工任务。 |
| 点击行尾「取消」或右键选「删除」 | 终止这一单的所有剩余工作。 |
| 点击「一键清空队列」 | 终止列表里的全部小队订单，包括暂停和已开工的任务。手动排入船台的任务保留。 |
| 在「舰队生产状态」中双击一行 | 在游戏中选中对应舰船。单击仍可查看详情。 |

游戏暂停时，船台指令等战局恢复后执行。已发出的移物指令仍可能完成，已转移的物品留在船上。船台未确认取消时，检查对应舰船后可点「重试」。

[单独下载小队工业 1.0.4](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r13/MasadaSquad-1.0.4-b27304004.zip) · 其余 11 个包和 CN NVCX 订阅不变。

## 功能一览

| 功能 | 说明 |
| --- | --- |
| **简体中文** | 修订界面、教程和提示的译文，补充舰船与组件说明，统一道具和蓝图名称。三部分可分别安装。 |
| **舰长立绘** | 替换 8 张舰长全身立绘和 8 张头像。 |
| **舰船装配** | 查看舰船数据和本船货舱。可独立收放两栏，在货舱与槽位间拖拽换装。 |
| **舰船提示汉化** | 悬停查看耐久、抗性、航行等属性的实际影响，示例随舰船更新。[查看示例](#舰船提示汉化-010) |
| **势力界面优化** | 在势力页调整涂装，切换 31 种船型并拖动旋转预览。[查看操作](#势力界面优化-100) |
| **周围仓库** | 在「货舱」→「附近的货物」中搜索附近己方舰船的货物。将物品拖到本船空槽装配，或拖到货舱移动一堆。可按物品或筛选结果一键转入本船。 |
| **小队工业** | 按 <kbd>F8</kbd> 或点击「舰队」→「舰船」→「小队命令」，安排造船、制造、拆解、研究和研读。查看材料缺口，点击「最大」按当前可造数量下单。[多船同时生产](#小队工业-105) · [管理订单和选船](#小队工业-104) |
| **自律** | 在舰队页设置自动加油、紧急避险、自动护航和战场撤离。[自动加油](#自律-111) · [战斗规则](https://github.com/nvbinbin/Masada-Mods/blob/mods-27304004-r11/README.md#r11-更新)。 |
| **该死的空间站** | 选中舰船，在空间站附近右键，点击「巡航进附近空港」。即使点中其他船，也会寻找右键位置 100 km 内最近的空间站并按原版规则停靠。 |
| **舰队任务** | 选中舰船，右键目标，在「舰队任务」中选择采集或警戒。编队巡航抵达后，采集任务放飞全部可出航的舰载机，矿机采矿、战机跟随。警戒任务放飞战机并切换为主动接敌。 |
| **我要进货** | 空间站市场显示自然补货倒计时。点「立即进货」，花 1 点和 1 万信用点，5 游戏秒后到货。每站共享 4 点，每 5 游戏分钟恢复 1 点。支持单机，联机需服务端与所有玩家启用同版。 |
| **宇宙行商** | 在「声望」查看关系。选中有商店标记的货船，可买到蓝图、整舰、炮塔或模块。[查看来访与交易规则](#宇宙行商-110) |
| **联机画面** | 改善多倍速联机时的画面流畅度。游戏倍速由服务器决定。 |

## 文件扫描

r19 新增「舰船装配」，仅包含 3 个 Lua 脚本，无 DLL。本机 Microsoft Defender 扫描本次 ZIP 和解压文件时未发现威胁。未向 VirusTotal 提交新文件。

r20 更新「周围仓库」的 Lua 脚本，DLL 与 1.1.2 完全相同。下方 1.1.2 的脚本记录仅对应旧版。本机 Microsoft Defender 扫描本次 ZIP 和解压文件时未发现威胁。未向 VirusTotal 提交新文件。

r18 新增「舰船提示汉化」，包含 4 个 Lua 脚本，无 DLL。2026 年 12 月 16 日，本机 Microsoft Defender 扫描了 ZIP 和解压后的 4 个脚本，未发现威胁。本次未另行送检 VirusTotal。其余 13 个 ZIP 与 r17 相同。

r17 仅更新自律的 `controller.lua`、`main.lua`、`route.lua` 和 `ui.lua`。2026 年 12 月 16 日，本机 Microsoft Defender 扫描了自律 ZIP 及解压文件，未发现威胁。4 个新脚本未另行送检 VirusTotal。DLL 沿用 1.1.0，原有的 Cynet 告警仍待复核。其余 12 个 ZIP 和 CN NVCX 订阅与 r16 一致。

r16 仅更新小队工业的 `industry.lua`、`scheduler.lua`、`transfer.lua` 和 `ui.lua`。2026 年 12 月 16 日，本机 Microsoft Defender 扫描了小队工业 ZIP 和解压文件，未发现威胁。这 4 个脚本未另行送检 VirusTotal。DLL、其余 12 个 ZIP 和 CN NVCX 订阅与 r15 一致。

r15 新增的「势力界面优化」包含 6 个 Lua 脚本，无 DLL。2026 年 12 月 15 日，本机 Microsoft Defender 扫描了 ZIP 和解压后的 6 个脚本，未发现威胁。这 6 个脚本未另行送检 VirusTotal。其他 12 个 ZIP 的 SHA-256 与 r14 相同，沿用下方记录。

2026 年 12 月 15 日，按 r14 包内文件的 SHA-256 核对了 7 个 DLL 和 34 个 Lua 文件。宇宙行商新送检 1 个 DLL 和 3 个 Lua 脚本。其余 6 个 DLL 和 31 个 Lua 脚本与 [r13](https://github.com/nvbinbin/Masada-Mods/blob/mods-27304004-r13/README.md#文件扫描) 相同，沿用其中已有的报告。

### DLL 扫描报告

逐一统计各包内的 `dlls/main.dll`。分母只计给出判定的引擎，每个 DLL 另有 3 个引擎不支持该类型，周围仓库有 1 个超时。

| Mod | 版本 | 恶意判定 | SHA-256 前 12 位 | VirusTotal |
| --- | --- | --- | --- | --- |
| 宇宙行商 | 1.1.0 | 1/66 · Cynet，待复核 | `7cfc2972a243` | [查看报告](https://www.virustotal.com/gui/file/7cfc2972a24384cb8c02d5c52b2b2a25d329a3f2289774f3d5b41daac47ce28e/detection) |
| 自律 | 1.1.1 | 1/66 · Cynet，待复核 | `b195c7b57969` | [查看报告](https://www.virustotal.com/gui/file/b195c7b5796954542d0f4e5fdcc6b09de084571ce38b623f6b4eacd42fe8401f/detection) |
| 周围仓库 | 1.1.3 | 1/65 · Cynet，待复核 | `29904b8889ec` | [查看报告](https://www.virustotal.com/gui/file/29904b8889ec1c4af35e8cd4dabb55701ec2f85986094d80d8524c9869902eb0/detection) |
| 该死的空间站 | 1.0.2 | 1/66 · Cynet，待复核 | `61c6aa1afacf` | [查看报告](https://www.virustotal.com/gui/file/61c6aa1afacfdeb6e34ddf304792929c5b04ffce126e81dbfeb060429a812118/detection) |
| 舰队任务 | 1.0.1 | 0/66 · 未见告警 | `90e72e142f41` | [查看报告](https://www.virustotal.com/gui/file/90e72e142f410812351adff0caa1a03d6226d37e80fe7b8836ef4658e7ccfcce/detection) |
| 我要进货 | 1.0.2 | 1/66 · Cynet，待复核 | `0ef63af7f408` | [查看报告](https://www.virustotal.com/gui/file/0ef63af7f40878378e134dc53012f9d8a96de7af77b5b7e22fe0bf1e1db2d805/detection) |
| 小队工业 | 1.0.5 | 0/66 · 未见告警 | `dbdc8f2dd653` | [查看报告](https://www.virustotal.com/gui/file/dbdc8f2dd653b93106c279b3e9a033167c06dfaf160ab5341ce148c907ad2e2c/detection) |

宇宙行商 DLL 在独立目录重建后与送检样本逐字节一致。本机 Microsoft Defender 对该 ZIP 和解压副本的扫描未发现威胁。以上结果无法排除 Cynet 报告的风险。

### Lua 扫描报告

下表只列出 SHA-256 与原报告一致的 23 个脚本。自律 1.1.1 仅有 `fleet.lua`、`hangars.lua` 与此前的报告匹配，小队工业 1.0.5 仅有 `catalog.lua` 匹配。[旧版扫描记录](https://github.com/nvbinbin/Masada-Mods/blob/mods-27304004-r16/README.md#lua-扫描报告)保留在 r16。未检出不保证安全。

<details>
<summary>展开查看 23 个 Lua 文件的报告</summary>

| Mod | 脚本数 | 点击文件名查看 VirusTotal 报告 |
| --- | --- | --- |
| 宇宙行商 1.1.0 | 4 | [main.lua](https://www.virustotal.com/gui/file/72fdc780d41d47a429639718547336ead0eed1d12fbb7087f2b2c8aadab715b4/detection) · [hud.lua](https://www.virustotal.com/gui/file/1ae4e3f83ec347456ab169e89973a2ec2bbb9efc81b98163a2d03fbb349547e7/detection) · [licenses.lua](https://www.virustotal.com/gui/file/327e985109bcf924163ebac9acbf64fb0a71c18b3b9a1892e5489267b32afba3/detection) · [shop.lua](https://www.virustotal.com/gui/file/d182d4f0c3a9384e3eb7f38a19c4dd104699ad32c0811f6ba08bc8fc2ade608a/detection) |
| 自律 1.1.1 | 2 / 6 | [fleet.lua](https://www.virustotal.com/gui/file/6420b3907dd5aea29f1ba2c5052b8a69845d2f84a6189b8d34747a2055b6afbd/detection) · [hangars.lua](https://www.virustotal.com/gui/file/15286818e6783a1e88cb5be60a2748281f6b084d5c487ffaf18b133b0479edd7/detection) |
| 周围仓库 1.1.2 | 6 | [main.lua](https://www.virustotal.com/gui/file/41c0eb6dc4832bb80176203edbcf175f900b6cc59878e9f78d91d9fa3be4090a/detection) · [actions.lua](https://www.virustotal.com/gui/file/a85db558ad3041d0839aedffb5abe7c0c3ba4a39f40ef4fa12ed0baf1afc0571/detection) · [catalog.lua](https://www.virustotal.com/gui/file/d1a6307412b62069a00ff9acb4408c35d343d2ec2d4f8c200b7bee6f2cd58b5c/detection) · [drag.lua](https://www.virustotal.com/gui/file/aa745526005dff54b0d3d70aae13f8c7e0cf794f801aaa904bbc2c67474bf2d6/detection) · [model.lua](https://www.virustotal.com/gui/file/530bc25861f5d0a32f49a92adefa4b38b09c239a6b367e5b8921d0764a656d4f/detection) · [ui.lua](https://www.virustotal.com/gui/file/224ecc815b951f68c012344ada1fb51a0c4c9652f8e4e835801f9cd525a25849/detection) |
| 该死的空间站 1.0.2 | 1 | [main.lua](https://www.virustotal.com/gui/file/3732a069a589fb3ad7a1a1fa5704d08fc532ded7503eaebcdcbd90aec307b881/detection) |
| 舰队任务 1.0.1 | 4 | [main.lua](https://www.virustotal.com/gui/file/a61ac246bb2f74bed1e1311be3ba0e9ed14deaee8b71bfa5f2fdcdfa9b6d1f95/detection) · [fleet.lua](https://www.virustotal.com/gui/file/4261750d6761c7b4e9fbfa5e8926e716d696208c784438f4b209e3aaf56ce633/detection) · [missions.lua](https://www.virustotal.com/gui/file/4e588c66173734aa5e97d542982356f92b51a1039ff0f5e79cde7a26455c79b9/detection) · [ui.lua](https://www.virustotal.com/gui/file/0587057b773ea47bfb7ee31ded5386bd681f2465ddd5342499ede0c487e6a6ba/detection) |
| 我要进货 1.0.2 | 3 | [main.lua](https://www.virustotal.com/gui/file/2e7a3011882d17574215e26de8c7de59cc7007d57238b58d29a03eb1e245aeba/detection) · [licenses.lua](https://www.virustotal.com/gui/file/327e985109bcf924163ebac9acbf64fb0a71c18b3b9a1892e5489267b32afba3/detection) · [ui.lua](https://www.virustotal.com/gui/file/6cc1280daeab2a1d062982c2e6132c264379813b54bc747dc5d7cda6131cfc35/detection) |
| 小队工业 1.0.5 | 1 / 8 | [catalog.lua](https://www.virustotal.com/gui/file/50ee65bdac9835d57dc14e8969665ee4d3408f43d0e599239e744e8c06252c3e/detection) |
| MasadaTempo 0.1.0 | 2 | [main.lua](https://www.virustotal.com/gui/file/325b574917200e5e82adb69bcbbb705f179e4ac9558b143343a18a8733e939fd/detection) · [tempo.lua](https://www.virustotal.com/gui/file/f1234c20ac82f0638e550dda2ee4c37f06389fa731f7253b24b491f31f27dcda/detection) |

</details>

### 管理器菜单与 UE4SS

**管理器 v1.5.4 主程序有两条告警，建议暂缓升级。** [查看 EXE 检测结果](https://github.com/nvbinbin/Masada-Mod-Manager/releases/tag/v1.5.4)。下方统计只涵盖菜单脚本和运行库中的 DLL、Lua 文件。

<details>
<summary>展开查看游戏内菜单、UE4SS 运行库及原包附带脚本的 15 份报告</summary>

[管理器 v1.5.4](https://github.com/nvbinbin/Masada-Mod-Manager/releases/tag/v1.5.4) 的游戏内菜单脚本和 [UE4SS 4.0.0 官方包](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/v4.0.0) 的 14 个文件均未见恶意或可疑告警。菜单和 UE4SS 与 1.5.3 内嵌的文件相同，按 SHA-256 查询已有报告。

| 用途 | 文件与报告 | 分析日期（北京时间） | 未检出 | 超时 | 失败 | 不支持 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 可选菜单 | [MasadaManager/Scripts/main.lua](https://www.virustotal.com/gui/file/ec53c73cf6f1b9b1a2953129e2585516b67170ecf448e9221dd73740e061f7b9/detection) | 2026-12-15 | 58 | 0 | 0 | 11 |
| 运行库 | [dwmapi.dll](https://www.virustotal.com/gui/file/21fafb3e49958e2b16721d57d5c1af3efcaaae6d91a430bb6124a67e80f5fb42/detection) | 2026-12-14 | 66 | 0 | 0 | 3 |
| 运行库 | [ue4ss/UE4SS.dll](https://www.virustotal.com/gui/file/3843d81a8280096b0de3c750eebf15507e374c250dc551cbf07e7be7acc1e2ba/detection) | 2026-12-10 | 61 | 4 | 2 | 3 |
| 原包附带 | [BPML_GenericFunctions/main.lua](https://www.virustotal.com/gui/file/df87c361cdfc231ac8017ff9b930c323fac09f436ca4c41d48e952ff4b38d38f/detection) | 2026-03-03 | 59 | 0 | 0 | 13 |
| 原包附带 | [BPModLoaderMod/main.lua](https://www.virustotal.com/gui/file/40d02e6ca9441913b6be5f3c9b78c10af5769ba62f35d77f76e8c1e56e77ebd7/detection) | 2026-11-02 | 58 | 0 | 0 | 13 |
| 原包附带 | [CheatManagerEnablerMod/main.lua](https://www.virustotal.com/gui/file/15c7722168eb8966ed454e900e04de4b0ade42657905d8016c0e0660c119cd9e/detection) | 2026-11-19 | 58 | 0 | 1 | 12 |
| 原包附带 | [ConsoleCommandsMod/dump_object.lua](https://www.virustotal.com/gui/file/365b7e8a803f8ae917f54f6c852854c681e388227dd1f94b0ea3f6fb938b5086/detection) | 2026-08-31 | 56 | 0 | 2 | 13 |
| 原包附带 | [ConsoleCommandsMod/main.lua](https://www.virustotal.com/gui/file/5bf33cd4ef9f6a155fe5f7842218a6486c2c227858ffd99806e75d81d0da9f27/detection) | 2025-10-29 | 59 | 0 | 0 | 13 |
| 原包附带 | [ConsoleCommandsMod/set.lua](https://www.virustotal.com/gui/file/876e7de49f0e30a4329c081472bc7d5e1948459c774b7abbb8be4b6323f16ec8/detection) | 2026-08-31 | 57 | 0 | 1 | 13 |
| 原包附带 | [ConsoleCommandsMod/summon_unloaded_assets.lua](https://www.virustotal.com/gui/file/194b557404b6078767f8b57b836aa44d084cf6f3f2cbde71a6831857567f8103/detection) | 2026-08-31 | 57 | 0 | 0 | 12 |
| 原包附带 | [ConsoleEnablerMod/main.lua](https://www.virustotal.com/gui/file/4455bf19d498b74747ea17e61e118464fa3a010b8ecfebc9c92804ecb73357ab/detection) | 2026-12-10 | 59 | 0 | 0 | 11 |
| 原包附带 | [Keybinds/main.lua](https://www.virustotal.com/gui/file/297dd6f7f560e1cebc15cd4509ad481495d9179f5758a8034be4c417a369803a/detection) | 2026-09-12 | 58 | 0 | 0 | 13 |
| 原包附带 | [LineTraceMod/main.lua](https://www.virustotal.com/gui/file/05c181a5cc3cb24e0bd7496d6bbc14a1111d0a1e731a2526203b41b07d972dae/detection) | 2025-10-29 | 59 | 0 | 0 | 13 |
| 原包附带 | [shared/UEHelpers/UEHelpers.lua](https://www.virustotal.com/gui/file/7476f02eef0c87bfeab169f2ffe2e704363faeaae4bf9f1bda574b1e34f4a0e9/detection) | 2026-10-07 | 58 | 0 | 0 | 13 |
| 原包附带 | [SplitScreenMod/main.lua](https://www.virustotal.com/gui/file/05094ab61f016ebfcb651a0271a4c614884881b847090e6a74e6a51754e088db/detection) | 2026-10-14 | 57 | 0 | 0 | 13 |

管理器安装 UE4SS 时只取两个 DLL、设置和许可文件。官方包附带的 12 个 Lua 文件不会随运行库安装。

</details>

**如何核对**　在解压后的 Mod 目录中用 PowerShell 运行 `Get-FileHash .\Scripts\main.lua -Algorithm SHA256`，将路径换成要检查的文件，再与报告中的完整 SHA-256 比对。

Mod 检测结果只涵盖列出的 DLL 和 Lua 文件，不含整个 ZIP 或 PAK。未检出不保证安全。超时、失败和不支持均不计入未检出。

## 安装与更新

[Masada Mod 管理器](https://github.com/nvbinbin/Masada-Mod-Manager#readme) 标准版内嵌官方 **UE4SS 4.0.0**，使用脚本和原生模块时无需另行下载。资源包由游戏直接加载。

1. 退出游戏，运行管理器（v1.5.1 或更高版本），确认游戏目录。
2. 打开「在线 Mod」，点击「检查 Mod 更新」，选择需要的 Mod 并点击「安装」。
3. 在「我的 Mod」中调整资源包的开关和优先级，修改后点击「应用更改」。脚本和原生模块首次安装后默认停用，确认来源可信后再单独启用。

可在「在线 Mod」中检查更新。资源包可一键更新，原生模块需逐项确认。管理器 1.5.4 还可在「我的 Mod」选中条目后直接更新。

### 加入 CN NVCX

打开「在线 Mod」→「同步服务器」。当前只需启用 **介绍补全** 和 **道具与蓝图名称**，「宇宙行商」等改变世界模拟的模块需要全员配套。服务器未启用时，请在加入前停用。

自行配置时，请使用同一批次的两个资源包，确保「道具与蓝图名称」的优先级高于「介绍补全」。

## 其他安装方式

<details>
<summary>使用管理器离线安装</summary>

1. 从[最新发布页](https://github.com/nvbinbin/Masada-Mods/releases/latest)下载 `catalog.json`，从[仓库清单](仓库清单.md)下载需要的 Mod ZIP，保留原文件名，放在同一文件夹内。
2. 在「在线 Mod」中打开下载源菜单，选择「本地签名包」，再选中 `catalog.json`。管理器校验通过后即可安装。

</details>

<details>
<summary>手动安装资源包（简体中文、介绍、名称和立绘）</summary>

1. 退出游戏。在 Steam 库中右键 Masada Playtest，选择「管理」→「浏览本地文件」，打开 `Windows\Masada\Content\Paks`。
2. 解压资源包，将同名的 `.pak`、`.utoc` 和 `.ucas` 三个文件一起复制到 `Paks`，保留原名。安装简体中文重校版后，在游戏语言中选择「简体中文」。
3. 停用时，退出游戏，将该包的三个文件一起移出 `Paks`。更新联机所需的两个包时，先移出两组旧文件，再放入同一批次的新文件，保留文件名中的 `_2_P` 和 `_3_P`。

</details>

<details>
<summary>手动安装 UE4SS、脚本和原生模块</summary>

退出游戏，打开游戏目录下的 `Windows\Masada`。以下路径均从这里开始。

**准备 UE4SS**

已安装兼容的官方 UE4SS 4.0.0 时，可跳过以下三步。如有其他加载器或同名文件，请先核对并备份，避免覆盖现有配置。

1. 从 [UE4SS 4.0.0 官方发布页](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/v4.0.0)下载 `UE4SS_v4.0.0.zip`。
2. 将压缩包中的 `dwmapi.dll`、`ue4ss\UE4SS.dll`、`ue4ss\UE4SS-settings.ini` 和 `ue4ss\LICENSE` 按原目录结构复制到 `Binaries\Win64`。
3. 在 `Binaries\Win64\ue4ss` 下新建 `Mods` 文件夹，在其中创建空文件 `mods.txt`。已有该文件时保留原内容。

官方 ZIP 的 SHA-256 为 `251ad0d1381a241750e036f5918cbf2b5d7ec58ebc608cb2dd09d459d0c81e45`。

**舰船装配**

将 ZIP 内的 `MasadaFitting` 文件夹复制到 `Binaries\Win64\ue4ss\Mods`，确认来源可信后，在 `MasadaFitting` 下创建空文件 `enabled.txt`，与 `Scripts` 文件夹同级。

**舰船提示汉化**

将 ZIP 内的 `MasadaShipTips` 文件夹完整复制到 `Binaries\Win64\ue4ss\Mods`。确认来源可信后，在 `MasadaShipTips` 下创建空文件 `enabled.txt`，与 `Scripts` 文件夹同级。启用简体中文后生效。

**势力界面优化**

将 ZIP 内的 `MasadaFactionPreview` 文件夹完整复制到 `Binaries\Win64\ue4ss\Mods`。确认来源可信后，在 `MasadaFactionPreview` 下创建空文件 `enabled.txt`，与 `Scripts` 文件夹同级。仅在客户端安装。

**周围仓库、小队工业、自律、该死的空间站、舰队任务、我要进货和宇宙行商**

将 ZIP 内的 `MasadaCargo`、`MasadaSquad`、`MasadaAutonomy`、`MasadaDamnStation`、`MasadaFleet`、`MasadaRestock` 或 `MasadaBlueprintMerchant` 文件夹完整复制到 `Binaries\Win64\ue4ss\Mods`。确认来源可信后，在对应模块文件夹内新建空文件 `enabled.txt`。这七项含 DLL，不能通过纯 Lua 脚本入口导入。请先查看上方告警和报告。宇宙行商联机需全员同版，「我要进货」沿用 r10 协议，勿与 r9 混用。

**MasadaTempo**

1. 将 ZIP 内的 `Binaries\Win64\ue4ss\Mods\MasadaTempo` 文件夹复制到相同路径。已有 `Tempo.ini` 时先备份并保留本机配置。
2. 在 `Tempo.ini` 所在目录创建空文件 `enabled.txt`。如果 `mods.txt` 中已有 `MasadaTempo` 条目，请先核对原有设置，避免重复启用。
3. 需要启用时，将 ZIP 内的 `Masada-Windows_MasadaTempo_1_P.pak` 复制到 `Content\Paks`。停用时退出游戏，将该文件移出即可。

</details>
