---
name: feature-directory-scaffold
description: Use when 用户要求在现有 iOS 或 SwiftUI 项目中，为一个业务 Feature 创建 MVVM + Clean 目录骨架，并且只需要创建目录、不需要创建文件。
---

# Feature 目录骨架

仅在项目已有对应分层时使用 `scripts/create_feature_directories.py`。业务 Feature 用 PascalCase，页面、弹窗和流程步骤不独立建层。默认创建 Presentation、Domain、Data 三层，仅按用户明确要求缩减。缺基础目录时说明不适用，不另造架构。只建目录，不写源码或改工程。分别报告新建和已存在的目录。
