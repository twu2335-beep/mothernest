# MotherNest

Unreal Engine 打包的完整游戏（Windows 64 位）。

## 下载

**最新版本：** [v1.2](../../releases/tag/v1.2)

游戏体积 **3.13 GB**，超过 GitHub 单个附件 2 GB 的上限，因此发布时拆成了 3 个分卷：

| 文件 | 大小 |
|---|---|
| `MotherNest_v1.2.7z.001` | 1500 MB |
| `MotherNest_v1.2.7z.002` | 1500 MB |
| `MotherNest_v1.2.7z.003` | 201 MB |

**三个文件必须全部下载，放在同一个文件夹里。** 只下其中一两个解不开。

## 解压

不需要手动合并分卷。

1. 装 [7-Zip](https://www.7-zip.org/)（免费）
2. 三个文件放同一目录
3. 右键 `MotherNest_v1.2.7z.001` → `7-Zip` → `解压到 MotherNest_v1.2\`
4. 7-Zip 会自动读取 `.002`、`.003`

## 运行

解压后进入 `Windows\` 文件夹，双击 **`母巢深井.exe`**。

- 需要 64 位 Windows 10 / 11
- 首次启动较慢（加载着色器），属正常现象
- 提示缺少运行库时，运行 `Engine\Extras\Redist\en-us\vc_redist.x64.exe`

## 完整性校验

```powershell
Get-FileHash .\MotherNest_v1.2.7z.001 -Algorithm SHA256
Get-FileHash .\MotherNest_v1.2.7z.002 -Algorithm SHA256
Get-FileHash .\MotherNest_v1.2.7z.003 -Algorithm SHA256
```

正确值：

```
001 333F685627E993EA0E79C25264FC7280AB9C3AB6364AEE525FCEF33BF8FA95CA
002 B6167B846F62000DD82C74728AA996B84218B341A12B3F6A3DFBC18E93AFC68A
003 DE82D53327FB2B9DEBD75E4DBC9C754E302C968F5CBEE43D0D8A566628E920BF
```

## 说明

本仓库通过 Release 分发构建产物，不含 Unreal 工程源文件。