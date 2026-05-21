# Batch Workflow

## Table of Contents

- Purpose
- 7-Day Workflow
- 30-Day Planning Table
- Topic Pool CSV Fields
- Daily Publishing SOP
- Batch Guardrails

## Purpose

Use this file when the user wants a weekly plan, 30-day content calendar, batch article production, topic pool, or daily publishing system.

Batch production should still preserve quality: every article needs a reader, conflict, safe angle, title, outline, and review.

## 7-Day Workflow

| Day | Work | Output |
| --- | --- | --- |
| Day 1 | account positioning | profile, columns, taboo list |
| Day 2 | benchmark collection | 20 benchmark titles, 5 reusable structures |
| Day 3 | topic expansion | 30 topic seeds, score top 10 |
| Day 4 | title pool | 10 titles for top 3 topics |
| Day 5 | draft production | 2 complete drafts |
| Day 6 | rewrite and quality gate | publish-ready version, risk notes |
| Day 7 | publish/review | data sheet, next test |

For beginners, do not batch-generate 30 full drafts before testing. Publish and learn from small batches.

## 30-Day Planning Table

Use this format:

| Day | Column | Topic | Title Seed | Reader Pain | Hook | Material Needed | Risk | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Status values:

- `idea`
- `briefed`
- `drafted`
- `checked`
- `published`
- `reviewed`

## Topic Pool CSV Fields

Use these fields when the user asks for a spreadsheet-ready topic pool:

```csv
id,column,niche,target_reader,topic,title_seed,reader_pain,conflict,benchmark_title,material_needed,risk_level,status,next_action
```

Recommended field meanings:

- `column`: recurring栏目, such as 儿女边界篇 or 降价捡漏篇
- `reader_pain`: why the reader cares
- `conflict`: the anomaly or contradiction
- `benchmark_title`: title pattern to study, not copy
- `material_needed`: facts, scenes, prices, sources, reader comments
- `next_action`: research, outline, draft, check, publish, review

## Daily Publishing SOP

### Before Writing

1. Pick one column.
2. Pick one reader pain.
3. Find or reference one benchmark pattern.
4. Write the brief.
5. Check source needs if facts are unstable.

### Writing

1. Generate title pool.
2. Select one title and one backup.
3. Draft outline.
4. Draft article.
5. Rewrite opening and ending.

### Before Publishing

1. Run quality gate.
2. Verify facts, prices, names, and sensitive claims.
3. Check title-body consistency.
4. Check mobile readability.
5. Save final title, publish time, and article link/data placeholder.

### After Publishing

1. Record data after 24h and 72h.
2. Extract comment keywords.
3. Decide next action: adjacent topic, title rewrite, structure change, or pause column.

## Batch Guardrails

- Do not make all titles share the same phrase.
- Do not repeat the same opening scene across articles.
- Do not batch current digital product articles without source checks.
- Do not publish several high-risk topics back-to-back.
- Do not scale a column until at least 3-5 articles show promising data.
- Keep one "learning note" for every published article.

## Batch Output Format

```markdown
**账号定位**
...

**栏目设计**
...

**30天选题表**
| Day | Column | Topic | Title Seed | Reader Pain | Hook | Material Needed | Risk | Status |

**本周优先写**
1. ...

**今日文章包**
选题：
标题：
大纲：
正文：
发布检查：

**复盘字段**
...
```

