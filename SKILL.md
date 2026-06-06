---
name: cloud-build
version: 2.0.0
description: 通过 GitHub Actions 云端编译 Readest 全平台安装包（Windows/Linux/macOS/Android），自动触发构建、监控进度、验证签名、报告结果。当用户说"云打包"、"云端构建"、"触发 CI"、"GitHub Actions 打包"、"编译安装包"时使用此 skill。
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
| 构建产物 | Windows EXE (NSIS)、Linux AppImage+deb、macOS DMG (Universal)、Android APK (arm64, 已签名) |
| 典型耗时 | 17-22 分钟（含 release job） |

## 必需的 GitHub Secrets

在执行前，确保以下 Secrets 已配置（否则构建会失败或 APK 未签名）：

| Secret | 用途 |
|--------|------|
| `SUPABASE_ANON_KEY` | Supabase 匿名 Key |
| `TAURI_SIGNING_PRIVATE_KEY` | Tauri 更新签名私钥 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Tauri 签名密码（可为空） |
| `ANDROID_KEY_ALIAS` | Android keystore 别名（`readest`） |
| `ANDROID_KEY_PASSWORD` | Android keystore 密码 |
| `ANDROID_KEY_BASE64` | Android keystore 的 base64 编码 |

## 执行流程

### Step 1：前置检查

在触发构建前，先验证环境就绪：

```bash
# 1. 检查 gh 认证状态
gh auth status

# 2. 检查关键 Secrets 是否已配置
gh api repos/JiangLongLiu/fork-readest/actions/secrets \
  --jq '[.secrets[].name] | sort'
```

**必需的 Secrets 列表**：`ANDROID_KEY_ALIAS`、`ANDROID_KEY_BASE64`、`ANDROID_KEY_PASSWORD`、`SUPABASE_ANON_KEY`、`TAURI_SIGNING_PRIVATE_KEY`。

如果缺少 `ANDROID_*` 开头的 Secrets，APK 将不会被签名，安装时会报错。

### Step 2：计算版本号

**自动递增规则**（无需用户确认，直接计算）：

```bash
# 获取最新版本号并递增
LATEST=$(gh release list -R JiangLongLiu/fork-readest --limit 10 \
  --json tagName --jq '.[].tagName' | grep 'self-hosted\.' | head -1)
echo "最新版本: $LATEST"

# 提取序号 N，计算 N+1
# 例如 v0.11.4-self-hosted.3 → 新序号 4 → v0.11.4-self-hosted.4
if [ -n "$LATEST" ]; then
  N=$(echo "$LATEST" | sed 's/.*self-hosted\.//')
  NEW_N=$((N + 1))
  BASE=$(echo "$LATEST" | sed 's/-self-hosted\..*//' | sed 's/^v//')
  NEW_VERSION="${BASE}-self-hosted.${NEW_N}"
else
  NEW_VERSION="0.11.4-self-hosted.1"
fi
echo "新版本: $NEW_VERSION"
```

**用户指定版本号时**，直接使用用户提供的值，跳过自动递增。

### Step 3：触发 Workflow

```bash
gh workflow run build-all-platforms.yml \
  -R JiangLongLiu/fork-readest \
  --ref oec-4-fnOS-deploy \
  -f version="$NEW_VERSION" \
  -f prerelease=true
```

触发后立即告知用户：
```
云打包已触发：v{VERSION}
构建链接：https://github.com/JiangLongLiu/fork-readest/actions/runs/{RUN_ID}
预计耗时：17-22 分钟
```

**获取 Run ID**（`gh workflow run` 不直接返回 Run ID，需要查询）：

```bash
# 等待 10 秒让 workflow 启动，然后获取最新的 run
sleep 10
RUN_ID=$(gh api repos/JiangLongLiu/fork-readest/actions/runs \
  --jq '.workflow_runs[] | select(.event=="workflow_dispatch") | select(.head_branch=="oec-4-fnOS-deploy") | .id' \
  | head -1)
echo "Run ID: $RUN_ID"
```

### Step 4：监控构建进度

**自适应轮询策略**：

