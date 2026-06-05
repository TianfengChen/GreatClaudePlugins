# Claude Code Plugin Catalog — Concise Edition

A fast-scan companion to [Plugin_List.md](Plugin_List.md). Plugins are ordered by where they earn their keep in the AI software-development workflow, and each lists only its few **signature** components with a one-line explanation.

**Workflow sequence:** Discover → Remember → Understand → Plan → Build → Review → Learn → Present → Extend

---

## 1 · Discover & Orient

- **Awesome Claude Plugins** — [quemsah/awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins)
  Ranked index of Claude plugins/skills/agents.
  - Top-100 leaderboard — popularity-ranked table by stars, subscribers, and adoption.
- **Claude Code Tips** — [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips)
  45 numbered tips, basics → advanced.
  - Git/GitHub workflow tips — commit, PR, and review patterns.
  - Context-management tips — staying productive past `/compact`.

## 2 · Remember

- **Claude-mem** — [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  Persistent cross-session memory, auto-injected at session start.
  - `mem-search` (skill) — natural-language query over project history with progressive disclosure.
  - `search` (MCP) — compact result index with observation IDs (~50–100 tokens each).
  - `SessionStart` (hook) — injects relevant memory from prior sessions at session open.

## 3 · Understand the Codebase

- **Understand-Anything** — [Lum1104/Understand-Anything](https://github.com/Lum1104/Understand-Anything)
  Multi-agent pipeline turning a repo into an interactive knowledge graph.
  - `/understand` — runs the pipeline and saves the knowledge graph.
  - `/understand-dashboard` — interactive, layer-colored graph dashboard.
  - `/understand-chat` — natural-language Q&A over the codebase.
- **Context7** — [upstash/context7](https://github.com/upstash/context7)
  Injects up-to-date, version-specific **library** docs into the prompt.
  - `resolve-library-id` — maps a library name to its Context7 docs ID.
  - `query-docs` — pulls current, version-pinned docs/examples for that library.
- **Claude Context** — [zilliztech/claude-context](https://github.com/zilliztech/claude-context)
  Semantic code search over your own repo via MCP + vector store.
  - `search_code` — hybrid BM25 + dense-vector search by intent, not keyword.
  - `index_codebase` — AST-aware chunked indexing into Milvus/Zilliz.
- **GitNexus** — [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)
  Local knowledge-graph code intelligence (also strong for review).
  - `query` — hybrid graph search (BM25 + semantic + reciprocal-rank fusion).
  - `impact` — blast-radius analysis with confidence scoring.
  - `Refactoring` (skill) — plan safe refactors using dependency mapping.
- **Google Code Wiki** — [Google service](https://developers.googleblog.com/introducing-code-wiki-accelerating-your-code-understanding/) — Google-hosted (no repo)
  Auto-regenerating Gemini wiki + chat for any repo.
  - Auto-synced wiki — regenerates within minutes of each commit.
  - Codebase chat — Gemini Q&A grounded in the whole repo, deep-linked to source.
- **LightRAG** — [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG)
  Knowledge-graph-enhanced RAG framework (EMNLP 2025) for grounding agents on docs.
  - `LightRAG` class — embeddable dual-level (vector + graph) retrieval library.
  - `lightrag-server` — REST API + WebUI for indexing, KG viz, and queries.

## 4 · Plan & Design

- **Superpowers** — [obra/superpowers](https://github.com/obra/superpowers)
  Design-first engineering methodology: brainstorm → plan → TDD → debug → review.
  - `brainstorming` — Socratic design refinement before any code.
  - `writing-plans` — structured multi-step plan from a spec.
  - `test-driven-development` — RED-GREEN-REFACTOR discipline.
  - `systematic-debugging` — four-phase root-cause analysis.
- **Skills for Real Engineers** — [mattpocock/skills](https://github.com/mattpocock/skills)
  Composable single-purpose skills across the whole dev loop.
  - `tdd` — red-green-refactor test-driven development loop.
  - `grill-me` — one-question-at-a-time interview that stress-tests a plan.
  - `diagnose` — structured reproduce → minimize → fix → regression-test loop.
- **Task Master** — [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master)
  Parses a PRD into a dependency-tracked task list agents work one at a time.
  - `parse_prd` — PRD document → initial structured task list.
  - `next_task` — picks the next task by priority and dependencies.
  - `expand_task` — breaks one task into granular subtasks.
- **Awesome Design MD** — [voltagent/awesome-design-md](https://github.com/voltagent/awesome-design-md)
  71 DESIGN.md files agents consume to match a brand's UI.
  - DESIGN.md library — pre-extracted palette, typography, and component specs.
  - Light/dark + "Do's and Don'ts" — per-system guardrails for agent-generated UI.

## 5 · Build & Execute

- **Awesome Claude Code Subagents** — [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)
  131+ specialist subagents Claude routes work to automatically.
  - `code-reviewer`, `security-auditor` — quality and security specialist agents.
  - `python-pro`, `rust-engineer` — deep per-language specialist agents.
  - `subagent-catalog` (skill) — browse and fetch agents from the collection.
- **Ruflo** — [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
  Agent-orchestration platform: self-organizing swarms + shared vector memory.
  - Swarm coordination — hierarchical/mesh/adaptive multi-agent topologies.
  - AgentDB memory — HNSW vector memory with sub-millisecond retrieval.
  - `coder`/`tester`/`reviewer` — 100+ specialist agent roles.
- **Ralph** — [snarktank/ralph](https://github.com/snarktank/ralph) + [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code)
  Autonomous loops that re-run until a PRD is fully built.
  - `ralph` — main loop driver; re-runs until completion or rate limit.
  - `prd` — generates a structured PRD from a feature description.
  - `ralph-monitor` — tmux live-monitoring dashboard (frankbria build).
- **Routines** — [Anthropic docs](https://code.claude.com/docs/en/routines) — Anthropic built-in
  Scheduled / API / GitHub-triggered cloud runs.
  - `/schedule` — create a routine in natural language ("daily PR review at 9am").
  - `/schedule list` — show all routines on the account.
  - `/schedule run` — trigger a routine immediately, bypassing its trigger.
- **Atomic Agents** — [BrainBlend-AI/atomic-agents](https://github.com/BrainBlend-AI/atomic-agents)
  Python framework for building strongly-typed agent pipelines (external).
  - `AtomicAgent` — core agent class to subclass for custom behavior.
  - `BaseIOSchema` — Pydantic typed I/O contract between agents.
  - `AtomicAssembler` — CLI for scaffolding projects and managing tools.
- **Caveman** — [juliusbrussee/caveman](https://github.com/juliusbrussee/caveman)
  ~75% output-token reduction across long build sessions.
  - `/caveman` — switch output-compression intensity (lite/full/ultra/文言文).
  - `/caveman:compress` — rewrite memory files to cut input tokens ~46%.
  - `/caveman-stats` — real token usage, savings, and cost report.

## 6 · Review & Document

- **Code Review** — [Anthropic](https://claude.com/plugins/code-review)
  5 parallel reviewer agents with 0–100 confidence filtering on PRs.
  - `/code-review` — runs CLAUDE.md-compliance, bug-detection, git-history, prior-comment, and comment-verification reviewers in parallel.
- **Code Simplifier** — [Anthropic](https://claude.com/plugins/code-simplifier)
  Autonomous agent that refines recently-changed code while preserving behavior.
  - code-simplifier (agent) — reduces nesting, improves naming, untangles conditionals ("simplify this component").
- **GitNexus** — [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)
  *(also under Understand)* — review-time code intelligence.
  - `impact` — pre-commit blast-radius assessment.
  - `detect_changes` — maps git diffs to affected processes and symbols.
  - `wiki` — LLM-generated docs from the knowledge graph.

## 7 · Learn & Compound

- **CLAUDE.md Management** — [Anthropic](https://claude.com/plugins/claude-md-management)
  Audits CLAUDE.md quality and captures session learnings into project memory.
  - `claude-md-improver` (skill) — scores CLAUDE.md files and suggests targeted fixes.
  - `/revise-claude-md` — captures discovered commands/patterns into the right CLAUDE.md with an approval diff.
- **Compound Engineering** — [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)
  Plan/build/review/learn loop that writes lessons back to the repo.
  - `/ce-plan` — turn a feature idea into a detailed implementation plan.
  - `/ce-work` — execute the plan with worktrees and task tracking.
  - `/ce-compound` — document learnings to make future work easier.
- **Hindsight** — [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
  Agent memory that learns over time (Retain/Recall/Reflect).
  - `Recall` — parallel semantic + keyword + graph + temporal retrieval, then rerank.
  - `Reflect` — generates insights from connections between existing memories.

## 8 · Present & Share

- **Frontend Slides** — [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides)
  Single-file HTML decks from scratch or from PPTX.
  - `/frontend-slides` — generate animation-rich HTML decks; convert `.pptx` → responsive web.

## 9 · Extend the Toolchain

- **Skill Creator** — [Anthropic](https://claude.com/plugins/skill-creator)
  Create, evaluate, and iterate on skills.
  - `/skill-creator` — interactive Q&A that scaffolds a complete `SKILL.md` directory.
  - Evaluation & iteration — generates the skill structure and helps refine triggers/edge cases.
- **Plugin Dev** — [anthropics/claude-code](https://github.com/anthropics/claude-code/tree/main/plugins/plugin-dev)
  Official toolkit for building and validating plugins.
  - `/create-plugin` — guided 8-phase plugin creation workflow.
  - `plugin-validator` (agent) — structural validation across plugin files.
  - `skill-development` (skill) — how to write a well-triggering skill.

---

*Concise edition. For full per-component descriptions and usage, see [Plugin_List.md](Plugin_List.md).*
