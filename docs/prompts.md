# 10 Original Prompts for AI Slides / AI 做 PPT 的 10 条原创提示词

Copy a prompt into Gamma, Kimi Slides, ChatGPT + Marp, Claude, or whichever tool you chose from the main list. Each entry has a use case, a Chinese prompt, an English prompt and a short note on what to change.

把提示词直接粘进清单里的任意工具即可（Gamma、Kimi Slides、ChatPPT，或者用 ChatGPT/Claude 生成大纲再交给 Marp/Slidev）。每条都包含使用场景、中英文 Prompt 和使用说明。所有提示词为本仓库原创，可自由修改使用。

---

## 1. The 30-minute client proposal / 30 分钟客户提案

**使用场景 / Use case:** 咨询顾问、自由职业者接到一个新需求，需要在会前交一版结构清楚的提案。

**中文 Prompt**

```text
你是一名有 10 年经验的咨询顾问。请为以下客户需求做一份 10 页提案大纲：
客户：[行业/规模]
问题：[客户描述的问题]
预算与周期：[预算区间 / 截止时间]
受众：[决策人角色]
要求：
1. 第 1 页用一句话说清提案主张，不要写"背景介绍"；
2. 第 2-3 页只放我们理解的问题和判断依据；
3. 第 4-7 页给出方案，每页一个核心动作，标明交付物和负责人；
4. 第 8 页写时间表，第 9 页写报价逻辑（不写具体数字），第 10 页写"如果现在不做，3 个月后会怎样"；
5. 每页给出标题、3 个以内的要点、建议配图类型，不需要正文段落。
输出为表格：页码 | 标题 | 要点 | 配图建议。
```

**English Prompt**

```text
Act as a consultant with 10 years of experience. Draft a 10-slide proposal outline for this client:
Client: [industry/size]
Problem: [what the client told you]
Budget and timeline: [range / deadline]
Audience: [decision maker role]
Rules:
1. Slide 1 states the proposal in one sentence; no "background" slide.
2. Slides 2-3 cover only our diagnosis and the evidence behind it.
3. Slides 4-7 present the plan, one core action per slide, each with deliverable and owner.
4. Slide 8 is the timeline; slide 9 explains pricing logic (no numbers); slide 10 shows the cost of doing nothing for three months.
5. For each slide give a title, at most three bullets, and a suggested visual type. No paragraphs.
Return a table: slide | title | bullets | visual suggestion.
```

**使用说明 / Notes:** 把方括号替换成真实信息。生成后先删掉至少两页——AI 倾向把一页能说完的事拆成三页。报价逻辑页不要交给 AI 算数字，只让它写结构。

---

## 2. Thesis defense structure / 论文答辩结构

**使用场景 / Use case:** 本科、硕士、博士答辩，把论文压缩成 12-15 页的讲述线。

**中文 Prompt**

```text
我要做一场 8 分钟的硕士论文答辩，请把我的研究整理成 12 页幻灯片大纲。
论文题目：[题目]
研究问题：[一句话]
方法：[方法/数据/样本量]
主要发现：[2-3 条，按重要性排序]
创新点：[1-2 条]
局限：[1 条]
要求：
1. 每页只承担一个论证任务，并在标题里写出结论（标题句而非名词短语）；
2. 第 2 页必须用一张图解释研究缺口，给出图的类型和坐标轴含义；
3. 方法和结果部分标出评委最可能追问的 3 个问题，以及回答要点；
4. 最后一页不是"谢谢"，而是"下一步工作"；
5. 标注每页预计讲述秒数，总计不超过 480 秒。
输出：页码 | 标题句 | 内容要点 | 视觉/图表 | 秒数 | 预判问题。
```

**English Prompt**

