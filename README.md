# Dure Skills（失效技能聚合托管）

本仓库由 [Dure AI HUB](https://www.dure.me) 维护，聚合托管原来源仓库已失效（2026-12-26 核实 GitHub 返回 404）的 Agent Skills，共 **106** 条，目的是让 dure.me Skills 库中已收录技能的安装命令继续可用。

## 安装方法

```bash
npx skills add Listencur/dure-skills --skill <skill-id>
```

例如：`npx skills add Listencur/dure-skills --skill c02-057`

全部技能清单见 [index.json](index.json)。

## 版权与删除

- 每条技能的原出处（原来源仓库与原技能名）逐条标注在下方清单与各 `SKILL.md` 文末。
- 版权归原作者所有，许可证以原仓库为准；本仓库仅作失效后的聚合托管，不主张任何权利。
- 权利人如要求删除，请联系 **support@dure.me**，核实后立即移除对应技能。

## 来源仓库（已失效）

- `panaversity/agentfactory`：53 条
- `Ed1s0nZ/CyberStrikeAI`：18 条
- `openwebf/webf`：9 条
- `XiaoMi/mone`：7 条
- `dust-tt/dust`：6 条
- `useautumn/autumn`：3 条
- `andrlange/spring-documentation-mcp-server`：2 条
- `iamzhihuix/happy-claude-skills`：2 条
- `snarktank/amp-skills`：1 条
- `flowglad/flowglad`：1 条
- `badass-courses/course-builder`：1 条
- `databuddy-analytics/Databuddy`：1 条
- `regenrek/peky`：1 条
- `dailydotdev/daily-api`：1 条

## 技能清单

| skill-id | 名称 | 原来源仓库 | 原技能名 |
|---|---|---|---|
| [c02-057](skills/c02-057/SKILL.md) | docusaurus 部署器 | `panaversity/agentfactory` | `docusaurus-deployer` |
| [c02-265](skills/c02-265/SKILL.md) | 安全自动化 | `Ed1s0nZ/CyberStrikeAI` | `security-automation` |
| [c02-294](skills/c02-294/SKILL.md) | 构建与 Kafka strimzi | `panaversity/agentfactory` | `building-with-kafka-strimzi` |
| [c02-308](skills/c02-308/SKILL.md) | 构建与 envoy 网关 | `panaversity/agentfactory` | `building-with-envoy-gateway` |
| [c02-312](skills/c02-312/SKILL.md) | 容器安全测试 | `Ed1s0nZ/CyberStrikeAI` | `container-security-testing` |
| [c02-320](skills/c02-320/SKILL.md) | 构建与可观测性 | `panaversity/agentfactory` | `building-with-observability` |
| [c02-326](skills/c02-326/SKILL.md) | 生产 dockerfile | `panaversity/agentfactory` | `production-dockerfile` |
| [c02-329](skills/c02-329/SKILL.md) | 构建与多云 | `panaversity/agentfactory` | `building-with-multi-cloud` |
| [c02-338](skills/c02-338/SKILL.md) | k8s 故障排查 | `XiaoMi/mone` | `k8s-troubleshoot` |
| [c02-350](skills/c02-350/SKILL.md) | operational excellence | `panaversity/agentfactory` | `operational-excellence` |
| [c02-469](skills/c02-469/SKILL.md) | 构建与云安全 | `panaversity/agentfactory` | `building-with-cloud-security` |
| [c02-497](skills/c02-497/SKILL.md) | compound engineering | `snarktank/amp-skills` | `compound-engineering` |
| [c02-506](skills/c02-506/SKILL.md) | work 摘要 | `XiaoMi/mone` | `work-summary` |
| [c02-706](skills/c02-706/SKILL.md) | prometheus 技能 | `XiaoMi/mone` | `prometheus-skill` |
| [c02-715](skills/c02-715/SKILL.md) | hera | `XiaoMi/mone` | `hera` |
| [c03-092](skills/c03-092/SKILL.md) | 构建检索增强 systems | `panaversity/agentfactory` | `building-rag-systems` |
| [c03-109](skills/c03-109/SKILL.md) | 上下文 degradation | `panaversity/agentfactory` | `context-degradation` |
| [c03-137](skills/c03-137/SKILL.md) | dust 大模型 | `dust-tt/dust` | `dust-llm` |
| [c03-344](skills/c03-344/SKILL.md) | 构建 chat 组件 | `panaversity/agentfactory` | `building-chat-widgets` |
| [c03-495](skills/c03-495/SKILL.md) | 技能创建器 pro | `panaversity/agentfactory` | `skill-creator-pro` |
| [c03-521](skills/c03-521/SKILL.md) | dust temporal | `dust-tt/dust` | `dust-temporal` |
| [c03-588](skills/c03-588/SKILL.md) | lark 文档 | `XiaoMi/mone` | `lark-doc` |
| [c04-007](skills/c04-007/SKILL.md) | notebooklm 演示 | `panaversity/agentfactory` | `notebooklm-slides` |
| [c04-012](skills/c04-012/SKILL.md) | 图像生成器 | `panaversity/agentfactory` | `image-generator` |
| [c04-063](skills/c04-063/SKILL.md) | 技能校验器 | `panaversity/agentfactory` | `skill-validator` |
| [c04-094](skills/c04-094/SKILL.md) | 代码校验沙箱 | `panaversity/agentfactory` | `code-validation-sandbox` |
| [c04-099](skills/c04-099/SKILL.md) | browsing 与 playwright | `panaversity/agentfactory` | `browsing-with-playwright` |
| [c04-105](skills/c04-105/SKILL.md) | 写作测试 | `useautumn/autumn` | `write-test` |
| [c04-238](skills/c04-238/SKILL.md) | dust 测试 | `dust-tt/dust` | `dust-test` |
| [c04-299](skills/c04-299/SKILL.md) | contextual 评审 | `flowglad/flowglad` | `contextual-review` |
| [c04-337](skills/c04-337/SKILL.md) | webf 路由配置 | `openwebf/webf` | `webf-routing-setup` |
| [c04-338](skills/c04-338/SKILL.md) | webf 接口 compatibility | `openwebf/webf` | `webf-api-compatibility` |
| [c04-340](skills/c04-340/SKILL.md) | webf infinite scrolling | `openwebf/webf` | `webf-infinite-scrolling` |
| [c04-342](skills/c04-342/SKILL.md) | webf 异步渲染 | `openwebf/webf` | `webf-async-rendering` |
| [c04-415](skills/c04-415/SKILL.md) | ldap injection 测试 | `Ed1s0nZ/CyberStrikeAI` | `ldap-injection-testing` |
| [c04-419](skills/c04-419/SKILL.md) | vulnerability assessment | `Ed1s0nZ/CyberStrikeAI` | `vulnerability-assessment` |
| [c04-426](skills/c04-426/SKILL.md) | 业务逻辑测试 | `Ed1s0nZ/CyberStrikeAI` | `business-logic-testing` |
| [c04-434](skills/c04-434/SKILL.md) | csrf 测试 | `Ed1s0nZ/CyberStrikeAI` | `csrf-testing` |
| [c04-435](skills/c04-435/SKILL.md) | 接口安全测试 | `Ed1s0nZ/CyberStrikeAI` | `api-security-testing` |
| [c04-438](skills/c04-438/SKILL.md) | 文件上传测试 | `Ed1s0nZ/CyberStrikeAI` | `file-upload-testing` |
| [c04-439](skills/c04-439/SKILL.md) | ssrf 测试 | `Ed1s0nZ/CyberStrikeAI` | `ssrf-testing` |
| [c04-445](skills/c04-445/SKILL.md) | xpath injection 测试 | `Ed1s0nZ/CyberStrikeAI` | `xpath-injection-testing` |
| [c04-446](skills/c04-446/SKILL.md) | 安全代码评审 | `Ed1s0nZ/CyberStrikeAI` | `secure-code-review` |
| [c04-514](skills/c04-514/SKILL.md) | Google calendar 同步 | `badass-courses/course-builder` | `google-calendar-sync` |
| [c04-551](skills/c04-551/SKILL.md) | 网络 penetration 测试 | `Ed1s0nZ/CyberStrikeAI` | `network-penetration-testing` |
| [c04-564](skills/c04-564/SKILL.md) | 云安全审计 | `Ed1s0nZ/CyberStrikeAI` | `cloud-security-audit` |
| [c05-011](skills/c05-011/SKILL.md) | 构建 chat interfaces | `panaversity/agentfactory` | `building-chat-interfaces` |
| [c05-017](skills/c05-017/SKILL.md) | 提示词模板 designer | `panaversity/agentfactory` | `prompt-template-designer` |
| [c05-024](skills/c05-024/SKILL.md) | databuddy | `databuddy-analytics/Databuddy` | `databuddy` |
| [c05-042](skills/c05-042/SKILL.md) | 构建 chatgpt 应用 | `panaversity/agentfactory` | `building-chatgpt-apps` |
| [c05-061](skills/c05-061/SKILL.md) | researching 与 deepwiki | `panaversity/agentfactory` | `researching-with-deepwiki` |
| [c05-144](skills/c05-144/SKILL.md) | Next.js devtools | `panaversity/agentfactory` | `nextjs-devtools` |
| [c05-163](skills/c05-163/SKILL.md) | 样式与 shadcn | `panaversity/agentfactory` | `styling-with-shadcn` |
| [c05-171](skills/c05-171/SKILL.md) | dust React hook 表单写作 | `dust-tt/dust` | `dust-react-hook-form-writer` |
| [c05-188](skills/c05-188/SKILL.md) | 构建 Next.js 应用 | `panaversity/agentfactory` | `building-nextjs-apps` |
| [c05-243](skills/c05-243/SKILL.md) | webf 原生界面 | `openwebf/webf` | `webf-native-ui` |
| [c05-252](skills/c05-252/SKILL.md) | webf 原生界面开发 | `openwebf/webf` | `webf-native-ui-dev` |
| [c05-397](skills/c05-397/SKILL.md) | 配置 better 认证 | `panaversity/agentfactory` | `configuring-better-auth` |
| [c06-149](skills/c06-149/SKILL.md) | 计费 | `useautumn/autumn` | `billing` |
| [c06-167](skills/c06-167/SKILL.md) | 体验 evaluator | `panaversity/agentfactory` | `ux-evaluator` |
| [c07-017](skills/c07-017/SKILL.md) | 知识 | `XiaoMi/mone` | `knowledge` |
| [c07-029](skills/c07-029/SKILL.md) | working 与 spreadsheets | `panaversity/agentfactory` | `working-with-spreadsheets` |
| [c07-086](skills/c07-086/SKILL.md) | idor 测试 | `Ed1s0nZ/CyberStrikeAI` | `idor-testing` |
| [c07-111](skills/c07-111/SKILL.md) | 接口 documenter sb3x | `andrlange/spring-documentation-mcp-server` | `api-documenter-sb3x` |
| [c07-114](skills/c07-114/SKILL.md) | 章节 evaluator | `panaversity/agentfactory` | `chapter-evaluator` |
| [c07-119](skills/c07-119/SKILL.md) | quiz 生成器 | `panaversity/agentfactory` | `quiz-generator` |
| [c07-122](skills/c07-122/SKILL.md) | mit exam 生成器 | `panaversity/agentfactory` | `mit-exam-generator` |
| [c07-161](skills/c07-161/SKILL.md) | Word 格式 replicator | `iamzhihuix/happy-claude-skills` | `docx-format-replicator` |
| [c07-189](skills/c07-189/SKILL.md) | 锻炼 designer | `panaversity/agentfactory` | `exercise-designer` |
| [c07-273](skills/c07-273/SKILL.md) | 接口 documenter sb4x | `andrlange/spring-documentation-mcp-server` | `api-documenter-sb4x` |
| [c07-305](skills/c07-305/SKILL.md) | concept scaffolding | `panaversity/agentfactory` | `concept-scaffolding` |
| [c07-308](skills/c07-308/SKILL.md) | assessment 构建器 | `panaversity/agentfactory` | `assessment-builder` |
| [c07-309](skills/c07-309/SKILL.md) | 学习 objectives | `panaversity/agentfactory` | `learning-objectives` |
| [c07-341](skills/c07-341/SKILL.md) | AI collaborate 教学 | `panaversity/agentfactory` | `ai-collaborate-teaching` |
| [c07-402](skills/c07-402/SKILL.md) | 摘要生成器 | `panaversity/agentfactory` | `summary-generator` |
| [c07-427](skills/c07-427/SKILL.md) | 会话 intelligence harvester | `panaversity/agentfactory` | `session-intelligence-harvester` |
| [c07-428](skills/c07-428/SKILL.md) | canonical 格式检查器 | `panaversity/agentfactory` | `canonical-format-checker` |
| [c08-044](skills/c08-044/SKILL.md) | 网关 | `XiaoMi/mone` | `gateway` |
| [c08-385](skills/c08-385/SKILL.md) | deserialization 测试 | `Ed1s0nZ/CyberStrikeAI` | `deserialization-testing` |
| [c10-011](skills/c10-011/SKILL.md) | 构建与 Claude 代理 SDK | `panaversity/agentfactory` | `building-with-claude-agent-sdk` |
| [c10-031](skills/c10-031/SKILL.md) | 代理 evals | `panaversity/agentfactory` | `agent-evals` |
| [c10-034](skills/c10-034/SKILL.md) | 构建与 Google adk | `panaversity/agentfactory` | `building-with-google-adk` |
| [c10-036](skills/c10-036/SKILL.md) | 构建与 OpenAI 代理 | `panaversity/agentfactory` | `building-with-openai-agents` |
| [c10-079](skills/c10-079/SKILL.md) | nx 单仓 | `panaversity/agentfactory` | `nx-monorepo` |
| [c10-087](skills/c10-087/SKILL.md) | book scaffolding | `panaversity/agentfactory` | `book-scaffolding` |
| [c10-151](skills/c10-151/SKILL.md) | peky | `regenrek/peky` | `peky` |
| [c10-183](skills/c10-183/SKILL.md) | assessment 架构师 | `panaversity/agentfactory` | `assessment-architect` |
| [c10-193](skills/c10-193/SKILL.md) | dust MCP 服务端 | `dust-tt/dust` | `dust-mcp-server` |
| [c10-206](skills/c10-206/SKILL.md) | Linear ticket | `useautumn/autumn` | `linear-ticket` |
| [c10-294](skills/c10-294/SKILL.md) | 内容评估框架 | `panaversity/agentfactory` | `content-evaluation-framework` |
| [c11-087](skills/c11-087/SKILL.md) | technical clarity | `panaversity/agentfactory` | `technical-clarity` |
| [c11-093](skills/c11-093/SKILL.md) | 内容 refiner | `panaversity/agentfactory` | `content-refiner` |
| [c11-204](skills/c11-204/SKILL.md) | 视频 processor | `iamzhihuix/happy-claude-skills` | `video-processor` |
| [c12-014](skills/c12-014/SKILL.md) | 构建与代理记忆 | `panaversity/agentfactory` | `building-with-agent-memory` |
| [c12-015](skills/c12-015/SKILL.md) | 测试 AI 代理 | `panaversity/agentfactory` | `testing-ai-agents` |
| [c12-041](skills/c12-041/SKILL.md) | 构建与 dapr | `panaversity/agentfactory` | `building-with-dapr` |
| [c12-044](skills/c12-044/SKILL.md) | dust hive | `dust-tt/dust` | `dust-hive` |
| [c12-092](skills/c12-092/SKILL.md) | 获取库文档 | `panaversity/agentfactory` | `fetch-library-docs` |
| [c12-127](skills/c12-127/SKILL.md) | 构建与 sqlmodel 异步 | `panaversity/agentfactory` | `building-with-sqlmodel-async` |
| [c12-173](skills/c12-173/SKILL.md) | 本地环境 | `dailydotdev/daily-api` | `local-env` |
| [c12-197](skills/c12-197/SKILL.md) | SQL injection 测试 | `Ed1s0nZ/CyberStrikeAI` | `sql-injection-testing` |
| [c13-080](skills/c13-080/SKILL.md) | 移动端应用安全测试 | `Ed1s0nZ/CyberStrikeAI` | `mobile-app-security-testing` |
| [c13-137](skills/c13-137/SKILL.md) | webf 快速上手 | `openwebf/webf` | `webf-quickstart` |
| [c15-054](skills/c15-054/SKILL.md) | webf 原生插件开发 | `openwebf/webf` | `webf-native-plugin-dev` |
| [c15-061](skills/c15-061/SKILL.md) | webf 原生插件 | `openwebf/webf` | `webf-native-plugins` |
| [c16-040](skills/c16-040/SKILL.md) | 安全 awareness 训练 | `Ed1s0nZ/CyberStrikeAI` | `security-awareness-training` |