```bash
# 第 1 次检查：触发后 5 分钟（此时 prepare 应已完成，build 刚启动）
sleep 300
gh api repos/JiangLongLiu/fork-readest/actions/runs/$RUN_ID/jobs \
  --jq '.jobs[] | {name, status, conclusion}'

# 后续每 3 分钟检查一次，直到所有 job 完成
while true; do
  sleep 180
  STATUS=$(gh api repos/JiangLongLiu/fork-readest/actions/runs/$RUN_ID --jq '.status')
  CONCLUSION=$(gh api repos/JiangLongLiu/fork-readest/actions/runs/$RUN_ID --jq '.conclusion')
  gh api repos/JiangLongLiu/fork-readest/actions/runs/$RUN_ID/jobs \
    --jq '.jobs[] | {name, status, conclusion}'

  if [ "$STATUS" = "completed" ]; then
    break
  fi
done
```

**进度展示格式**（每次轮询后向用户报告）：

```
⏱ 已耗时 {X} 分钟
prepare       ✅
build-windows 🔄 (进行中)
build-linux   ✅
build-macos   🔄 (进行中)
build-android ⏳ (排队中)
release       ⏳ (等待中)
```

状态图标说明：`✅` 成功、`❌` 失败、`🔄` 进行中、`⏳` 等待/排队、`⏭` 已跳过。

**Job 预期耗时**（基于实际观测）：

| Job | 平均耗时 | 说明 |
|-----|---------|------|
| prepare | ~1 min | 计算版本、生成 .env |
| build-linux | ~12 min | 最先完成（系统依赖安装快） |
| build-android | ~15 min | 含 tauri android init + Rust 编译 + Gradle + apksigner 签名 |
| build-macos | ~17 min | 含双架构编译（aarch64 + x86_64） |
| build-windows | ~20 min | 通常最慢（NSIS 打包） |
| release | ~2 min | 收集资产、创建 GitHub Release |

### Step 5：处理构建结果

#### 全部成功

```bash
# 获取 Release 详情
gh release view v$NEW_VERSION -R JiangLongLiu/fork-readest \
  --json name,tagName,assets \
  --jq '{tag: .tagName, assets: [.assets[] | {name: .name, size: (.size / 1048576 * 10 | round / 10 | tostring + " MB")}]}'
```

向用户展示：
```
✅ 构建完成！v{VERSION}

资产列表：
  Readest-arm64-*.apk          (62 MB)
  Readest_*_x64-setup.exe      (30.3 MB)
  Readest_*_amd64.AppImage     (108.5 MB)
  Readest_*_amd64.deb          (36.3 MB)
  Readest_*_universal.dmg      (69.5 MB)

Release 链接：https://github.com/JiangLongLiu/fork-readest/releases/tag/v{VERSION}
```

**预期资产数量：5 个**。如果少于 5 个，说明某个平台构建可能失败了。

#### APK 签名验证

构建成功后，可选下载 APK 验证签名（用户首次构建或修复签名问题时建议执行）：

```bash
# 下载 APK
gh release download v$NEW_VERSION -R JiangLongLiu/fork-readest \
  --pattern "*.apk" --dir /tmp/apk-verify

# 用 Python 检查 APK 签名文件
python3 -c "
import zipfile, glob
for apk in glob.glob('/tmp/apk-verify/*.apk'):
    with zipfile.ZipFile(apk) as z:
        sigs = [n for n in z.namelist() if n.startswith('META-INF/') and
                (n.endswith('.RSA') or n.endswith('.SF') or n.endswith('.EC'))]
        status = '✅ 已签名' if sigs else '❌ 未签名'
        print(f'{apk}: {status}')
"
```

如果 APK 未签名，说明 CI 中的 "Sign APK with apksigner" 步骤可能失败，需要检查日志。

#### 有 Job 失败

```bash
# 1. 找到失败的 job
FAILED=$(gh api repos/JiangLongLiu/fork-readest/actions/runs/$RUN_ID/jobs \
  --jq '.jobs[] | select(.conclusion=="failure") | {name, id}')
echo "$FAILED"

# 2. 下载失败 job 的日志
JOB_ID=$(echo "$FAILED" | python3 -c "import sys,json; print(json.loads(sys.stdin.read())['id'])")
gh api repos/JiangLongLiu/fork-readest/actions/jobs/$JOB_ID/logs > /tmp/failed_job.log

# 3. 搜索关键错误模式
```

**各平台常见错误模式**：

