# Masada Mods

Windows 版 **Masada Playtest** 的 Mod 下载与投稿仓库。当前适配 Steam Build `27304004`。

**[浏览并下载 Mod](仓库清单.md)**　·　[下载管理器](https://github.com/nvbinbin/Masada-Mod-Manager/releases/latest)　·　[全部版本](https://github.com/nvbinbin/Masada-Mods/releases)　·　[投稿指南](CONTRIBUTING.md)

> [!WARNING]
> **建议暂不启用「周围仓库」「该死的空间站」和「我要进货」。** Cynet 将这三个 Mod 的 DLL 标为恶意，原因待复核。r10 的 30 个 Lua 脚本均未见恶意或可疑告警。
>
> [6 份 DLL 报告](#dll-扫描报告) · [30 份 Lua 报告](#lua-扫描报告) · [管理器菜单与 UE4SS](#管理器菜单与-ue4ss)

## r10 更新

| Mod | 修复内容 |
| --- | --- |
| 周围仓库 1.1.1 | 点击期间货物或目标变化会取消操作。批量转入超时后停止，不再继续发送下一堆。 |
| 该死的空间站 1.0.1 | 无法停靠时显示原因，切换或关闭菜单后清理残留按钮。 |
| 我要进货 1.0.1 | 下单和结算时核对付款方，归属改变时取消订单，成交后刷新余额。 |

**「我要进货」联机协议已更新。** 服务端与所有玩家需使用同一版。旧服尚未更新时请保留旧版或停用该模块。单机可独立更新。版本以管理器和 ZIP 文件名为准，部分组件的加载日志仍显示旧版本号。

## 功能一览

| 功能 | 说明 |
| --- | --- |
| **简体中文** | 修订界面、教程和提示的译文，补充舰船与组件说明，统一道具和蓝图名称。三部分可分别安装。 |
| **舰长立绘** | 替换 8 张舰长全身立绘和 8 张头像。 |
| **周围仓库** | 在「货舱」→「附近的货物」中搜索附近己方舰船的货物。将物品拖到本船空槽装配，或拖到货舱移动一堆。可按物品或筛选结果一键转入本船。 |
| **小队工业** | 按 <kbd>F8</kbd> 或点击「舰队」→「舰船」→「小队命令」，在编队旁安排造船、制造、拆解、研究和研读。窗口大小固定，拖动时跟随编队。可查看缺料数量，点击「最大」按当前可造数量下单。 |
| **自律** | 点击「舰队」→「舰船」→「自律」，分别设置自动加油和紧急避险。零燃料时寻找补给，装甲低于 50% 时尝试返舰维修。近处飞行、远处巡航，完成后尝试恢复原任务。 |
| **该死的空间站** | 选中舰船，在空间站附近右键，点击「巡航进附近空港」。即使点中其他船，也会寻找右键位置 100 km 内最近的空间站并按原版规则停靠。 |
| **舰队任务** | 选中舰船，右键目标，在「舰队任务」中选择采集或警戒。编队巡航抵达后，采集任务放飞全部可出航的舰载机，矿机采矿、战机跟随。警戒任务放飞战机并切换为主动接敌。 |
| **我要进货** | 空间站市场显示自然补货倒计时。点「立即进货」，花 1 点和 1 万信用点，5 游戏秒后到货。每站共享 4 点，每 5 游戏分钟恢复 1 点。支持单机，联机需服务端与所有玩家启用同版。 |
| **联机画面** | 改善多倍速联机时的画面流畅度。游戏倍速由服务器决定。 |

## 文件扫描

2026 年 12 月 15 日，我们按签名清单核对了 [r10 发行包](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r10)中全部 **6 个 DLL 和 30 个 Lua 文件**的 SHA-256，并逐个核对 VirusTotal 报告。本次补检了 6 个有改动的脚本和「我要进货」的新 DLL，其他文件沿用相同指纹的报告。[查看 r9 历史记录](https://github.com/nvbinbin/Masada-Mods/blob/0e404bb3594ff114b20f20ae48878647ace37e07/README.md#文件扫描)

### DLL 扫描报告

每个 Mod 检查的是 `dlls/main.dll`。三份出现告警的报告均只有 Cynet 报警，目前无法确认感染或误报。每份报告有 3 个引擎不支持该类型，「周围仓库」另有 1 个引擎超时。

| Mod | 版本 | 本次核对 | DLL 的 SHA-256 前 12 位 | VirusTotal |
| --- | --- | --- | --- | --- |
| 周围仓库 | 1.1.1 | ⚠️ 有告警，待复核（另有超时） | `29904b8889ec` | [查看报告](https://www.virustotal.com/gui/file/29904b8889ec1c4af35e8cd4dabb55701ec2f85986094d80d8524c9869902eb0/detection) |
| 小队工业 | 1.0.2 | 未见告警 | `dbdc8f2dd653` | [查看报告](https://www.virustotal.com/gui/file/dbdc8f2dd653b93106c279b3e9a033167c06dfaf160ab5341ce148c907ad2e2c/detection) |
| 自律 | 1.0.0 | 未见告警 | `a0a4de425a45` | [查看报告](https://www.virustotal.com/gui/file/a0a4de425a4529a16279a1589fdd562ef31da4c8d8ccf0f52a17d322612d9fdb/detection) |
| 该死的空间站 | 1.0.1 | ⚠️ 有告警，待复核 | `61c6aa1afacf` | [查看报告](https://www.virustotal.com/gui/file/61c6aa1afacfdeb6e34ddf304792929c5b04ffce126e81dbfeb060429a812118/detection) |
| 舰队任务 | 1.0.0 | 未见告警 | `90e72e142f41` | [查看报告](https://www.virustotal.com/gui/file/90e72e142f410812351adff0caa1a03d6226d37e80fe7b8836ef4658e7ccfcce/detection) |
| 我要进货 | 1.0.1 | ⚠️ 有告警，待复核 | `0ef63af7f408` | [查看报告](https://www.virustotal.com/gui/file/0ef63af7f40878378e134dc53012f9d8a96de7af77b5b7e22fe0bf1e1db2d805/detection) |

### Lua 扫描报告

7 个 Mod 的 30 个脚本均未见恶意或可疑告警。每份报告有 54～58 个引擎未检出，11～12 个引擎不支持该文件类型，部分报告另有超时或失败。

<details>
<summary>展开查看 30 个脚本的逐文件报告</summary>

| Mod | 脚本数 | 点击文件名查看 VirusTotal 报告 |
| --- | ---: | --- |
| 周围仓库 1.1.1 | 6 | [main.lua](https://www.virustotal.com/gui/file/41c0eb6dc4832bb80176203edbcf175f900b6cc59878e9f78d91d9fa3be4090a/detection) · [actions.lua](https://www.virustotal.com/gui/file/a85db558ad3041d0839aedffb5abe7c0c3ba4a39f40ef4fa12ed0baf1afc0571/detection) · [catalog.lua](https://www.virustotal.com/gui/file/d1a6307412b62069a00ff9acb4408c35d343d2ec2d4f8c200b7bee6f2cd58b5c/detection) · [drag.lua](https://www.virustotal.com/gui/file/aa745526005dff54b0d3d70aae13f8c7e0cf794f801aaa904bbc2c67474bf2d6/detection) · [model.lua](https://www.virustotal.com/gui/file/530bc25861f5d0a32f49a92adefa4b38b09c239a6b367e5b8921d0764a656d4f/detection) · [ui.lua](https://www.virustotal.com/gui/file/448dd085fde06a10bc0307494ebbffa483a7ccb30cff5021f42f1d223b8657ce/detection) |
| 小队工业 1.0.2 | 8 | [main.lua](https://www.virustotal.com/gui/file/c374a02c20e17f586cea83cc697fdfa625a422c6474578bae960cc0a752591d2/detection) · [catalog.lua](https://www.virustotal.com/gui/file/50ee65bdac9835d57dc14e8969665ee4d3408f43d0e599239e744e8c06252c3e/detection) · [fleet.lua](https://www.virustotal.com/gui/file/f837a25825cc3b3ea92fb7f5d0293c9c01074edea44e5a2ea9b1ebd505b6b4f7/detection) · [industry.lua](https://www.virustotal.com/gui/file/a294c947bec7072c9449d48dcf2a05ea6a097e7462f5a78b7ce961fd7cfe0094/detection) · [roster.lua](https://www.virustotal.com/gui/file/db2c1a1b08c070862865b9e61bccbc39542d3d57b2bdbeaeaa35d79aa6231724/detection) · [scheduler.lua](https://www.virustotal.com/gui/file/f69338dcf0739b9d7148a0a1f4de31ad0a950d5aa5ecb3d76fd663894509025b/detection) · [transfer.lua](https://www.virustotal.com/gui/file/4dfce2c12cbd6b1184b57a28774ded73b209cf2bd49ada3839537e9020eb3f2f/detection) · [ui.lua](https://www.virustotal.com/gui/file/8476b315e3d4eef9821bbdee904b1ea858492bd3a2d869fdf99dce30636d721a/detection) |
| 自律 1.0.0 | 6 | [main.lua](https://www.virustotal.com/gui/file/512292d5e5e259a30619184bbc2e22f4bc0cd864cbb95496499810313f0a50dc/detection) · [controller.lua](https://www.virustotal.com/gui/file/cfd97e2fa66756206d4b46699e093ebba5e1d137799618c9a97347e3f9214291/detection) · [fleet.lua](https://www.virustotal.com/gui/file/58554422d0e45a301e477e639ad104e81c5f9d5ee8ef9ff57dd0f79ad7ac9703/detection) · [hangars.lua](https://www.virustotal.com/gui/file/15286818e6783a1e88cb5be60a2748281f6b084d5c487ffaf18b133b0479edd7/detection) · [route.lua](https://www.virustotal.com/gui/file/c130eaee71c9dcdcc9ef168ab77483a22a3e90a192d72eadf1f24030a61f3a5f/detection) · [ui.lua](https://www.virustotal.com/gui/file/f23dd9beb48d1c9481cfe86ea74457839b479b9fc98ff3b12490dde566b104a3/detection) |
| 该死的空间站 1.0.1 | 1 | [main.lua](https://www.virustotal.com/gui/file/e449655de197b52e564dd2698cad81bcd1e251e84d4ca5f82fd0c6c70d73a334/detection) |
| 舰队任务 1.0.0 | 4 | [main.lua](https://www.virustotal.com/gui/file/a61ac246bb2f74bed1e1311be3ba0e9ed14deaee8b71bfa5f2fdcdfa9b6d1f95/detection) · [fleet.lua](https://www.virustotal.com/gui/file/4261750d6761c7b4e9fbfa5e8926e716d696208c784438f4b209e3aaf56ce633/detection) · [missions.lua](https://www.virustotal.com/gui/file/4e588c66173734aa5e97d542982356f92b51a1039ff0f5e79cde7a26455c79b9/detection) · [ui.lua](https://www.virustotal.com/gui/file/feea4b2847bd681adbf9df0b87efaf965bbb362470d333deb70734a5ca6b619b/detection) |
| 我要进货 1.0.1 | 3 | [main.lua](https://www.virustotal.com/gui/file/2e7a3011882d17574215e26de8c7de59cc7007d57238b58d29a03eb1e245aeba/detection) · [licenses.lua](https://www.virustotal.com/gui/file/327e985109bcf924163ebac9acbf64fb0a71c18b3b9a1892e5489267b32afba3/detection) · [ui.lua](https://www.virustotal.com/gui/file/e51e6c66c3954b2c072f82a5852a65f81df451a67091b16c21e9142fb390c27c/detection) |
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

打开「在线 Mod」→「同步服务器」。当前只需启用 **介绍补全** 和 **道具与蓝图名称**，其余 Mod 均可选。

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

**周围仓库、小队工业、自律、该死的空间站、舰队任务和我要进货**

将 ZIP 内的 `MasadaCargo`、`MasadaSquad`、`MasadaAutonomy`、`MasadaDamnStation`、`MasadaFleet` 或 `MasadaRestock` 文件夹完整复制到 `Binaries\Win64\ue4ss\Mods`。确认来源可信后，在对应模块文件夹内新建空文件 `enabled.txt`。这六项含 DLL，不能通过纯 Lua 脚本入口导入。

**MasadaTempo**

1. 将 ZIP 内的 `Binaries\Win64\ue4ss\Mods\MasadaTempo` 文件夹复制到相同路径。已有 `Tempo.ini` 时先备份并保留本机配置。
2. 在 `Tempo.ini` 所在目录创建空文件 `enabled.txt`。如果 `mods.txt` 中已有 `MasadaTempo` 条目，请先核对原有设置，避免重复启用。
3. 需要启用时，将 ZIP 内的 `Masada-Windows_MasadaTempo_1_P.pak` 复制到 `Content\Paks`。停用时退出游戏，将该文件移出即可。

</details>
