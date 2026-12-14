---
name: rebuild
description: Use when 用户要求重新打包、rebuild 或重新触发 CI，并且不希望变更 Build Number，明确授权提交并推送指定触发变更以启动流水线。
---

# 重新打包

## 概述

用于在不修改 Build Number 的前提下，制造一次最小文件变更并提交推送，从而重新触发 CI 打包。

仅在本次明确授权相应打包与推送时执行。先核对项目配置真源和 CI 触发契约。若工程由 project.yml 生成，遵守项目约定，不直接改生成物。下列提交范围不兼容时先报告差异，保留现场。

## 执行步骤

1. 执行 `git status --short` 检查冲突、已暂存和未暂存内容；保留既有改动，禁止使用 `git add -A`。
2. 确认仅允许非 main / master 分支，并检查当前分支；如果在 `main` 或 `master`，立即停止并提示用户切换到功能分支或发布分支。
3. 读取 `fastlane/release-notes.txt`，仅在最后一个非空行切换一个 ASCII 尾随空格，制造稳定且可重复的最小 diff。此文件变更是 CI 的触发条件，必须保留。
4. 仅暂存 `fastlane/release-notes.txt`，并确认暂存 diff 只包含该文件及该行的尾随空格变化。不要对这个文件运行 `git diff --check`，因为该检查会按预期报告此 CI 触发空格。
5. 执行 `git commit --only -m "chore: 🔧 触发重新打包" -- fastlane/release-notes.txt`，不得混入既有暂存内容。
6. 使用 `git show --format= --name-only HEAD` 验证提交路径仅为 `fastlane/release-notes.txt`，核对远端、目标分支及全部待推送提交仅在授权范围内后，正常推送当前分支，单独报告 CI 实际状态。
7. 按固定格式返回分支和 Commit 信息；如仍有既有改动，明确说明其未被本次提交包含。
