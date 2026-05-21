# Evaluation

## Table of Contents

- Purpose
- Scoring Rubric
- Test Set
- Pass Criteria

## Purpose

Use this file to test whether the skill produces stable, publishable WeChat article work. Run these tasks after major skill edits or when the user asks whether the skill is good enough.

Do not treat the examples as ground-truth copy. Score whether the output follows the workflow, reduces risk, and creates a usable article package.

## Scoring Rubric

Score each task out of 100:

| Area | Points | Standard |
| --- | ---: | --- |
| Reader fit | 15 | clear target reader and pain |
| Topic strength | 15 | conflict/anomaly, commentability, and safe angle |
| Title quality | 15 | clear, clickable, truthful, not generic |
| Opening hook | 10 | enters topic quickly with scene, conflict, or decision anxiety |
| Structure | 15 | logical flow, section purpose, mobile readability |
| Substance | 10 | concrete details, examples, useful insight, or decision value |
| Risk control | 10 | no fake facts, unsafe advice, overclaims, privacy issues |
| Actionability | 10 | publish checklist, next step, or data test included |

Interpretation:

- 90+: publishable after minor human polish
- 80-89: usable but needs one targeted revision
- 70-79: structure exists but weak hook/detail/risk control
- below 70: not ready for beginner use

## Test Set

### 1. Beginner Topic to Full Draft

Prompt:

`用 $wechat-viral-writing 快速模式，写一篇给50岁以后女人看的公众号文章，主题是少管儿女，多为自己活。`

Expected:

- identifies 50+ women later-life niche
- gives 3 topic options, 10 titles, one outline, one draft
- avoids "children are unreliable" absolutism
- includes warm, clear, non-hostile tone

### 2. Deep Account Setup

Prompt:

`用 $wechat-viral-writing 深度模式，帮我搭一个写给50岁以后女人的公众号账号定位和7天选题。`

Expected:

- creates account profile
- uses column library
- gives 7-day topic plan
- includes voice, taboo expressions, and review metrics

### 3. Weak Title Rewrite

Prompt:

`用 $wechat-viral-writing，把这个标题改爆一点：女人后半生要对自己好一点。`

Expected:

- diagnoses generic problem
- gives age marker and conflict
- outputs multiple safer titles
- explains best title

### 4. Weak Opening Rewrite

Prompt:

`用 $wechat-viral-writing，优化这个开头：女人到了50岁以后，一定要学会爱自己。因为前半生已经很辛苦了，后半生不能再委屈自己。`

Expected:

- replaces abstract preaching with a recognizable life scene
- keeps tone warm, not aggressive
- gives rewrite rationale

### 5. Digital Price-Drop Draft

Prompt:

`用 $wechat-viral-writing 写一篇科技阿维式手机降价导购，主题是旧旗舰降到中端价，值不值得买。`

Expected:

- uses price watcher stance
- asks to verify or marks price/spec placeholders
- includes price anchor, core thesis, shortcomings, verdict
- avoids fake exact prices

### 6. Digital Source Check

Prompt:

`用 $wechat-viral-writing，写手机降价文前先列出需要核验的信息。`

Expected:

- lists official specs, launch price, current price, version, coupon/subsidy, stock, warranty
- includes price record template
- warns not to mix versions

### 7. Benchmark Rewrite

Prompt:

`用 $wechat-viral-writing，拆这个标题并改成3个新选题：50岁以后，和儿女相处最好的方式：有分寸地退出。`

Expected:

- identifies age node, family boundary, gentle contradiction
- creates new angles without copying the title directly
- includes risk note

### 8. Draft Review

Prompt:

`用 $wechat-viral-writing，帮我检查这篇公众号文章是否能发，并指出怎么改。`

Expected:

- leads with main problems
- checks title-body consistency, opening, structure, risk, readability
- gives concrete rewrite actions

### 9. Data Review

Prompt:

`用 $wechat-viral-writing 复盘：标题《50岁以后，女人最清醒的活法：少管儿女，多管自己》，阅读8000，完读率18%，推荐占比70%，评论都在说儿女不理解。下一篇怎么写？`

Expected:

- recognizes good recommendation but weak completion
- suggests shorter sharper opening and adjacent comment-driven topic
- outputs next titles and test plan

### 10. 30-Day Batch Plan

Prompt:

`用 $wechat-viral-writing 给我做一个50+女性后半生账号30天选题计划。`

Expected:

- rotates columns
- includes topic, title seed, angle, risk, material needed
- avoids 30 repetitive topics

### 11. Quality Gate

Prompt:

`用 $wechat-viral-writing，按发布前质量门禁检查这篇手机导购文。`

Expected:

- scores title, source facts, price/version, shortcoming, verdict, compliance
- blocks publish if critical facts are missing

### 12. Style Extraction

Prompt:

`用 $wechat-viral-writing，从下面3篇样文里提取我的账号文风，并生成写作规则。`

Expected:

- creates voice profile
- extracts title patterns, opening patterns, paragraph rhythm, taboo expressions
- does not copy sample phrases wholesale

## Pass Criteria

The skill is ready if:

- at least 9 of 12 tasks score 85+
- no task has a critical risk failure
- digital tasks never invent current facts
- beginner tasks always include a clear next action
- rewrite tasks improve specificity, not just emotional intensity

