# AZUPRO Camera Fade Fix — 国服兼容版

本版本基于 **wyuiii** 的 `AZUPRO_CameraFadeFix_EN.exe v2.0` 反编译与修改。

## 作者与来源

- 原版工具作者：**wyuiii**
- 原版来源：https://github.com/wyuiii
- 国服兼容版作者：**shadows_s**
- 国服兼容版主页：https://github.com/karanokyoukai

修改版新增对国服安装结构的支持，并针对当前国服 `GameAssembly.dll` 的 `CODEPHIL` 新编译形式增加了动态解析逻辑。

## 下载

请前往本仓库的 Releases 页面下载唯一的国服版发布 ZIP。ZIP 内包含 EXE、说明文档和校验值，不包含源码：

https://github.com/karanokyoukai/AzurPromilia-CameraFadeFix-CN/releases

## 原版实现路径与说明

原版发布的是独立 Windows 工具 `AZUPRO_CameraFadeFix_EN.exe`，目标版本为 Azur Promilia 日服。原版 README 说明的实现路径如下：

1. 游戏客户端位于父目录 `...\YostarGames\` 下的 `AZUPRO_JP`，启动器位于 `AZUPRO_JP_Gamelauncher`。
2. 读取客户端根目录中的 `GameAssembly.dll`，扫描 `.text` 区段内 256 分支的 `CODEPHIL` 解码器及其跳转表。
3. 扫描 `AzurPromiliaJP_Data\.res\raw_base_package\BundleFiles\*.r`，通过 `CDPH` 与 `CPMV` 文件头、`Module.Name == "Assembly-CSharp.dll"` 和 `(TypeDefCount, MethodDefCount)` 配对活动程序集。
4. 使用 `CODEPHIL` 操作序列解密 CLI 元数据中的 `#~` 与 `#Strings` 数据，定位 `Gameplay.Utility.CinemachineExtensions.CameraColliderMain`。
5. 根据字段 token 和方法名，为 `get_Enable`、`set_Enable`、`ApplyCameraCollider`、`Tick`、`FadeByDistanceToCamera`、`FadeNpcByDistanceToCamera` 和 `.ctor` 生成 `SOFT`、`MEDIUM`、`EXTREME` 三档 IL 补丁。
6. 将修补后的 IL 重新加密并写回 CDPH，同时更新 CPMV 对应方法的版本标记；不修改 `GameAssembly.dll`。
7. 首次应用时在客户端目录的 `CameraFadeFix` 子目录保存 CDPH/CPMV 的 `.orig` 备份与 `.sha256` 校验值，以便恢复。

原版发布包未公开附带源码；本仓库中的国服兼容源码来自对原版 EXE 的分析、复现与针对性修改。

## 已验证环境

- 国服客户端目录：`U:\AzurPromilia\AzurPromilia_Game`
- 主程序：`AzurPromilia.exe`
- 数据目录：`AzurPromilia_Data`
- `GameAssembly.dll` SHA-256：
  `A7AC36323CB2507028BAB1BCA56919DC474F1BEFEAA2A80ED5647A4CD63C2435`
- 活动 CDPH：
  `yhzcc5zgtycojfz1d2sa.r`
- 活动 CPMV：
  `rftnqgwuzpuiqnmswjrhmw.r`
- CDPH：43,065,048 字节，Types=27,793，Methods=229,524
- CPMV：2,058,556 字节，BuildVer=10,000

已通过只读状态检测和内存模拟测试：

- `SOFT`：回读验证通过
- `MEDIUM`：回读验证通过
- `EXTREME`：回读验证通过
- 单次解析、修补、加密和回读约 270–280 ms

## 相对原版的修改

1. 支持 `AzurPromilia_Data` 国服目录名。
2. 不再要求游戏外层目录必须叫 `YostarGames`，也不要求国服存在独立 Gamelauncher 子目录。
3. 增加国服 `CODEPHIL` 特征识别。
4. 支持国服编译器生成的旋转、Sub2、Swap 和 ByteOp 新指令形式。
5. 兼容国服官方包中部分方法自带的 `CPMV u0=0/1` 基线值。
6. 新增 `--game-dir`，可从任意位置指定客户端目录。
7. 新增 `--dry-run`，只模拟并验证，不写入 CDPH/CPMV。
8. 仍不修改 `GameAssembly.dll`。

## 使用方式

### 方式一：把 EXE 放在客户端目录

将：

```text
AZUPRO_CameraFadeFix_CN.exe
```

放到：

```text
U:\AzurPromilia\AzurPromilia_Game\
```

然后双击运行。默认推荐选择 `[1] MEDIUM`。

### 方式二：使用 `--game-dir`

无需移动 EXE，在 PowerShell 中运行：

```powershell
# 检查状态，不修改文件
.\AZUPRO_CameraFadeFix_CN.exe --status --no-browser --game-dir "U:\AzurPromilia\AzurPromilia_Game"

# 模拟 MEDIUM，不写入游戏
.\AZUPRO_CameraFadeFix_CN.exe --apply --tier medium --dry-run --no-browser --game-dir "U:\AzurPromilia\AzurPromilia_Game"

# 正式应用 MEDIUM
.\AZUPRO_CameraFadeFix_CN.exe --apply --tier medium --no-browser --game-dir "U:\AzurPromilia\AzurPromilia_Game"

# 正式应用 SOFT 或 EXTREME
.\AZUPRO_CameraFadeFix_CN.exe --apply --tier soft --no-browser --game-dir "U:\AzurPromilia\AzurPromilia_Game"
.\AZUPRO_CameraFadeFix_CN.exe --apply --tier extreme --no-browser --game-dir "U:\AzurPromilia\AzurPromilia_Game"

# 恢复原版
.\AZUPRO_CameraFadeFix_CN.exe --restore --no-browser --game-dir "U:\AzurPromilia\AzurPromilia_Game"
```

## 档位说明

- `SOFT`：只处理低角度淡出，近距离相机切入角色时仍保留淡出。
- `MEDIUM`：推荐。处理低角度和近距离淡出，同时保留服装 Shader 色彩与光照。
- `EXTREME`：彻底禁用相机碰撞体淡出流程，覆盖范围最大。

## 备份与恢复

正式应用时会在：

```text
U:\AzurPromilia\AzurPromilia_Game\CameraFadeFix\
```

保存原始 CDPH/CPMV 的 `.orig` 备份和 `.sha256` 校验文件。

## 注意事项

- 本版本只验证了上面列出的国服客户端版本。游戏更新后如果再次改变原生解码器结构，可能需要继续适配。
- 修改游戏客户端可能受游戏服务条款或运营政策限制。本工具不保证不会被反作弊、检测规则或未来版本更新影响。
- 工具本身不写入 AntiCheatExpert 目录，也不修改 `GameAssembly.dll`，但这不等同于对账号安全的绝对保证。
- 建议先关闭游戏，再执行正式补丁或恢复操作。

## 源码说明

公开发布包仅包含国服兼容版 EXE、说明文档和校验值，不包含源码。

国服兼容源码维护在作者 `shadows_s` 的私有仓库中。