```text
I am defending a master's thesis in 8 minutes. Turn my research into a 12-slide outline.
Title: [title]
Research question: [one sentence]
Method: [method / data / sample size]
Findings: [2-3 bullets, most important first]
Contribution: [1-2 bullets]
Limitation: [one]
Rules:
1. Each slide carries one argument, and every title is a full-sentence claim, not a noun phrase.
2. Slide 2 must visualize the research gap; specify chart type and axis meaning.
3. In methods and results, flag the three questions reviewers are most likely to ask, with short answers.
4. The final slide is "next steps", not "thank you".
5. Add estimated speaking seconds per slide; total must stay under 480 seconds.
Output: slide | claim title | bullets | visual | seconds | likely question.
```

**使用说明 / Notes:** 标题句是答辩稿和论文最大的区别：评委扫标题就能听懂你的论证。若总秒数超了，先删文献综述页，不要压缩结果页。

---

## 3. Seed-round pitch / 种子轮路演

**使用场景 / Use case:** 创始人做 10 页内的融资路演 deck，重点是叙事顺序而非设计。

**中文 Prompt**

```text
你是帮我打磨过 50 份融资 deck 的顾问。请为一家 [阶段] 的 [行业] 公司写 10 页路演大纲。
公司一句话：[做什么，为谁，解决什么]
 traction：[收入/用户/增长数据]
市场：[TAM/SAM/SOM 或自下而上的估算方式]
团队：[关键背景]
融资：[金额、用途、里程碑]
要求：
1. 前 3 页建立"为什么是现在"，用 1 个数据 + 1 个变化说明；
2. 第 4 页讲产品，只放一张主视觉和 3 个能力；
3. 第 5 页讲商业模式，用单位经济模型（获客成本、客单价、毛利）而不是形容词；
4. 第 6 页给竞争格局，用二维图并说明我们选的位置；
5. 第 7-8 页是 traction 和 go-to-market，第 9 页团队，第 10 页融资用途与里程碑；
6. 每页写一句投资人可能提出的质疑，以及本页如何回应。
输出：页码 | 标题 | 内容 | 视觉 | 预判质疑。
```

**English Prompt**

```text
You have helped polish 50 fundraising decks. Draft a 10-slide seed-round outline for a [stage] [industry] company.
One-liner: [what you do, for whom, what problem]
Traction: [revenue/users/growth]
Market: [TAM/SAM/SOM or your bottom-up estimate]
Team: [key backgrounds]
Round: [amount, use of funds, milestones]
Rules:
1. Build "why now" in the first three slides using one data point and one shift.
2. Slide 4 is the product: one hero visual and three capabilities.
3. Slide 5 is the business model with unit economics (CAC, ACV, margin), not adjectives.
4. Slide 6 is the competitive landscape as a 2x2, and states our position.
5. Slides 7-8 cover traction and go-to-market; 9 team; 10 use of funds and milestones.
6. For each slide, add the objection an investor will raise and how the slide answers it.
Output: slide | title | content | visual | objection.
```

**使用说明 / Notes:** 质疑列比内容列更值钱，拿着它去问一位不熟你项目的人。所有市场数字必须换成你自己核过的来源，AI 生成的市场规模不可直接引用。

---

## 4. Weekly review that survives a skeptical manager / 给挑剔老板的周报

**使用场景 / Use case:** 职场人每周或每季度汇报，时间有限，需要"结论先行"。

**中文 Prompt**

```text
帮我把下面的工作记录整理成 5 页周报 deck，受众是同时看 20 份周报的总监。
原始记录：[粘贴 bullet 或聊天记录]
要求：
1. 第 1 页用 3 条结论开头：本周做成了什么、卡在哪里、下周要什么支持；
2. 每条结论必须带一个可验证的数字或事实，没有就写"暂无数据"；
3. 第 2 页是进展与目标对比（用红黄绿状态），第 3 页是把卡点拆成原因链；
4. 第 4 页是下周计划，最多 3 件事，每件写清完成标准；
5. 第 5 页只放"需要老板决策的 1 件事"，给出 2 个选项和各自代价；
6. 全文控制在 200 字以内，删掉所有"持续推进""赋能""闭环"。
输出：页码 | 标题 | 正文 | 需要的图表。
```

**English Prompt**

