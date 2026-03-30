---
name: fullstack-pipeline
trigger_phrases:
  - "从idea到上线"
  - "完整的想法到产品流程"
  - "idea到link"
  - "fullstack-pipeline"
  - "端到端产品开发"
description: |
  完整 7 层产品开发流水线。从 idea 验证到上线增长，整合 slavingia-skills、lenny-skills、dbskill、gstack、gstack-auto、quick-start 模板、web-publish-workflow。
  触发后自动判断当前阶段，路由到对应 skill 组合。
---

# fullstack-pipeline

完整 7 层产品开发流水线，整合你已安装的所有 skill 组合，从 idea 到上线一条龙。

## 流水线架构

```
idea
  └─ 第1层：验证  ──────────────────────────────────────────
       /find-community → /validate-idea        (slavingia)
       /startup-ideation, /problem-definition  (lenny)
       /dbs-diagnosis                          (dbskill)
  └─ 第2层：规划  ──────────────────────────────────────────
       /writing-prds, /scoping-cutting         (lenny)
       /processize → /mvp                      (slavingia)
  └─ 第3层：构建（三选一 + 自动迭代）────────────────────────
       快速(2h)   → /quick-start-shipany       (AI SaaS)
       生产级     → /quick-start-full-stack    (Next.js+Supabase)
       Cloudflare → /quick-start-mksaas        (CF 订阅制)
       并行迭代   → /gstack-auto               (N路并行，自动选优)
  └─ 第4层：质量  ──────────────────────────────────────────
       /qa, /review, /design-review            (gstack)
       /gstack                                 (浏览器实测)
       /dogfooding, /usability-testing         (lenny)
  └─ 第5层：发布  ──────────────────────────────────────────
       /web-publish-workflow                   (本地→GitHub→Vercel)
       /land-and-deploy                        (部署专项)
       /appbun                                 (可选：打包桌面App)
  └─ 第6层：增长  ──────────────────────────────────────────
       /first-customers → /pricing             (slavingia)
       /dbs-benchmark → /dbs-content           (dbskill)
       /designing-growth-loops                 (lenny)
  └─ 第7层：团队  ──────────────────────────────────────────
       /company-values                         (slavingia)
       /building-team-culture, /coaching-pms   (lenny)
```

## 如何使用

### 全流程启动
输入 `/fullstack-pipeline` 后描述你的 idea，Claude 会询问你当前所处阶段，然后路由到对应的 skill。

### 按阶段单独进入
```
验证阶段：/find-community
规划阶段：/writing-prds
构建阶段：/quick-start-shipany 或 /gstack-auto
发布阶段：/web-publish-workflow
增长阶段：/first-customers
```

### 构建方案选择指南

| 场景 | 推荐方案 |
|------|----------|
| 想快速验证，2小时上线 | `/quick-start-shipany` |
| 需要完整功能（支付/邮件/缓存） | `/quick-start-full-stack` |
| 主要用 Cloudflare，订阅制产品 | `/quick-start-mksaas` |
| 有完整 spec，想要最优实现 | `/gstack-auto`（写好 product-spec.md 后运行） |

## 前置依赖

需要已安装以下 skill（默认已全局配置）：
- [slavingia/skills](https://github.com/slavingia/skills)
- [RefoundAI/lenny-skills](https://github.com/RefoundAI/lenny-skills)
- [dontbesilent2025/dbskill](https://github.com/dontbesilent2025/dbskill)
- [garrytan/gstack](https://github.com/garrytan/gstack)
- [loperanger7/gstack-auto](https://github.com/loperanger7/gstack-auto)

## 关键决策点

1. **有没有完整 spec？** 有 → `gstack-auto`；没有 → 先跑验证层
2. **多快要上线？** 2小时 → `shipany`；要稳健 → `full-stack`；要省钱 → `mksaas`
3. **构建完成后** → 统一走 `web-publish-workflow` 发布
4. **发布后** → `gstack` 浏览器实测，再进增长层
