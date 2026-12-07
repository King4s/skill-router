# AI Agent Skills – curated list

A curated overview of AI-agent skill projects: SKILL.md-based Agent Skills (Claude Code / Anthropic), Cursor rules and plugins, Codex/OpenAI skills, awesome lists, marketplaces, registries and tooling.

- **Last updated:** 2026-12-07
- **Updated:** weekly (automated research, verified against the GitHub API)
- ★ = GitHub stars at time of update. "Updated" = last push (UTC).
- Abandoned (~9+ months without a push), empty and suspicious repos are left out. Star counts in this space are very high; they are reported as shown, not verified as organic.

## Changes this week

- **Added (official):** nestjs/agent-skills, Esri/esri-developer-agent-skills.
- **Added (collections):** Imbad0202/academic-research-skills, AgriciDaniel/claude-seo, muratcankoylan/Agent-Skills-for-Context-Engineering, jakubkrehel/skills, MengTo/Skills.
- **Added (awesome lists):** The-Web-Scraping-Insider/awesome-web-scraping-skills.
- **Added (marketplaces):** Databricks Marketplace skills (beta, 2026-12-01), LobeHub Skills.
- **Added (tooling):** xingkongliang/skills-manager, skillland-io/skills (SKILL.md validator).
- **Stars/dates refreshed** for all listed GitHub repos; none archived, renamed or newly abandoned. Biggest ★ movers: mattpocock/skills (+16.1k), obra/superpowers (+15.9k), affaan-m/ECC (+13.9k), mvanhorn/last30days-skill (+13.8k), cathrynlavery/diagram-design (+12.6k).
- **Removed:** none this week.
- **Flagged:** voyager67/JaneStreet-Agentic-Skills (Jane Street name impersonation); benjitaylor/skills and sybil-solutions/skill-distill (stars far out of line with 2–3 commits); DeadInternetStudios/100x-engineer-skill (unverifiable "former Cursor engineer" claim, ~4.9k★ in two weeks); wanghuan9/skilldock still 404; numman-ali/openskills still no push since 2026-01-18.

