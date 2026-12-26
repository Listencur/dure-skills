---
name: c07-017
description: "面向技术文档检索的智能知识查询能力，支持结合语义理解与关键词匹配，在产品知识库中精准定位使用指南、配置方法、功能说明、最佳实践及故障排查方案，特别适用于解答“如何”“是什么”类问题。"
---

# 知识

# Knowledge Base Skill

Search the WeKnora knowledge base with intelligent tag filtering for precise results. Supports hybrid search (keyword + vector).

## When to Use

- User asks "how to use", "how to configure", "what is"
- Questions about product features, usage guides, API docs
- Best practices, configuration examples
- Keywords: usage, configuration, feature, guide, document, how to, 如何, 怎么, 配置, 使用

## Workflow

1. **Get tags first** - Understand available knowledge categories
2. **Match tags** - Select appropriate tags based on user query
3. **Search** - Use tag filtering for better precision

## Scripts

### 1. Get Available Tags

Fetch all tags to understand knowledge structure:

```bash
uv run python .claude/skills/knowledge/scripts/get_tags.py
```

**Output**: JSON with `tags` array containing `name` and `description` for each tag

### 2. Search Knowledge

Search with optional tag filtering:

```bash
uv run python .claude/skills/knowledge/scripts/search.py -q "your query" --tags '["tesla"]'
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `-q, --query` | Yes | Search query |
| `-t, --tags` | No | JSON array of tag names, e.g., `'["tesla", "miline"]'` |
| `-m, --tag-mode` | No | `any` (default) or `all` |
| `--kb-id` | No | Knowledge base ID (has default) |

**Output**: JSON with `results` array containing `content`, `score`, `metadata`

## Tag Mapping Guide

| User Query Keywords | Suggested Tags |
|---------------------|----------------|
| Tesla, gateway, routing, 网关 | `tesla` |
| Dayu, microservice, governance, 微服务 | `Dayu` |
| CI/CD, pipeline, deployment, 部署, 流水线 | `miline` |
| Task scheduling, cron, 调度 | `moon` |
| General questions, 常见问题 | `常见问题` |

## Examples

### Search with tag filtering (recommended)
```bash
uv run python .claude/skills/knowledge/scripts/search.py -q "如何配置网关" --tags '["tesla"]'
```

### Search with multiple tags
```bash
uv run python .claude/skills/knowledge/scripts/search.py -q "部署流水线" --tags '["miline"]' --tag-mode any
```

### Search without tags (fallback)
```bash
uv run python .claude/skills/knowledge/scripts/search.py -q "系统架构设计"
```27:T8c1,
# Knowledge Base Skill

Search the WeKnora knowledge base with intelligent tag fi

---

> 来源：本技能原收录于 Dure AI HUB（https://www.dure.me），原来源仓库 `XiaoMi/mone`（原技能名 `knowledge`）已无法访问（2026-12-26 核实 GitHub 返回 404），故聚合托管于本仓库以保持安装可用。版权与许可证以原仓库/原作者为准；如权利人要求删除，请联系 support@dure.me，将立即移除。
