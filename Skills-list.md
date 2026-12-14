# AI Agent Skills – curated list

A curated overview of AI-agent skill projects: SKILL.md-based Agent Skills (Claude Code / Anthropic), Cursor rules and plugins, Codex/OpenAI skills, awesome lists, marketplaces, registries and tooling.

- **Last updated:** 2026-12-14
- **Updated:** weekly (automated research, verified against the GitHub API)
- ★ = GitHub stars at time of update. "Updated" = last push (UTC).
- Abandoned (~9+ months without a push), empty and suspicious repos are left out. Star counts in this space are very high; they are reported as shown, not verified as organic.

## Changes this week

- **Added (official):** d2lang/d2 (official `skills/d2` agent skill).
- **Added (collections):** EL4CTEO/fast-anything, ibelick/skills.
- **Added (marketplaces):** Cloudsmith AI Skills registry (governed, versioned SKILL.md/plugin registry; early access).
- **Added (tooling):** itsthecsguy/ratchet (skill linter/enforcer), erkamyaman/safe-anything (security reviewer incl. agent setup).
- **Stars/dates refreshed** for all listed GitHub repos (plus GitLab/Hugging Face entries); none archived, renamed or newly abandoned. Biggest ★ movers: heygen-com/hyperframes (+5.5k), mattpocock/skills (+5.1k), tt-a1i/archify (+5.1k), affaan-m/ECC (+4.7k), cloudflare/security-audit-skill (+4.4k).
- **Removed:** none this week.
- **Flagged:** xikhar/pixelcore (2.9k★ with 2 commits) and Jaksenc/icon-design (758★ with 1 commit); wrong-nebula/sculta and Misakago/langcore-live2d-studio (out of scope, very rapid star growth); spam "billing guide" repos tagged claude-skills; wanghuan9/skilldock still 404; numman-ali/openskills still no push since 2026-01-18.