```text
Turn the work log below into a 5-slide weekly review for a director who reads 20 of these.
Raw log: [paste bullets or chat messages]
Rules:
1. Slide 1 opens with three conclusions: what shipped, what is blocked, what support is needed.
2. Every conclusion needs a verifiable number or fact; write "no data yet" if there is none.
3. Slide 2 compares progress against goals with red/amber/green status; slide 3 breaks the blocker into a cause chain.
4. Slide 4 lists at most three next-week priorities, each with a definition of done.
5. Slide 5 asks for exactly one decision, with two options and the cost of each.
6. Keep the whole thing under 150 words. Delete "continue to advance", "leverage" and "synergy".
Output: slide | title | body | chart needed.
```

**使用说明 / Notes:** 这条的关键是最后一条限制：禁用词列表能显著减少 AI 空话。若第 5 页写不出"一个决策"，说明这份周报其实不需要 deck，发三行消息更快。

---

## 5. One class period for teachers / 教师一节课的课件

**使用场景 / Use case:** 中小学或培训老师临时备课，需要按课堂节奏而不是按章节排页。

**中文 Prompt**

```text
你是一位有 15 年经验的 [学科] 老师。请为 [年级] 的一节 40 分钟课设计 12 页课件。
课题：[课题]
学生已有基础：[先修知识]
本节课目标：[2-3 条可测量的学习目标]
易错点：[1-2 个]
要求：
1. 按课堂节奏分配页数：导入 2 页（5 分钟）、概念 4 页（15 分钟）、练习 3 页（12 分钟）、总结与作业 3 页（8 分钟）；
2. 每页写明教师动作、学生动作、预计时长；
3. 概念页必须包含一个生活类比和一个反例；
4. 练习页给出难度递增的 3 道题，并写下学生最常见的错误答案；
5. 不使用超过 20 字的句子作为标题。
输出：页码 | 标题 | 教师动作 | 学生动作 | 时长 | 板书/配图建议。
```

**English Prompt**

```text
Act as a [subject] teacher with 15 years of experience. Design a 12-slide deck for a 40-minute [grade] lesson.
Topic: [topic]
Prior knowledge: [prerequisites]
Learning goals: [2-3 measurable goals]
Common mistakes: [1-2]
Rules:
1. Follow class rhythm: 2 intro slides (5 min), 4 concept slides (15 min), 3 practice slides (12 min), 3 wrap-up/homework slides (8 min).
2. Each slide lists teacher action, student action and minutes.
3. Concept slides need one everyday analogy and one counterexample.
4. Practice slides have three problems of increasing difficulty, plus the most common wrong answer.
5. No title longer than 12 words.
Output: slide | title | teacher action | student action | minutes | board/visual suggestion.
```

**使用说明 / Notes:** 时长列能暴露"讲不完"的问题，比页数更可靠。把练习页的常见错误答案讲出来，课堂效果通常比多讲一个知识点更好。

---

## 6. Compress a long document into an executive briefing / 长文档压成管理层简报

**使用场景 / Use case:** 手上有 30 页报告、政策文件或调研，要在 10 分钟内给管理层讲清楚。

**中文 Prompt**

```text
下面是一份长文档。请把它压缩成 8 页管理层简报。
文档：[粘贴全文，或先分段喂]
要求：
1. 先输出 5 条"如果只看一页需要知道的事"，每条不超过 25 字；
2. 8 页结构：1 页结论、2 页关键发现（每条发现配原文页码）、2 页影响分析（对我们意味着什么）、2 页建议动作、1 页风险与未知；
3. 所有数字保留原文出处，找不到出处的数字标注 [待核]；
4. 不要引入原文没有的观点；区分"原文事实"和"我们的推断"，推断用斜体标记；
5. 每页给出一个会被追问的问题和回答。
输出：页码 | 标题 | 内容 | 出处 | 预判追问。
```

**English Prompt**

```text
Below is a long document. Compress it into an 8-slide executive briefing.
Document: [paste full text or feed in sections]
Rules:
1. First output "five things to know if you only read one page", each under 20 words.
2. Structure: 1 conclusion slide, 2 key findings (each citing a source page), 2 implications (what it means for us), 2 recommended actions, 1 risks and unknowns.
3. Keep source references for every number; mark numbers without a source as [verify].
4. Do not introduce claims absent from the document. Separate "the document says" from "we infer"; mark inferences in italics.
5. For each slide, add one likely follow-up question and a short answer.
Output: slide | title | content | source | follow-up question.
```

