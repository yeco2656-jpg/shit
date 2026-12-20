# shit — Minecraft Java Edition 双端启动器

Windows 与 Android 双端 Minecraft Java 版启动器的第一版（2026-12-20）。

## 下载

- **Windows**：Releases → `shit.exe`（12.01 MB，双击运行，需要 Java 17+）
- **Android**：Releases → `shit.apk`（315.1 MB，传到手机安装，允许未知来源）

## 说明

- Windows 版基于 HMCL 3.18 快照源码：改名 `shit`，崩溃窗口新增「复制诊断」按钮（原因分析 + 环境信息一键复制）。
- Android 版基于 FCL 1.3.5.3 源码：应用名改为 `shit`（包名 `com.tungsten.fcl.debug`，调试签名变体，全 ABI 合包）。
- 详细说明看 `docs/02-交付结果-2026-12-20.md`；改动点看 `改动说明.md`；Windows 改后源码在 `source/HMCL-main-shit-mod.zip`。

## 目录

- `docs/` —— 盘点/方案/交付说明三份文档
- `改动说明.md` —— 对 HMCL / FCL 源码的改动清单
- `source/HMCL-main-shit-mod.zip` —— 改名 + 复制诊断后的 HMCL 源码（5.82 MB）
- Releases —— `shit.exe`、`shit.apk` 二进制

## 已知不足

- 启动体检 / 启动耗时面板、模组冲突预检、双端配置同步还没做
- 图标仍是 HMCL / FCL 原图标

## 许可

基于 HMCL（GPL-3.0-or-later WITH AdditionRef-HMCL）与 FCL（GPL-3.0）修改，本仓库同样按 GPL-3.0 发布，保留原作者署名。
## v0.2.0（2026-12-20）

- Android 换 release 正式包（非 debuggable，包名 com.tungsten.fcl，300.6 MB）
- Windows 默认关闭自动更新弹窗（防止被官方 HMCL 更新覆盖）
- 并入本地游戏库（工作台 → 游戏库 → Minecraft），桌面快捷方式已删除
- 详见 docs/03-优化与并入游戏库-2026-12-20.md
