# 云打包（Cloud Build）

通过 GitHub Actions 触发 Readest 全平台 CI/CD 构建 — 只需在 QoderWork 对话中说一句话。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[[English](README.md)] [[中文](README_zh.md)]

## 概述

云打包是一个 QoderWork skill，用于自动化 [Readest](https://github.com/JiangLongLiu/fork-readest) 自托管部署的 GitHub Actions 构建流水线。你无需手动打开 GitHub、选择 workflow、填写参数、监控进度，只需在 QoderWork 对话中说"云打包"，skill 就会自动完成所有操作。

该 skill 触发 `build-all-platforms.yml` workflow，为 Windows（EXE）、Linux（AppImage + deb）、macOS（DMG）和 Android（APK）编译安装包。它通过每 3 分钟轮询一次来监控构建进度，并在完成后报告结果，包括下载链接和文件大小。如果有 Job 失败，会自动下载失败日志并分析根因。

## 功能特性

- **一句话构建**：说"云打包"即可触发完整 CI/CD 流水线
- **自动版本号递增**：自动读取最新 release 标签并递增构建序号
- **进度监控**：每 3 分钟轮询 GitHub Actions，逐 Job 报告状态
- **失败分析**：下载失败 Job 日志，搜索错误模式并诊断问题
- **重试支持**：遇到临时性故障时，可用相同参数轻松重新触发构建

## 快速开始

### 安装

1. 将 `cloud-build` 目录复制到 QoderWork 的 skills 文件夹：

   ```bash
   # Windows
   xcopy /E /I cloud-build "%USERPROFILE%\.qoderworkcn\skills\cloud-build"

   # macOS / Linux
   cp -r cloud-build ~/.qoderworkcn/skills/cloud-build
   ```

2. 确保 `gh` CLI 已安装并完成认证：

   ```bash
   gh auth login
   ```

### 使用方法

打开新的 QoderWork 对话，说以下任意一种：

- "云打包"
- "云端构建"
- "触发 CI"
- "GitHub Actions 打包"
- "编译安装包"

Skill 会：

1. 从 `tauri.conf.json` 读取当前版本并自动递增构建序号
2. 在 `oec-4-fnOS-deploy` 分支上触发 workflow
3. 监控进度并报告结果

## 使用示例

### 示例 1：简单云打包

只需说：

> 云打包

Skill 会自动检测最新版本（如 `v0.11.4-self-hosted.1`），递增为 `v0.11.4-self-hosted.2`，触发构建并持续监控直到完成。

**输出：**
```
构建已触发：v0.11.4-self-hosted.2
Workflow 运行：https://github.com/JiangLongLiu/fork-readest/actions/runs/12345678

[3 分钟后]
进度：prepare ✅ | build-windows 🔄 | build-linux 🔄 | build-macos 🔄 | build-android 🔄

[15 分钟后]
构建完成！
Release：https://github.com/JiangLongLiu/fork-readest/releases/tag/v0.11.4-self-hosted.2
资产：
  - Readest_0.11.4-self-hosted.2_x64-setup.exe (85.3 MB)
  - readest_0.11.4-self-hosted.2_amd64.AppImage (92.1 MB)
  - Readest-0.11.4-self-hosted.2-aarch64.dmg (78.6 MB)
  - Readest-arm64-release.apk (45.2 MB)
```

### 示例 2：指定版本号

> 云打包 版本号 0.12.0-self-hosted.1

Skill 会直接使用指定的版本号。

### 示例 3：失败后重试

如果构建失败，Skill 会分析错误原因。然后你可以说：

> 重试

它会使用相同参数重新触发构建。

## 工作流

### 逐步流程

1. **确认参数**：读取最新 release 版本号，自动递增，向用户确认
2. **触发 Workflow**：使用 `gh workflow run` 分发构建任务，传入版本号和预发布参数
3. **监控进度**：每 3 分钟通过 `gh api` 轮询各 Job 状态（prepare、build-windows、build-linux、build-macos、build-android、release）
4. **报告结果**：成功时展示 Release 链接和所有资产及大小；失败时下载日志并分析错误
5. **可选重试**：如果用户要求重试，使用相同参数重新触发

## 文件结构

```
cloud-build/
├── SKILL.md        # 主要 skill 文档（Agent 指令）
├── README.md       # 英文文档
├── README_zh.md    # 中文文档（本文件）
├── LICENSE         # MIT 许可证
└── .gitignore      # Git 忽略规则
```

## 最佳实践

### 构建前

1. 确保所有代码更改已提交并推送到 `oec-4-fnOS-deploy` 分支
2. 确认 GitHub Actions 未出现故障（`gh api repos/JiangLongLiu/fork-readest/actions/runs --jq '.total_count'`）
3. 检查 GitHub secrets（SUPABASE_ANON_KEY、TAURI_SIGNING_PRIVATE_KEY 等）仍然有效

### 构建后

1. 验证 release 中包含全部 5 个平台的资产
2. 至少在真实设备或虚拟机上测试一个安装包
3. 如果创建稳定版 release，将 `prerelease` 设为 `false`

## 故障排除

### 常见问题

**问题："workflow not found"**
**解决方案：** 确保命令指定了 fork 仓库（`-R JiangLongLiu/fork-readest`），而不是上游 Readest 仓库。

**问题：构建超时**
**解决方案：** GitHub Actions 单 Job 最长允许 6 小时。如果某个 Job 卡住，取消后重试：
```bash
gh run cancel <RUN_ID> -R JiangLongLiu/fork-readest
```

**问题：Release 中缺少 Android APK**
**解决方案：** Android 构建需要特定的 Gradle 补丁（移除 store flavor、修复 ABI splits）。检查 workflow 中的 "Patch Gradle configs" 步骤是否成功完成。

## 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 反馈

> 本仓库**未启用 Issues**。如需反馈：
>
> - 通过维护者的 [GitHub 主页](https://github.com/JiangLongLiu) 联系
> - Fork 仓库后提交 Pull Request

## 支持我们

如果这个 skill 对您有帮助，请给它一个星标！

---

由 [JiangLongLiu](https://github.com/JiangLongLiu) 用心制作