## 1. Official repos (vendors and orgs)

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | 205,255 | 2026-12-04 | Reference Agent Skills repo (docx/pdf/pptx/xlsx, frontend-design, skill-creator, claude-api) |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 158,366 | 2026-12-06 | Claude Code; `plugins/` holds the official example plugins |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,337 | 2026-12-06 | Anthropic's directory of high-quality Claude Code plugins |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | 37,695 | 2026-12-05 | Plugins and skills for knowledge workers (Claude Cowork) |
| [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community) | 4,990 | 2026-12-03 | Community plugin marketplace (read-only mirror) |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,897 | 2026-12-07 | GitHub's community instructions, agents and skills for Copilot |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 35,566 | 2026-11-20 | Vercel's official skills (React best practices, web design guidelines) |
| [openai/skills](https://github.com/openai/skills) | 29,352 | 2026-10-28 | Skills catalog for Codex |
| [openai/plugins](https://github.com/openai/plugins) | 8,589 | 2026-11-18 | OpenAI/Codex plugins |
| [huggingface/skills](https://github.com/huggingface/skills) | 11,481 | 2026-12-04 | Hugging Face skills (hf-cli, training, datasets, evals) |
| [cursor/plugins](https://github.com/cursor/plugins) | 22,179 | 2026-12-07 | Cursor plugin specification and official plugins |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 17,035 | 2026-12-05 | Google's Agent Skills for the Stitch MCP server |
| [google/agents-cli](https://github.com/google/agents-cli) | 6,527 | 2026-12-02 | Google CLI plus skills for building and evaluating agents (ADK) |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 5,125 | 2026-12-07 | Skills for the Gemini API and SDK |
| [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) | 3,848 | 2026-09-01 | Gemini CLI extension for spec-driven development |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 8,683 | 2026-12-02 | Security research and audit skills |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | 8,912 | 2026-12-02 | Remotion's official skills |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 96,803 | 2026-12-07 | HeyGen's HTML-to-video skills |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 58,520 | 2026-12-04 | Alibaba open-source code-review tool with bundled agent skills (deterministic + LLM) |
| [larksuite/cli](https://github.com/larksuite/cli) | 18,321 | 2026-12-07 | Official Lark/Feishu CLI with many skills |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,652 | 2026-12-05 | Google Workspace CLI with bundled AI agent skills (Drive, Gmail, Calendar, Docs, Sheets, Chat, Admin) |
| [microsoft/skills](https://github.com/microsoft/skills) | 3,319 | 2026-12-04 | Microsoft skills, MCP servers and AGENTS.md for its SDKs |
| [microsoft/azure-skills](https://github.com/microsoft/azure-skills) | 1,696 | 2026-12-04 | Official Azure skills plus MCP configuration |
| [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills) | 1,215 | 2026-12-07 | Power Platform plugin marketplace |
| [cloudflare/skills](https://github.com/cloudflare/skills) | 3,609 | 2026-12-02 | Cloudflare skills |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | 3,201 | 2026-12-02 | Supabase skills |
| [expo/skills](https://github.com/expo/skills) | 4,330 | 2026-12-04 | Expo/EAS skills |
| [stripe/ai](https://github.com/stripe/ai) | 2,115 | 2026-12-04 | Stripe's AI toolkit (includes skills) |
| [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) | 1,725 | 2026-10-08 | React Native skills from Callstack |
| [browserbase/skills](https://github.com/browserbase/skills) | 3,760 | 2026-11-17 | Browserbase's official agent skills for web access and browser automation |
| [matlab/matlab-agentic-toolkit](https://github.com/matlab/matlab-agentic-toolkit) | 1,420 | 2026-12-04 | MATLAB skills for agents |
| [matlab/simulink-agentic-toolkit](https://github.com/matlab/simulink-agentic-toolkit) | 1,453 | 2026-12-04 | MathWorks' Simulink skills plus MCP tools for Model-Based Design (Claude Code, Copilot, Codex, Gemini CLI) |
| [getsentry/skills](https://github.com/getsentry/skills) | 1,229 | 2026-11-14 | Sentry's skills |
| [awslabs/agent-plugins](https://github.com/awslabs/agent-plugins) | 959 | 2026-12-07 | AWS agent plugins and skills |
| [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills) | 950 | 2026-11-04 | HashiCorp skills and Claude Code plugins |
| [firebase/agent-skills](https://github.com/firebase/agent-skills) | 537 | 2026-12-04 | Firebase skills |
| [mongodb/agent-skills](https://github.com/mongodb/agent-skills) | 213 | 2026-12-06 | Official MongoDB agent skills (Atlas, schema, query, search) |
| [redis/agent-skills](https://github.com/redis/agent-skills) | 178 | 2026-11-05 | Redis' official collection of agent skills |
| [neondatabase/agent-skills](https://github.com/neondatabase/agent-skills) | 122 | 2026-12-07 | Neon Postgres skills |
| [google/skills](https://github.com/google/skills) | 25,710 | 2026-12-06 | Agent Skills for Google products and technologies |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 82,876 | 2026-09-14 | Cloudflare's multi-phase security-audit skill with verified findings |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 268,840 | 2026-12-07 | Hermes Agent with built-in SKILL.md support |
| [NousResearch/hermes-official-plugins](https://github.com/NousResearch/hermes-official-plugins) | 880 | 2026-12-07 | Nous Research's official first-party plugins for Hermes Agent (plugin catalog) |
| [android/skills](https://github.com/android/skills) | 10,911 | 2026-12-04 | Android's official Agent Skills (SKILL.md) based on developer.android.com guidance |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,959 | 2026-12-05 | Tencent's CLI + extension that lets agents use your real, logged-in browser |
| [dotnet/skills](https://github.com/dotnet/skills) | 6,491 | 2026-12-06 | Microsoft .NET team's skills for .NET and C# (100+ SKILL.md) |
| [BuilderIO/skills](https://github.com/BuilderIO/skills) | 4,696 | 2026-12-05 | Builder.io's small, composable agent skills (`npx @agent-native/skills`) |
| [apify/agent-skills](https://github.com/apify/agent-skills) | 2,536 | 2026-12-03 | Apify's agent skills for web scraping and Actors |
| [WordPress/agent-skills](https://github.com/WordPress/agent-skills) | 2,435 | 2026-12-03 | WordPress' official skills (blocks, themes, plugins, best practices) |
| [Kotlin/kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills) | 1,162 | 2026-12-03 | JetBrains/Kotlin agent skills for Kotlin projects |
| [laravel/agent-skills](https://github.com/laravel/agent-skills) | 750 | 2026-12-01 | Laravel's official agent skills |
| [elastic/agent-skills](https://github.com/elastic/agent-skills) | 615 | 2026-12-03 | Elastic's official skills (50+ SKILL.md) |
| [ClickHouse/agent-skills](https://github.com/ClickHouse/agent-skills) | 582 | 2026-11-24 | Official skills for ClickHouse and ClickHouse Cloud |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 25,581 | 2026-12-06 | Google's Elephant-Goldfish Model plugin/skills: deep-context agent drafts specs, zero-context subagents review them |
| [google-deepmind/science-skills](https://github.com/google-deepmind/science-skills) | 3,738 | 2026-11-10 | Google DeepMind's science skills for grounded, token-efficient agentic scientific workflows |
| [typesafe-ai/skills](https://github.com/typesafe-ai/skills) | 2,939 | 2026-10-23 | TypeSafe's official skill/Claude Code plugin for its System One API (typed decisions, e.g. Jev) |
| [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | 2,108 | 2026-10-27 | Epic Games' Claude Code plugin: `unreal-mcp` skill plus hooks to drive Unreal Editor via MCP |
| [MicrosoftDocs/Agent-Skills](https://github.com/MicrosoftDocs/Agent-Skills) | 834 | 2026-11-09 | Microsoft Learn's curated skills for Microsoft and Azure services |
| [dbt-labs/dbt-agent-skills](https://github.com/dbt-labs/dbt-agent-skills) | 779 | 2026-12-07 | dbt Labs' official skills for working with dbt projects |
| [TheQtCompanyRnD/agent-skills](https://github.com/TheQtCompanyRnD/agent-skills) | 586 | 2026-12-01 | The Qt Company's official Qt/QML skills (Claude Code, Codex, Copilot, Gemini) |
| [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills) | 427 | 2026-12-06 | Databricks' skills and plugins for Claude Code, Cursor and Codex |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | 17,372 | 2026-11-30 | Jane Street's agent skills repo (released 2026-11-03; first skill: `socratic-tutor`) |
| [MiniMax-AI/mcode-stack](https://github.com/MiniMax-AI/mcode-stack) | 762 | 2026-11-11 | Workflows and skills the MiniMax Code team uses to build MiniMax Code |
| [nestjs/agent-skills](https://github.com/nestjs/agent-skills) | 180 | 2026-11-30 | NestJS team's official agent skills for the Nest framework (Node.js) |
| [Esri/esri-developer-agent-skills](https://github.com/Esri/esri-developer-agent-skills) | 48 | 2026-12-04 | Esri's official agent skills for ArcGIS development |

## 2. Large community collections

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | 334,073 | 2026-11-28 | Skills framework and development methodology (brainstorming, TDD, debugging) |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 341,477 | 2026-12-06 | Engineering skills; most-installed source on skills.sh |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 160,066 | 2026-12-07 | UI/UX design skill for many agents |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 125,297 | 2026-12-07 | Token-saving skill plus proxy |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 123,136 | 2026-12-03 | Production-grade engineering skills |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 111,349 | 2026-12-07 | Open-source design plugin/harness with a large SKILL.md library (prototypes, landing pages, slides) |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 126,509 | 2026-12-04 | Design-taste skills against generic "AI slop" |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 104,717 | 2026-12-07 | Agent skill that turns ideas or codebases into interactive architecture diagrams |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 123,167 | 2026-12-07 | Design-language skill |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 86,957 | 2026-12-07 | AI job-search agent skills: board scan, CV scoring, resume/cover letters, interview prep |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 80,047 | 2026-12-06 | Editorial diagram-design skill (44 types, HTML/SVG) for Claude Code, Codex, Cursor, Copilot |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 64,842 | 2026-12-06 | Marketing, CRO and SEO skills |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,787 | 2026-11-30 | Large library of science skills |
| [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 56,361 | 2026-12-07 | Academic/research skills for Nature-style writing, figures and literature search |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 63,340 | 2026-12-02 | Skills for designers and engineers |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,301 | 2026-12-07 | Plugin marketplace for Claude Code, Codex, Cursor, OpenCode and Copilot |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,853 | 2026-12-06 | Turns technical book PDFs into ready-to-use Claude Code skills |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 31,005 | 2026-12-05 | 380+ skills, agents and commands |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,407 | 2026-12-06 | Persistent file-based planning for coding agents (crash-proof plans, session recovery) |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | 28,571 | 2026-11-08 | 100+ product-management skills |
| [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | 28,260 | 2026-11-20 | Popular Chinese skills collection |
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | 26,354 | 2026-12-07 | Compound Engineering plugin (Claude Code, Codex, Cursor) |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 30,674 | 2026-10-18 | Skill that builds interactive isometric illustrations of machines and systems (SVG, WebGL, 3D) |
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | 15,064 | 2026-10-11 | AI research and ML-engineering skills |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | 12,622 | 2026-12-07 | 67 full-stack skills |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | 31,788 | 2026-12-05 | HTML-native design skill: web/app prototypes, editable PPTX, animation, infographics (Chinese/English) |
| [titanwings/distilly](https://github.com/titanwings/distilly) | 27,046 | 2026-10-13 | Distills how people think into reusable skills (formerly Colleague Skill) |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | 10,086 | 2026-12-07 | Skills, tools and knowledge base that let coding agents mod almost any PC game (with fal MCP) |
| [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 8,361 | 2026-12-05 | Art-animation skill: 35+ art styles and 9 narration grammars rendered in code (Chinese/English) |
| [Mindrally/skills](https://github.com/Mindrally/skills) | 326 | 2026-10-08 | 255+ skills converted from Cursor rules |
| [Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills) | 226 | 2026-11-24 | Minecraft modding/server skills for Codex and Claude Code |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 317,859 | 2026-12-07 | Agent harness system (formerly everything-claude-code): skills, memory, security |
| [garrytan/gstack](https://github.com/garrytan/gstack) | 142,747 | 2026-12-07 | Garry Tan's Claude Code setup: opinionated role skills (CEO, designer, eng manager, QA) |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 81,587 | 2026-12-07 | Research skill across Reddit, X, YouTube, HN and the web |
| [blader/humanizer](https://github.com/blader/humanizer) | 77,798 | 2026-11-19 | Skill that removes signs of AI-generated writing |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | 65,039 | 2026-12-06 | Skill that keeps agent answers short and ADHD-friendly (stops burying the answer) |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 56,893 | 2026-11-26 | Obsidian skills (CLI, Markdown, Bases, Canvas) from Obsidian's CEO |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 13,702 | 2026-12-04 | 74 game-dev skills (Godot, Unity, Unreal, Phaser, three.js, Bevy) |
| [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 30,973 | 2026-10-30 | Skill for polished HTML slide decks (editorial magazine and Swiss layouts) |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,834 | 2026-11-18 | Popular Chinese skills collection (goal-setting, writing, analysis) |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,355 | 2026-11-19 | Skills for web design, knowledge retrieval and image generation |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | 11,166 | 2026-12-05 | Turns text, code, Terraform/K8s, SQL and API specs into draw.io diagrams |
| [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | 11,863 | 2026-12-05 | UI skills for design engineers |
| [antfu/skills](https://github.com/antfu/skills) | 6,121 | 2026-12-04 | Anthony Fu's curated agent skills (Vue/Vite ecosystem) |
| [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | 39,907 | 2026-12-05 | Skill that distills how anyone thinks (mental models, decision heuristics, style) into a reusable skill (Chinese/English) |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 25,460 | 2026-12-05 | AI video skill for Claude Code and Codex: cinematic, editable product promos with Remotion |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,516 | 2026-12-02 | ARIS: Markdown-only skills for autonomous ML research with cross-model review |
| [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | 8,290 | 2026-12-06 | Product-management skills framework for Claude Code, Cowork, Codex and other agents |
| [tw93/Waza](https://github.com/tw93/Waza) | 7,677 | 2026-12-06 | Familiar engineering habits packaged as skills for Claude Code, Codex and Cursor |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,884 | 2026-12-06 | Academic research skills for Claude Code: research → write → review → revise → finalize |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 34,974 | 2026-12-01 | SEO skill for Claude Code with 29 sub-skills and 20 sub-agents (technical SEO, E-E-A-T, schema) |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18,493 | 2026-11-27 | Agent Skills for context engineering, multi-agent architectures and production agent systems |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 13,708 | 2026-12-06 | Agent skills for building polished interfaces (UI craft, animation, design details) |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 9,482 | 2026-12-07 | Agent skills for designers and builders using Codex, Claude, Cursor and other coding agents |

## 3. Awesome lists

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,151 | 2026-09-18 | The biggest Claude Skills list |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,538 | 2026-12-07 | Claude Code skills, hooks, commands and plugins |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 54,149 | 2026-11-29 | 5,400+ OpenClaw skills, categorized |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,958 | 2026-12-06 | Large skills catalog plus a local catalog tool |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 41,213 | 2026-05-30 | The canonical Cursor rules list |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 37,873 | 2026-11-29 | 1,000+ skills from official teams and the community |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,534 | 2026-07-26 | Codex skills |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 16,026 | 2026-04-28 | Claude Skills list (updates have slowed) |
| [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) | 10,538 | 2026-11-02 | Claude Skills list |
| [VoltAgent/awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents) | 6,599 | 2026-11-02 | Curated list of 130+ specialized Codex subagents |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,470 | 2026-12-07 | Tutorials and skill directories |
| [Prat011/awesome-llm-skills](https://github.com/Prat011/awesome-llm-skills) | 1,907 | 2026-07-14 | LLM and agent skills |
| [hashgraph-online/awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) | 1,656 | 2026-12-06 | Codex plugins and skills |
| [ccplugins/awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) | 1,029 | 2026-08-12 | Claude Code plugins |
| [spencerpauly/awesome-cursor-skills](https://github.com/spencerpauly/awesome-cursor-skills) | 908 | 2026-08-02 | Cursor skills |
| [ZeroPointRepo/awesome-hermes-skills](https://github.com/ZeroPointRepo/awesome-hermes-skills) | 724 | 2026-11-23 | Hermes Agent skills |
| [quemsah/awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins) | 1,756 | 2026-12-06 | Automated index of Claude Code plugins with adoption metrics |
| [lawve-ai/awesome-legal-skills](https://github.com/lawve-ai/awesome-legal-skills) | 1,003 | 2026-10-19 | Agent Skills for legal work |
| [0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) | 6,131 | 2026-12-04 | Independent directory of Hermes Agent skills, plugins, memory providers and tools |
| [libukai/awesome-agent-skills](https://github.com/libukai/awesome-agent-skills) | 5,237 | 2026-10-25 | The Ultimate Guide to Agent Skills: quick start, resources, curated skills and tools (Chinese/English) |
| [composio-community/awesome-claude-plugins](https://github.com/composio-community/awesome-claude-plugins) | 2,015 | 2026-11-05 | Curated list of Claude Code plugins (commands, agents, hooks, MCP servers) |
| [LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills) | 2,247 | 2026-12-04 | Curated collection of 2,700+ harness-agnostic agent skills |
| [The-Web-Scraping-Insider/awesome-web-scraping-skills](https://github.com/The-Web-Scraping-Insider/awesome-web-scraping-skills) | 167 | 2026-12-06 | Curated, auto-ranked list of web-scraping Agent Skills (ScrapeOps) |

## 4. Marketplaces and registries

| Site / repo | ★ | Updated | Description |
|---|---:|---|---|
| [skills.sh](https://skills.sh) | – | – | Vercel's skills directory with install leaderboard (`npx skills`) |
| [SkillsMP](https://skillsmp.com) | – | – | Aggregator claiming 3M+ skills from GitHub; REST API and MCP server |
| [Smithery skills](https://smithery.ai/skills) | – | – | Skill registry with install counts |
| [claude-plugins.dev](https://claude-plugins.dev) ([source](https://github.com/Kamalnrf/claude-plugins)) | 565 | 2026-11-09 | Registry plus `npx claude-plugins` CLI |
| [cursor.directory](https://cursor.directory) | – | – | Cursor plugins, rules and MCP servers |
| [ClawHub](https://clawhub.ai) ([openclaw/clawhub](https://github.com/openclaw/clawhub)) | 9,578 | 2026-12-06 | OpenClaw skill and plugin registry |
| [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) | 3,841 | 2026-12-05 | Hub for skills, plugins and marketplaces |
| [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | 1,351 | 2026-11-22 | Curated Claude Code marketplace |
| [numman-ali/n-skills](https://github.com/numman-ali/n-skills) | 1,051 | 2026-09-12 | Curated marketplace (Claude Code, Codex, openskills) |
| [LinklyAI/best-skills](https://github.com/LinklyAI/best-skills) | 834 | 2026-12-07 | Daily Top 100 skills ranking |
| [trailofbits/skills-curated](https://github.com/trailofbits/skills-curated) | 551 | 2026-07-14 | Community-vetted marketplace |
| [skilld-dev/skilld](https://github.com/skilld-dev/skilld) | 339 | 2026-12-07 | Open-source alternative to skills.sh |
| [jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace) | 2,978 | 2026-12-06 | Model-agnostic skills marketplace with adapters for several agents |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | 7,244 | 2026-12-05 | Validated skill registry for coding agents (Claude Code, Cursor, Copilot, Antigravity) |
| [iflytek/skillhub](https://github.com/iflytek/skillhub) | 5,538 | 2026-12-07 | iFlytek's self-hosted enterprise skill registry: versioning, RBAC, audit logs, Docker/Kubernetes |
| [Databricks Marketplace skills](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills) | – | – | Governed SKILL.md skills from providers (NVIDIA first) installed into Unity Catalog; beta since 2026-12-01 |
| [LobeHub Skills](https://lobehub.com/skills) | – | – | SKILL.md bundle marketplace with versioned releases; claims 330k+ skills |

## 5. Tooling (spec, CLI, convert, validate, security)

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | 42,616 | 2026-12-07 | `npx skills`, the open install CLI |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | 34,868 | 2026-12-07 | CLI to configure Claude Code (skills, agents, hooks) |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) ([agentskills.io](https://agentskills.io)) | 27,939 | 2026-11-04 | Open Agent Skills spec plus `skills-ref validate`; ~50 supporting clients |
| [agentsmd/agents.md](https://github.com/agentsmd/agents.md) | 25,892 | 2026-09-10 | The AGENTS.md standard |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,030 | 2026-12-04 | Security scanner for skills |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | 19,695 | 2026-12-02 | Optimizer/trainer for natural-language skills |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) | 15,424 | 2026-12-06 | Turns docs sites, repos and PDFs into skills |
| [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) | 4,126 | 2026-12-04 | A skill that builds and improves your other skills |
| [intellectronica/ruler](https://github.com/intellectronica/ruler) | 3,009 | 2026-11-22 | Same rules for all coding agents |
| [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | 2,806 | 2026-12-03 | Security scanner for skills |
| [rohitg00/skillkit](https://github.com/rohitg00/skillkit) | 1,594 | 2026-06-02 | Install, translate and share skills across agents |
| [dyoshikawa/rulesync](https://github.com/dyoshikawa/rulesync) | 1,691 | 2026-12-06 | Syncs rules and skills between agents |
| [jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager) | 1,075 | 2026-09-10 | Desktop app: write once, sync to 32 tools |
| [huggingface/upskill](https://github.com/huggingface/upskill) | 773 | 2026-10-27 | Generates and evaluates skills |
| [EverMind-AI/SkillCorpus](https://github.com/EverMind-AI/SkillCorpus) | 713 | 2026-12-03 | Turns SKILL.md files into a searchable corpus |
| [VikashLoomba/copilot-mcp](https://github.com/VikashLoomba/copilot-mcp) | 507 | 2026-06-15 | VS Code extension to find and install skills for Copilot |
| [K-Dense-AI/claude-skills-mcp](https://github.com/K-Dense-AI/claude-skills-mcp) | 412 | 2026-07-20 | MCP server for skill search |
| [VintLin/skill-flow](https://github.com/VintLin/skill-flow) | 271 | 2026-12-06 | Install and share skills across agents |
| [block/ai-rules](https://github.com/block/ai-rules) | 148 | 2026-05-11 | Manages rules and skills across agents |
| [microsoft/skill-recorder](https://github.com/microsoft/skill-recorder) | 5,985 | 2026-11-25 | Desktop app that records a work session and turns it into a reusable skill (Copilot SDK) |
| [cloudflare/agent-skills-discovery-rfc](https://github.com/cloudflare/agent-skills-discovery-rfc) | 410 | 2026-04-23 | Proposal for discovering Agent Skills via `.well-known` URIs (RFC 8615) |
| [refly-ai/refly](https://github.com/refly-ai/refly) | 7,575 | 2026-11-02 | Open-source visual builder for agent skills that run in Claude Code, Cursor and Codex |
| [benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench) | 1,949 | 2026-12-07 | Benchmark of how much skills help agents (dataset on Hugging Face below) |
| [Adyen/agent-marketplace](https://github.com/Adyen/agent-marketplace) | 101 | 2026-12-06 | Adyen's open-source CLI that installs shared skills, commands, subagents, hooks and MCP servers into each agent's format (released 2026-10-22) |
| [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) | 7,197 | 2026-12-05 | Autonomous skill optimizer: evaluate → improve → test → keep or roll back |
| [activeloopai/hivemind](https://github.com/activeloopai/hivemind) | 1,668 | 2026-11-11 | Turns agent traces into reusable skills shared across agents |
| [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) | 7,992 | 2026-12-03 | Desktop app to manage, sync and organize skills across 50+ coding tools |
| [skillland-io/skills](https://github.com/skillland-io/skills) | 160 | 2026-11-30 | Skills that validate, fix and build SKILL.md files with the Skillland validator |

## 6. GitLab and Hugging Face

| Project | ★ / likes | Updated | Description |
|---|---:|---|---|
| [gitlab-org/ai/skills](https://gitlab.com/gitlab-org/ai/skills) | 48 | 2026-11-16 | GitLab's official skills; also a Claude Code marketplace. GitLab Duo supports SKILL.md natively ([docs](https://docs.gitlab.com/user/duo_agent_platform/customize/agent_skills/)) |
| [hf-skills](https://huggingface.co/hf-skills) | – | – | Hugging Face org with skill Spaces (skill-finder, llm-trainer); `hf skills add` installs from the Hub |
| [benchflow/skillsbench](https://huggingface.co/datasets/benchflow/skillsbench) | 19 | 2026-06-16 | Skills benchmark dataset |
| [open-index/open-skills](https://huggingface.co/datasets/open-index/open-skills) | 15 | 2026-04-10 | Archive of skills.sh |

## Flagged / excluded

- [wanghuan9/skilldock](https://github.com/wanghuan9/skilldock) (Desktop skill manager; last recorded 607★, pushed 2026-10-03): GitHub API and public repository URL returned HTTP 404 on 2026-10-12 and again on 2026-10-19, 2026-10-26, 2026-11-02, 2026-11-16 and 2026-12-07 (the owner account `wanghuan9` also returns 404). Moved here with owner approval; retained for source accounting, excluded from indexing until available again.
- [numman-ali/openskills](https://github.com/numman-ali/openskills) (Cross-agent skills loader; 10,837★, last push 2026-01-18): no push for 9+ months as of 2026-12-07; removed from Tooling. Will be restored if development resumes.
- skills.sh leaderboard entries with install counts far out of line with GitHub activity (e.g. `prime-skills/runcomfy-agent-skills`, `flowkit-labs/skills`, `lllllllama/RigorPilot-Skills`).
- Repos copying the `obra/superpowers` name (`101-skills/superpowers`, `qu-skills/superpowers`).
- `mukul975/Anthropic-Cybersecurity-Skills` (35.4k★): uses "Anthropic" in its name but is not from Anthropic.
- `DietrichGebert/ponytail` (182k★, single skill, unclear star origin) and `anbeime/skill` (points to an external store).
- `Jakeschincariol/*-skill` series (`replica-skill` 7.0k★, `day-trader-skill` 4.4k★, `instagram-agent-skill` 4.4k★, `youtube-agent-skill` 4.2k★, `linkedin-agent-skill` 3.0k★, `founder-skill` 2.3k★, `arena-skill` 1.2k★, `trader-skill` 1.1k★, plus 8 smaller ones): near-identical "Eleven free Claude skills" repos with few commits (checked 2026-11-02); stars out of line with substance.
- `morluto/rea` (419.9k★, created 2026-04-14): reverse-engineering tool tagged agent-skills; out of scope and star count out of line with age. `unclebob/ub-mode` (6.4k★, 4 commits, no description).
- `*/GitHub-Copilot-app` clones (e.g. `trackersnailgrip/GitHub-Copilot-app`, `TrapBladesmith/GitHub-Copilot-app`; 8+ throwaway accounts, all created 2026-11-14 with ~375–385★ each): impersonate GitHub's Copilot app; do not install.
- `voyager67/JaneStreet-Agentic-Skills` (34★, single account, created 2026-11-11): uses the Jane Street name but is not from Jane Street (official repo is janestreet/agent_skills).
- `benjitaylor/skills` (4.5k★, 3 commits) and `sybil-solutions/skill-distill` (1.3k★, 2 commits): star counts far out of line with substance (checked 2026-12-07).
- `DeadInternetStudios/100x-engineer-skill` (4.9k★, created 2026-11-23): unverifiable "former Cursor engineer" / "formally verified" claims, rapid star growth.
- Older than ~9 months: `flyeric0212/cursor-rules`, `ananddtyagi/cc-marketplace`.

> Before installing third-party skills, prefer official repos or run them through a scanner such as SkillSpector or cisco-ai-defense/skill-scanner.
