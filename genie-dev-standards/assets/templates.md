# 变更记录模板合集

本文件包含所有变更留痕所需的模板，使用时将 `{{占位符}}` 替换为实际值。

---

## 1. 迭代级 README

路径：`/upgrade-record/{{ITERATION_NAME}}/README.md`

```markdown
# 变更说明（{{ITERATION_NAME}}）

## 功能
<!-- 列出本次迭代新增/修改的功能 -->

## 涉及范围
- backend
- frontend
- agent

## 数据库
<!-- 列出数据库变更，无则写"无" -->

## ES
<!-- 列出 ES 索引变更，无则写"无" -->

## 配置
<!-- 列出配置变更，无则写"无" -->

## 风险评估
<!-- 选择一项：低 / 中 / 高 -->

## 发布负责人
<!-- 指定负责人 -->

## 回滚方案
- GitTag 回滚
- SQL 回滚（见各模块目录）
```

---

## 2. 模块级 README

路径：`/upgrade-record/{{ITERATION_NAME}}/{{TEAM}}/{{MODULE}}/README.md`

```markdown
# {{MODULE_NAME}} 模块变更

## 功能
<!-- 列出本模块新增/修改的功能 -->

## 数据库
<!-- 列出本模块数据库变更，无则写"无" -->

## ES
<!-- 列出本模块 ES 变更，无则写"无" -->

## 配置
<!-- 列出本模块配置变更，无则写"无" -->

## 风险
<!-- 选择一项：低 / 中 / 高 -->

## 回滚
<!-- 列出本模块的回滚操作 -->
```

---

## 3. 数据库变更 SQL

路径：`/upgrade-record/{{ITERATION_NAME}}/{{TEAM}}/{{MODULE}}/db.sql`

```sql
-- ============================================================
-- {{MODULE_NAME}} 模块数据库变更
-- 迭代：{{ITERATION_NAME}}
-- 日期：{{DATE}}
-- 负责人：{{AUTHOR}}
-- ============================================================

-- ========== 正向变更（执行） ==========

-- 表结构变更
-- ALTER TABLE xxx ADD COLUMN xxx TYPE;

-- 索引变更
-- CREATE INDEX idx_xxx ON xxx(xxx);

-- ========== 回滚变更（回退） ==========

-- 回滚表结构变更
-- ALTER TABLE xxx DROP COLUMN xxx;

-- 回滚索引变更
-- DROP INDEX IF EXISTS idx_xxx;
```

---

## 4. ES 变更

路径：`/upgrade-record/{{ITERATION_NAME}}/{{TEAM}}/{{MODULE}}/es.md`

```markdown
# ES 变更说明

## 基本信息
- 迭代：{{ITERATION_NAME}}
- 日期：{{DATE}}
- 负责人：{{AUTHOR}}

## 索引名称
<!-- 填写索引名称 -->

## 变更内容
<!-- 描述变更内容 -->

## Mapping
```json
{
  "mappings": {
    "properties": {
      "field_name": { "type": "keyword" }
    }
  }
}
```

## 是否需要重建索引
<!-- 是 / 否 -->

## 重建索引执行方式（如需要）
<!-- 描述具体步骤 -->
```

---

## 5. 配置变更

路径：`/upgrade-record/{{ITERATION_NAME}}/{{TEAM}}/{{MODULE}}/config.yaml`

```yaml
# 配置变更说明
# 迭代：{{ITERATION_NAME}}
# 日期：{{DATE}}
# 负责人：{{AUTHOR}}

# ========== 新增配置 ==========

# 环境标识（dev / prod）
# spring:
#   profiles:
#     active: dev

# ========== 修改配置 ==========

# 修改前：
# key: old_value

# 修改后：
# key: new_value

# ========== 影响范围 ==========

# 影响的服务：
# 是否影响已有服务：是 / 否
# 需要重启的服务：
```