## 1. Official repos (vendors and orgs)

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | 207,850 | 2026-12-04 | Reference Agent Skills repo (docx/pdf/pptx/xlsx, frontend-design, skill-creator, claude-api) |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 159,206 | 2026-12-13 | Claude Code; `plugins/` holds the official example plugins |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,832 | 2026-12-13 | Anthropic's directory of high-quality Claude Code plugins |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | 38,039 | 2026-12-11 | Plugins and skills for knowledge workers (Claude Cowork) |
| [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community) | 5,014 | 2026-12-08 | Community plugin marketplace (read-only mirror) |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,106 | 2026-12-14 | GitHub's community instructions, agents and skills for Copilot |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 35,911 | 2026-12-11 | Vercel's official skills (React best practices, web design guidelines) |
| [openai/skills](https://github.com/openai/skills) | 29,609 | 2026-10-28 | Skills catalog for Codex |
| [openai/plugins](https://github.com/openai/plugins) | 8,742 | 2026-12-10 | OpenAI/Codex plugins |
| [huggingface/skills](https://github.com/huggingface/skills) | 11,501 | 2026-12-11 | Hugging Face skills (hf-cli, training, datasets, evals) |
| [cursor/plugins](https://github.com/cursor/plugins) | 24,228 | 2026-12-14 | Cursor plugin specification and official plugins |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 18,028 | 2026-12-12 | Google's Agent Skills for the Stitch MCP server |
| [google/agents-cli](https://github.com/google/agents-cli) | 6,579 | 2026-12-09 | Google CLI plus skills for building and evaluating agents (ADK) |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 5,320 | 2026-12-10 | Skills for the Gemini API and SDK |
| [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) | 3,883 | 2026-09-01 | Gemini CLI extension for spec-driven development |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 8,808 | 2026-12-10 | Security research and audit skills |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | 9,300 | 2026-12-07 | Remotion's official skills |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 102,287 | 2026-12-14 | HeyGen's HTML-to-video skills |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,374 | 2026-12-14 | Alibaba open-source code-review tool with bundled agent skills (deterministic + LLM) |
| [larksuite/cli](https://github.com/larksuite/cli) | 18,394 | 2026-12-14 | Official Lark/Feishu CLI with many skills |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,758 | 2026-12-11 | Google Workspace CLI with bundled AI agent skills (Drive, Gmail, Calendar, Docs, Sheets, Chat, Admin) |
| [microsoft/skills](https://github.com/microsoft/skills) | 3,338 | 2026-12-11 | Microsoft skills, MCP servers and AGENTS.md for its SDKs |
| [microsoft/azure-skills](https://github.com/microsoft/azure-skills) | 1,711 | 2026-12-10 | Official Azure skills plus MCP configuration |
| [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills) | 1,229 | 2026-12-14 | Power Platform plugin marketplace |
| [cloudflare/skills](https://github.com/cloudflare/skills) | 3,670 | 2026-12-10 | Cloudflare skills |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | 3,236 | 2026-12-13 | Supabase skills |
| [expo/skills](https://github.com/expo/skills) | 4,407 | 2026-12-12 | Expo/EAS skills |
| [stripe/ai](https://github.com/stripe/ai) | 2,133 | 2026-12-10 | Stripe's AI toolkit (includes skills) |
| [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) | 1,735 | 2026-10-08 | React Native skills from Callstack |
| [browserbase/skills](https://github.com/browserbase/skills) | 3,767 | 2026-11-17 | Browserbase's official agent skills for web access and browser automation |
| [matlab/matlab-agentic-toolkit](https://github.com/matlab/matlab-agentic-toolkit) | 1,460 | 2026-12-11 | MATLAB skills for agents |
| [matlab/simulink-agentic-toolkit](https://github.com/matlab/simulink-agentic-toolkit) | 1,487 | 2026-12-10 | MathWorks' Simulink skills plus MCP tools for Model-Based Design (Claude Code, Copilot, Codex, Gemini CLI) |
| [getsentry/skills](https://github.com/getsentry/skills) | 1,249 | 2026-12-11 | Sentry's skills |
| [awslabs/agent-plugins](https://github.com/awslabs/agent-plugins) | 962 | 2026-12-14 | AWS agent plugins and skills |
| [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills) | 956 | 2026-11-04 | HashiCorp skills and Claude Code plugins |
| [firebase/agent-skills](https://github.com/firebase/agent-skills) | 549 | 2026-12-11 | Firebase skills |
| [mongodb/agent-skills](https://github.com/mongodb/agent-skills) | 215 | 2026-12-13 | Official MongoDB agent skills (Atlas, schema, query, search) |
| [redis/agent-skills](https://github.com/redis/agent-skills) | 180 | 2026-11-05 | Redis' official collection of agent skills |
| [neondatabase/agent-skills](https://github.com/neondatabase/agent-skills) | 124 | 2026-12-12 | Neon Postgres skills |
| [google/skills](https://github.com/google/skills) | 26,050 | 2026-12-14 | Agent Skills for Google products and technologies |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 87,269 | 2026-12-09 | Cloudflare's multi-phase security-audit skill with verified findings |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 271,843 | 2026-12-14 | Hermes Agent with built-in SKILL.md support |
| [NousResearch/hermes-official-plugins](https://github.com/NousResearch/hermes-official-plugins) | 931 | 2026-12-13 | Nous Research's official first-party plugins for Hermes Agent (plugin catalog) |
| [android/skills](https://github.com/android/skills) | 10,994 | 2026-12-08 | Android's official Agent Skills (SKILL.md) based on developer.android.com guidance |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,072 | 2026-12-14 | Tencent's CLI + extension that lets agents use your real, logged-in browser |
| [dotnet/skills](https://github.com/dotnet/skills) | 6,560 | 2026-12-13 | Microsoft .NET team's skills for .NET and C# (100+ SKILL.md) |
| [BuilderIO/skills](https://github.com/BuilderIO/skills) | 4,708 | 2026-12-08 | Builder.io's small, composable agent skills (`npx @agent-native/skills`) |
| [apify/agent-skills](https://github.com/apify/agent-skills) | 2,540 | 2026-12-10 | Apify's agent skills for web scraping and Actors |
| [WordPress/agent-skills](https://github.com/WordPress/agent-skills) | 2,450 | 2026-12-14 | WordPress' official skills (blocks, themes, plugins, best practices) |
| [Kotlin/kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills) | 1,173 | 2026-12-08 | JetBrains/Kotlin agent skills for Kotlin projects |
| [laravel/agent-skills](https://github.com/laravel/agent-skills) | 753 | 2026-12-01 | Laravel's official agent skills |
| [elastic/agent-skills](https://github.com/elastic/agent-skills) | 619 | 2026-12-11 | Elastic's official skills (50+ SKILL.md) |
| [ClickHouse/agent-skills](https://github.com/ClickHouse/agent-skills) | 583 | 2026-12-11 | Official skills for ClickHouse and ClickHouse Cloud |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,074 | 2026-12-14 | Google's Elephant-Goldfish Model plugin/skills: deep-context agent drafts specs, zero-context subagents review them |
| [google-deepmind/science-skills](https://github.com/google-deepmind/science-skills) | 3,801 | 2026-11-10 | Google DeepMind's science skills for grounded, token-efficient agentic scientific workflows |
| [typesafe-ai/skills](https://github.com/typesafe-ai/skills) | 2,949 | 2026-10-23 | TypeSafe's official skill/Claude Code plugin for its System One API (typed decisions, e.g. Jev) |
| [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | 2,163 | 2026-10-27 | Epic Games' Claude Code plugin: `unreal-mcp` skill plus hooks to drive Unreal Editor via MCP |
| [MicrosoftDocs/Agent-Skills](https://github.com/MicrosoftDocs/Agent-Skills) | 840 | 2026-11-09 | Microsoft Learn's curated skills for Microsoft and Azure services |
| [dbt-labs/dbt-agent-skills](https://github.com/dbt-labs/dbt-agent-skills) | 787 | 2026-12-07 | dbt Labs' official skills for working with dbt projects |
| [TheQtCompanyRnD/agent-skills](https://github.com/TheQtCompanyRnD/agent-skills) | 596 | 2026-12-01 | The Qt Company's official Qt/QML skills (Claude Code, Codex, Copilot, Gemini) |
| [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills) | 437 | 2026-12-13 | Databricks' skills and plugins for Claude Code, Cursor and Codex |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | 18,758 | 2026-11-30 | Jane Street's agent skills repo (released 2026-11-03; first skill: `socratic-tutor`) |
| [MiniMax-AI/mcode-stack](https://github.com/MiniMax-AI/mcode-stack) | 784 | 2026-11-11 | Workflows and skills the MiniMax Code team uses to build MiniMax Code |
| [nestjs/agent-skills](https://github.com/nestjs/agent-skills) | 190 | 2026-12-09 | NestJS team's official agent skills for the Nest framework (Node.js) |
| [Esri/esri-developer-agent-skills](https://github.com/Esri/esri-developer-agent-skills) | 54 | 2026-12-08 | Esri's official agent skills for ArcGIS development |
| [d2lang/d2](https://github.com/d2lang/d2) | 26,158 | 2026-12-14 | D2 diagram language; ships an official `skills/d2` agent skill (`npx skills add d2lang/d2`, added 2026-12-01) |

## 2. Large community collections

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | 337,468 | 2026-12-12 | Skills framework and development methodology (brainstorming, TDD, debugging) |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 346,601 | 2026-12-13 | Engineering skills; most-installed source on skills.sh |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 163,465 | 2026-12-13 | UI/UX design skill for many agents |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 126,628 | 2026-12-08 | Token-saving skill plus proxy |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 124,641 | 2026-12-03 | Production-grade engineering skills |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,170 | 2026-12-14 | Open-source design plugin/harness with a large SKILL.md library (prototypes, landing pages, slides) |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 129,052 | 2026-12-14 | Design-taste skills against generic "AI slop" |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 109,832 | 2026-12-14 | Agent skill that turns ideas or codebases into interactive architecture diagrams |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 126,256 | 2026-12-14 | Design-language skill |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 88,323 | 2026-12-14 | AI job-search agent skills: board scan, CV scoring, resume/cover letters, interview prep |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 81,983 | 2026-12-13 | Editorial diagram-design skill (44 types, HTML/SVG) for Claude Code, Codex, Cursor, Copilot |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,186 | 2026-12-11 | Marketing, CRO and SEO skills |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,497 | 2026-12-07 | Large library of science skills |
| [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 57,128 | 2026-12-13 | Academic/research skills for Nature-style writing, figures and literature search |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 65,216 | 2026-12-13 | Skills for designers and engineers |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,562 | 2026-12-14 | Plugin marketplace for Claude Code, Codex, Cursor, OpenCode and Copilot |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,319 | 2026-12-13 | Turns technical book PDFs into ready-to-use Claude Code skills |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 31,258 | 2026-12-05 | 380+ skills, agents and commands |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,560 | 2026-12-13 | Persistent file-based planning for coding agents (crash-proof plans, session recovery) |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | 28,745 | 2026-11-08 | 100+ product-management skills |
| [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | 28,405 | 2026-11-20 | Popular Chinese skills collection |
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | 26,455 | 2026-12-14 | Compound Engineering plugin (Claude Code, Codex, Cursor) |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 31,430 | 2026-10-18 | Skill that builds interactive isometric illustrations of machines and systems (SVG, WebGL, 3D) |
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | 15,217 | 2026-10-11 | AI research and ML-engineering skills |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | 12,690 | 2026-12-11 | 67 full-stack skills |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | 32,237 | 2026-12-10 | HTML-native design skill: web/app prototypes, editable PPTX, animation, infographics (Chinese/English) |
| [titanwings/distilly](https://github.com/titanwings/distilly) | 27,149 | 2026-10-13 | Distills how people think into reusable skills (formerly Colleague Skill) |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | 10,174 | 2026-12-14 | Skills, tools and knowledge base that let coding agents mod almost any PC game (with fal MCP) |
| [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 8,671 | 2026-12-11 | Art-animation skill: 35+ art styles and 9 narration grammars rendered in code (Chinese/English) |
| [Mindrally/skills](https://github.com/Mindrally/skills) | 330 | 2026-10-08 | 255+ skills converted from Cursor rules |
| [Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills) | 231 | 2026-11-24 | Minecraft modding/server skills for Codex and Claude Code |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 322,555 | 2026-12-14 | Agent harness system (formerly everything-claude-code): skills, memory, security |
| [garrytan/gstack](https://github.com/garrytan/gstack) | 143,926 | 2026-12-14 | Garry Tan's Claude Code setup: opinionated role skills (CEO, designer, eng manager, QA) |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 84,228 | 2026-12-14 | Research skill across Reddit, X, YouTube, HN and the web |
| [blader/humanizer](https://github.com/blader/humanizer) | 80,435 | 2026-12-13 | Skill that removes signs of AI-generated writing |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | 66,393 | 2026-12-10 | Skill that keeps agent answers short and ADHD-friendly (stops burying the answer) |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 58,685 | 2026-11-26 | Obsidian skills (CLI, Markdown, Bases, Canvas) from Obsidian's CEO |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 15,148 | 2026-12-13 | 74 game-dev skills (Godot, Unity, Unreal, Phaser, three.js, Bevy) |
| [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 31,296 | 2026-10-30 | Skill for polished HTML slide decks (editorial magazine and Swiss layouts) |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,772 | 2026-12-09 | Popular Chinese skills collection (goal-setting, writing, analysis) |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,695 | 2026-12-13 | Skills for web design, knowledge retrieval and image generation |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | 11,274 | 2026-12-13 | Turns text, code, Terraform/K8s, SQL and API specs into draw.io diagrams |
| [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | 12,190 | 2026-12-11 | UI skills for design engineers |
| [antfu/skills](https://github.com/antfu/skills) | 6,148 | 2026-12-13 | Anthony Fu's curated agent skills (Vue/Vite ecosystem) |
| [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | 40,404 | 2026-12-10 | Skill that distills how anyone thinks (mental models, decision heuristics, style) into a reusable skill (Chinese/English) |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 26,941 | 2026-12-14 | AI video skill for Claude Code and Codex: cinematic, editable product promos with Remotion |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,830 | 2026-12-14 | ARIS: Markdown-only skills for autonomous ML research with cross-model review |
| [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | 8,363 | 2026-12-11 | Product-management skills framework for Claude Code, Cowork, Codex and other agents |
| [tw93/Waza](https://github.com/tw93/Waza) | 7,734 | 2026-12-11 | Familiar engineering habits packaged as skills for Claude Code, Codex and Cursor |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,707 | 2026-12-14 | Academic research skills for Claude Code: research → write → review → revise → finalize |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,746 | 2026-12-13 | SEO skill for Claude Code with 29 sub-skills and 20 sub-agents (technical SEO, E-E-A-T, schema) |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18,520 | 2026-11-27 | Agent Skills for context engineering, multi-agent architectures and production agent systems |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 14,093 | 2026-12-12 | Agent skills for building polished interfaces (UI craft, animation, design details) |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 10,416 | 2026-12-13 | Agent skills for designers and builders using Codex, Claude, Cursor and other coding agents |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 7,507 | 2026-12-13 | Performance skills/plugin for Claude Code and Codex: profiles a slow command, tries changes, keeps what is faster |
| [ibelick/skills](https://github.com/ibelick/skills) | 3,202 | 2026-12-11 | ibelick's new skills set (extract/refine taste, product films, device frames, canvases); companion to ui-skills |

## 3. Awesome lists

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,604 | 2026-09-18 | The biggest Claude Skills list |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,994 | 2026-12-14 | Claude Code skills, hooks, commands and plugins |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 54,238 | 2026-12-13 | 5,400+ OpenClaw skills, categorized |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,468 | 2026-12-13 | Large skills catalog plus a local catalog tool |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 41,237 | 2026-05-30 | The canonical Cursor rules list |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 38,070 | 2026-12-13 | 1,000+ skills from official teams and the community |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,592 | 2026-07-26 | Codex skills |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 16,098 | 2026-04-28 | Claude Skills list (updates have slowed) |
| [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) | 10,549 | 2026-11-02 | Claude Skills list |
| [VoltAgent/awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents) | 6,644 | 2026-12-13 | Curated list of 130+ specialized Codex subagents |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,491 | 2026-12-14 | Tutorials and skill directories |
| [Prat011/awesome-llm-skills](https://github.com/Prat011/awesome-llm-skills) | 1,917 | 2026-07-14 | LLM and agent skills |
| [hashgraph-online/awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) | 1,679 | 2026-12-13 | Codex plugins and skills |
| [ccplugins/awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) | 1,036 | 2026-08-12 | Claude Code plugins |
| [spencerpauly/awesome-cursor-skills](https://github.com/spencerpauly/awesome-cursor-skills) | 914 | 2026-12-13 | Cursor skills |
| [ZeroPointRepo/awesome-hermes-skills](https://github.com/ZeroPointRepo/awesome-hermes-skills) | 732 | 2026-12-07 | Hermes Agent skills |
| [quemsah/awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins) | 1,793 | 2026-12-12 | Automated index of Claude Code plugins with adoption metrics |
| [lawve-ai/awesome-legal-skills](https://github.com/lawve-ai/awesome-legal-skills) | 1,017 | 2026-12-12 | Agent Skills for legal work |
| [0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) | 6,154 | 2026-12-07 | Independent directory of Hermes Agent skills, plugins, memory providers and tools |
| [libukai/awesome-agent-skills](https://github.com/libukai/awesome-agent-skills) | 5,246 | 2026-10-25 | The Ultimate Guide to Agent Skills: quick start, resources, curated skills and tools (Chinese/English) |
| [composio-community/awesome-claude-plugins](https://github.com/composio-community/awesome-claude-plugins) | 2,024 | 2026-11-05 | Curated list of Claude Code plugins (commands, agents, hooks, MCP servers) |
| [LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills) | 2,263 | 2026-12-13 | Curated collection of 2,700+ harness-agnostic agent skills |
| [The-Web-Scraping-Insider/awesome-web-scraping-skills](https://github.com/The-Web-Scraping-Insider/awesome-web-scraping-skills) | 222 | 2026-12-13 | Curated, auto-ranked list of web-scraping Agent Skills (ScrapeOps) |

## 4. Marketplaces and registries

| Site / repo | ★ | Updated | Description |
|---|---:|---|---|
| [skills.sh](https://skills.sh) | – | – | Vercel's skills directory with install leaderboard (`npx skills`) |
| [SkillsMP](https://skillsmp.com) | – | – | Aggregator claiming 3M+ skills from GitHub; REST API and MCP server |
| [Smithery skills](https://smithery.ai/skills) | – | – | Skill registry with install counts |
| [claude-plugins.dev](https://claude-plugins.dev) ([source](https://github.com/Kamalnrf/claude-plugins)) | 565 | 2026-12-10 | Registry plus `npx claude-plugins` CLI |
| [cursor.directory](https://cursor.directory) | – | – | Cursor plugins, rules and MCP servers |
| [ClawHub](https://clawhub.ai) ([openclaw/clawhub](https://github.com/openclaw/clawhub)) | 9,585 | 2026-12-14 | OpenClaw skill and plugin registry |
| [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) | 3,863 | 2026-12-13 | Hub for skills, plugins and marketplaces |
| [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | 1,354 | 2026-12-12 | Curated Claude Code marketplace |
| [numman-ali/n-skills](https://github.com/numman-ali/n-skills) | 1,049 | 2026-09-12 | Curated marketplace (Claude Code, Codex, openskills) |
| [LinklyAI/best-skills](https://github.com/LinklyAI/best-skills) | 847 | 2026-12-14 | Daily Top 100 skills ranking |
| [trailofbits/skills-curated](https://github.com/trailofbits/skills-curated) | 555 | 2026-07-14 | Community-vetted marketplace |
| [skilld-dev/skilld](https://github.com/skilld-dev/skilld) | 339 | 2026-12-07 | Open-source alternative to skills.sh |
| [jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace) | 2,992 | 2026-12-14 | Model-agnostic skills marketplace with adapters for several agents |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | 7,274 | 2026-12-10 | Validated skill registry for coding agents (Claude Code, Cursor, Copilot, Antigravity) |
| [iflytek/skillhub](https://github.com/iflytek/skillhub) | 5,564 | 2026-12-14 | iFlytek's self-hosted enterprise skill registry: versioning, RBAC, audit logs, Docker/Kubernetes |
| [Databricks Marketplace skills](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills) | – | – | Governed SKILL.md skills from providers (NVIDIA first) installed into Unity Catalog; beta since 2026-12-01 |
| [LobeHub Skills](https://lobehub.com/skills) | – | – | SKILL.md bundle marketplace with versioned releases; claims 330k+ skills |
| [Cloudsmith AI Skills registry](https://docs.cloudsmith.com/formats/ai-skills) | – | – | Hosts, versions, caches (GitHub upstreams) and governs SKILL.md skills and Claude Code plugins with allow/deny policies and audit logs; early access |

## 5. Tooling (spec, CLI, convert, validate, security)

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | 43,594 | 2026-12-14 | `npx skills`, the open install CLI |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | 34,998 | 2026-12-14 | CLI to configure Claude Code (skills, agents, hooks) |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) ([agentskills.io](https://agentskills.io)) | 28,124 | 2026-11-04 | Open Agent Skills spec plus `skills-ref validate`; ~50 supporting clients |
| [agentsmd/agents.md](https://github.com/agentsmd/agents.md) | 26,008 | 2026-09-10 | The AGENTS.md standard |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,656 | 2026-12-11 | Security scanner for skills |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | 19,905 | 2026-12-14 | Optimizer/trainer for natural-language skills |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) | 15,503 | 2026-12-07 | Turns docs sites, repos and PDFs into skills |
| [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) | 4,183 | 2026-12-04 | A skill that builds and improves your other skills |
| [intellectronica/ruler](https://github.com/intellectronica/ruler) | 3,019 | 2026-12-09 | Same rules for all coding agents |
| [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | 2,836 | 2026-12-07 | Security scanner for skills |
| [rohitg00/skillkit](https://github.com/rohitg00/skillkit) | 1,596 | 2026-06-02 | Install, translate and share skills across agents |
| [dyoshikawa/rulesync](https://github.com/dyoshikawa/rulesync) | 1,724 | 2026-12-14 | Syncs rules and skills between agents |
| [jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager) | 1,076 | 2026-09-10 | Desktop app: write once, sync to 32 tools |
| [huggingface/upskill](https://github.com/huggingface/upskill) | 773 | 2026-10-27 | Generates and evaluates skills |
| [EverMind-AI/SkillCorpus](https://github.com/EverMind-AI/SkillCorpus) | 714 | 2026-12-03 | Turns SKILL.md files into a searchable corpus |
| [VikashLoomba/copilot-mcp](https://github.com/VikashLoomba/copilot-mcp) | 507 | 2026-06-15 | VS Code extension to find and install skills for Copilot |
| [K-Dense-AI/claude-skills-mcp](https://github.com/K-Dense-AI/claude-skills-mcp) | 410 | 2026-07-20 | MCP server for skill search |
| [VintLin/skill-flow](https://github.com/VintLin/skill-flow) | 272 | 2026-12-08 | Install and share skills across agents |
| [block/ai-rules](https://github.com/block/ai-rules) | 148 | 2026-12-10 | Manages rules and skills across agents |
| [microsoft/skill-recorder](https://github.com/microsoft/skill-recorder) | 6,019 | 2026-11-25 | Desktop app that records a work session and turns it into a reusable skill (Copilot SDK) |
| [cloudflare/agent-skills-discovery-rfc](https://github.com/cloudflare/agent-skills-discovery-rfc) | 417 | 2026-04-23 | Proposal for discovering Agent Skills via `.well-known` URIs (RFC 8615) |
| [refly-ai/refly](https://github.com/refly-ai/refly) | 7,579 | 2026-11-02 | Open-source visual builder for agent skills that run in Claude Code, Cursor and Codex |
| [benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench) | 1,965 | 2026-12-09 | Benchmark of how much skills help agents (dataset on Hugging Face below) |
| [Adyen/agent-marketplace](https://github.com/Adyen/agent-marketplace) | 101 | 2026-12-11 | Adyen's open-source CLI that installs shared skills, commands, subagents, hooks and MCP servers into each agent's format (released 2026-10-22) |
| [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) | 7,290 | 2026-12-11 | Autonomous skill optimizer: evaluate → improve → test → keep or roll back |
| [activeloopai/hivemind](https://github.com/activeloopai/hivemind) | 1,675 | 2026-11-11 | Turns agent traces into reusable skills shared across agents |
| [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) | 8,103 | 2026-12-08 | Desktop app to manage, sync and organize skills across 50+ coding tools |
| [skillland-io/skills](https://github.com/skillland-io/skills) | 158 | 2026-12-12 | Skills that validate, fix and build SKILL.md files with the Skillland validator |
| [itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet) | 563 | 2026-12-13 | "Typecheck your skills": turns CLAUDE.md/AGENTS.md/SKILL.md guardrails into deterministic lint rules enforced at tool-call time |
| [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) | 1,165 | 2026-12-13 | Security reviewer CLI + skill/Claude plugin; also audits AI-agent setup (skills, configs) for risky patterns |

## 6. GitLab and Hugging Face

| Project | ★ / likes | Updated | Description |
|---|---:|---|---|
| [gitlab-org/ai/skills](https://gitlab.com/gitlab-org/ai/skills) | 53 | 2026-12-14 | GitLab's official skills; also a Claude Code marketplace. GitLab Duo supports SKILL.md natively ([docs](https://docs.gitlab.com/user/duo_agent_platform/customize/agent_skills/)) |
| [hf-skills](https://huggingface.co/hf-skills) | – | – | Hugging Face org with skill Spaces (skill-finder, llm-trainer); `hf skills add` installs from the Hub |
| [benchflow/skillsbench](https://huggingface.co/datasets/benchflow/skillsbench) | 19 | 2026-06-16 | Skills benchmark dataset |
| [open-index/open-skills](https://huggingface.co/datasets/open-index/open-skills) | 18 | 2026-04-10 | Archive of skills.sh |

## Flagged / excluded

- [wanghuan9/skilldock](https://github.com/wanghuan9/skilldock) (Desktop skill manager; last recorded 607★, pushed 2026-10-03): GitHub API and public repository URL returned HTTP 404 on 2026-10-12 and again on 2026-10-19, 2026-10-26, 2026-11-02, 2026-11-16, 2026-12-07 and 2026-12-14 (the owner account `wanghuan9` also returns 404). Moved here with owner approval; retained for source accounting, excluded from indexing until available again.
- [numman-ali/openskills](https://github.com/numman-ali/openskills) (Cross-agent skills loader; 10,833★, last push 2026-01-18): no push for 9+ months as of 2026-12-14; removed from Tooling. Will be restored if development resumes.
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
- `xikhar/pixelcore` (2.9k★, 2 commits, created 2026-12-04) and `Jaksenc/icon-design` (758★, 1 commit, created 2026-12-09): star counts far out of line with substance (checked 2026-12-14).
- `wrong-nebula/sculta` (24.4k★, created 2026-12-02; 3D modeling engine) and `Misakago/langcore-live2d-studio` (3.2k★, created 2026-12-09; Live2D studio): tagged agent-skills but out of scope, with star growth out of line with age.
- Repos named `coregold-usdt-vcc-*` (280+ repos across many accounts, e.g. `dohocanis673-source`, `manassiradao368-tech`) tagged claude-skills: virtual-card promotion spam posing as Claude news/guides; do not install.
- Older than ~9 months: `flyeric0212/cursor-rules`, `ananddtyagi/cc-marketplace`.

> Before installing third-party skills, prefer official repos or run them through a scanner such as SkillSpector or cisco-ai-defense/skill-scanner.
