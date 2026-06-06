# Cloud Build

Trigger full-platform CI/CD builds for Readest via GitHub Actions — right from your QoderWork conversation.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[[English](README.md)] [[中文](README_zh.md)]

## Overview

Cloud Build is a QoderWork skill that automates the entire GitHub Actions build pipeline for the [Readest](https://github.com/JiangLongLiu/fork-readest) self-hosted deployment. Instead of manually navigating to GitHub, selecting a workflow, filling in parameters, and monitoring progress, you simply say "cloud build" (or "云打包") in your QoderWork conversation and the skill handles everything.

The skill triggers the `build-all-platforms.yml` workflow which compiles installers for Windows (EXE), Linux (AppImage + deb), macOS (DMG), and Android (APK). It then monitors the build progress by polling every 3 minutes, and reports the final result including download links and asset sizes. If any job fails, it automatically downloads the failed job's logs and analyzes the root cause.

## Features

- **One-Command Build**: Say "云打包" or "cloud build" to trigger the full CI/CD pipeline
- **Auto Version Increment**: Automatically reads the latest release tag and increments the build number
- **Progress Monitoring**: Polls GitHub Actions every 3 minutes and reports job-by-job status
- **Failure Analysis**: Downloads failed job logs and searches for error patterns to diagnose issues
- **Retry Support**: Easily re-trigger builds with the same parameters if a transient failure occurs

## Quick Start

### Installation

1. Copy the `cloud-build` directory to your QoderWork skills folder:

   ```bash
   # Windows
   xcopy /E /I cloud-build "%USERPROFILE%\.qoderworkcn\skills\cloud-build"

   # macOS / Linux
   cp -r cloud-build ~/.qoderworkcn/skills/cloud-build
   ```

2. Ensure the `gh` CLI is installed and authenticated:

   ```bash
   gh auth login
   ```

### Usage

Open a new QoderWork conversation and say any of the following:

- "云打包" (cloud build)
- "云端构建"
- "触发 CI"
- "GitHub Actions 打包"
- "编译安装包"

The skill will:

1. Read the current version from `tauri.conf.json` and auto-increment the build number
2. Trigger the workflow on the `oec-4-fnOS-deploy` branch
3. Monitor progress and report results

## Examples

### Example 1: Simple Cloud Build

Just say:

> 云打包

The skill will auto-detect the latest version (e.g., `v0.11.4-self-hosted.1`), increment to `v0.11.4-self-hosted.2`, trigger the build, and monitor until completion.

**Output:**
```
Build triggered: v0.11.4-self-hosted.2
Workflow run: https://github.com/JiangLongLiu/fork-readest/actions/runs/12345678

[3 min later]
Progress: prepare ✅ | build-windows 🔄 | build-linux 🔄 | build-macos 🔄 | build-android 🔄

[15 min later]
Build complete!
Release: https://github.com/JiangLongLiu/fork-readest/releases/tag/v0.11.4-self-hosted.2
Assets:
  - Readest_0.11.4-self-hosted.2_x64-setup.exe (85.3 MB)
  - readest_0.11.4-self-hosted.2_amd64.AppImage (92.1 MB)
  - Readest-0.11.4-self-hosted.2-aarch64.dmg (78.6 MB)
  - Readest-arm64-release.apk (45.2 MB)
```

### Example 2: Specify a Version

> 云打包 版本号 0.12.0-self-hosted.1

The skill will use the specified version directly.

### Example 3: Retry After Failure

If a build fails, the skill will analyze the error. You can then say:

> 重试

And it will re-trigger the same build with identical parameters.

## Workflow

### Step-by-step Process

1. **Confirm Parameters**: Read the latest release version, auto-increment, and confirm with the user
2. **Trigger Workflow**: Use `gh workflow run` to dispatch the build with version and prerelease parameters
3. **Monitor Progress**: Poll `gh api` every 3 minutes to check each job's status (prepare, build-windows, build-linux, build-macos, build-android, release)
4. **Report Results**: On success, display the release link and all assets with sizes; on failure, download logs and analyze the error
5. **Optional Retry**: If the user requests a retry, re-trigger with the same parameters

## Files

```
cloud-build/
├── SKILL.md        # Main skill documentation (agent instructions)
├── README.md       # English documentation (this file)
├── README_zh.md    # Chinese documentation
├── LICENSE         # MIT License
└── .gitignore      # Git ignore rules
```

## Best Practices

### Before Building

1. Ensure all code changes are committed and pushed to the `oec-4-fnOS-deploy` branch
2. Verify GitHub Actions is not experiencing an outage (`gh api repos/JiangLongLiu/fork-readest/actions/runs --jq '.total_count'`)
3. Check that GitHub secrets (SUPABASE_ANON_KEY, TAURI_SIGNING_PRIVATE_KEY, etc.) are still valid

### After Building

1. Verify all 5 platform assets are present in the release
2. Test at least one installer on a real device or VM
3. If creating a stable release, set `prerelease` to `false`

## Troubleshooting

### Common Issues

**Issue: "workflow not found"**
**Solution:** Make sure the command specifies the fork repository (`-R JiangLongLiu/fork-readest`), not the upstream Readest repo.

**Issue: Build timeout**
**Solution:** GitHub Actions allows up to 6 hours per job. If a job hangs, cancel and retry:
```bash
gh run cancel <RUN_ID> -R JiangLongLiu/fork-readest
```

**Issue: Android APK missing from release**
**Solution:** The Android build requires specific Gradle patches (store flavor removal, ABI splits fix). Check that the "Patch Gradle configs" step in the workflow completed successfully.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Feedback

> Issues are intentionally disabled on this repository.
> For bug reports or feature requests:
>
> - Reach out via the maintainer's [GitHub profile](https://github.com/JiangLongLiu)
> - Fork the repo and send a Pull Request

## Show Your Support

If this skill helped you, please give it a star!

---

Made with care by [JiangLongLiu](https://github.com/JiangLongLiu)
