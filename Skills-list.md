# AI Agent Skills – curated list

A curated overview of AI-agent skill projects: SKILL.md-based Agent Skills (Claude Code / Anthropic), Cursor rules and plugins, Codex/OpenAI skills, awesome lists, marketplaces, registries and tooling.

- **Last updated:** 2026-12-28
- **Updated:** weekly (automated research, verified against the GitHub API)
- ★ = GitHub stars at time of update. "Updated" = last push (UTC).
- Abandoned (~9+ months without a push), empty and suspicious repos are left out. Star counts in this space are very high; they are reported as shown, not verified as organic.

## Changes this week

- **Added (official):** adaptyteam/paywall-expert (Adapty's Claude Code skill/plugin for paywall and pricing decisions; created 2026-12-24).
- **Added (collections):** gwevans/skills (`deslop-ui` skill that removes AI slop from UI; created 2026-12-22).
- **Stars/dates refreshed** for all 188 listed GitHub repos (plus GitLab/Hugging Face entries); none archived, renamed or newly abandoned. Biggest ★ movers: nextlevelbuilder/ui-ux-pro-max-skill (+7.9k), mattpocock/skills (+4.7k), affaan-m/ECC (+4.7k), heygen-com/hyperframes (+4.0k), obra/superpowers (+3.2k).
- **Removed:** none this week.
- **Flagged:** ClickFix malware-lure repos posing as Claude Code, Codex/OpenAI Agents SDK, OpenHands, Cursor rules and other agent tools (e.g. `margaretthompson1990/claude-code-skills`, `forgwe958/claude-code-cli`, `cachekernel2/openai-agents-sdk`, `adelcetin/openhands`; 307 repos created 2026-12-22 found, all pointing to the same `file-installer[.]cc` download, matching AIR Security's "Naughty List" report of 2026-12-26); `binkljinokef/anthropics-skills` (copies the `anthropics/skills` name, no SKILL.md) and look-alike "What is ...?"/tutorial repos `bharinosha/security-audit-skill` and `khang99kl/claude-skills-zh` (no SKILL.md, all link the same Telegram channel). skills.sh leaderboard manipulation continued after LeaderboardCoup (JFrog, 2026-12-21).

## 1. Official repos (vendors and orgs)

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | 212,904 | 2026-12-22 | Reference Agent Skills repo (docx/pdf/pptx/xlsx, frontend-design, skill-creator, claude-api) |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 160,737 | 2026-12-28 | Claude Code; `plugins/` holds the official example plugins |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,792 | 2026-12-25 | Anthropic's directory of high-quality Claude Code plugins |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | 38,715 | 2026-12-18 | Plugins and skills for knowledge workers (Claude Cowork) |
| [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community) | 5,030 | 2026-12-16 | Community plugin marketplace (read-only mirror) |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,496 | 2026-12-25 | GitHub's community instructions, agents and skills for Copilot |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 36,448 | 2026-12-11 | Vercel's official skills (React best practices, web design guidelines) |
| [openai/skills](https://github.com/openai/skills) | 30,850 | 2026-10-28 | Skills catalog for Codex |
| [openai/plugins](https://github.com/openai/plugins) | 13,372 | 2026-12-23 | OpenAI/Codex plugins |
| [huggingface/skills](https://github.com/huggingface/skills) | 11,576 | 2026-12-17 | Hugging Face skills (hf-cli, training, datasets, evals) |
| [cursor/plugins](https://github.com/cursor/plugins) | 28,165 | 2026-12-27 | Cursor plugin specification and official plugins |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 19,100 | 2026-12-22 | Google's Agent Skills for the Stitch MCP server |
| [google/agents-cli](https://github.com/google/agents-cli) | 6,654 | 2026-12-23 | Google CLI plus skills for building and evaluating agents (ADK) |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 8,472 | 2026-12-18 | Skills for the Gemini API and SDK |
| [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) | 3,930 | 2026-09-01 | Gemini CLI extension for spec-driven development |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 9,195 | 2026-12-23 | Security research and audit skills |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | 10,452 | 2026-12-21 | Remotion's official skills |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 115,178 | 2026-12-28 | HeyGen's HTML-to-video skills |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,177 | 2026-12-28 | Alibaba open-source code-review tool with bundled agent skills (deterministic + LLM) |
| [larksuite/cli](https://github.com/larksuite/cli) | 18,505 | 2026-12-25 | Official Lark/Feishu CLI with many skills |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,951 | 2026-12-15 | Google Workspace CLI with bundled AI agent skills (Drive, Gmail, Calendar, Docs, Sheets, Chat, Admin) |
| [microsoft/skills](https://github.com/microsoft/skills) | 3,385 | 2026-12-25 | Microsoft skills, MCP servers and AGENTS.md for its SDKs |
| [microsoft/azure-skills](https://github.com/microsoft/azure-skills) | 1,730 | 2026-12-25 | Official Azure skills plus MCP configuration |
| [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills) | 1,267 | 2026-12-28 | Power Platform plugin marketplace |
| [cloudflare/skills](https://github.com/cloudflare/skills) | 3,801 | 2026-12-17 | Cloudflare skills |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | 3,301 | 2026-12-17 | Supabase skills |
| [expo/skills](https://github.com/expo/skills) | 4,477 | 2026-12-18 | Expo/EAS skills |
| [stripe/ai](https://github.com/stripe/ai) | 2,175 | 2026-12-24 | Stripe's AI toolkit (includes skills) |
| [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) | 1,759 | 2026-10-08 | React Native skills from Callstack |
| [browserbase/skills](https://github.com/browserbase/skills) | 3,775 | 2026-12-18 | Browserbase's official agent skills for web access and browser automation |
| [matlab/matlab-agentic-toolkit](https://github.com/matlab/matlab-agentic-toolkit) | 1,498 | 2026-12-21 | MATLAB skills for agents |
| [matlab/simulink-agentic-toolkit](https://github.com/matlab/simulink-agentic-toolkit) | 1,541 | 2026-12-17 | MathWorks' Simulink skills plus MCP tools for Model-Based Design (Claude Code, Copilot, Codex, Gemini CLI) |
| [getsentry/skills](https://github.com/getsentry/skills) | 1,279 | 2026-12-22 | Sentry's skills |
| [awslabs/agent-plugins](https://github.com/awslabs/agent-plugins) | 972 | 2026-12-24 | AWS agent plugins and skills |
| [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills) | 963 | 2026-11-04 | HashiCorp skills and Claude Code plugins |
| [firebase/agent-skills](https://github.com/firebase/agent-skills) | 568 | 2026-12-24 | Firebase skills |
| [mongodb/agent-skills](https://github.com/mongodb/agent-skills) | 225 | 2026-12-25 | Official MongoDB agent skills (Atlas, schema, query, search) |
| [redis/agent-skills](https://github.com/redis/agent-skills) | 187 | 2026-11-05 | Redis' official collection of agent skills |
| [neondatabase/agent-skills](https://github.com/neondatabase/agent-skills) | 130 | 2026-12-27 | Neon Postgres skills |
| [google/skills](https://github.com/google/skills) | 27,863 | 2026-12-27 | Agent Skills for Google products and technologies |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 90,653 | 2026-12-17 | Cloudflare's multi-phase security-audit skill with verified findings |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 276,754 | 2026-12-28 | Hermes Agent with built-in SKILL.md support |
| [NousResearch/hermes-official-plugins](https://github.com/NousResearch/hermes-official-plugins) | 1,014 | 2026-12-28 | Nous Research's official first-party plugins for Hermes Agent (plugin catalog) |
| [android/skills](https://github.com/android/skills) | 11,200 | 2026-12-24 | Android's official Agent Skills (SKILL.md) based on developer.android.com guidance |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,261 | 2026-12-24 | Tencent's CLI + extension that lets agents use your real, logged-in browser |
| [dotnet/skills](https://github.com/dotnet/skills) | 6,650 | 2026-12-27 | Microsoft .NET team's skills for .NET and C# (100+ SKILL.md) |
| [BuilderIO/skills](https://github.com/BuilderIO/skills) | 4,722 | 2026-12-18 | Builder.io's small, composable agent skills (`npx @agent-native/skills`) |
| [apify/agent-skills](https://github.com/apify/agent-skills) | 2,558 | 2026-12-10 | Apify's agent skills for web scraping and Actors |
| [WordPress/agent-skills](https://github.com/WordPress/agent-skills) | 2,495 | 2026-12-21 | WordPress' official skills (blocks, themes, plugins, best practices) |
| [Kotlin/kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills) | 1,198 | 2026-12-08 | JetBrains/Kotlin agent skills for Kotlin projects |
| [laravel/agent-skills](https://github.com/laravel/agent-skills) | 758 | 2026-12-17 | Laravel's official agent skills |
| [elastic/agent-skills](https://github.com/elastic/agent-skills) | 622 | 2026-12-24 | Elastic's official skills (50+ SKILL.md) |
| [ClickHouse/agent-skills](https://github.com/ClickHouse/agent-skills) | 589 | 2026-12-21 | Official skills for ClickHouse and ClickHouse Cloud |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,492 | 2026-12-27 | Google's Elephant-Goldfish Model plugin/skills: deep-context agent drafts specs, zero-context subagents review them |
| [google-deepmind/science-skills](https://github.com/google-deepmind/science-skills) | 3,908 | 2026-11-10 | Google DeepMind's science skills for grounded, token-efficient agentic scientific workflows |
| [typesafe-ai/skills](https://github.com/typesafe-ai/skills) | 2,958 | 2026-10-23 | TypeSafe's official skill/Claude Code plugin for its System One API (typed decisions, e.g. Jev) |
| [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | 2,274 | 2026-10-27 | Epic Games' Claude Code plugin: `unreal-mcp` skill plus hooks to drive Unreal Editor via MCP |
| [MicrosoftDocs/Agent-Skills](https://github.com/MicrosoftDocs/Agent-Skills) | 847 | 2026-12-27 | Microsoft Learn's curated skills for Microsoft and Azure services |
| [dbt-labs/dbt-agent-skills](https://github.com/dbt-labs/dbt-agent-skills) | 799 | 2026-12-07 | dbt Labs' official skills for working with dbt projects |
| [TheQtCompanyRnD/agent-skills](https://github.com/TheQtCompanyRnD/agent-skills) | 613 | 2026-12-01 | The Qt Company's official Qt/QML skills (Claude Code, Codex, Copilot, Gemini) |
| [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills) | 454 | 2026-12-28 | Databricks' skills and plugins for Claude Code, Cursor and Codex |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | 21,938 | 2026-11-30 | Jane Street's agent skills repo (released 2026-11-03; first skill: `socratic-tutor`) |
| [MiniMax-AI/mcode-stack](https://github.com/MiniMax-AI/mcode-stack) | 800 | 2026-11-11 | Workflows and skills the MiniMax Code team uses to build MiniMax Code |
| [nestjs/agent-skills](https://github.com/nestjs/agent-skills) | 197 | 2026-12-09 | NestJS team's official agent skills for the Nest framework (Node.js) |
| [Esri/esri-developer-agent-skills](https://github.com/Esri/esri-developer-agent-skills) | 66 | 2026-12-17 | Esri's official agent skills for ArcGIS development |
| [d2lang/d2](https://github.com/d2lang/d2) | 26,320 | 2026-12-28 | D2 diagram language; ships an official `skills/d2` agent skill (`npx skills add d2lang/d2`, added 2026-12-01) |
| [adaptyteam/paywall-expert](https://github.com/adaptyteam/paywall-expert) | 1,241 | 2026-12-24 | Adapty's Claude Code skill/plugin for paywall and pricing decisions in subscription apps (ship, hold or roll back) |

## 2. Large community collections

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | 344,672 | 2026-12-25 | Skills framework and development methodology (brainstorming, TDD, debugging) |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 358,801 | 2026-12-27 | Engineering skills; most-installed source on skills.sh |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 174,082 | 2026-12-27 | UI/UX design skill for many agents |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,092 | 2026-12-23 | Token-saving skill plus proxy |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 127,061 | 2026-12-23 | Production-grade engineering skills |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,764 | 2026-12-28 | Open-source design plugin/harness with a large SKILL.md library (prototypes, landing pages, slides) |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 134,338 | 2026-12-28 | Design-taste skills against generic "AI slop" |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 114,769 | 2026-12-28 | Agent skill that turns ideas or codebases into interactive architecture diagrams |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 131,848 | 2026-12-28 | Design-language skill |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 91,155 | 2026-12-28 | AI job-search agent skills: board scan, CV scoring, resume/cover letters, interview prep |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 84,392 | 2026-12-26 | Editorial diagram-design skill (44 types, HTML/SVG) for Claude Code, Codex, Cursor, Copilot |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 68,897 | 2026-12-25 | Marketing, CRO and SEO skills |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,966 | 2026-12-21 | Large library of science skills |
| [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 58,458 | 2026-12-28 | Academic/research skills for Nature-style writing, figures and literature search |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 68,823 | 2026-12-28 | Skills for designers and engineers |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,193 | 2026-12-28 | Plugin marketplace for Claude Code, Codex, Cursor, OpenCode and Copilot |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,148 | 2026-12-27 | Turns technical book PDFs into ready-to-use Claude Code skills |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 31,699 | 2026-12-05 | 380+ skills, agents and commands |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,839 | 2026-12-27 | Persistent file-based planning for coding agents (crash-proof plans, session recovery) |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | 29,032 | 2026-11-08 | 100+ product-management skills |
| [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | 28,780 | 2026-11-20 | Popular Chinese skills collection |
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | 26,573 | 2026-12-28 | Compound Engineering plugin (Claude Code, Codex, Cursor) |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 33,318 | 2026-10-18 | Skill that builds interactive isometric illustrations of machines and systems (SVG, WebGL, 3D) |
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | 15,494 | 2026-10-11 | AI research and ML-engineering skills |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | 12,825 | 2026-12-23 | 67 full-stack skills |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | 32,931 | 2026-12-27 | HTML-native design skill: web/app prototypes, editable PPTX, animation, infographics (Chinese/English) |
| [titanwings/distilly](https://github.com/titanwings/distilly) | 27,500 | 2026-10-13 | Distills how people think into reusable skills (formerly Colleague Skill) |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | 10,386 | 2026-12-28 | Skills, tools and knowledge base that let coding agents mod almost any PC game (with fal MCP) |
| [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 9,218 | 2026-12-27 | Art-animation skill: 35+ art styles and 9 narration grammars rendered in code (Chinese/English) |
| [Mindrally/skills](https://github.com/Mindrally/skills) | 340 | 2026-10-08 | 255+ skills converted from Cursor rules |
| [Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills) | 241 | 2026-12-20 | Minecraft modding/server skills for Codex and Claude Code |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 330,584 | 2026-12-28 | Agent harness system (formerly everything-claude-code): skills, memory, security |
| [garrytan/gstack](https://github.com/garrytan/gstack) | 146,109 | 2026-12-28 | Garry Tan's Claude Code setup: opinionated role skills (CEO, designer, eng manager, QA) |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 88,218 | 2026-12-28 | Research skill across Reddit, X, YouTube, HN and the web |
| [blader/humanizer](https://github.com/blader/humanizer) | 85,109 | 2026-12-24 | Skill that removes signs of AI-generated writing |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | 67,990 | 2026-12-10 | Skill that keeps agent answers short and ADHD-friendly (stops burying the answer) |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,097 | 2026-12-14 | Obsidian skills (CLI, Markdown, Bases, Canvas) from Obsidian's CEO |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 18,733 | 2026-12-27 | 74 game-dev skills (Godot, Unity, Unreal, Phaser, three.js, Bevy) |
| [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | 31,808 | 2026-10-30 | Skill for polished HTML slide decks (editorial magazine and Swiss layouts) |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,866 | 2026-12-26 | Popular Chinese skills collection (goal-setting, writing, analysis) |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,214 | 2026-12-13 | Skills for web design, knowledge retrieval and image generation |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | 11,515 | 2026-12-26 | Turns text, code, Terraform/K8s, SQL and API specs into draw.io diagrams |
| [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | 12,749 | 2026-12-26 | UI skills for design engineers |
| [antfu/skills](https://github.com/antfu/skills) | 6,178 | 2026-12-15 | Anthony Fu's curated agent skills (Vue/Vite ecosystem) |
| [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | 41,452 | 2026-12-25 | Skill that distills how anyone thinks (mental models, decision heuristics, style) into a reusable skill (Chinese/English) |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 29,488 | 2026-12-24 | AI video skill for Claude Code and Codex: cinematic, editable product promos with Remotion |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,400 | 2026-12-28 | ARIS: Markdown-only skills for autonomous ML research with cross-model review |
| [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | 8,484 | 2026-12-11 | Product-management skills framework for Claude Code, Cowork, Codex and other agents |
| [tw93/Waza](https://github.com/tw93/Waza) | 7,775 | 2026-12-27 | Familiar engineering habits packaged as skills for Claude Code, Codex and Cursor |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 62,002 | 2026-12-26 | Academic research skills for Claude Code: research → write → review → revise → finalize |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,100 | 2026-12-24 | SEO skill for Claude Code with 29 sub-skills and 20 sub-agents (technical SEO, E-E-A-T, schema) |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 18,587 | 2026-12-24 | Agent Skills for context engineering, multi-agent architectures and production agent systems |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 14,674 | 2026-12-26 | Agent skills for building polished interfaces (UI craft, animation, design details) |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 14,402 | 2026-12-21 | Agent skills for designers and builders using Codex, Claude, Cursor and other coding agents |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 8,369 | 2026-12-24 | Performance skills/plugin for Claude Code and Codex: profiles a slow command, tries changes, keeps what is faster |
| [ibelick/skills](https://github.com/ibelick/skills) | 3,861 | 2026-12-22 | ibelick's new skills set (extract/refine taste, product films, device frames, canvases); companion to ui-skills |
| [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | 2,579 | 2026-12-26 | Agent skill: film a place on your phone, get it back in Blender at real size |
| [Intelfy-Co/virality-skills](https://github.com/Intelfy-Co/virality-skills) | 716 | 2026-12-27 | Agent skills for making games people click on, built on Intelfy's free game data API |
| [gwevans/skills](https://github.com/gwevans/skills) | 804 | 2026-12-26 | Skills for coding agents; `deslop-ui` removes AI slop from UI (less text, fewer borders, better layout) |

## 3. Awesome lists

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,366 | 2026-09-18 | The biggest Claude Skills list |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,929 | 2026-12-28 | Claude Code skills, hooks, commands and plugins |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | 54,491 | 2026-12-21 | 5,400+ OpenClaw skills, categorized |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55,538 | 2026-12-27 | Large skills catalog plus a local catalog tool |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 41,282 | 2026-05-30 | The canonical Cursor rules list |
| [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) | 38,657 | 2026-12-27 | 1,000+ skills from official teams and the community |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,690 | 2026-07-26 | Codex skills |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 16,218 | 2026-04-28 | Claude Skills list (updates have slowed) |
| [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) | 10,588 | 2026-11-02 | Claude Skills list |
| [VoltAgent/awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents) | 6,708 | 2026-12-21 | Curated list of 130+ specialized Codex subagents |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,541 | 2026-12-28 | Tutorials and skill directories |
| [Prat011/awesome-llm-skills](https://github.com/Prat011/awesome-llm-skills) | 1,941 | 2026-07-14 | LLM and agent skills |
| [hashgraph-online/awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) | 1,791 | 2026-12-28 | Codex plugins and skills |
| [ccplugins/awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) | 1,052 | 2026-08-12 | Claude Code plugins |
| [spencerpauly/awesome-cursor-skills](https://github.com/spencerpauly/awesome-cursor-skills) | 923 | 2026-12-25 | Cursor skills |
| [ZeroPointRepo/awesome-hermes-skills](https://github.com/ZeroPointRepo/awesome-hermes-skills) | 748 | 2026-12-21 | Hermes Agent skills |
| [quemsah/awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins) | 1,858 | 2026-12-27 | Automated index of Claude Code plugins with adoption metrics |
| [lawve-ai/awesome-legal-skills](https://github.com/lawve-ai/awesome-legal-skills) | 1,054 | 2026-12-27 | Agent Skills for legal work |
| [0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) | 6,201 | 2026-12-27 | Independent directory of Hermes Agent skills, plugins, memory providers and tools |
| [libukai/awesome-agent-skills](https://github.com/libukai/awesome-agent-skills) | 5,262 | 2026-10-25 | The Ultimate Guide to Agent Skills: quick start, resources, curated skills and tools (Chinese/English) |
| [composio-community/awesome-claude-plugins](https://github.com/composio-community/awesome-claude-plugins) | 2,039 | 2026-11-05 | Curated list of Claude Code plugins (commands, agents, hooks, MCP servers) |
| [LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills) | 2,288 | 2026-12-24 | Curated collection of 2,700+ harness-agnostic agent skills |
| [The-Web-Scraping-Insider/awesome-web-scraping-skills](https://github.com/The-Web-Scraping-Insider/awesome-web-scraping-skills) | 322 | 2026-12-27 | Curated, auto-ranked list of web-scraping Agent Skills (ScrapeOps) |

## 4. Marketplaces and registries

| Site / repo | ★ | Updated | Description |
|---|---:|---|---|
| [skills.sh](https://skills.sh) | – | – | Vercel's skills directory with install leaderboard (`npx skills`) |
| [SkillsMP](https://skillsmp.com) | – | – | Aggregator claiming 3M+ skills from GitHub; REST API and MCP server |
| [Smithery skills](https://smithery.ai/skills) | – | – | Skill registry with install counts |
| [claude-plugins.dev](https://claude-plugins.dev) ([source](https://github.com/Kamalnrf/claude-plugins)) | 565 | 2026-12-14 | Registry plus `npx claude-plugins` CLI |
| [cursor.directory](https://cursor.directory) | – | – | Cursor plugins, rules and MCP servers |
| [ClawHub](https://clawhub.ai) ([openclaw/clawhub](https://github.com/openclaw/clawhub)) | 9,606 | 2026-12-27 | OpenClaw skill and plugin registry |
| [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) | 3,911 | 2026-12-27 | Hub for skills, plugins and marketplaces |
| [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | 1,366 | 2026-12-12 | Curated Claude Code marketplace |
| [numman-ali/n-skills](https://github.com/numman-ali/n-skills) | 1,052 | 2026-09-12 | Curated marketplace (Claude Code, Codex, openskills) |
| [LinklyAI/best-skills](https://github.com/LinklyAI/best-skills) | 871 | 2026-12-28 | Daily Top 100 skills ranking |
| [trailofbits/skills-curated](https://github.com/trailofbits/skills-curated) | 560 | 2026-12-27 | Community-vetted marketplace |
| [skilld-dev/skilld](https://github.com/skilld-dev/skilld) | 342 | 2026-12-07 | Open-source alternative to skills.sh |
| [jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace) | 3,011 | 2026-12-28 | Model-agnostic skills marketplace with adapters for several agents |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | 7,318 | 2026-12-25 | Validated skill registry for coding agents (Claude Code, Cursor, Copilot, Antigravity) |
| [iflytek/skillhub](https://github.com/iflytek/skillhub) | 5,622 | 2026-12-28 | iFlytek's self-hosted enterprise skill registry: versioning, RBAC, audit logs, Docker/Kubernetes |
| [Databricks Marketplace skills](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills) | – | – | Governed SKILL.md skills from providers (NVIDIA first) installed into Unity Catalog; beta since 2026-12-01 |
| [LobeHub Skills](https://lobehub.com/skills) | – | – | SKILL.md bundle marketplace with versioned releases; claims 330k+ skills |
| [Cloudsmith AI Skills registry](https://docs.cloudsmith.com/formats/ai-skills) | – | – | Hosts, versions, caches (GitHub upstreams) and governs SKILL.md skills and Claude Code plugins with allow/deny policies and audit logs; early access |

## 5. Tooling (spec, CLI, convert, validate, security)

| Repo | ★ | Updated | Description |
|---|---:|---|---|
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | 45,408 | 2026-12-23 | `npx skills`, the open install CLI |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | 35,277 | 2026-12-28 | CLI to configure Claude Code (skills, agents, hooks) |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) ([agentskills.io](https://agentskills.io)) | 28,478 | 2026-11-04 | Open Agent Skills spec plus `skills-ref validate`; ~50 supporting clients |
| [agentsmd/agents.md](https://github.com/agentsmd/agents.md) | 26,244 | 2026-09-10 | The AGENTS.md standard |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,881 | 2026-12-18 | Security scanner for skills |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | 20,358 | 2026-12-28 | Optimizer/trainer for natural-language skills |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) | 15,569 | 2026-12-16 | Turns docs sites, repos and PDFs into skills |
| [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) | 4,286 | 2026-12-23 | A skill that builds and improves your other skills |
| [intellectronica/ruler](https://github.com/intellectronica/ruler) | 3,031 | 2026-12-26 | Same rules for all coding agents |
| [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | 2,931 | 2026-12-23 | Security scanner for skills |
| [rohitg00/skillkit](https://github.com/rohitg00/skillkit) | 1,605 | 2026-06-02 | Install, translate and share skills across agents |
| [dyoshikawa/rulesync](https://github.com/dyoshikawa/rulesync) | 1,778 | 2026-12-28 | Syncs rules and skills between agents |
| [jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager) | 1,082 | 2026-09-10 | Desktop app: write once, sync to 32 tools |
| [huggingface/upskill](https://github.com/huggingface/upskill) | 777 | 2026-10-27 | Generates and evaluates skills |
| [EverMind-AI/SkillCorpus](https://github.com/EverMind-AI/SkillCorpus) | 725 | 2026-12-24 | Turns SKILL.md files into a searchable corpus |
| [VikashLoomba/copilot-mcp](https://github.com/VikashLoomba/copilot-mcp) | 507 | 2026-06-15 | VS Code extension to find and install skills for Copilot |
| [K-Dense-AI/claude-skills-mcp](https://github.com/K-Dense-AI/claude-skills-mcp) | 410 | 2026-07-20 | MCP server for skill search |
| [VintLin/skill-flow](https://github.com/VintLin/skill-flow) | 270 | 2026-12-28 | Install and share skills across agents |
| [block/ai-rules](https://github.com/block/ai-rules) | 148 | 2026-12-10 | Manages rules and skills across agents |
| [microsoft/skill-recorder](https://github.com/microsoft/skill-recorder) | 6,059 | 2026-11-25 | Desktop app that records a work session and turns it into a reusable skill (Copilot SDK) |
| [cloudflare/agent-skills-discovery-rfc](https://github.com/cloudflare/agent-skills-discovery-rfc) | 421 | 2026-04-23 | Proposal for discovering Agent Skills via `.well-known` URIs (RFC 8615) |
| [refly-ai/refly](https://github.com/refly-ai/refly) | 7,616 | 2026-12-23 | Open-source visual builder for agent skills that run in Claude Code, Cursor and Codex |
| [benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench) | 1,988 | 2026-12-09 | Benchmark of how much skills help agents (dataset on Hugging Face below) |
| [Adyen/agent-marketplace](https://github.com/Adyen/agent-marketplace) | 102 | 2026-12-28 | Adyen's open-source CLI that installs shared skills, commands, subagents, hooks and MCP servers into each agent's format (released 2026-10-22) |
| [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) | 7,489 | 2026-12-24 | Autonomous skill optimizer: evaluate → improve → test → keep or roll back |
| [activeloopai/hivemind](https://github.com/activeloopai/hivemind) | 1,685 | 2026-12-16 | Turns agent traces into reusable skills shared across agents |
| [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) | 8,293 | 2026-12-25 | Desktop app to manage, sync and organize skills across 50+ coding tools |
| [skillland-io/skills](https://github.com/skillland-io/skills) | 156 | 2026-12-19 | Skills that validate, fix and build SKILL.md files with the Skillland validator |
| [itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet) | 618 | 2026-12-27 | "Typecheck your skills": turns CLAUDE.md/AGENTS.md/SKILL.md guardrails into deterministic lint rules enforced at tool-call time |
| [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) | 1,387 | 2026-12-27 | Security reviewer CLI + skill/Claude plugin; also audits AI-agent setup (skills, configs) for risky patterns |

## 6. GitLab and Hugging Face

| Project | ★ / likes | Updated | Description |
|---|---:|---|---|
| [gitlab-org/ai/skills](https://gitlab.com/gitlab-org/ai/skills) | 53 | 2026-12-23 | GitLab's official skills; also a Claude Code marketplace. GitLab Duo supports SKILL.md natively ([docs](https://docs.gitlab.com/user/duo_agent_platform/customize/agent_skills/)) |
| [hf-skills](https://huggingface.co/hf-skills) | – | – | Hugging Face org with skill Spaces (skill-finder, llm-trainer); `hf skills add` installs from the Hub |
| [benchflow/skillsbench](https://huggingface.co/datasets/benchflow/skillsbench) | 19 | 2026-06-16 | Skills benchmark dataset |
| [open-index/open-skills](https://huggingface.co/datasets/open-index/open-skills) | 19 | 2026-04-10 | Archive of skills.sh |

## Flagged / excluded

- [wanghuan9/skilldock](https://github.com/wanghuan9/skilldock) (Desktop skill manager; last recorded 607★, pushed 2026-10-03): GitHub API and public repository URL returned HTTP 404 on 2026-10-12 and again on 2026-10-19, 2026-10-26, 2026-11-02, 2026-11-16, 2026-12-07, 2026-12-14 and 2026-12-28 (the owner account `wanghuan9` also returns 404). Moved here with owner approval; retained for source accounting, excluded from indexing until available again.
- [numman-ali/openskills](https://github.com/numman-ali/openskills) (Cross-agent skills loader; 10,849★, last push 2026-01-18): no push for 9+ months as of 2026-12-14; removed from Tooling. Will be restored if development resumes.
- skills.sh leaderboard entries with install counts far out of line with GitHub activity (e.g. `prime-skills/runcomfy-agent-skills`, `flowkit-labs/skills`, `lllllllama/RigorPilot-Skills`).
- Repos copying the `obra/superpowers` name (`101-skills/superpowers`, `qu-skills/superpowers`).
- `mukul975/Anthropic-Cybersecurity-Skills` (35.4k★): uses "Anthropic" in its name but is not from Anthropic.
- `DietrichGebert/ponytail` (182k★, single skill, unclear star origin) and `anbeime/skill` (points to an external store).
- `Jakeschincariol/*-skill` series (`replica-skill` 7.0k★, `day-trader-skill` 4.4k★, `instagram-agent-skill` 4.4k★, `youtube-agent-skill` 4.2k★, `linkedin-agent-skill` 3.0k★, `founder-skill` 2.3k★, `arena-skill` 1.2k★, `trader-skill` 1.1k★, plus 8 smaller ones): near-identical "Eleven free Claude skills" repos with few commits (checked 2026-11-02); stars out of line with substance.
- `morluto/rea` (419.9k★, created 2026-04-14): reverse-engineering tool tagged agent-skills; out of scope and star count out of line with age. `unclebob/ub-mode` (6.4k★, 4 commits, no description).
- `*/GitHub-Copilot-app` clones (e.g. `trackersnailgrip/GitHub-Copilot-app`, `TrapBladesmith/GitHub-Copilot-app`; 8+ throwaway accounts, all created 2026-11-14 with ~375–385★ each): impersonate GitHub's Copilot app; do not install.
- `voyager67/JaneStreet-Agentic-Skills` (34★, single account, created 2026-11-11): uses the Jane Street name but is not from Jane Street (official repo is janestreet/agent_skills).
- `benjitaylor/skills` (4.5k★, 3 commits) and `sybil-solutions/skill-distill` (1.3k★, 2 commits): star counts far out of line with substance (checked 2026-12-07).
- ClickFix malware-lure repos created 2026-12-22 on fresh accounts, posing as Windows builds of agent tools, skills and rules (e.g. `margaretthompson1990/claude-code-skills`, `forgwe958/claude-code-cli`, `putramartins6/opencode-ai`, `cachekernel2/openai-agents-sdk`, `adelcetin/openhands`, `Chauhanfatih/cursor-project-rules`, `Moreiramarilyn/cursor-rules`, `raniaalmeida54/windsurf-rules`, `newshellowl9899/copilot-instructions`; ~440–455★ each): README links to a GitHub Pages "reference" page whose hidden `install-link` points to `file-installer[.]cc`, the download server AIR Security tied to a remote-control bot (report of 2026-12-26); 307 such repos found. Do not install.
- `binkljinokef/anthropics-skills` (207★, created 2026-12-26, no SKILL.md): copies the `anthropics/skills` name; tutorial-style repo linking a Telegram channel. `bharinosha/security-audit-skill` (205★, created 2026-12-26) and `khang99kl/claude-skills-zh` (335★, created 2026-12-20): same template, no SKILL.md, same Telegram channel (checked 2026-12-28).
- skills.sh: JFrog's LeaderboardCoup (2026-12-21; thousands of fake skills with inflated install counts, Windows infostealer) was followed by three more malicious-skill crews reported by AIR Security on 2026-12-26; treat skills.sh install counts and "SAFE" badges with caution.
- `DeadInternetStudios/dead-internet-skills` (150★, 2 commits, no description, created 2026-12-16; checked 2026-12-21).
- `DeadInternetStudios/100x-engineer-skill` (4.9k★, created 2026-11-23): unverifiable "former Cursor engineer" / "formally verified" claims, rapid star growth.
- `xikhar/pixelcore` (2.9k★, 2 commits, created 2026-12-04) and `Jaksenc/icon-design` (758★, 1 commit, created 2026-12-09): star counts far out of line with substance (checked 2026-12-14).
- `wrong-nebula/sculta` (24.4k★, created 2026-12-02; 3D modeling engine) and `Misakago/langcore-live2d-studio` (3.2k★, created 2026-12-09; Live2D studio): tagged agent-skills but out of scope, with star growth out of line with age.
- Repos named `coregold-usdt-vcc-*` (280+ repos across many accounts, e.g. `dohocanis673-source`, `manassiradao368-tech`) tagged claude-skills: virtual-card promotion spam posing as Claude news/guides; do not install.
- Older than ~9 months: `flyeric0212/cursor-rules`, `ananddtyagi/cc-marketplace`.

> Before installing third-party skills, prefer official repos or run them through a scanner such as SkillSpector or cisco-ai-defense/skill-scanner.
