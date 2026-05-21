# Templates

## Table of Contents

- Article Package
- Delivery Modes
- Prompt Templates
- Beginner Fixed Output
- Universal Structures
- Niche Structures
- Rewrite Commands

## Article Package

Use this when delivering a complete result:

```markdown
**选题判断**
读者是谁：
为什么会点：
爆点：
风险：

**标题备选**
直接型：
反差型：
情绪型：
实用型：

**文章大纲**
1. 开头：
2. 第一部分：
3. 第二部分：
4. 第三部分：
5. 结尾：

**正文**
...

**发布前检查**
...
```

## Delivery Modes

Use these modes when the user asks for "快速模式", "深度模式", "一键交付", "直接给我成稿", or similar wording.

### 快速模式

Use when the user wants speed or only gives a simple topic.

```markdown
**3个选题**
1. ...
2. ...
3. ...

**10个标题**
1. ...

**推荐标题**
...

**大纲**
1. ...

**正文**
...

**发布检查**
- ...
```

Rules:

- Do not over-teach.
- Make reasonable assumptions and label them.
- For digital/current topics, use placeholders for unverified prices/specs and add `待核验信息`.

### 深度模式

Use when the user wants a full system, account setup, repeatable workflow, or higher-quality output.

```markdown
**账号/读者定位**
...

**对标拆解**
...

**选题判断**
...

**事实/来源核验**
...

**写作Brief**
...

**标题池**
...

**推荐标题**
...

**文章大纲**
...

**正文**
...

**改稿说明**
...

**发布前检查**
...

**发布后复盘表**
...

**下一篇选题**
...
```

Rules:

- Load account profile, column library, source check, and review references when relevant.
- Explain why the chosen title and structure fit the reader.
- Include one next test after publishing.

## Beginner Fixed Output

When the user is a beginner, deliver in this fixed order unless they ask otherwise:

1. `选题判断`: decide whether the topic is worth writing.
2. `写作Brief`: lock reader, niche, conflict, article type, and risk.
3. `标题备选`: provide 8-12 options, grouped by angle.
4. `推荐标题`: pick 1-2 and explain why.
5. `文章大纲`: write 5-6 sections.
6. `正文`: draft in short mobile paragraphs.
7. `发布前检查`: quality, factuality, compliance, readability.
8. `下一步怎么做`: 2-3 actions the user can take immediately.

Default brief fields:

```markdown
读者：
赛道：
细分方向：
选题一句话：
异常/冲突：
文章类型：
核心观点：
素材来源：
对标结构：
风险等级：
```

If the user only provides a niche, produce:

- 10 topic ideas
- 5 title seeds
- one recommended first article
- one benchmark collection table

Benchmark collection table:

| 标题 | 账号/来源 | 发布时间 | 阅读信号 | 标题钩子 | 正文结构 | 可借鉴点 | 风险 |
| --- | --- | --- | --- | --- | --- | --- | --- |

## Prompt Templates

Benchmark extraction:

```text
请把下面这篇公众号文章/标题当作对标材料，只拆结构，不复制表达。
输出：标题钩子、读者情绪、开头方式、正文结构、可复用角度、风险点、可以改写的新选题。
材料：
{{benchmark}}
```

Topic expansion:

```text
我做的公众号赛道是 {{niche}}，目标读者是 {{reader}}。
请给我 20 个适合新手写的公众号爆文选题。
要求：每个选题包含标题雏形、读者为什么会点、异常/冲突、风险等级、建议文章结构。
```

Draft generation:

```text
请根据下面 brief 写一篇微信公众号文章。
要求：中文口语化，短句短段，开头快，标题和正文一致，不编造事实，不复制对标内容。
字数：{{length}}。
brief:
{{brief}}
```

Humanization rewrite:

```text
请把下面文章改得更像真人公众号作者写的。
重点：减少模板感，增加具体场景，压短长句，删除空话，保留核心观点，不增加未提供的事实。
文章：
{{draft}}
```

## Universal Structures

### Story Conflict

Use for 情感, 职场, 家庭, 小众职业.

1. concrete scene or quote
2. contradiction: what looked normal, what went wrong
3. background: why this happens often
4. analysis: 3 reasons or 3 lessons
5. turn: what most people ignore
6. ending: reader self-reflection or gentle discussion question

### Hot Topic Explanation

Use for low-risk current topics with sources.

1. conclusion-first summary
2. what happened, only with verified facts
3. why readers care
4. deeper context or pattern
5. what ordinary people can learn
6. neutral ending

### Opinion Essay

Use when the topic is not news-dependent.

1. strong claim
2. common misconception
3. example or observation
4. three-part reasoning
5. counterpoint
6. final takeaway

### List/Practical Guide

Use for food, lifestyle, workplace, learning.

1. direct benefit
2. quick credibility/context
3. 5-7 points, each with concrete detail
4. common mistakes
5. easy action step

## Niche Structures

### Workplace

Angles: layoffs, salary, promotion, manager behavior, workplace boundaries, job search.

Safe structure:

1. one workplace scene
2. hidden rule or conflict
3. why employees feel this way
4. what can be learned
5. practical but non-legal/non-financial suggestions

Avoid naming real companies unless sourced and necessary.

### Drama Review

Angles: character reversal, plot controversy, hidden detail, actor performance, social issue reflected by the drama.

Structure:

1. most controversial scene
2. why viewers reacted
3. character motivation
4. screenwriting detail
5. broader human issue
6. spoiler warning when needed

### History

Angles:人物命运, decision moments, misunderstood events, contrast between reputation and reality.

Structure:

1. surprising historical question
2. basic context
3. key turning point
4. three causes or consequences
5. modern reflection

Avoid unsupported野史 as fact. Mark uncertainty clearly.

### Emotional / Family

Angles: marriage boundaries, adult children and parents, in-law conflict, loneliness, money and relationships.

Structure:

1. emotionally specific scene
2. conflict escalation
3. reader recognition
4. deeper reason
5. gentle advice without moralizing

Avoid misogyny, humiliation, explicit sex, minors, and private details.

### Food / Local Life

Angles: local specialty, seasonal food, family memory, city guide, cheap but good restaurant patterns.

Structure:

1. sensory opening
2. origin or local context
3. how to eat/cook/choose
4. common mistakes
5. memory or local identity ending

## Rewrite Commands

Use these as internal operations:

- "压缩开头": remove throat-clearing and enter the conflict earlier.
- "增强画面": replace abstract claims with a concrete scene.
- "降低风险": remove named accusations, unsupported claims, sensitive words, and private details.
- "提高完读": move the strongest section earlier, add transitions, trim repetition.
- "标题一致": ensure the title promise is fulfilled in the first third of the article.
