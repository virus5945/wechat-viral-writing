# WeChat Viral Writing Skill

一个面向小白的微信公众号爆文写作 Agent Skill。

它不是简单的“AI 写文章提示词”，而是一套从账号定位、选题、对标拆解、标题、大纲、正文、发布前检查、数据复盘到批量运营的公众号写作工作流。

## 适合谁

- 想从 0 开始写公众号爆文的新手
- 想稳定产出公众号文章的个人号运营者
- 想做 `50+女性后半生`、中老年女性情感生活内容的人
- 想写数码导购、手机降价、旧旗舰、购机指南类文章的人
- 想把公众号写作流程沉淀成可复用 AI 工作流的人

## 核心能力

- 公众号选题判断
- 爆款标题生成与评分
- 对标文章结构拆解
- 小白固定成稿流程
- 50+ 女性后半生赛道案例
- 数码消费决策 / 科技阿维式导购案例
- 差标题、差开头、差稿改写
- 账号人设与长期文风配置
- 7 天 / 30 天栏目化选题规划
- 发布前质量门禁
- 阅读数据复盘与下一篇选题建议
- 数码价格、参数、库存、补贴等事实核验流程

## 快速使用

把本目录放到 Codex skills 目录中：

```text
~/.codex/skills/wechat-viral-writing
```

Windows 示例：

```text
C:\Users\<你的用户名>\.codex\skills\wechat-viral-writing
```

然后在 Codex 中调用：

```text
Use $wechat-viral-writing 帮我写一篇给50岁以后女人看的公众号文章，主题是少管儿女，多为自己活。
```

或者：

```text
Use $wechat-viral-writing 写一篇科技阿维式手机降价导购，主题是旧旗舰降到中端价，值不值得买。
```

## 在 Claude Code / OpenClaw / Hermes 中调用

这个 skill 采用通用的 Agent Skills 目录结构：

```text
wechat-viral-writing/
├── SKILL.md
└── references/
```

所以除了 Codex，也可以放到支持 `SKILL.md` 的 Agent/CLI 中使用。安装时请复制整个 `wechat-viral-writing` 文件夹，不要只复制 `SKILL.md`，否则 `references/` 里的模板、案例和质量门禁无法被加载。

### Claude Code

Claude Code 支持个人 skills 和项目 skills：

```text
~/.claude/skills/wechat-viral-writing
```

或项目内：

```text
<your-project>/.claude/skills/wechat-viral-writing
```

macOS / Linux：

```bash
mkdir -p ~/.claude/skills
cp -R wechat-viral-writing ~/.claude/skills/
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force ".\wechat-viral-writing" "$HOME\.claude\skills\wechat-viral-writing"
```

调用方式：

```text
/wechat-viral-writing 快速模式，写一篇给50岁以后女人看的公众号文章，主题是少管儿女，多为自己活。
```

也可以自然语言触发：

```text
帮我写一篇科技阿维式手机降价导购，主题是旧旗舰降到中端价，值不值得买。
```

