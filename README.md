# fullstack-pipeline

> From idea to live product. A 7-layer skill pipeline for Claude Code.

完整 7 层产品开发流水线，整合 slavingia-skills、lenny-skills、dbskill、gstack、gstack-auto 和多套 quick-start 模板。一句话 idea，系统自动路由到对应 skill 组合，覆盖验证 → 规划 → 构建 → 质量 → 发布 → 增长 → 团队全链路。

## 快速开始

```bash
git clone https://github.com/kenchikuliu/fullstack-pipeline ~/.claude/skills/fullstack-pipeline
```

在 Claude Code 中输入 `/fullstack-pipeline` 即可启动。

## 7 层架构

```
idea
  └─ 第1层：验证
       /find-community → /validate-idea        (slavingia)
       /startup-ideation, /problem-definition  (lenny)
       /dbs-diagnosis                          (dbskill)
  └─ 第2层：规划
       /writing-prds, /scoping-cutting         (lenny)
       /processize → /mvp                      (slavingia)
  └─ 第3层：构建（三选一 + 自动迭代）
       快速(2h)   → /quick-start-shipany
       生产级     → /quick-start-full-stack
       Cloudflare → /quick-start-mksaas
       并行迭代   → /gstack-auto
  └─ 第4层：质量
       /qa, /review, /design-review, /gstack   (gstack)
       /dogfooding, /usability-testing         (lenny)
  └─ 第5层：发布
       /web-publish-workflow  (本地→GitHub→Vercel 全自动)
       /appbun                (可选：打包桌面 App)
  └─ 第6层：增长
       /first-customers → /pricing             (slavingia)
       /dbs-benchmark → /dbs-content           (dbskill)
       /designing-growth-loops                 (lenny)
  └─ 第7层：团队
       /company-values                         (slavingia)
       /building-team-culture, /coaching-pms   (lenny)
```

## 构建方案选择

| 场景 | 推荐方案 |
|------|----------|
| 快速验证，2小时上线 | `/quick-start-shipany` |
| 需要完整功能（支付/邮件/缓存） | `/quick-start-full-stack` |
| Cloudflare 优化，订阅制 | `/quick-start-mksaas` |
| 有完整 spec，想要最优实现 | `/gstack-auto` |

## 前置依赖

需要已安装以下 skill：

- [slavingia/skills](https://github.com/slavingia/skills)
- [RefoundAI/lenny-skills](https://github.com/RefoundAI/lenny-skills)
- [dontbesilent2025/dbskill](https://github.com/dontbesilent2025/dbskill)
- [garrytan/gstack](https://github.com/garrytan/gstack)
- [loperanger7/gstack-auto](https://github.com/loperanger7/gstack-auto)

## License

MIT
