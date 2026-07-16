# CC Daily Review

> Claude Code 每日使用复盘 Skill — 5 分钟完成高质量复盘，让每一天的编码都有迹可循。

## 这个 Skill 解决什么问题？

Claude Code 用久了，会有一个隐性问题：**你能感觉到自己越来越会用，但你很难说清楚自己到底学到了什么。** 每次 session 产生的大量对话记录是散落的，没有人会去翻一个月前的对话。

这个 Skill 把"积累"变成自动化流程——每天收工时花 5 分钟，由 AI 驱动的复盘流程帮你提炼：

- **Done** — 今天做了什么，按领域归类
- **Pitfalls** — 踩了什么坑，为什么是坑，正确做法是什么
- **Learned** — 学到了什么新概念，原理是什么
- **Claude Tips** — 每天随机推送 3-5 条你没见过的 Claude Code 技巧（内置 60 条技巧库）
- **基础补全** — 检测到 3+ 轮追问的话题，自动识别知识缺口并补充底层认知

## 核心设计

### 1. 技巧随机推送，不重复
内置 60 条 Claude Code 技巧，按 category（快捷键、CLAUDE.md、配置、工作流、Agent）分类。每天随机抽 3-5 条，与前一天重复超过 2 条自动重抽。覆盖 12-20 天不重样。

### 2. 追问链检测 → 知识缺口
同一个话题产生 3+ 轮追问时，不只是记录答案，而是补一段该领域的基础认知。比如你不懂 shell 环境模型，下次遇到同类问题能自己判断。

### 3. 长期可回溯
- **本周汇总**：聚合本周所有 daily 文件 → `weekly-YYYY-WW.md`
- **概念索引**：扫描所有"基础补全"和"Learned"区块 → `concepts.md`
- **坑重复检测**：同一 Pitfall 出现 3 次以上主动提醒
- **技巧库刷新**：自动抓取 Claude Code 最新文档补充技巧

## 安装

将整个目录复制到 `~/.claude/skills/cc-daily-review/`，然后在 Claude Code 中说"复盘今天"即可触发。

```bash
cp -r . ~/.claude/skills/cc-daily-review/
```

## 使用

```
复盘今天
本周汇总
概念索引
刷新技巧库
```

## 文件结构

```
cc-daily-review/
├── SKILL.md    # Skill 定义与工作流
└── tips.json   # 60 条 Claude Code 技巧库
```
