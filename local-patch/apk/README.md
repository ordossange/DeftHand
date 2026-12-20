# 编译好的 APK / Prebuilt APK

本文件夹存放**云端编译好的、已应用本地修复的妙手（DeftHand）APK**，可直接下载安装。

## 文件说明

| 文件 | 大小 | 适用设备 |
|---|---|---|
| `DeftHand-1.0.0-beta.2-26121901-20261220_152944-arm64-v8a-debug.apk` | 65 MB | **推荐**，绝大多数现代安卓手机（64 位 ARM） |
| `DeftHand-1.0.0-beta.2-26121901-20261220_152944-armeabi-v7a-debug.apk` | 56 MB | 较老的 32 位 ARM 设备 |

## 这个 APK 改了什么

基于官方 `1.0.0-beta.2` 源码，应用了 `local-patch/长任务中断修复.patch`，共 7 个文件改动：

1. **修复长任务中途停止**（核心）
   - 主 Agent 单次运行轮次上限：`DEFAULT_MAX_ROUNDS` 由 **64 轮改为 512 轮**
   - 到达软上限（512 轮）时**不再弹窗停止**，而是强制压缩上下文（保留已完成步骤摘要）+ 注入续跑指令，**自动继续执行**
   - 硬上限 4096 轮，仅用于防止死循环无限消耗 API 额度
   - 新增 `autoContinue` 开关，仅主 Agent 开启，子智能体保持原行为
   - 子智能体步数上限放宽（默认 24→48，最大 64→512）
2. **可与官网版同时安装（共存）**
   - `app/build.gradle.kts`：debug 包 `applicationIdSuffix` 由 `.debug` 改为 `.patched`
   - 包名变为 **`com.joker.defthand.patched`**，官网版是 `com.joker.defthand`
   - 两者包名不同、签名不同，**可以同时装在同一台手机上**，互不覆盖、不需要卸载官网版

> 注意：这只是 debug 签名构建（与官网 release 签名不同）。由于包名不同，它和官网版是两个独立 App，
> 数据（设置、聊天记录）互不相通。详细根因与改动见上一级目录的 `修复说明.md` 和 `README.md`。

## 安装方式

1. 手机上允许"安装未知来源应用"
2. 下载对应架构的 APK（一般选 arm64-v8a）
3. 点击安装即可；已装官网版也不用卸载

## 来源

- 编译工作流：`.github/workflows/build-patched-apk.yml`
- 编译运行记录：https://github.com/ordossange/DeftHand/actions/runs/50643972839
- 修复源码分支：`long-task-fix`
