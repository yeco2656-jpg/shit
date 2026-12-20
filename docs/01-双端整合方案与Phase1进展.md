# 新启动器 · 双端整合方案与 Phase 1 进展（2026-12-20）

## 一、本轮结果

1. **朋友协作者已发邀请**（按你批注「帮我做，所有仓」）：向 10 个活跃仓发出 `qingci9178` 的 Write 协作者邀请（pending，等他接受）；`dragonlauncher` 之前就有 Write。8 个归档只读仓 GitHub 返回 403 加不了（归档仓禁止加协作者），要加得先取消归档。
2. **7 家源码全部解包**（`_temp\src\`）：
   - PC：HMCL-main、PrismLauncher-develop、PCL-CE-dev、PCL-main
   - 安卓：FoldCraftLauncher-main（FCL 1.3.5.3）、ZalithLauncher2-main、Amethyst-Android-3_openjdk
3. **HMCL 编译成功**：`gradlew makeExecutables` → BUILD SUCCESSFUL in 6m 17s（JDK 21、Gradle 9.9.3）；产物 `HMCL-3.18.SNAPSHOT.exe` 12.01 MB、jar 11.58 MB、sh 11.59 MB，已复制到 `产物\HMCL-3.18.SNAPSHOT\`。
4. **安卓构建条件**：本机只有 android-34 + build-tools 34.0.0，FCL 需要 compileSdk 35 + NDK 27.0.12077973（+ sdkmanager），缺；本轮没编安卓。
5. **第二轮资料检索**：FCL 官方「基于 HMCL 核心 + Amethyst 渲染后端」、HMCL 3.7+ 的 Terracotta 联机 / Modrinth 整合包导出、Zalith 2 的 Compose Material3 UI / Mobile GLUES 兼容层等；摘录在 `_temp\搜索摘录-第二轮.md`。

## 二、双端选型

| 端 | 底仓 | 许可 | 依据 |
|---|---|---|---|
| Windows | HMCL main（3.18.SNAPSHOT） | GPL-3.0-or-later WITH AdditionRef-HMCL | 功能最全、最活跃、已在本机编译通过；安卓 FCL 也用 HMCL 核心 → 双端共用一套版本/下载/模组逻辑 |
| Android | FCL 1.3.5.3（FoldCraftLauncher） | GPL-3.0 | 基于 HMCL 核心 + Amethyst 渲染后端；和你之前的龙裔安卓版同源，熟 |
| 安卓渲染后端 | Amethyst-Android | LGPL-3.0 | FCL 的 JVM 启动与渲染后端 |
| 灵感来源 | Zalith Launcher 2、Prism、PCL-CE、Modrinth App | GPL-3.0 / Apache-2.0 | 只借设计与功能思路；不碰 PCL 主线（分发有限许可）和闭源 BakaXL |

## 三、取长补短：功能吸收清单

| 功能 | 强项来源 | 现在有没有 | 计划 |
|---|---|---|---|
| 安装/下载/加载器管理（Forge·NeoForge·Fabric·Quilt·OptiFine·Cleanroom） | HMCL 核心（PC+安卓共用） | 有 | 直接用 HMCL Core |
| 模组 / 整合包 / 资源下载 | HMCL、Prism、Modrinth | 有 | 保留 HMCL；补 Modrinth 风格「发现页」 |
| 整合包导入导出（含 Modrinth 导出） | HMCL 3.7+ | 有 | 保留，补「一键打包本实例」 |
| 版本隔离 / 实例管理 | HMCL、Prism | 有 | 保留 HMCL 版本隔离 |
| 陶瓦 Terracotta P2P 联机 | HMCL 3.7+ | 有 | 保留 |
| 崩溃诊断 | PCL 强项；HMCL 有 CrashReport / GameCrashWindow | 部分 | **新增「崩溃医生」：日志→中文诊断→修复建议** |
| JVM / 内存参数推荐 | Prism、PCL | 部分 | 按设备与版本推荐 G1GC / ZGC 与内存 |
| 启动耗时分析 | Prism 日志 | 无 | 新增启动阶段计时面板 |
| 内容发现（模组/光影/资源包/服务器） | Modrinth App | 弱 | 新增「发现页」 |
| 现代 UI（Material3） | PCL、Zalith 2 | 传统 JavaFX | 分阶段改主题，不重写 |
| 安卓多 Java 8/17/21/25 | FCL | — | 保留 FCL |
| 安卓渲染 VirGL/Zink/MG | FCL、Zalith 2 | — | 保留 FCL + 吸收 Mobile GLUES |
| 触摸控制 / 按键映射 | FCL、Zalith 2 | — | 保留 + 吸收自定义布局 |
| 自动 Java 安装 | HMCL、PCL | 有 | 保留 |

**要新加的功能（各家都没有或不完整）**

1. 崩溃医生：解析 crash-report / latest.log，中文结论 + 修复建议
2. 启动体检 + 启动耗时面板
3. 模组依赖 / 冲突预检
4. 双端实例配置同步（可选）

## 四、源码解包统计（`_temp\src\`）

| 目录 | 文件数 | 代码文件数 | 技术栈 |
|---|---:|---:|---|
| HMCL-main | 1,600 | 1,048（7.7 MB） | Java / JavaFX / Gradle 9.9.3 |
| PrismLauncher-develop | 1,718 | 843（4.1 MB） | C++ / Qt / CMake |
| PCL-CE-dev | 1,695 | 1,364（6.6 MB） | C# / .NET 10 |
| PCL-main | 313 | 122（2.2 MB） | VB.NET + C# |
| FoldCraftLauncher-main | 1,850 | 1,202 | Java/Kotlin / Gradle 8.14.4 / compileSdk 35 / NDK 27 |
| ZalithLauncher2-main | 1,851 | 1,236 | Kotlin / AGP 9.3.0 / targetSdk 34 |
| Amethyst-Android-3_openjdk | 810 | 462 | C / Java（JVM 与渲染后端） |

安卓 zip 原始大小：FCL 338.1 MB、Zalith 388.0 MB、Amethyst 166.1 MB（存在 `_temp\dl_android\`）。

## 五、下一步（Phase 2）

1. 安卓工具链：sdkmanager 装 platform 35 + build-tools 35 + NDK 27.0.12077973 → `gradlew :FCL:assembleDebug` 验基线（约 1–2 GB 下载）
2. PC fork：HMCL-main 开工作副本 → 定工作名 / 图标 → 加「崩溃医生」第一版 → 编译
3. 逐项做第三节里「新增」的四个功能

## 六、来源（访问 2026-12-20）

- FCL 官方介绍（基于 HMCL 核心 + Amethyst 后端）：https://www.fclmc.cn/about/
- HMCL 3.7.1 更新日志（Terracotta 联机、Modrinth 导出、Cleanroom）：https://www.bilibili.com/opus/1124733750249259010
- Zalith Launcher 2 文档（Pojav 核心、Compose Material3、GPL-3.0）：https://docs.zalithlauncher.cn/docs/projects/zl2
- Zalith Launcher 2 Mobile GLUES：https://zalith-launcher2.com/mobile-glues/
- HMCL 贡献指南（构建：JDK 17+、`./gradlew clean makeExecutables`）：源码 `docs/Contributing_zh_Hans.md`
- 完整摘录：`_temp\搜索摘录-第二轮.md`