# 投稿 Masada Mod

欢迎提交新 Mod 或更新自己已经上架的版本。首次投稿先看[仓库清单](仓库清单.md)，选择一个还没用过的英文 ID。投稿无需仓库写入权限。

## 两种投稿方式，任选一种

- **直接填表**　[新建 Mod 投稿](https://github.com/nvbinbin/Masada-Mods/issues/new?template=mod.md)。把 ZIP 附到 Issue 或填写固定版本的下载链接，补齐作者、适用 Build、玩法、测试结果和再分发许可。
- **提交 PR**　复制 [JSON 示例](submissions/example.json)，将文件名改为 `submissions/你的ID.json`。修改这一份资料即可，ZIP 放在自己的 Release 中。更新时沿用原 ID 和投稿文件，附上改动说明。

上传包按原始字节计算 SHA-256。Windows 可运行 `Get-FileHash -Algorithm SHA256 .\MyMod.zip`。更新已发布的文件时请递增版本号，例如从 1.0.0 调到 1.0.1。请保留旧版本附件。

## ZIP 内容

| 类型 | ZIP 内的文件 | 说明 |
| --- | --- | --- |
| `pak` | 根目录下 `Masada-Windows_你的ID_1_P.pak`、同名 `.utoc` 和 `.ucas` | 三份配齐，标明修改了哪些资源和数据表 |
| `lua` | `你的ID/Scripts/main.lua` 和同目录的其他 Lua 文件 | 用 UTF-8 保存，说明需要的 UE4SS 版本 |
| `native` | 在上述 Lua 结构内增加 `你的ID/dlls/main.dll` | 附对应版本的源码或可复核的构建资料，说明 DLL 的用途、文件读写和网络行为 |

ID 和 Lua 文件名主体用英文字母开头，限 48 位英文字母、数字、下划线或短横线。不要附带安装程序、游戏本体、运行库、存档、个人配置、`enabled.txt` 或 `mods.txt`。涉及其他作者的内容时请注明来源和授权范围。

## 审核和上架

维护者会核对作者、许可、压缩包指纹及内容，在隔离环境检查安装、启停、卸载和声明的兼容性。资料由维护者复核后写入发行清单，签名并发布到本仓的 Release。提交 Issue、合并 PR 都不会自动发布。

管理器 1.5.1 起会在下次检查时显示兼容的已签名版本。新投稿默认可选，Lua 和 DLL 模块首次安装后保持停用。发现问题或需要下架，请在原投稿中说明 ID、版本和原因。
