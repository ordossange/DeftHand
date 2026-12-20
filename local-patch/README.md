# 本地修改说明 / Local Patch

本文件夹存放**对妙手（DeftHand）官方源码的本地修改**，与官方仓库保持同步。

> 官方仓库（Upstream）：https://github.com/Joker-x-dev/DeftHand
> 本 Fork：https://github.com/ordossange/DeftHand
> 官方官网：https://hand.jokerxdev.com/

---

## 这个文件夹里有什么

| 文件 | 说明 |
|---|---|
| `长任务中断修复.patch` | 标准 `git diff` 补丁，包含全部代码改动，可直接 `git apply` |
| `修复说明.md` | 中文详细说明：根因、改动内容、编译与验证步骤 |
| `apk/` | 云端编译好的 APK 成品（可直接下载安装）及该文件夹的说明 |

## 改了什么（一句话）

官方源码把主 Agent 的单次运行轮次上限硬编码为 **64 轮**，长任务跑到 64 轮就会弹出
「本次运行达到最大轮次 64……已停止」并中断。

本修改把它改为 **512 轮软上限 + 自动压缩续跑 + 4096 轮硬上限兜底**，并把包名改为独立值以便与官网版共存：

1. `DEFAULT_MAX_ROUNDS` 64 → 512
2. 到达软上限时不停止，而是**强制压缩上下文**（保留已完成步骤摘要）+ 注入续跑指令，自动继续
3. 硬上限 4096 轮，仅用于防止死循环无限消耗 API 额度
4. 新增 `autoContinue` 开关，仅主 Agent 开启，子智能体保持原行为
5. 子智能体步数上限适度放宽（默认 24→48，最大 64→512）
6. `app/build.gradle.kts`：debug 包 `applicationIdSuffix` 由 `.debug` 改为 `.patched`，
   包名变为 `com.joker.defthand.patched`（官网版是 `com.joker.defthand`），**可与官网版同时安装**

## 如何应用到官方源码

```bash
git clone https://github.com/Joker-x-dev/DeftHand.git
cd DeftHand
git apply local-patch/长任务中断修复.patch
```

> 补丁基于官方 `main` 分支生成。官方后续更新可能导致补丁上下文变化，
> 若 `git apply` 失败，可按 `修复说明.md` 手动修改对应文件。

## 如何编译出 APK

在 GitHub 仓库的 **Actions** 页面运行 **Build DeftHand (patched)** 工作流（`workflow_dispatch`），
编译完成后在该次运行的 Artifacts 里下载 `DeftHand-patched-debug`。

也可以在本地按 `修复说明.md` 的步骤用 Android Studio / Gradle 编译。

## 同步官方更新

仓库内置 `Sync upstream` 工作流，每天定时把官方仓库的新提交合并到本 Fork 的 `main` 分支
（也可在 Actions 页面手动触发）。本地修改文件放在 `local-patch/` 目录，与官方源码文件不重叠，
同步时不会冲突。若官方改动了同一批源码文件导致补丁失效，需要重新生成补丁。

## 中英文 README

官方已提供中文 README（`README.zh-CN.md`），且根目录 `README.md` 与 `README.zh-CN.md`
顶部均已自带语言切换入口：`English · 简体中文`。因此本 Fork **不修改官方 README**，
官方 README 更新时直接原样同步到原位置；所有本地改动说明只放在本文件夹内。

## 目录约定

- 官方源码文件（含 README）：**保持原样**，位于各自原本的路径；官方更新会直接合并到原位置。
- 本地改动与说明：**全部放在 `local-patch/` 文件夹**，不改动任何官方文件。
- `.github/workflows/` 下的两个工作流是 GitHub 唯一要求的位置（无法放进 `local-patch/`），
  属于新增文件，不碰官方源码。
