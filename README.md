[English](README.md) · [简体中文](README.zh-CN.md)

<div align="center"><img src=".github/banner.svg" width="100%" alt="banner"></div>

# Awesome AI Slides

**AI tools, open-source projects and prompts for making a usable presentation fast — with free tier and form factor in every row.**

![Stars](https://img.shields.io/github/stars/Serennity007/awesome-ai-slides?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)
![Updated](https://img.shields.io/badge/updated-2026--12--12-green)
![Entries](https://img.shields.io/badge/entries-58-orange)
[![link check](https://img.shields.io/github/actions/workflow/status/Serennity007/awesome-ai-slides/link-check.yml?style=flat-square&label=link-check)](https://github.com/Serennity007/awesome-ai-slides/actions/workflows/link-check.yml)

You have a meeting in 30 minutes and no deck — or a defense next week, a pitch on Friday, a lesson tomorrow morning. This list is for people who need slides they can actually present, with a checked link, a free-tier signal and a form factor in every row. It covers hosted products, Chinese-first tools and open-source stacks, with no affiliate links and a check log in [`link-check.tsv`](link-check.tsv).

## Contents

- [Why this list](#why-this-list)
- [Start here](#start-here)
- [Prompt to deck](#prompt-to-deck)
- [Chinese-first tools](#chinese-first-tools)
- [Design and polish](#design-and-polish)
- [Open source and code toolchain](#open-source-and-code-toolchain)
- [Agents and workflows](#agents-and-workflows)
- [Assets, icons and fonts](#assets-icons-and-fonts)
- [Speaker aid](#speaker-aid)
- [How we verify](#how-we-verify)
- [Pitfalls](#pitfalls)
- [Prompts](#prompts)
- [More from Serennity007](#more-from-serennity007)
- [Contributing](#contributing)
- [License](#license)

## Why this list

- **Decision fields, not just links.** Every row says what the tool actually does, whether you can use it for free, and where it runs. You can choose a tool before creating an account.
- **Three routes in one place.** Existing lists tend to be developer-only (GitHub's `awesome-ai-ppt`-style repos) or single-product prompt dumps (NotebookLM prompt repos). This one puts hosted SaaS, Chinese-first tools and open-source toolchains side by side, so a consultant, a student and an engineer can start from the same page.
- **Checked on a date.** Links were tested on 2026-12-12 and logged row by row in [`link-check.tsv`](link-check.tsv). Cloudflare bot-blocks are disclosed instead of hidden. No submissions were accepted for payment, and there are no referral links.

## Start here

| You want to… | Start with | Why |
| --- | --- | --- |
| Ship a presentable deck from one prompt in 30 minutes | [Gamma](#prompt-to-deck) or [Presentations.AI](#prompt-to-deck) | Fast first draft, then edit slide by slide in the browser. |
| Keep the company template and brand rules | [Beautiful.ai](#design-and-polish), [Pitch](#design-and-polish) or [iSlide](#design-and-polish) | Layout constraints and PowerPoint add-ins keep brand elements intact. |
| Turn an existing Chinese report into slides | [Kimi Slides](#chinese-first-tools), [iFlytek Zhiwen](#chinese-first-tools) or [Baidu Wenku AI](#chinese-first-tools) | Built for Chinese documents and templates; PPTX export. |
| Present a paper or thesis defense | [ChatPPT](#chinese-first-tools), [SlideSpeak](#prompt-to-deck) or [Quarto](#open-source-and-code-toolchain) | Handles long documents, speaker notes and academic layouts. |
| Generate decks in bulk or from a data pipeline | [Presenton](#open-source-and-code-toolchain), [PptxGenJS](#open-source-and-code-toolchain) or [python-pptx](#open-source-and-code-toolchain) | API/CLI first, no manual clicking. |
| Write slides in Markdown and keep them in Git | [Marp](#open-source-and-code-toolchain), [Slidev](#open-source-and-code-toolchain) or [MindShow](#chinese-first-tools) | Plain text source, version control friendly. |
| Make a lesson or workshop interactive | [Genially](#design-and-polish) or [Prezi](#design-and-polish) | Hotspots, quizzes and non-linear navigation. |
| Practice the delivery, not the slides | [Speaker Coach](#speaker-aid), [Yoodli](#speaker-aid) or [CuePrompter](#speaker-aid) | Rehearsal feedback and a free teleprompter. |

## Prompt to deck

Hosted tools that go from a sentence, outline or document to an editable deck.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Gamma](https://gamma.app) | Describe a topic or paste a document; Gamma drafts slides, then you edit them in a web editor. | limited | Web app |
| [Canva](https://www.canva.com) | Canva's AI presentation maker builds outlines and slide designs inside its template editor; export to PPTX or PDF. | limited | Web + mobile |
| [Microsoft 365 Copilot in PowerPoint](https://www.microsoft.com/en-us/microsoft-365/copilot) | Drafts a deck from a prompt or a Word/PDF file inside PowerPoint, and rewrites or summarizes existing slides. | paid | Desktop + web add-in |
| [Gemini in Google Slides](https://support.google.com/docs/answer/14355071) | Generates new slides and images and summarizes deck content inside Google Slides. | limited | Google Slides add-in |
| [Presentations.AI](https://www.presentations.ai) | Turns prompts, files or links into brand-aligned decks with editable PowerPoint export and an API. | limited | Web app + API |
| [SlidesAI](https://www.slidesai.io) | Google Slides add-on that turns text, outlines or topics into slide decks without leaving Google Slides. | limited | Google Slides add-in |
| [Plus AI](https://www.plusai.com) | Generates and edits decks inside Google Slides and PowerPoint; paid plans start with a 7-day trial. | paid | Google Slides / PowerPoint add-in |
| [SlideSpeak](https://slidespeak.co) | Generates decks from files or prompts, then offers AI editing, narration and document chat. | limited | Web app |
| [Decktopus](https://www.decktopus.com) | Prompt-to-deck builder with templates, an AI coach and viewer analytics; exports PPTX/PDF. | limited | Web app |

## Chinese-first tools

Tools built for Chinese documents, templates and workflows. Useful when your source material is in Chinese and you want the deck to look local, not translated.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [WPS AI](https://www.wps.ai) | AI copilot inside WPS Office that drafts slides, rewrites text and polishes layouts in Chinese. | limited | Desktop + web |
| [iFlytek Zhiwen (讯飞智文)](https://zhiwen.xfyun.cn) | Spark-model PPT generator: enter a topic or upload a document to get an outline and an editable deck. | limited | Web app |
| [Kimi Slides](https://www.kimi.com/slides) | Kimi's slide generator turns documents, PDFs or prompts into designed presentations in Chinese. | limited | Web app |
| [Baidu Wenku AI (百度文库 AI)](https://wenku.baidu.com/ppt) | Baidu Wenku's AI PPT: generate from a topic or document, pick a template, then edit with instructions. | limited | Web app |
| [Biling AI PPT (笔灵 AI PPT)](https://ibiling.cn) | AI writing suite with a PPT generator and a speaker-script companion; exports editable slides. | limited | Web app |
| [Meitu Design Studio LivePPT (美图设计室)](https://www.designkit.cn/ppt) | Meitu's design studio generates decks from a topic, outline or pasted text, with template switching. | limited | Web app |
| [GeZhe PPT (歌者 PPT)](https://gezhe.com) | Chinese AI PPT tool that converts a topic, pasted text or imported material into slides. | unknown | Web app |
| [ChatPPT](https://www.chatppt.cn) | Prompt, file or link to deck, with scene templates and brand controls; the free plan is 10 slides per month. | limited | Web app |
| [MindShow](https://mindshow.fun) | Write an outline or Markdown, then MindShow lays it out as slides; exports PDF and PPTX. | limited | Web app |

## Design and polish

Tools that make an already-planned deck look intentional — layout rules, templates, collaboration and visuals.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Beautiful.ai](https://www.beautiful.ai) | Smart templates keep layouts aligned as you add content; strong for polished consulting-style decks. | paid | Web app |
| [Pitch](https://pitch.com) | Collaborative deck editor with AI writing and templates, built for team review and versioning. | limited | Web app |
| [Prezi](https://prezi.com) | Zoomable-canvas presentations plus an AI generator; good for non-linear storytelling. | limited | Web app |
| [Genially](https://genially.com) | Interactive presentations with clickable hotspots, quizzes and animations; popular with teachers. | limited | Web app |
| [iSlide](https://www.islide.cc) | PowerPoint add-in with templates, icons, charts, alignment tools and AI slide generation. | limited | PowerPoint add-in |
| [Napkin AI](https://www.napkin.ai) | Turns text into diagrams, flowcharts and visuals for slides; exports PNG and PowerPoint. | limited | Web app |

## Open source and code toolchain

Everything here is open source. Links go to GitHub repositories so you can check the license and activity yourself.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Marp](https://github.com/marp-team/marp-cli) | Markdown to slides via CLI or VS Code; exports HTML, PDF, images and PPTX. | free | OSS CLI |
| [Slidev](https://github.com/slidevjs/slidev) | Vue-powered Markdown slides for developers, with code highlighting and live editing. | free | OSS CLI + web |
| [reveal.js](https://github.com/hakimel/reveal.js) | HTML presentation framework with CSS transitions and a full speaker-notes plugin ecosystem. | free | OSS library |
| [Quarto](https://github.com/quarto-dev/quarto-cli) | Pandoc-based publishing that renders Markdown and notebooks to reveal.js, PPTX or PDF decks. | free | OSS CLI |
| [python-pptx](https://github.com/scanny/python-pptx) | Python library to create and modify PPTX files programmatically, including text, tables and charts. | free | OSS library |
| [PPTist](https://github.com/pipipi-pikachu/PPTist) | Browser-based PowerPoint-style editor with AI generation and PPTX export. | free | OSS web app |
| [Presenton](https://github.com/presenton/presenton) | Self-hosted AI presentation generator with an API and PPTX/PDF export. | free | OSS self-hosted |
| [PptxGenJS](https://github.com/gitbrent/PptxGenJS) | JavaScript library that builds PPTX files in Node or the browser; common for automated reporting. | free | OSS library |
| [impress.js](https://github.com/impress/impress.js) | CSS3-transform presentation framework for spatial, animated decks in a single HTML file. | free | OSS library |
| [Spectacle](https://github.com/FormidableLabs/spectacle) | React library for writing presentations in JSX, with built-in themes and presenter mode. | free | OSS library |
| [presenterm](https://github.com/mfontanini/presenterm) | Terminal-based Markdown slideshow with code highlighting and speaker notes, for live demos. | free | OSS CLI |

## Agents and workflows

For people who want an agent or a skill to do the planning and assembling, or who want research and slides in one pass.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Orkas](https://github.com/Orkas-AI/Orkas) | Coordinates PptMaker to turn an outline or source notes into an editable PowerPoint deck. | limited | OSS desktop app |
| [PPTAgent](https://github.com/icip-cas/PPTAgent) | Research framework that plans, writes and reflectively improves PowerPoint decks from source documents. | free | OSS framework |
| [Claude for Microsoft 365](https://claude.com/claude-for-microsoft-365) | Claude add-in that drafts and edits PowerPoint decks, plus Word, Excel and Outlook work, from chat. | unknown | Office add-in |
| [NotebookLM](https://notebooklm.google.com) | Google's research notebook turns sources into slide decks, audio overviews and study material. | free | Web app |
| [Genspark](https://www.genspark.ai) | General AI agent that can research a topic and assemble a slide deck with images. | limited | Web app |
| [Manus](https://manus.im) | Autonomous agent that plans tasks and builds decks, documents and research with limited free credits. | limited | Web app |
| [ppt-master](https://github.com/hugohe3/ppt-master) | Agent skill that converts documents or topics into native PowerPoint decks with shapes and animations. | free | OSS agent skill |
| [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Agent skill for editorial and Swiss-style HTML slide decks, with layout rules and image prompts. | free | OSS agent skill |
| [banana-slides](https://github.com/Anionex/banana-slides) | Chinese open-source AI PPT app: template upload, outline or one-line generation, editable PPT export. | free | OSS web app |
| [dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) | Agent skill that generates browser-editable decks across visual themes, with HTML export. | free | OSS agent skill |

## Assets, icons and fonts

Free or open-license material for decks. Licenses differ by item — check before a client-facing presentation.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [unDraw](https://undraw.co) | Open-license SVG illustrations with a one-click brand-color picker. | free | Web app |
| [Iconify](https://iconify.design) | Unified icon framework with 200,000+ open icons, usable as SVG or through framework components. | free | Web + library |
| [Lucide](https://lucide.dev) | Consistent open-source icon set with SVG, React and Vue packages. | free | OSS library |
| [Google Fonts](https://fonts.google.com) | Free font library for headings and body text, with web and desktop downloads. | free | Web app |
| [Fontsource](https://fontsource.org) | Self-host Google and open-source fonts via npm, with no third-party font requests. | free | OSS library |
| [SVGRepo](https://www.svgrepo.com) | Searchable library of SVG vectors; licenses vary per file. | free | Web app |
| [Wikimedia Commons](https://commons.wikimedia.org) | Free media repository for photos, diagrams and icons; check each file's license. | free | Web app |
| [SlidesCarnival](https://www.slidescarnival.com) | Free slide templates for Google Slides and PowerPoint; most require a credit line. | free | Web app |

## Speaker aid

The deck is only half the job. These tools help with rehearsal, filler words and delivery.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [PowerPoint Speaker Coach](https://support.microsoft.com/en-us/powerpoint/rehearse-your-slide-show-with-speaker-coach) | Built-in PowerPoint rehearsal that reports pacing, filler words and slide-reading, with suggestions. | free | Built into PowerPoint |
| [Orai](https://www.orai.com) | AI speech coach app that scores pacing, filler words and clarity from practice recordings. | limited | Mobile + web |
| [Yoodli](https://yoodli.ai) | AI speaking coach with drills, filler-word tracking and interview practice. | limited | Web app |
| [Poised](https://www.poised.com) | Communication coach that gives feedback on meetings and presentation practice. | unknown | Desktop app |
| [VirtualSpeech](https://www.virtualspeech.com) | Online and VR practice for public speaking and presentations, with feedback and courses. | unknown | Web + VR |
| [CuePrompter](https://cueprompter.com) | Free browser teleprompter: paste a script, set speed and font size, then start scrolling. | free | Web app |

## How we verify

- **What was checked.** All external links in this README were tested on **2026-12-12**. GitHub repositories were checked with `gh api repos/<owner>/<repo>` so archived or missing projects fail loudly. Other links were requested with `curl` (HTTP status and redirects).
- **Where the log is.** Every URL, HTTP code, method and timestamp is in [`link-check.tsv`](link-check.tsv). The file is meant to be boring and auditable.
- **Cloudflare bot-blocks.** A few sites (`gamma.app`, `canva.com`) block automated clients with HTTP 403. The raw status is kept in the log instead of being relabelled as success; those entries stay because they are long-established products, not because the check passed.
- **What this does not prove.** A reachable link is not a safe product, a good fit or a stable price. Free limits change often. Features and prices here follow the vendor's official page on the check date; verify before you rely on a quota or export format.
- **No paid placement.** Nothing in this list is paid, sponsored or affiliate. If a tool cannot be verified, it is left out.

- **This page re-checks itself.** The [`link-check`](.github/workflows/link-check.yml) GitHub Action re-requests every link here every Monday and on README changes; a red run means a link died and is queued for repair.

## Pitfalls

1. **"Free" often stops at export — and pretty is not editable.** Several tools generate for free but charge to download PPTX, remove a watermark or use your own template; ChatPPT's free plan is 10 slides per month and SlidesAI gives 200 credits per month. Image-based decks look great and are painful to fix, so if you need to edit text later, pick PPTX-native output (Presentations.AI, ChatPPT, iSlide, python-pptx, PptxGenJS).
2. **Licenses vary per asset.** SlidesCarnival templates often need a credit line; Google Fonts use open licenses; Wikimedia Commons files each carry their own license. Client-facing decks should be checked, not assumed.
3. **Do not paste confidential material into consumer tools.** Internal financials, unreleased fundraising decks and student records are not "just prompts". Read the privacy terms, prefer enterprise plans or self-hosted tools (Presenton, PPTist), and know where the data is processed.
4. **AI output is a first draft, not a talk.** Generated decks pad slide counts and repeat themselves. Budget time to cut pages, add sources and write the one sentence you want the audience to remember.
5. **Dead tools still rank in search results.** Tome's Slides feature was discontinued in April 2025 and `tome.app` now returns 404. Old tutorials outlive products; use the checked links here instead.

## Prompts

Ten original, copy-paste prompts for outlines, data pages, bilingual decks, design consistency and rehearsal are in [`docs/prompts.md`](docs/prompts.md). Each one has a Chinese and an English version, a use case and a note on what to change.

## More from Serennity007

- [awesome-ai-excel](https://github.com/Serennity007/awesome-ai-excel) — AI tools and workflows for Excel and spreadsheets.
- [awesome-ai-job-search](https://github.com/Serennity007/awesome-ai-job-search) — AI for résumés, applications and interview prep.
- [awesome-ai-browser-automation](https://github.com/Serennity007/awesome-ai-browser-automation) — browser agents and automation tools.
- [awesome-agent-interview](https://github.com/Serennity007/awesome-agent-interview) — agent-design interview questions and answers.
- [awesome-video-creation](https://github.com/Serennity007/awesome-video-creation) — AI video generation and editing.
- [awesome-mcp-servers](https://github.com/Serennity007/awesome-mcp-servers) — Model Context Protocol servers worth installing.

## Contributing

Found a tool that belongs here, or a link that died? Read [`CONTRIBUTING.md`](CONTRIBUTING.md) first. New entries need a working public link, a one-line description, a free-tier signal and a form factor. Paid placement and affiliate links are not accepted.

## License

[MIT](LICENSE) © 2026 Serennity007