**使用说明 / Notes:** "区分事实与推断"是这条提示词的核心，也是 AI 摘要最容易出问题的地方。喂长文档时分段给，并要求它保留原文页码，否则无法核查。

---

## 7. Make a data table tell one story / 让数据表讲一个结论

**使用场景 / Use case:** 手里有 Excel 汇总表，需要在 deck 里放一页有结论的图，而不是贴表。

**中文 Prompt**

```text
我有一张数据表，想做成 1 页幻灯片。请先判断这张表最重要的结论，再设计图表。
数据：[粘贴 CSV 或表格，最多 20 行]
受众：[角色]
这张页要支持的决策：[决策是什么]
要求：
1. 用一句话写出这页的标题结论（必须是判断句，不能是"各区域销售情况"这类描述）；
2. 指出表中支持该结论的 1 个关键对比和 1 个反例；
3. 推荐图表类型并解释为什么，给出坐标轴、排序方式、是否需要标注基准线；
4. 列出会被这张图误导的 2 种读法，以及如何用注释避免；
5. 不改变原始数据，不补造数据。
输出：标题结论 | 图表类型 | 编码说明 | 注释文案 | 可能的误读。
```

**English Prompt**

```text
I have a data table for a single slide. First find its most important conclusion, then design the chart.
Data: [paste CSV or table, up to 20 rows]
Audience: [role]
Decision this slide supports: [decision]
Rules:
1. Write the slide title as a claim in one sentence, not a label like "sales by region".
2. Identify one key comparison that supports the claim and one counterexample in the data.
3. Recommend a chart type and explain why; specify axes, sort order and whether a baseline is needed.
4. List two ways a reader could misread the chart, and the annotation that prevents it.
5. Do not alter or invent data.
Output: claim title | chart type | encoding notes | annotation copy | possible misreadings.
```

**使用说明 / Notes:** 把这页结论先发给同事，问"你同意吗"；同意后再让 AI 画图。图表类型建议只用它给的第一个理由，后续理由常是套话。

---

## 8. Design system in one prompt / 一次说清设计规范

**使用场景 / Use case:** 一套 deck 要做十几页，先定字号、色板、留白和版式，避免越做越乱。

**中文 Prompt**

```text
请为一份 [受众] 的 [类型] deck 定义一套可执行的设计规范，输出为表格。
品牌色：[主色 HEX / 辅助色 HEX / 禁用色]
页数：[页数]
投影环境：[会议室投影 / 线上共享 / 打印]
要求：
1. 给出 4 级字号（封面、页标题、正文、注释）和对应行距，说明在投影环境下的最小字号；
2. 给出 60-30-10 的三色使用比例，并说明每色出现的具体元素；
3. 定义 12 栏网格的边距和栏间距，说明哪种版式可以破格；
4. 给出 5 种页面模板：封面、结论页、图表页、对比页、结尾页，每种写清元素位置；
5. 列出 5 条"禁止事项"（例如：正文不用纯黑、图表不超过 4 条线）；
6. 最后给一个检查清单，用于逐页自查。
```

**English Prompt**

```text
Define an executable design system for a [type] deck for [audience]. Return tables.
Brand colors: [primary HEX / secondary HEX / banned colors]
Page count: [number]
Viewing context: [projector / shared screen / print]
Rules:
1. Four type sizes (cover, slide title, body, caption) with line heights, plus the minimum readable size in this context.
2. A 60-30-10 color ratio, naming the exact elements for each color.
3. A 12-column grid with margins and gutters, and which layouts may break the grid.
4. Five page templates: cover, conclusion, chart, comparison, closing — with element positions.
5. Five hard rules (for example: no pure black body text, no more than four lines on a chart).
6. A per-page QA checklist at the end.
```

