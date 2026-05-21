# Quality Gate

## Table of Contents

- Purpose
- Gate Decision
- Universal Gate
- 50+ Women Gate
- Digital Buying Guide Gate
- Output Format

## Purpose

Use this file before final delivery, publication, or when the user asks "能不能发", "帮我检查", "发布前把关", or "质量门禁".

The gate must be strict. If a critical item fails, say what must be fixed before publishing.

## Gate Decision

Use three statuses:

- `PASS`: publishable after minor human proofread
- `REVISE`: usable, but revise specified issues first
- `BLOCK`: do not publish until critical facts or risks are fixed

Critical blockers:

- invented or unverified current facts presented as true
- fake quotes, fake reader letters, fake data, fake prices
- medical/legal/financial advice framed as authority
- privacy exposure or direct accusations without proof
- title promise not supported by the body
- digital article missing product version or price source

## Universal Gate

Score each item 0-2:

| Item | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Reader | unclear | broad | specific |
| Title | generic/misleading | usable | clear and clickable |
| Opening | slow/abstract | acceptable | enters conflict fast |
| Structure | scattered | mostly clear | clean flow |
| Detail | empty | some detail | concrete and useful |
| Originality | close to benchmark | partly distinct | distinct angle and wording |
| Risk | unsafe | needs caution | safe enough |
| Mobile readability | dense | acceptable | short paragraphs |
| Ending | abrupt | okay | closes loop |
| Next action | missing | vague | concrete |

Interpretation:

- 17-20: PASS if no blocker
- 13-16: REVISE
- 0-12: REVISE or BLOCK depending on risk

## 50+ Women Gate

Check:

- Does it respect the reader instead of lecturing her?
- Does it avoid demonizing children, daughters-in-law, husbands, or older women?
- Does it use scenes that feel familiar to 50+ women?
- Does it avoid extreme claims like "儿女都靠不住"?
- Does it give a gentle way forward, not only emotional release?
- Does it avoid medical, legal, or investment advice?

If the article is too harsh, soften:

- from `必须` to `可以`
- from `不要再管` to `有分寸地退出`
- from `靠不住` to `不能把全部日子都押在别人身上`

## Digital Buying Guide Gate

Check:

- product model and version are clear
- current price has a source and timestamp or is marked as placeholder
- coupon/subsidy/platform price is not called official price
- specs match the named version
- shortcoming is included before verdict
- recommendation says who should buy and who should skip
- no unsupported `全网最低`, `历史最低`, `销量第一`, `好评率99%`
- no fake hands-on claims
- price-sensitive claims use uncertainty language

If price/spec facts are missing, status must be `BLOCK` or `REVISE`, not `PASS`.

## Output Format

```markdown
**门禁结论**
状态：PASS / REVISE / BLOCK
理由：

**评分**
读者：
标题：
开头：
结构：
细节：
原创：
风险：
可读性：
结尾：
下一步：
总分：

**必须修改**
1. ...

**建议优化**
1. ...

**可替换标题/开头**
...

**发布前最后检查**
- ...
```

