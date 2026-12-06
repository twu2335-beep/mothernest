# MotherNest

Unreal Engine packaged game · Windows 64-bit

---

## English

**MotherNest** is a packaged Unreal Engine game for 64-bit Windows.

### Download

Latest release: [v1.2](../../releases/tag/v1.2)

The build is **3.13 GB**, which exceeds GitHub's 2 GB per-asset limit, so it is published as three split volumes:

| File | Size |
|---|---|
| `MotherNest_v1.2.7z.001` | 1500 MB |
| `MotherNest_v1.2.7z.002` | 1500 MB |
| `MotherNest_v1.2.7z.003` | 201 MB |

**All three files are required.** Put them in the same folder — one or two alone cannot be extracted.

### Extract

#### Option A — no installation (easiest)

Windows cannot open split `.7z.001` archives on its own, so a helper is provided:

1. From the **same release page**, download `MotherNest-unzip-helper.zip` (2.4 MB)
2. Extract it into the folder that contains the three volumes (Windows opens `.zip` natively)
3. Double-click **`EXTRACT.bat`**

The helper bundles a portable 7-Zip engine — nothing is installed, no admin rights needed. It unpacks the volumes into `MotherNest_v1.2\` and then offers to launch the game.

#### Option B — install 7-Zip

1. Install [7-Zip](https://www.7-zip.org/) (free)
2. Put all three volumes in one folder
3. Right-click `MotherNest_v1.2.7z.001` → `7-Zip` → `Extract to MotherNest_v1.2\`

7-Zip reads `.002` and `.003` automatically. Always start from `.001`.

> Common failure: only one or two volumes downloaded, or the volumes are not in the same folder.

### Run

Open the extracted `Windows\` folder and double-click **`母巢深井.exe`** (the executable is named in Chinese; it means "MotherNest").

- Requires 64-bit Windows 10 or 11
- The first launch is slow — Unreal is compiling shaders, this is normal
- If Windows reports a missing runtime, run `Engine\Extras\Redist\en-us\vc_redist.x64.exe`

### Verify integrity (optional)

```powershell
Get-FileHash .\MotherNest_v1.2.7z.001 -Algorithm SHA256
Get-FileHash .\MotherNest_v1.2.7z.002 -Algorithm SHA256
Get-FileHash .\MotherNest_v1.2.7z.003 -Algorithm SHA256
```

Expected values:

```
001 333F685627E993EA0E79C25264FC7280AB9C3AB6364AEE525FCEF33BF8FA95CA
002 B6167B846F62000DD82C74728AA996B84218B341A12B3F6A3DFBC18E93AFC68A
003 DE82D53327FB2B9DEBD75E4DBC9C754E302C968F5CBEE43D0D8A566628E920BF
```

A mismatch means the download was interrupted — re-download that volume.

### Note

This repository distributes build artifacts only. The Unreal Engine source project is not included.

---

## 中文

**MotherNest** 是用 Unreal Engine 打包的完整游戏，面向 64 位 Windows。

### 下载

最新版本：[v1.2](../../releases/tag/v1.2)

游戏体积 **3.13 GB**，超过 GitHub 单个附件 2 GB 的上限，因此发布时拆成了 3 个分卷：

| 文件 | 大小 |
|---|---|
| `MotherNest_v1.2.7z.001` | 1500 MB |
| `MotherNest_v1.2.7z.002` | 1500 MB |
| `MotherNest_v1.2.7z.003` | 201 MB |

**三个文件必须全部下载，放在同一个文件夹里。** 只下其中一两个解不开。

### 解压

#### 方式一：免安装（最省事）

Windows 自带的解压**打不开** `.7z.001` 这种分卷，所以提供了一个小工具：

1. 在**同一个发布页面**下载 `MotherNest-unzip-helper.zip`（2.4 MB）
2. 把它解压到【三个分卷所在的同一个文件夹】（`.zip` Windows 能直接打开）
3. 双击 **`EXTRACT.bat`**

工具里自带便携版 7-Zip 引擎，**不安装任何软件、不需要管理员权限**。它会自动把三个分卷解压到 `MotherNest_v1.2\`，然后提示你启动游戏。

#### 方式二：安装 7-Zip

1. 安装 [7-Zip](https://www.7-zip.org/)（免费）
2. 三个分卷放同一目录
3. 右键点击 `MotherNest_v1.2.7z.001` → `7-Zip` → `解压到 MotherNest_v1.2\`

7-Zip 会自动读取 `.002`、`.003`，记得一定要从 `.001` 开始。

> 最常见的失败原因：只下载了一两个分卷，或者分卷没有放在同一个文件夹。

### 运行

解压后进入 `Windows\` 文件夹，双击 **`母巢深井.exe`**。

- 需要 64 位 Windows 10 / 11
- 首次启动较慢（Unreal 正在编译着色器），属正常现象
- 如果提示缺少运行库，运行 `Engine\Extras\Redist\en-us\vc_redist.x64.exe`

### 完整性校验（可选）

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

不一致说明下载中断，请重新下载该分卷。

### 说明

本仓库通过 Release 分发构建产物，不含 Unreal 工程源文件。