**使用说明 / Notes:** 把这份规范存成团队共用的一段文本，后续每次让 AI 出页都附上。字号和最小字号要按会议室实际投影距离调，AI 给的是起点不是答案。

---

## 9. Bilingual deck without translationese / 双语 deck，不要翻译腔

**使用场景 / Use case:** 同一份内容要给中文团队和海外客户，或要做中英对照的对外材料。

**中文 Prompt**

```text
下面是一份中文 deck 的文字内容。请输出英文版，并做本地化而不是逐字翻译。
中文内容：[粘贴每页标题和要点]
受众：[英文受众所在国家和角色]
要求：
1. 英文标题控制在 8 个词以内，用动词开头；
2. 中文里的四字短语、口号、排比句，改写成英文里具体的动作和结果；
3. 保留所有数字、日期、专有名词，单位换算成英文受众习惯（如万元→USD 并注明汇率日期）；
4. 中文里没有主语的句子，补出明确主语；
5. 输出三列：页码 | 中文原文 | 英文定稿；英文栏不要出现 "unleash""empower""leverage" 这类词；
6. 最后列出 3 处你认为翻译后仍然可能被误解的地方。
```

**English Prompt**

```text
Below is the text of a Chinese deck. Produce an English version that is localized, not translated word for word.
Chinese content: [paste titles and bullets per slide]
Audience: [country and role]
Rules:
1. English titles under eight words, starting with a verb.
2. Replace four-character slogans and parallel structures with concrete actions and outcomes.
3. Keep every number, date and proper noun; convert units to the audience's convention (e.g. CNY to USD with the conversion date noted).
4. Add explicit subjects where Chinese omitted them.
5. Output three columns: slide | Chinese source | final English. Do not use "unleash", "empower" or "leverage".
6. End with three places where the English may still be misread.
```

**使用说明 / Notes:** 中文口号直译是 bilingual deck 最常见的减分项。第三列要求"定稿"而不是"翻译"，会让模型主动改写而不是逐句对应。数字和单位务必人工复核。

---

## 10. Deck review before you present / 上台前的 deck 审稿

**使用场景 / Use case:** 稿子已经生成或写完，需要一个人挑逻辑漏洞、删页和改标题。

**中文 Prompt**

```text
你是我的演示教练，也是一位不客气的评审。下面是 deck 的逐页文字（只有标题和要点）。
deck 内容：[粘贴]
听众：[角色，几个人，他们最关心什么]
时长：[分钟]
我的目标：[希望听众听完做什么决定]
请做四件事：
1. 用一句话复述你听到的主线；如果复述不出来，指出原因；
2. 逐页标注：保留 / 合并 / 删除，并给理由；目标是把页数压到 [目标页数]；
3. 找出 3 个逻辑跳跃（结论缺少前提、数据不支持、因果倒置），并给出补什么证据；
4. 重写所有"名词短语式"标题，改成结论句；最多给 5 个新标题。
最后给一个 3 分钟的讲述版本：只保留最能支撑目标的 5 页，按顺序写出每页的一句话口播。
```

**English Prompt**

```text
You are my presentation coach and a blunt reviewer. Here is the slide-by-slide text of my deck (titles and bullets only).
Deck: [paste]
Audience: [role, headcount, what they care about]
Time: [minutes]
Goal: [what decision I want them to make]
Do four things:
1. Restate the through-line in one sentence. If you cannot, explain why.
2. Mark every slide keep / merge / cut, with a reason; target [number] slides.
3. Find three logical gaps (claim without premise, data that does not support the claim, reversed causality) and say what evidence is missing.
4. Rewrite every noun-phrase title as a claim; give at most five new titles.
End with a three-minute version: the five slides that best serve the goal, in order, with one spoken sentence per slide.
```

**使用说明 / Notes:** 这条适合在生成初稿后立刻用，成本最低、收益最大。如果它复述不出主线，问题通常不在措辞，而在你要讲的决策本身还没想清楚。改完标题再交给设计工具，返工最少。

---

*All prompts in this file are original to this repository. Adapt them freely; attribution appreciated but not required.*