参考文档：[Claude Code Skills](https://code.claude.com/docs/en/skills)

### OpenClaw

OpenClaw 支持多种 skills 位置。常见选择：

```text
<workspace>/skills/wechat-viral-writing
<workspace>/.agents/skills/wechat-viral-writing
~/.agents/skills/wechat-viral-writing
~/.openclaw/skills/wechat-viral-writing
```

如果只给当前 workspace 使用，推荐放到：

```text
<workspace>/skills/wechat-viral-writing
```

macOS / Linux：

```bash
mkdir -p ./skills
cp -R wechat-viral-writing ./skills/
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force ".\skills" | Out-Null
Copy-Item -Recurse -Force ".\wechat-viral-writing" ".\skills\wechat-viral-writing"
```

调用方式：

```text
/wechat-viral-writing 深度模式，帮我搭一个50+女性后半生公众号账号，并给我30天选题计划。
```

如果你的 OpenClaw agent 配置了 skills allowlist，需要把 `wechat-viral-writing` 加入对应 agent 的 skills 列表。

参考文档：[OpenClaw Skills](https://docs.openclaw.ai/tools/skills)

### Hermes Agent

Hermes Agent 的自定义 skills 通常放在：

```text
~/.hermes/skills/wechat-viral-writing
```

macOS / Linux：

```bash
mkdir -p ~/.hermes/skills
cp -R wechat-viral-writing ~/.hermes/skills/
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME\.hermes\skills" | Out-Null
Copy-Item -Recurse -Force ".\wechat-viral-writing" "$HOME\.hermes\skills\wechat-viral-writing"
```

调用方式：

```text
使用 wechat-viral-writing，帮我把这个标题改爆一点：女人后半生要对自己好一点。
```

如果你的 Hermes 环境支持 slash skill，也可以尝试：

```text
/wechat-viral-writing 复盘这篇文章：阅读8000，完读率18%，推荐占比70%，评论都在说儿女不理解。下一篇怎么写？
```

参考文档：[Create Hermes Skills](https://hermes-agent.ai/how-to/create-hermes-skills)

### 通用兜底调用

如果某个 Agent 不支持自动扫描 skills 目录，可以把下面这段作为系统提示或任务上下文：

```text
请使用本目录中的 wechat-viral-writing/SKILL.md 作为工作流说明。
当需要细分模板时，按 SKILL.md 的 Reference Files 说明读取 references/ 下的对应文件。
不要只自由发挥；必须按照 skill 的选题、标题、大纲、正文、质量门禁、复盘流程执行。
```

## 推荐调用方式

### 快速模式

适合只想马上拿到一篇文章：

```text
Use $wechat-viral-writing 快速模式，写一篇50+女性后半生公众号文章，主题是女人后半生要为自己活。
```

输出内容包括：

- 3 个选题
- 10 个标题
- 推荐标题
- 文章大纲
- 正文
- 发布检查

### 深度模式

适合搭建账号或长期运营：

```text
Use $wechat-viral-writing 深度模式，帮我搭一个50+女性后半生公众号账号，并给我30天选题计划。
```

输出内容包括：

- 账号定位
- 读者画像
- 栏目设计
- 对标拆解
- 标题池
- 文章结构
- 发布前质量门禁
- 发布后复盘表

### 改稿模式

适合把普通稿子改得更像公众号爆文：

```text
Use $wechat-viral-writing 帮我把这个标题改爆一点：女人后半生要对自己好一点。
```

### 复盘模式

适合根据数据决定下一篇怎么写：

```text
Use $wechat-viral-writing 复盘这篇文章：阅读8000，完读率18%，推荐占比70%，评论都在说儿女不理解。下一篇怎么写？
```

## 目录结构

```text
wechat-viral-writing/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── account-profile.md
    ├── batch-workflow.md
    ├── column-library.md
    ├── data-review.md
    ├── evaluation.md
    ├── examples.md
    ├── niche-cases.md
    ├── novice-workflow.md
    ├── quality-gate.md
    ├── rewrite-clinic.md
    ├── source-check.md
    ├── style-samples.md
    ├── templates.md
    └── title-and-review.md
```

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `SKILL.md` | Skill 入口文件，定义触发词、核心流程和引用导航 |
| `account-profile.md` | 账号定位、人设、文风、禁用表达 |
| `batch-workflow.md` | 7 天 / 30 天批量生产与日更 SOP |
| `column-library.md` | 50+ 女性和数码导购栏目化选题库 |
| `data-review.md` | 阅读数据复盘和下一篇选题判断 |
| `evaluation.md` | Skill 测试任务和评分标准 |
| `examples.md` | 完整成稿示例 |
| `niche-cases.md` | 细分赛道案例 |
| `novice-workflow.md` | 新手从 0 到 1 工作流 |
| `quality-gate.md` | 发布前质量门禁 |
| `rewrite-clinic.md` | 差稿改爆文流程 |
| `source-check.md` | 数码、平台规则、敏感事实核验流程 |
| `style-samples.md` | 文风提取与种子文风 |
| `templates.md` | 快速模式、深度模式和通用输出模板 |
| `title-and-review.md` | 标题公式、评分和风控清单 |

## 重点赛道

### 50+ 女性后半生

定位：

```text
写给50岁以后女人的后半生。聊儿女、婆媳、婚姻、养老、钱和自我活法。
前半生为家，后半生也要为自己。
```

适合栏目：

- 儿女边界篇
- 婚姻后半场篇
- 婆媳关系篇
- 养老钱篇
- 独处自我篇

### 数码消费决策

定位：

```text
站在普通消费者角度，写手机和数码产品值不值得买。
像价格观察员和购机助手，而不是参数表复读机。
```

适合栏目：

- 降价捡漏篇
- 旧旗舰篇
- 预算推荐篇
- 避坑篇
- 父母换机篇

## 质量门禁

这个 skill 内置发布前质量门禁，会给文章判断：

```text
PASS / REVISE / BLOCK
```

其中数码导购类文章如果缺少以下信息，会被要求补充或阻断发布：

- 产品型号
- 具体版本
- 当前价格来源
- 补贴 / 券 / 活动条件
- 库存状态
- 官方参数
- 短板说明

## 注意事项

- 不承诺 10w+、固定收益或平台推荐。
- 不鼓励刷量、诱导广告点击、搬运抄袭或规避平台审核。
- 对数码价格、参数、库存、补贴等实时信息，需要发布前核验。
- 对医疗、法律、金融、政策、事故、明星争议等敏感内容，需要谨慎处理并核验来源。
- 对标文章只能拆结构和角度，不能复制段落、故事和独特表达。

## License

私有付费授权。

本项目不采用开源许可证。未经作者或权利方明确书面授权，任何个人或组织不得复制、分发、转售、公开发布、二次打包、改编、商用或用于训练/构建同类付费产品。

如需使用、部署、二次开发或商业合作，请先获得付费授权。