| 平台 | 搜索关键词 | 常见原因 |
|------|-----------|---------|
| Android | `What went wrong`、`BUILD FAILED`、`AAPT`、`apksigner` | Gradle 配置错误、资源缺失、签名失败 |
| Windows | `error`、`LINK`、`NSIS` | Rust 编译错误、链接器失败 |
| Linux | `apt-get`、`cargo`、`linking` | 系统依赖缺失、链接错误 |
| macOS | `xcodebuild`、`codesign` | 代码签名问题（自托管用 ad-hoc 签名 `'-'`） |
| release | `softprops`、`artifact` | 资产缺失、Release 创建失败 |

```bash
# 在日志中搜索错误
grep -i -E "FAILURE|BUILD FAILED|error:|What went wrong|AAPT:" /tmp/failed_job.log | tail -20
```

向用户报告失败原因并给出修复建议。

### Step 6：失败重试（可选）

如果用户要求重试（例如网络临时故障），可以直接重新触发：

```bash
gh workflow run build-all-platforms.yml \
  -R JiangLongLiu/fork-readest \
  --ref oec-4-fnOS-deploy \
  -f version="$NEW_VERSION" \
  -f prerelease=true
```

注意：使用相同版本号会覆盖之前的 Release（如果已创建）。如果之前的 Release 已发布，建议递增版本号。

## 实用命令

### 取消正在运行的构建

```bash
gh run cancel $RUN_ID -R JiangLongLiu/fork-readest
```

### 查看构建日志（某个 job）

```bash
# 列出所有 job
gh api repos/JiangLongLiu/fork-readest/actions/runs/$RUN_ID/jobs \
  --jq '.jobs[] | {name, id, conclusion}'

# 查看某个 job 的日志
gh run view $RUN_ID -R JiangLongLiu/fork-readest --log --job $JOB_ID
```

### 清理旧 Release

```bash
# 列出所有 release
gh release list -R JiangLongLiu/fork-readest --limit 20

# 删除指定 release（含 tag）
gh release delete v0.11.4-self-hosted.1 -R JiangLongLiu/fork-readest -y --cleanup-tag

# 批量清理（删除所有 self-hosted 预发布版）
gh release list -R JiangLongLiu/fork-readest --limit 20 --json tagName,isPrerelease \
  --jq '.[] | select(.isPrerelease) | select(.tagName | test("self-hosted")) | .tagName' \
  | while read tag; do
      echo "Deleting $tag..."
      gh release delete "$tag" -R JiangLongLiu/fork-readest -y --cleanup-tag
    done
```

### 手动验证 APK 签名

```bash
# 方法 1：检查 META-INF 目录（快速）
python3 -c "
import zipfile, sys
with zipfile.ZipFile(sys.argv[1]) as z:
    sigs = [n for n in z.namelist() if 'META-INF/' in n and (n.endswith('.RSA') or n.endswith('.SF'))]
    print('SIGNED' if sigs else 'UNSIGNED', sigs)
" Readest-arm64-*.apk

# 方法 2：使用 apksigner（需要 Android SDK）
apksigner verify --verbose --print-certs Readest-arm64-*.apk

# 方法 3：使用 keytool
keytool -printcert -jarfile Readest-arm64-*.apk
```

## Workflow 架构说明

当前 `build-all-platforms.yml` 的构建流水线包含以下关键步骤：

```
prepare → [build-windows, build-linux, build-android, build-macos] → release
```

**Android 构建的特殊处理**（在 CI 中通过 Python 脚本 patch）：

1. `tauri android init` 重新生成 `gen/android/`（gen/ 被 gitignore）
2. **Patch 插件 Gradle**：移除 `store` flavor dimension，添加 foss source set
3. **Patch App Gradle**：移除 storeFlavor/missingDimensionStrategy、限制 ABI 为 arm64-v8a、禁用 universal APK
4. **创建缺失资源**：`ic_launcher_background.xml`
5. **Setup signing**：从 Secrets 解码 keystore，创建 `keystore.properties`
6. **Rust 编译 + Gradle 打包**：`tauri android build --apk --target aarch64`（失败时 fallback 到 `./gradlew assembleRelease`）
7. **apksigner 签名**：用 Android build-tools 的 `apksigner` 对 APK 后签名
