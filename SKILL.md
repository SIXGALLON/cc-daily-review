---
name: cc-daily-review
description: 每日 Claude Code 使用复盘。扫描今日 session，提炼做了什么、踩了什么坑、学了什么概念。检测追问链识别知识缺口，补基础认知。
---

# CC Daily Review

每日收工时用，5 分钟完成复盘。

核心原则：**每条结论带原因，让 3 个月后的自己看得懂；控制在 3 行内。当某个话题产生 3+ 轮追问，说明触及知识缺口，不只是记录答案，要补一段基础认知。**

## 触发

用户说"复盘今天""daily review""今日总结"等。

## 流程

### 1. 扫描今日 Session

```bash
find ~/.claude/projects/<your-project> -name "*.jsonl" -mtime -1
```

**只扫用户消息**（前 15 条/ session），不看工具调用和系统消息。

同时注意：**同一个话题出现 3+ 轮追问的，标记为知识缺口**。

### 2. 抽取今日 Claude Tips

从 `tips.json` 随机抽取 3-5 条技巧：

```bash
python3 -c "
import json, random
with open('tips.json') as f:
    tips = json.load(f)['tips']
selected = random.sample(tips, min(5, len(tips)))
for t in selected:
    print(f\"- [{t['category']}] {t['text']}\")
"
```

**抽取规则：**
- 每天随机 3-5 条，优先选不同 category 的
- 与前一天重复超过 2 条时重新抽取
- 当前总共 60 条技巧，可覆盖 12-20 天不重样

### 3. 生成结构化笔记

```markdown
# CC Daily YYYY-MM-DD

## Done
- 领域：做了什么 + 关键产出

## Pitfalls
- 问题 → 正确做法 + 原因

## Learned
- 概念 + 原理/因果关系

## Claude Tips
- 技巧标题：一句话说明 + 应用场景

## 基础补全
- 知识领域：今天暴露的底层认知缺口 + 主流方案/原理简述（3-5 行）

## Todo
- [ ] 行动项

---

## QA 追踪
按主题分组，每个 Q 后面紧跟 A，形成追问链
```

**各区块规则：**
- **Done**：按领域归类（飞书/API/文档/代码/其他），一条一句话
- **Pitfalls**：说清"为什么这是问题"
- **Learned**：说清"为什么是这样"，不只是结论
- **Claude Tips**：今日随机抽取的 3-5 条 Claude Code 使用技巧，按 category 分组。保留 category 标签方便搜索
- **基础补全**：识别方法——同一个话题今天问了 3 轮以上、或问题本身暴露了底层常识缺失（如不懂 shell 环境模型、不懂开发者常规方案）。**不只是记录，要主动补充这领域的基础认知和主流做法**，让下次遇到同类问题能自己判断，不用再追问
- **QA 追踪**：按"API key 安全""飞书操作""CC 基本操作"等主题分组，保留追问链，方便回溯认知路径

### 4. 追加到成长记录

输出到 `~/Desktop/cc-daily/YYYY-MM-DD.md`。如果文件已存在，更新和合并而非覆盖。

## 附加能力

- **本周汇总**：用户说"本周汇总"时，聚合本周所有 daily 文件的 Done/Pitfalls/Learned → `weekly-YYYY-WW.md`
- **概念索引**：用户说"概念索引"时，扫描所有 daily 文件中"基础补全"和"Learned"区块 → `concepts.md`
- **坑重复检测**：扫描历史 daily 中相同 Pitfall 出现次数，3 次以上主动提醒
- **技巧库刷新**：用户说"刷新技巧库"时，用 WebFetch 抓取 docs.anthropic.com/en/docs/claude-code 的最新页面内容，提取新技巧补充到 tips.json（去重）

---

## 延伸 Ideas

| 功能 | 说明 |
|------|------|
| Session 标签 | 自动给 session 打标签（飞书/API/文档/代码） |
| Token 消耗估算 | 基于 session 文件大小粗略估算 |
| 成果时间线 | 每日 Done 聚合为时间线视图 |
| 自动 Commit | daily 完成后 git commit |
