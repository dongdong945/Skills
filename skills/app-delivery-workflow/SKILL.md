---
name: app-delivery-workflow
description: "用户授权从需求、设计到实现并验证一个新 App 或较大 Feature 的首条可运行路径时使用。单项修改、只读方案和评审跳过。"
---

# App 交付

当前主目录顺序推进，不自动委派。交付范围以用户目标为准，首条路径是可验证的阶段。核心规则或权限缺口只阻塞相关部分。页面状态、真实依赖与失败恢复满足约定后，按风险验证并报告缺口。

- 范围、契约或接入有疑问时查 [实施约束](references/slice.md)。有实质需求缺口再用 review-product-requirements，Figma 落地用 figma-implement-design。
- 交互测试须用户明确要求。结项用 delivery-acceptance 只读核对，问题回到实现阶段解决。适用提交约定照常生效，不扩大远端权限。
