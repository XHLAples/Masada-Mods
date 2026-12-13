# Masada Mods

适用于 Windows 版 Masada Playtest 的五个独立 Mod。本批适配 Steam Build `27304004`，各包可直接下载并手动安装。想用图形界面管理或同步联机版本，可另行下载管理器。[获取 Masada Mod 管理器](https://github.com/nvbinbin/Masada-Mod-Manager/releases/latest)

## 下载

下表 ZIP 与 v1.4.1 对应附件的 SHA-256 一致。手动下载后可用 PowerShell 的 `Get-FileHash` 核对。[本批发行页](https://github.com/nvbinbin/Masada-Mods/releases/tag/mods-27304004-r1)

| Mod | ZIP 下载 | SHA-256 |
| --- | --- | --- |
| 主汉化 | [ZH-Hans-1.1.0-b27304004.zip](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r1/ZH-Hans-1.1.0-b27304004.zip) | `430f97479d08914eba38d3303f3c26cf30925fe948a3f48bcaf95af278da9bdd` |
| 介绍补全（DescrZH） | [DescrZH-1.1.0-b27304004.zip](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r1/DescrZH-1.1.0-b27304004.zip) | `019c6ceadfcb6342b59e15a4f29ae4f6d16ed54ba9ae686248c08e6e7116f96d` |
| 道具与蓝图名称（ItemNamesZH） | [ItemNamesZH-1.1.0-b27304004.zip](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r1/ItemNamesZH-1.1.0-b27304004.zip) | `ff0863787929cd04479fbbfa46343994bc405d0f723aaa800dea8fe7274a0ba5` |
| 舰长立绘 | [AnimeCaptains-1.0.0-b27304004.zip](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r1/AnimeCaptains-1.0.0-b27304004.zip) | `d69ae890b4f44fa45c99d9e95b38da3b28f2037344a574a72fb899be6f6da979` |
| MasadaTempo | [MasadaTempo-0.1.0-b27304004.zip](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r1/MasadaTempo-0.1.0-b27304004.zip) | `fad9458647d90cc940486cba4ca78e26057567760929c154222f6d877821f1ce` |

管理器在线安装前会验证 Mod 清单签名和 ZIP 的 SHA-256。离线安装时，把签名清单和所需 ZIP 保留原名放在同一目录，在「在线 Mod」选择「本地签名包」。[下载 mods.json](https://github.com/nvbinbin/Masada-Mods/releases/download/mods-27304004-r1/mods.json)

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
