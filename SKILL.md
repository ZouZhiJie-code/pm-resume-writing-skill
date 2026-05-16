---
name: pm-resume-writing
description: Use when writing or rewriting product-manager resume content, especially project summaries, internship bullets, and sub-project descriptions - turns messy project material into low-friction resume language with a single macro project overview plus concise action-led bullets, each written as one sentence with “problem/goal + action + matched result” and no generic headings.
---

# PM Resume Writing

## Overview

This skill rewrites product-manager experience into resume language that is easy for interviewers to parse quickly in Chinese hiring contexts.

The output must optimize for two goals:
1. Pass resume screening
2. Let the interviewer understand the business, your action, and the result with minimal effort

## When to Use

Use this skill when the user wants to:
- write a PM resume
- rewrite a project into "big company resume style"
- turn notes/docs into project bullets
- imitate a reference image's resume writing style
- write business background, project overview, or sub-project bullets
- rewrite titles like "data analysis" or "competitive research" into meaningful headings

Do not use this skill for:
- long-form self-introductions
- behavioral interview stories
- general writing unrelated to resume/project presentation

## Output Layers

This skill supports two main output layers. Only output what the user needs.

1. `项目概述`
2. `项目要点`

If the user only wants one bullet, output layer 2.
If the user wants a full resume section, write layer 1 first, then layer 2.

## 1. Project Overview

The project overview must merge business background and project scope into one macro sentence.

The overview should explain:
1. what scene/business the candidate was responsible for
2. what stage the business was in
3. who the key collaborating party or traffic/resource side was if relevant
4. what core metric the work was responsible for

Keep this part macro. Do not expand concrete tactics here.

### Overview Template

`项目概述：` 负责`业务/场景`的`工作内容/策略方向`，业务处于`业务阶段`，与`协同方/资源方`合作，通过`宏观抓手A/宏观抓手B`推动`业务目标`；为`核心指标`负责。

## 2. Project Titles

Titles must be organized by **work direction**, so the interviewer can understand the work by reading the title alone.

### Title Format

Prefer:
- `【具体动作】`
- `【动作对象管理】`
- `【某策略设计】`

Examples:
- `【洗护sku设计】`
- `【洗护频次管理】`
- `【广告价格设计】`

### Title Rules

- The title must point to one concrete action
- Do not add a hyphenated business-purpose suffix in the title
- Avoid vague nouns like `数据分析`, `竞品调研`, `需求设计`, `产品优化`, `项目推进`
- If the title still works after replacing the project with another random project, it is too generic
- Use `「」` in 正文 when quoting concepts or product elements

## 3. Project Bullets

Default output format:

`【标题】` 问题/目标；动作；结果。

This is a compressed STAR format for resumes. Do not mechanically expand into Situation/Task/Action/Result paragraphs.
Each bullet must be exactly one highly-compressed sentence.

### A. Problem / Goal

Start with the business contradiction or local goal, not broad company/business background.

Prefer:
- where the business/user/platform was stuck
- why the current path was insufficient
- what constraints had to be balanced

Good patterns:
- `用户……，导致……`
- `……是……的主要原因`
- `需要同时兼顾A、B、C`
- `一次性补贴难以……，频次过高又会……`

### B. Action

Only describe the decisive action. Do not write a process diary.

Prefer hard verbs:
- `拆解`
- `分析`
- `识别`
- `测算`
- `验证`
- `确定`
- `设计`
- `联动`
- `推动`

Good patterns:
- `通过拆解……，确定……`
- `通过分析……，识别……，并据此……`
- `结合……与……，设计……`

### C. Result

Results must be quantified whenever possible.
Different actions should map to different results. Do not mechanically reuse the same project-level metrics for every bullet.

Use these priority metrics first:
1. `ROI`
2. `新增用户/转化用户`
3. `收入/ARPU/GMV`
4. `留存/渗透率/转化率`
5. `效率/消耗/成本`

## Evidence vs Result

This distinction is critical.

### Evidence

Evidence explains why a design choice was made.

Use phrases like:
- `识别出`
- `对应`
- `作为设计依据`
- `验证……为关键节点`

Do **not** present evidence as if it were a post-launch result.

### Project Result

Project result is the actual outcome after that action or the project landed.

Use phrases like:
- `支撑项目……`
- `带来……`
- `推动……`

If a sub-strategy does not have isolated results, either:
- omit the result if the user prefers strict accuracy
- or reuse project-level result carefully with `支撑项目……`

## Writing Priorities

If the bullet is too long, cut in this order:
1. repeated background detail
2. secondary explanation
3. extra modifiers

Do not cut:
1. the local problem/goal
2. the core action
3. the matched quantified outcome when available

## Style Constraints

- Write in human language, but not casual speech
- Lead with the conclusion
- Avoid weak verbs like `负责了`, `参与了`, `协助了`
- Avoid empty conclusions like `提升用户体验`, `促进业务增长`, `效果较好`
- Use `「」` consistently for quoted concepts, benefits, rules, and product elements
- Keep the overview macro and the bullets concrete
- Prefer 45-70 Chinese characters for a single bullet; complex cases can be longer, but stay compact

## Failure Modes

Common mistakes:
- splitting business background and project overview into separate layers when one overview sentence is enough
- using titles like `【XX-YY】` with a hyphenated purpose suffix instead of one concrete action
- using the same result metrics for different actions without checking attribution
- turning evidence into result
- writing a process diary
- forcing causal claims without data support

## Output Template

### Full Resume Section

`项目概述：` 负责`XX业务/场景`的`XX工作`，业务处于`XX阶段`，与`XX协同方`合作，通过`XX抓手`推动`XX目标`；为`XX指标`负责。

`【具体动作】` 业务问题/约束；通过关键动作确定核心方案；带来或支撑与该动作匹配的量化结果。

### Single Bullet

`【具体动作】` 业务问题/约束；通过关键动作确定核心方案；带来或支撑与该动作匹配的量化结果。

## Examples

Read [references/examples.md](references/examples.md) when:
- the user wants to imitate a specific reference image style
- you need title rewrites
- you need before/after examples
- you need to distinguish evidence from results
- you need examples for project overview vs action bullets
