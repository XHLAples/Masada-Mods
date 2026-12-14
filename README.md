# Masada Mods

适用于 Windows 版 Masada Playtest，当前覆盖 Steam Build `27304004`。在[仓库清单](仓库清单.md)查看全部 7 个 Mod、作者、用途、下载链接与 SHA-256。欢迎[提交自己的 Mod](CONTRIBUTING.md)。

## 下载与管理

[下载管理器](https://github.com/nvbinbin/Masada-Mod-Manager/releases/latest) · [查看本批发行](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r2) · [下载 catalog.json](https://github.com/nvbinbin/Masada-Mods/releases/latest/download/catalog.json)

1. 使用管理器 1.5.1 或更新版本，打开「在线 Mod」检查更新。新收录的兼容 Mod 会出现在列表中，按需选择安装。
2. 「周围仓库」和「小队工业」在可选模块区单独安装、启用、更新和卸载。两者含 DLL，首次安装默认停用。退出游戏，确认信任作者和模块来源后再启用。原独立安装器装过相同版本时可选择「接管」。
3. 离线安装时，把 `catalog.json` 和所需 ZIP 保留原名放在同一目录，选「本地签名包」。管理器会核对清单签名、ZIP 和文件指纹。
4. 1.5.0 仍可用 [mods.json](https://github.com/nvbinbin/Masada-Mods/releases/latest/download/mods.json) 安装五件套。要查看扩展列表，请在「管理器更新」中升级。

## 两个可选模块

| 模块 | 游戏入口 | 用途 |
| --- | --- | --- |
| 周围仓库 | 选船 → 货舱 → 附近的货物 | 汇总附近货物，搜索并打开来源船的货舱 |
| 小队工业 | F8 或舰队 → 舰船 → 小队命令 | 选择小队与交付船，批量下达工业任务 |

两者只需本机安装。推荐由管理器安装和启停。手动安装时，先退出游戏并准备匹配的 UE4SS 4.0.0，把 ZIP 内的模块文件夹放入 `Windows\Masada\Binaries\Win64\ue4ss\Mods`，并在模块文件夹内创建空的 `enabled.txt`。保留原有目录和个人数据，遇到同名文件先核对来源。通用 Lua 拖放入口不接收含 DLL 的包。

## 加入 CN NVCX

Build `27304004` 首次同步只需安装并启用**同一批次**的介绍补全（`DescrZH`）和道具与蓝图名称（`ItemNamesZH`），**名称包优先**。手动安装时保留两组的 `_2_P` 和 `_3_P` 原名。用管理器可选「在线 Mod」→「同步服务器」。主汉化、立绘和 Tempo 按需安装。联机校验失败时，先核对双方 Build、双表批次和加载顺序。

## 手动安装资源包

1. 退出游戏。在 Steam 库右键 Masada Playtest，选「管理」→「浏览本地文件」。进入 `Windows\Masada\Content\Paks`。
2. 解压所需资源 ZIP。每包有一组同名的 `.pak`、`.utoc` 和 `.ucas`，三份一起复制到 `Paks`，保留原名。主汉化在游戏语言选「简体中文」。
3. 停用时，退出游戏，把对应的三个文件一起移出 `Paks`，保留游戏原文件。更新双表时，先移出旧双表，再一并装入同批新文件。

主汉化、双表和立绘由游戏直接加载，无需 UE4SS。Steam 更新后，若 Build 未适配，请先停用旧包，等对应 Build 发布再安装。

## 手动安装 Tempo

Tempo 适配 Build `27304004`，需要官方 UE4SS 4.0.0。已有同版运行时时，核对 `dwmapi.dll` 和 `ue4ss\UE4SS.dll` 与官方原件一致即可复用。若发现其他加载器、不完整的运行时或重复的 Tempo 开关，先核对原安装再继续。若 `ue4ss\Mods\mods.txt` 已列出 `MasadaTempo`，先处理旧条目，以下步骤使用 `enabled.txt` 启用脚本。

1. 退出游戏，打开游戏根目录的 `Windows\Masada`。全新安装时，将官方 `UE4SS_v4.0.0.zip` 中的 `dwmapi.dll`、`ue4ss\UE4SS.dll`、`ue4ss\UE4SS-settings.ini` 和 `ue4ss\LICENSE` 按原目录放入 `Binaries\Win64`，再新建空的 `Binaries\Win64\ue4ss\Mods\mods.txt`。官方 ZIP 的 SHA-256 为 `251ad0d1381a241750e036f5918cbf2b5d7ec58ebc608cb2dd09d459d0c81e45`。[下载官方 UE4SS 4.0.0](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/v4.0.0)
2. 解压 Tempo ZIP，把 `Binaries\Win64\ue4ss\Mods\MasadaTempo` 按原目录放入 `Windows\Masada`。已有 `Tempo.ini` 时，先备份并保留本机版本，只在文件缺失时复制 ZIP 内的默认 `Tempo.ini`。在 `MasadaTempo` 目录内新建空的 `enabled.txt`，与 `Tempo.ini` 同层。
3. 时间开关是 Tempo ZIP 里 `Content\Paks` 下的 `Masada-Windows_MasadaTempo_1_P.pak`，首次安装先将它留在游戏目录外。需要启用时，退出游戏，把它复制到 `Windows\Masada\Content\Paks`。停用时将它移出，保留个人配置和共用的 UE4SS。联机倍速由服务器决定，Tempo 的客户端设置用于加速联机时的画面平滑。

## 历史版本

旧发行页及附件保留归档。使用旧管理器的玩家可手动下载本页上方链接的新仓 ZIP，退出旧程序后解压运行。[v1.4.0](https://github.com/nvbinbin/Masada-Mods/releases/tag/v1.4.0) · [v1.4.1](https://github.com/nvbinbin/Masada-Mods/releases/tag/v1.4.1)
