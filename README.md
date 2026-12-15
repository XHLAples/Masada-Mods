# Masada Mods

Windows 版 **Masada Playtest** 的 Mod 下载与投稿仓库。当前适配 Steam Build `27304004`。

**[浏览并下载 Mod](仓库清单.md)**　·　[下载管理器](https://github.com/nvbinbin/Masada-Mod-Manager/releases/latest)　·　[全部版本](https://github.com/nvbinbin/Masada-Mods/releases)　·　[投稿指南](CONTRIBUTING.md)

> [!WARNING]
> **建议暂不启用「周围仓库」「该死的空间站」和「我要进货」。** 这三个 Mod 的 DLL 在本次扫描中出现告警，原因尚待复核。[查看 r9 的 6 份 DLL 扫描报告](#dll-扫描报告)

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

## DLL 扫描报告

2026 年 12 月 15 日 11:24（北京时间），我们将 [r9 发行包](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r9)里的 6 个 `dlls/main.dll` 分别提交给 VirusTotal 扫描。每个 DLL 的 SHA-256 均与签名清单一致。点击报告可查看最新检测明细。

| Mod | 版本 | 本次核对 | DLL 的 SHA-256 前 12 位 | VirusTotal |
| --- | --- | --- | --- | --- |
| 周围仓库 | 1.1.0 | ⚠️ 有告警，待复核（另有超时） | `29904b8889ec` | [查看报告](https://www.virustotal.com/gui/file/29904b8889ec1c4af35e8cd4dabb55701ec2f85986094d80d8524c9869902eb0/detection) |
| 小队工业 | 1.0.2 | 未见告警 | `dbdc8f2dd653` | [查看报告](https://www.virustotal.com/gui/file/dbdc8f2dd653b93106c279b3e9a033167c06dfaf160ab5341ce148c907ad2e2c/detection) |
| 自律 | 1.0.0 | 未见告警 | `a0a4de425a45` | [查看报告](https://www.virustotal.com/gui/file/a0a4de425a4529a16279a1589fdd562ef31da4c8d8ccf0f52a17d322612d9fdb/detection) |
| 该死的空间站 | 1.0.0 | ⚠️ 有告警，待复核 | `61c6aa1afacf` | [查看报告](https://www.virustotal.com/gui/file/61c6aa1afacfdeb6e34ddf304792929c5b04ffce126e81dbfeb060429a812118/detection) |
| 舰队任务 | 1.0.0 | 未见告警 | `90e72e142f41` | [查看报告](https://www.virustotal.com/gui/file/90e72e142f410812351adff0caa1a03d6226d37e80fe7b8836ef4658e7ccfcce/detection) |
| 我要进货 | 1.0.0 | ⚠️ 有告警，待复核 | `9372ebe76b62` | [查看报告](https://www.virustotal.com/gui/file/9372ebe76b626e32c583bf37da0d068b58dfc6737cf5f96bf120d60cbcd45e7c/detection) |

扫描只覆盖上述 DLL，未覆盖 Lua 脚本、UE4SS 或整个 ZIP。部分引擎不支持该文件类型。单次扫描无法保证文件安全，出现告警也不足以确认感染。

核对本地文件时，在解压后的 Mod 目录中运行 `Get-FileHash .\dlls\main.dll -Algorithm SHA256`，将完整结果与对应报告中的 SHA-256 比较。

## 安装与更新

[Masada Mod 管理器](https://github.com/nvbinbin/Masada-Mod-Manager#readme) 标准版内嵌官方 **UE4SS 4.0.0**，使用脚本和原生模块时无需另行下载。资源包由游戏直接加载。

1. 退出游戏，运行管理器（v1.5.1 或更高版本），确认游戏目录。
2. 打开「在线 Mod」，点击「检查 Mod 更新」，选择需要的 Mod 并点击「安装」。
3. 在「我的 Mod」中调整资源包的开关和优先级，修改后点击「应用更改」。脚本和原生模块首次安装后默认停用，确认来源可信后再单独启用。

后续在「在线 Mod」中检查更新。资源包可一键更新，原生模块需单独更新。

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
