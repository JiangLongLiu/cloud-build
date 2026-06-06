---
name: cloud-build
version: 1.0.0
description: 通过 GitHub Actions 云端编译 Readest 全平台安装包（Windows/Linux/macOS/Android），自动触发构建、监控进度、报告结果。当用户说"云打包"、"云端构建"、"触发 CI"、"GitHub Actions 打包"、"编译安装包"时使用此 skill。
description_zh: 通过 GitHub Actions 云端编译 Readest 全平台安装包，自动触发构建并监控进度。
---

# 云打包（Cloud Build）

通过 GitHub Actions 触发 Readest 全平台 CI/CD 构建，生成 Windows/Linux/macOS/Android 安装包并发布到 GitHub Releases。

## 仓库与 Workflow 信息

| 配置项 | 值 |
|--------|-----|
| 仓库 | `JiangLongLiu/fork-readest` |
| Workflow | `build-all-platforms.yml` |
| 分支 | `oec-4-fnOS-deploy` |
| 构建产物 | Windows EXE、Linux AppImage+deb、macOS DMG、Android APK |

## 执行流程

### Step 1：确认构建参数

向用户确认以下信息（提供合理默认值）：

- **版本号**：自动从 `apps/readest-app/src-tauri/tauri.conf.json` 读取，追加构建序号（如 `0.11.4-self-hosted.2`）
- **是否预发布**：默认 `true`（pre-release）
- **构建分支**：默认 `oec-4-fnOS-deploy`

如果用户直接说"云打包"没指定版本号，自动递增上次的构建序号。读取上次版本号：

```bash
gh release list -R JiangLongLiu/fork-readest --limit 5
```

### Step 2：触发 Workflow

```bash
gh workflow run build-all-platforms.yml \
  -R JiangLongLiu/fork-readest \
  --ref oec-4-fnOS-deploy \
  -f version=<版本号> \
  -f prerelease=<true|false>
```

触发后记录 Run URL，立即告知用户构建已启动。

### Step 3：监控构建进度

构建通常需要 15-20 分钟。使用轮询方式监控：

```bash
# 获取 run ID（从触发输出中提取，或查询最新 run）
gh api repos/JiangLongLiu/fork-readest/actions/runs?branch=oec-4-fnOS-deploy&event=workflow_dispatch \
  --jq '.workflow_runs[0] | {id, status, conclusion}'

# 查看所有 job 状态
gh api repos/JiangLongLiu/fork-readest/actions/runs/<RUN_ID>/jobs \
  --jq '.jobs[] | {name, status, conclusion}'
```

**Job 列表及预期耗时：**

| Job | 预计耗时 |
|-----|---------|
| prepare | ~2 min |
| build-windows | ~15 min |
| build-linux | ~12 min |
| build-macos | ~15 min |
| build-android | ~15 min |
| release | ~2 min（所有 build 完成后） |

轮询间隔：每 3 分钟检查一次，向用户报告进度。

### Step 4：处理构建结果

**全部成功时：**

```bash
gh release view v<版本号> -R JiangLongLiu/fork-readest \
  --json name,tagName,assets \
  --jq '{tag: .tagName, assets: [.assets[] | {name: .name, size: (.size / 1048576 * 10 | round / 10 | tostring + " MB")}]}'
```

向用户展示：
- Release 链接
- 所有资产文件及大小
- 构建总耗时

**有 Job 失败时：**

```bash
# 获取失败 job 的 ID
gh api repos/JiangLongLiu/fork-readest/actions/runs/<RUN_ID>/jobs \
  --jq '.jobs[] | select(.conclusion=="failure") | {name, id}'

# 下载失败 job 日志并搜索错误
gh api repos/JiangLongLiu/fork-readest/actions/jobs/<JOB_ID>/logs > /tmp/failed_job.txt
```

在日志中搜索关键错误信息（`FAILURE`、`BUILD FAILED`、`error`、`What went wrong`），分析失败原因并向用户报告。

### Step 5：失败重试（可选）

如果用户要求重试，可以直接重新触发相同参数的 workflow：

```bash
gh workflow run build-all-platforms.yml \
  -R JiangLongLiu/fork-readest \
  --ref oec-4-fnOS-deploy \
  -f version=<版本号> \
  -f prerelease=<true|false>
```

## 版本号自动递增规则

1. 读取最近 release 列表：`gh release list -R JiangLongLiu/fork-readest --limit 10`
2. 找到格式为 `v{BASE}-self-hosted.{N}` 的最新版本
3. 新编号 = N + 1
4. 如果没有 self-hosted 版本，使用 `v{BASE}-self-hosted.1`
5. BASE 版本号从 `tauri.conf.json` 的 `version` 字段获取

## 常见问题

### "workflow not found" 错误
确保使用 `-R JiangLongLiu/fork-readest` 指定 fork 仓库，而不是上游仓库。

### 构建超时
GitHub Actions 单 job 最长 6 小时，通常不会超时。如果网络问题导致卡住，可取消后重试：

```bash
gh run cancel <RUN_ID> -R JiangLongLiu/fork-readest
```

### 清理旧 Release
```bash
gh release delete <tag> -R JiangLongLiu/fork-readest -y --cleanup-tag
```
