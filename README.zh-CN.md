[English](README.md) · [简体中文](README.zh-CN.md)

<div align="center"><img src=".github/banner.svg" width="100%" alt="banner"></div>

# Awesome AI Slides

**用 AI 快速做出一份能讲的演示文稿——每个条目都标了免费额度和使用形态。**

![Stars](https://img.shields.io/github/stars/Serennity007/awesome-ai-slides?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)
![Updated](https://img.shields.io/badge/updated-2026--12--12-green)
![Entries](https://img.shields.io/badge/entries-58-orange)
[![link check](https://img.shields.io/github/actions/workflow/status/Serennity007/awesome-ai-slides/link-check.yml?style=flat-square&label=link-check)](https://github.com/Serennity007/awesome-ai-slides/actions/workflows/link-check.yml)

半小时后要开会，PPT 还没开始；也可能是下周答辩、周五见投资人、明天早上的第一节课。这份清单只收讲得出去、试得起的东西：每条都有核验过的链接、免费额度和使用形态，覆盖在线产品、中文本土工具和开源方案。没有返佣和付费收录，检查记录在 [`link-check.tsv`](link-check.tsv)。

## 目录

- [为什么是这份清单](#为什么是这份清单)
- [从这里开始](#从这里开始)
- [一句话出稿](#一句话出稿)
- [中文本土工具](#中文本土工具)
- [设计精修](#设计精修)
- [开源与代码工具链](#开源与代码工具链)
- [Agent 与工作流](#agent-与工作流)
- [素材、图标与字体](#素材图标与字体)
- [演讲辅助](#演讲辅助)
- [我们如何核验](#我们如何核验)
- [避坑](#避坑)
- [提示词](#提示词)
- [Serennity007 的其他清单](#serennity007-的其他清单)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 为什么是这份清单

- **给决策信息，而不只是链接。** 每行都写清楚工具实际做什么、能不能免费用、跑在哪里。不用先注册账号再判断值不值得。
- **三条路线放在一起。** 同类清单要么只收开发者项目（比如 GitHub 上的 awesome-ai-ppt 风格仓库），要么只是某个产品的提示词汇总（比如 NotebookLM 提示词仓库）。这里把在线 SaaS、中文本土工具和开源工具链并排放，咨询顾问、学生和工程师都能从同一页开始找。
- **有检查日期。** 2026-12-12 当天逐条测试，结果记录在 [`link-check.tsv`](link-check.tsv)。被 Cloudflare 拦脚本的站点会明说，而不是悄悄删掉。不接受付费收录，也没有推荐链接。

## 从这里开始

| 你的情况 | 建议先用 | 一句话理由 |
| --- | --- | --- |
| 半小时内要交一版能讲的 deck | [Gamma](#一句话出稿) 或 [Presentations.AI](#一句话出稿) | 出稿快，网页里逐页改。 |
| 必须套公司模板、不能破品牌规范 | [Beautiful.ai](#设计精修)、[Pitch](#设计精修) 或 [iSlide](#设计精修) | 版式约束和 Office 插件能保住品牌元素。 |
| 手上是中文报告，要转成 PPT | [Kimi Slides](#中文本土工具)、[讯飞智文](#中文本土工具) 或 [百度文库 AI](#中文本土工具) | 按中文文档和模板设计，能导出 PPTX。 |
| 论文答辩、开题、学术汇报 | [ChatPPT](#中文本土工具)、[SlideSpeak](#一句话出稿) 或 [Quarto](#开源与代码工具链) | 擅长长文档、讲稿备注和学术版式。 |
| 要批量生成，或接到数据流水线里 | [Presenton](#开源与代码工具链)、[PptxGenJS](#开源与代码工具链) 或 [python-pptx](#开源与代码工具链) | 以 API/CLI 为主，不用手点。 |
| 想用 Markdown 写、放进 Git 管理 | [Marp](#开源与代码工具链)、[Slidev](#开源与代码工具链) 或 [MindShow](#中文本土工具) | 纯文本源文件，版本管理友好。 |
| 做课件、培训或互动展示 | [Genially](#设计精修) 或 [Prezi](#设计精修) | 热点、测验、非线性的浏览路径。 |
| 临上台前练表达 | [Speaker Coach](#演讲辅助)、[Yoodli](#演讲辅助) 或 [CuePrompter](#演讲辅助) | 排练反馈和免费提词器。 |

## 一句话出稿

输入一句话、一个大纲或一份文档，直接产出可编辑的演示文稿。

| 名称 | 做什么 | 免费额度 | 形态 |
| --- | --- | --- | --- |
| [Gamma](https://gamma.app) | 输入主题或粘贴文档，生成幻灯片后可在网页编辑器里逐页修改。 | limited | 网页 |
| [Canva](https://www.canva.com) | Canva 的 AI 演示功能在模板编辑器里生成大纲和版式，可导出 PPTX/PDF。 | limited | 网页 + 移动端 |
| [Microsoft 365 Copilot in PowerPoint](https://www.microsoft.com/en-us/microsoft-365/copilot) | 在 PowerPoint 里根据提示词或 Word/PDF 起草 deck，也能改写、总结已有幻灯片。 | paid | 桌面端 + 网页插件 |
| [Gemini in Google Slides](https://support.google.com/docs/answer/14355071) | 在 Google 幻灯片里生成新幻灯片和配图，并总结现有内容。 | limited | Google 幻灯片插件 |
| [Presentations.AI](https://www.presentations.ai) | 把提示词、文件或链接变成符合品牌风格的 deck，支持可编辑 PPTX 导出和 API。 | limited | 网页 + API |
| [SlidesAI](https://www.slidesai.io) | Google 幻灯片插件，不离开编辑器就能把文字、大纲或主题变成幻灯片。 | limited | Google 幻灯片插件 |
| [Plus AI](https://www.plusai.com) | 在 Google 幻灯片和 PowerPoint 里生成、修改 deck，付费方案先给 7 天试用。 | paid | Google 幻灯片 / PowerPoint 插件 |
| [SlideSpeak](https://slidespeak.co) | 从文件或提示词生成 deck，并提供 AI 编辑、配音和文档问答。 | limited | 网页 |
| [Decktopus](https://www.decktopus.com) | 提示词出稿的建站式工具，带模板、AI 教练和观众数据分析，可导出 PPTX/PDF。 | limited | 网页 |

## 中文本土工具

按中文文档、模板和工作流设计的工具。素材本来就是中文时，用它们做出来的稿子更像本地作品，不像翻译腔。

| 名称 | 做什么 | 免费额度 | 形态 |
| --- | --- | --- | --- |
| [WPS AI](https://www.wps.ai) | WPS Office 里的 AI 助手，可用中文起草幻灯片、改写文字、调整版式。 | limited | 桌面端 + 网页 |
| [讯飞智文](https://zhiwen.xfyun.cn) | 基于星火大模型的 PPT 生成工具，输入主题或上传文档，输出大纲和可编辑幻灯片。 | limited | 网页 |
| [Kimi Slides](https://www.kimi.com/slides) | Kimi 的幻灯片生成功能，把文档、PDF 或提示词变成中文演示稿。 | limited | 网页 |
| [百度文库 AI](https://wenku.baidu.com/ppt) | 百度文库的智能 PPT：按主题或文档生成，选模板后可继续用指令修改。 | limited | 网页 |
| [笔灵 AI PPT](https://ibiling.cn) | AI 写作工具里的 PPT 生成入口，附带自述稿，可导出可编辑幻灯片。 | limited | 网页 |
| [美图设计室 LivePPT](https://www.designkit.cn/ppt) | 美图设计室的 AI 出稿功能，支持主题、大纲或粘贴文本生成，可切换模板。 | limited | 网页 |
| [歌者 PPT](https://gezhe.com) | 中文 AI PPT 工具，支持输入话题、粘贴文本或导入资料后生成幻灯片。 | unknown | 网页 |
| [ChatPPT](https://www.chatppt.cn) | 提示词、文件或链接出稿，带场景模板和品牌控制；免费版每月 10 页。 | limited | 网页 |
| [MindShow](https://mindshow.fun) | 写大纲或 Markdown，MindShow 负责排版成幻灯片，可导出 PDF/PPTX。 | limited | 网页 |

## 设计精修

已经想好内容之后，这些工具负责让稿子看起来是认真设计的：版式规则、模板、协作和视觉元素。

| 名称 | 做什么 | 免费额度 | 形态 |
| --- | --- | --- | --- |
| [Beautiful.ai](https://www.beautiful.ai) | 智能模板会随着内容增删自动对齐版式，适合做咨询风格的精修稿。 | paid | 网页 |
| [Pitch](https://pitch.com) | 面向团队协作的 deck 编辑器，带 AI 写作和模板，方便评审和版本管理。 | limited | 网页 |
| [Prezi](https://prezi.com) | 可缩放的画布式演示，另有 AI 生成功能，适合非线性叙事。 | limited | 网页 |
| [Genially](https://genially.com) | 可做带热点、测验和动画的互动演示，教师群体用得很多。 | limited | 网页 |
| [iSlide](https://www.islide.cc) | PowerPoint 插件，提供模板、图标、图表、对齐工具和 AI 生成。 | limited | PowerPoint 插件 |
| [Napkin AI](https://www.napkin.ai) | 把文字变成示意图、流程图和视觉素材，可导出 PNG 和 PowerPoint。 | limited | 网页 |

## 开源与代码工具链

这里全部是开源项目。链接指向 GitHub 仓库，许可证和维护状态可以自己核。

| 名称 | 做什么 | 免费额度 | 形态 |
| --- | --- | --- | --- |
| [Marp](https://github.com/marp-team/marp-cli) | 用 Markdown 写幻灯片，CLI 或 VS Code 导出 HTML、PDF、图片和 PPTX。 | free | 开源 CLI |
| [Slidev](https://github.com/slidevjs/slidev) | 面向开发者的 Vue + Markdown 幻灯片，支持代码高亮和实时编辑。 | free | 开源 CLI + 网页 |
| [reveal.js](https://github.com/hakimel/reveal.js) | HTML 演示框架，提供 CSS 转场和完整的演讲备注插件生态。 | free | 开源库 |
| [Quarto](https://github.com/quarto-dev/quarto-cli) | 基于 Pandoc 的发布工具，可把 Markdown 和 notebook 渲染成 reveal.js、PPTX 或 PDF。 | free | 开源 CLI |
| [python-pptx](https://github.com/scanny/python-pptx) | 用 Python 创建和修改 PPTX 的库，支持文本、表格和图表。 | free | 开源库 |
| [PPTist](https://github.com/pipipi-pikachu/PPTist) | 网页端的 PowerPoint 风格编辑器，带 AI 生成和 PPTX 导出。 | free | 开源网页应用 |
| [Presenton](https://github.com/presenton/presenton) | 可自部署的 AI 演示生成器，提供 API，支持 PPTX/PDF 导出。 | free | 开源自部署 |
| [PptxGenJS](https://github.com/gitbrent/PptxGenJS) | 用 JavaScript 在 Node 或浏览器里生成 PPTX，常用于自动化报表。 | free | 开源库 |
| [impress.js](https://github.com/impress/impress.js) | 基于 CSS3 变换的空间式演示框架，一个 HTML 文件就能跑。 | free | 开源库 |
| [Spectacle](https://github.com/FormidableLabs/spectacle) | 用 JSX 写演示的 React 库，自带主题和演讲者模式。 | free | 开源库 |
| [presenterm](https://github.com/mfontanini/presenterm) | 终端里的 Markdown 幻灯片，支持代码高亮和备注，适合现场演示。 | free | 开源 CLI |

## Agent 与工作流

想让 Agent 或 skill 接手策划和拼装，或者希望调研和出稿一步完成，从这里挑。

| 名称 | 做什么 | 免费额度 | 形态 |
| --- | --- | --- | --- |
| [Orkas](https://github.com/Orkas-AI/Orkas) | 调度 PptMaker，把提纲或参考资料制作成可编辑的 PowerPoint 演示文稿。 | limited | 开源桌面应用 |
| [PPTAgent](https://github.com/icip-cas/PPTAgent) | 研究型框架：从源文档规划、撰写并反思式改进 PowerPoint。 | free | 开源框架 |
| [Claude for Microsoft 365](https://claude.com/claude-for-microsoft-365) | Claude 的 Office 插件，可在对话中起草和修改 PowerPoint，也覆盖 Word、Excel、Outlook。 | unknown | Office 插件 |
| [NotebookLM](https://notebooklm.google.com) | 谷歌的调研笔记本，能把资料变成幻灯片、音频概览和学习材料。 | free | 网页 |
| [Genspark](https://www.genspark.ai) | 通用 AI Agent，可先调研主题再组装带图的幻灯片。 | limited | 网页 |
| [Manus](https://manus.im) | 自主 Agent，能规划任务并产出 deck、文档和调研，有少量免费额度。 | limited | 网页 |
| [ppt-master](https://github.com/hugohe3/ppt-master) | Agent skill，把文档或主题转成带原生形状和动画的 PowerPoint。 | free | 开源 Agent skill |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 生成杂志感、瑞士风 HTML 幻灯片的 Agent skill，带版式规则和配图提示词。 | free | 开源 Agent skill |
| [banana-slides](https://github.com/Anionex/banana-slides) | 中文开源 AI PPT 应用：上传模板、大纲或一句话生成，可导出可编辑 PPT。 | free | 开源网页应用 |
| [dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | Agent skill，按不同视觉主题生成浏览器内可编辑的 deck，支持 HTML 导出。 | free | 开源 Agent skill |

## 素材、图标与字体

免费或开放许可的素材。具体到每个文件许可可能不同，对外提案前要核。

| 名称 | 做什么 | 免费额度 | 形态 |
| --- | --- | --- | --- |
| [unDraw](https://undraw.co) | 开放许可的 SVG 插画，可一键替换成品牌色。 | free | 网页 |
| [Iconify](https://iconify.design) | 统一图标框架，聚合 20 万以上开放图标，可作为 SVG 或框架组件使用。 | free | 网页 + 库 |
| [Lucide](https://lucide.dev) | 风格统一的开源图标集，提供 SVG、React 和 Vue 包。 | free | 开源库 |
| [Google Fonts](https://fonts.google.com) | 免费字体库，标题和正文都能用，支持网页和桌面下载。 | free | 网页 |
| [Fontsource](https://fontsource.org) | 通过 npm 自托管 Google 和开源字体，不向第三方发字体请求。 | free | 开源库 |
| [SVGRepo](https://www.svgrepo.com) | 可搜索的 SVG 素材库，每个文件的许可证不同。 | free | 网页 |
| [Wikimedia Commons](https://commons.wikimedia.org) | 自由许可的图片、示意图和图标库，逐文件确认许可。 | free | 网页 |
| [SlidesCarnival](https://www.slidescarnival.com) | 免费的 Google 幻灯片和 PowerPoint 模板，多数要求署名。 | free | 网页 |

## 演讲辅助

稿子只是一半，这些工具帮你练节奏、口头禅和临场表达。

| 名称 | 做什么 | 免费额度 | 形态 |
| --- | --- | --- | --- |
| [PowerPoint Speaker Coach](https://support.microsoft.com/en-us/powerpoint/rehearse-your-slide-show-with-speaker-coach) | PowerPoint 内置的排练功能，报告语速、口头禅和照读幻灯片的问题，并给建议。 | free | PowerPoint 内置 |
| [Orai](https://www.orai.com) | AI 演讲教练，用练习录音给语速、口头禅和清晰度打分。 | limited | 移动端 + 网页 |
| [Yoodli](https://yoodli.ai) | AI 表达教练，提供练习、口头禅统计和面试模拟。 | limited | 网页 |
| [Poised](https://www.poised.com) | 沟通教练，对会议和演讲练习给出反馈。 | unknown | 桌面端 |
| [VirtualSpeech](https://www.virtualspeech.com) | 用在线或 VR 场景练习公开演讲和演示，带反馈和课程。 | unknown | 网页 + VR |
| [CuePrompter](https://cueprompter.com) | 免费的浏览器提词器：粘贴稿子，设好速度和字号就能滚动。 | free | 网页 |

## 我们如何核验

- **检查了什么。** 本文所有外链都在 **2026-12-12** 测试过。GitHub 项目用 `gh api repos/<owner>/<repo>` 确认仓库存在，防止把归档或已删除项目列进来；其他链接用 `curl` 检查 HTTP 状态和跳转。
- **记录在哪里。** 每个 URL、状态码、检查方式和时间都在 [`link-check.tsv`](link-check.tsv)，刻意做得乏味、可复核。
- **Cloudflare 拦截。** 少数站点（`gamma.app`、`canva.com`）对自动化客户端返回 403。记录里保留原始状态码，不把它改写成成功；这些条目保留是因为产品长期存在，而不是因为检查通过。
- **这不能证明什么。** 链接能打开，不等于产品安全、适合你、价格稳定。免费额度经常变；功能和价格以检查当天官网为准，依赖某个额度或导出格式前请再确认。
- **没有付费收录。** 本清单不接受付费、赞助或返佣。无法核实的工具不列。

- **本页会自检。** [`link-check`](.github/workflows/link-check.yml) GitHub Action 每周一和 README 变更时重新请求所有链接；变红说明有链接失效、等待修复。

## 避坑

1. **"免费"往往止步于导出，好看也不等于能改。** 不少工具能免费生成，但下载 PPTX、去水印或用自定义模板要付费；比如 ChatPPT 免费版每月 10 页，SlidesAI 每月 200 积分。图片式 deck 好看但难改，后面还要改文字，就选原生 PPTX 输出的工具（Presentations.AI、ChatPPT、iSlide、python-pptx、PptxGenJS）。
2. **素材许可逐个看。** SlidesCarnival 模板通常要署名，Google Fonts 是开放字体许可，Wikimedia Commons 每个文件各有许可。对客户的稿子要查，不要默认可用。
3. **别把机密材料贴进消费级工具。** 内部财务、未公开融资材料、学生信息都不是"随便一句提示词"。先看隐私条款，优先企业版或自部署（Presenton、PPTist），并弄清数据在哪里处理。
4. **AI 产出是初稿，不是讲稿。** 生成的 deck 往往页数虚多、内容重复。留时间删页、补数据来源，写下你最想让听众记住的那一句话。
5. **停服的工具还会出现在搜索结果里。** Tome 的 Slides 功能已于 2025 年 4 月停服，`tome.app` 现在返回 404。旧教程比产品活得久，用本清单里检查过的链接。

## 提示词

10 条原创、可直接复制的提示词，覆盖大纲、数据页、双语 deck、设计统一和排练，放在 [`docs/prompts.md`](docs/prompts.md)。每条都有中文版、英文版、使用场景和修改说明。

## Serennity007 的其他清单

- [awesome-ai-excel](https://github.com/Serennity007/awesome-ai-excel) — Excel 与表格的 AI 工具和工作流。
- [awesome-ai-job-search](https://github.com/Serennity007/awesome-ai-job-search) — 简历、投递和面试准备。
- [awesome-ai-browser-automation](https://github.com/Serennity007/awesome-ai-browser-automation) — 浏览器 Agent 与自动化工具。
- [awesome-agent-interview](https://github.com/Serennity007/awesome-agent-interview) — Agent 设计面试题与答案。
- [awesome-video-creation](https://github.com/Serennity007/awesome-video-creation) — AI 视频生成与剪辑。
- [awesome-mcp-servers](https://github.com/Serennity007/awesome-mcp-servers) — 值得安装的 MCP 服务器。

## 参与贡献

发现该收录的工具，或者链接失效了？先读 [`CONTRIBUTING.md`](CONTRIBUTING.md)。新条目需要可访问的公开链接、一句话说明、免费额度和使用形态。不接受付费收录和返佣链接。

## 许可证

[MIT](LICENSE) © 2026 Serennity007
