# Claude Code 插件目录 — 精简版

[Plugin_List_zh.md](Plugin_List_zh.md) 的快速浏览伴侣。插件按其在 AI 软件开发流程中的发力阶段排序，每个仅列出少数几个 **代表性** 组件，并附一句说明。

**工作流顺序：** 发现 → 记忆 → 理解 → 规划 → 构建 → 审查 → 学习 → 演示 → 扩展

---

## 1 · 发现与定位

- **Awesome Claude Plugins** — [quemsah/awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins)
  按热度排名的 Claude 插件/skill/agent 索引。
  - Top-100 排行榜 —— 按 star、订阅、采用度排序的排行表。
- **Claude Code Tips** — [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips)
  45 条编号贴士，入门 → 高阶。
  - Git/GitHub 工作流贴士 —— 提交、PR、评审套路。
  - 上下文管理贴士 —— 超出 `/compact` 限制后仍保持高效。

## 2 · 记忆

- **Claude-mem** — [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  跨会话持久记忆，会话开始时自动注入。
  - `mem-search`（skill）—— 自然语言查询项目历史，渐进式披露。
  - `search`（MCP）—— 带观察 ID 的紧凑结果索引（每条约 50–100 token）。
  - `SessionStart`（hook）—— 会话开始时注入历史会话的相关记忆。

## 3 · 理解代码库

- **Understand-Anything** — [Lum1104/Understand-Anything](https://github.com/Lum1104/Understand-Anything)
  把仓库变成交互式知识图谱的多 agent 流水线。
  - `/understand` —— 运行流水线并保存知识图谱。
  - `/understand-dashboard` —— 按架构层着色的交互式图谱仪表盘。
  - `/understand-chat` —— 基于知识图谱的自然语言问答。
- **Context7** — [upstash/context7](https://github.com/upstash/context7)
  把最新、版本精确的 **第三方库** 文档注入 prompt。
  - `resolve-library-id` —— 把库名映射到 Context7 文档 ID。
  - `query-docs` —— 拉取该库当前、版本锁定的文档与示例。
- **Claude Context** — [zilliztech/claude-context](https://github.com/zilliztech/claude-context)
  通过 MCP + 向量库对你的仓库做语义代码搜索。
  - `search_code` —— 混合 BM25 + 稠密向量、按意图而非关键词检索。
  - `index_codebase` —— AST 感知分块索引到 Milvus/Zilliz。
- **GitNexus** — [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)
  本地知识图谱代码智能（也很适合审查）。
  - `query` —— 混合图搜索（BM25 + 语义 + 倒数排名融合）。
  - `impact` —— 带置信度评分的影响半径分析。
  - `Refactoring`（skill）—— 用依赖图规划安全重构。
- **Google Code Wiki** — [Google 服务](https://developers.googleblog.com/introducing-code-wiki-accelerating-your-code-understanding/) — Google 托管（无仓库）
  为任意仓库自动重建的 Gemini wiki + 聊天。
  - 自动同步 wiki —— 每次提交后数分钟内重建。
  - 代码库聊天 —— 基于整库、深链到源文件的 Gemini 问答。
- **LightRAG** — [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG)
  知识图谱增强的 RAG 框架（EMNLP 2025），为 agent 提供有据可依的文档上下文。
  - `LightRAG` 类 —— 可嵌入的双层（向量 + 图）检索库。
  - `lightrag-server` —— 提供索引、KG 可视化、查询的 REST API + WebUI。

## 4 · 规划与设计

- **Superpowers** — [obra/superpowers](https://github.com/obra/superpowers)
  设计先行的工程方法论：头脑风暴 → 规划 → TDD → 调试 → 评审。
  - `brainstorming` —— 写代码前的苏格拉底式设计精炼。
  - `writing-plans` —— 从 spec 产出多步结构化计划。
  - `test-driven-development` —— RED-GREEN-REFACTOR 纪律。
  - `systematic-debugging` —— 四阶段根因分析。
- **Skills for Real Engineers** — [mattpocock/skills](https://github.com/mattpocock/skills)
  覆盖整个开发循环的可组合单一职责 skill。
  - `tdd` —— 红-绿-重构测试驱动开发循环。
  - `grill-me` —— 一次一个问题、压力测试方案的访谈。
  - `diagnose` —— 复现 → 最小化 → 修复 → 回归测试的结构化调试循环。
- **Task Master** — [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master)
  把 PRD 解析成带依赖追踪的任务列表，agent 一次做一个。
  - `parse_prd` —— PRD 文档 → 初始结构化任务列表。
  - `next_task` —— 按优先级与依赖确定下一个任务。
  - `expand_task` —— 把单个任务拆成更细的子任务。
- **Awesome Design MD** — [voltagent/awesome-design-md](https://github.com/voltagent/awesome-design-md)
  71 份供 agent 复刻品牌 UI 的 DESIGN.md。
  - DESIGN.md 库 —— 预提取的色板、字体、组件规格。
  - 亮/暗 + "Do's and Don'ts" —— 每套体系的 agent 生成 UI 守则。

## 5 · 构建与执行

- **Awesome Claude Code Subagents** — [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)
  131+ 个专精子代理，Claude 自动路由任务。
  - `code-reviewer`、`security-auditor` —— 质量与安全专精 agent。
  - `python-pro`、`rust-engineer` —— 各语言深度专精 agent。
  - `subagent-catalog`（skill）—— 浏览并拉取集合中的 agent。
- **Ruflo** — [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
  agent 编排平台：自组织 swarm + 共享向量记忆。
  - swarm 协调 —— hierarchical/mesh/自适应多 agent 拓扑。
  - AgentDB 记忆 —— 亚毫秒级检索的 HNSW 向量记忆。
  - `coder`/`tester`/`reviewer` —— 100+ 专精 agent 角色。
- **Ralph** — [snarktank/ralph](https://github.com/snarktank/ralph) + [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code)
  自主循环，反复运行直到 PRD 全部完成。
  - `ralph` —— 主循环驱动器；运行至完成或达到限速。
  - `prd` —— 从特性描述生成结构化 PRD。
  - `ralph-monitor` —— tmux 实时监控仪表盘（frankbria 版）。
- **Routines** — [Anthropic 文档](https://code.claude.com/docs/en/routines) — Anthropic 内置
  定时 / API / GitHub 触发的云端运行。
  - `/schedule` —— 用自然语言创建 routine（「每天 9am 评审 PR」）。
  - `/schedule list` —— 列出账户上所有 routine。
  - `/schedule run` —— 立即触发 routine，跳过其触发器。
- **Atomic Agents** — [BrainBlend-AI/atomic-agents](https://github.com/BrainBlend-AI/atomic-agents)
  构建强类型 agent 流水线的 Python 框架（外部）。
  - `AtomicAgent` —— 可继承自定义的核心 agent 类。
  - `BaseIOSchema` —— agent 之间的 Pydantic 类型化 I/O 契约。
  - `AtomicAssembler` —— 项目脚手架与工具管理 CLI。
- **Caveman** — [juliusbrussee/caveman](https://github.com/juliusbrussee/caveman)
  长构建会话中输出 token 减少约 75%。
  - `/caveman` —— 切换输出压缩强度（lite/full/ultra/文言文）。
  - `/caveman:compress` —— 改写记忆文件，输入 token 削减约 46%。
  - `/caveman-stats` —— 真实 token 用量、节省与成本报告。

## 6 · 审查与文档

- **Code Review** — [Anthropic](https://claude.com/plugins/code-review)
  对 PR 用 5 个并行评审 agent + 0–100 置信度过滤。
  - `/code-review` —— 并行运行 CLAUDE.md 合规、bug 检测、git 历史、历史评论、注释核验等评审员。
- **Code Simplifier** — [Anthropic](https://claude.com/plugins/code-simplifier)
  自主 agent，在保留行为的前提下精炼最近改动的代码。
  - code-simplifier（agent）—— 降低嵌套、改善命名、理顺条件分支（「简化这个组件」）。
- **GitNexus** — [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)
  *（亦见「理解」）* —— 审查阶段的代码智能。
  - `impact` —— 提交前影响半径评估。
  - `detect_changes` —— 把 git diff 映射到受影响的流程与符号。
  - `wiki` —— 基于知识图谱用 LLM 生成文档。

## 7 · 学习与沉淀

- **CLAUDE.md Management** — [Anthropic](https://claude.com/plugins/claude-md-management)
  审计 CLAUDE.md 质量并把会话经验沉淀进项目记忆。
  - `claude-md-improver`（skill）—— 给 CLAUDE.md 打分并给出针对性改进建议。
  - `/revise-claude-md` —— 把发现的命令/模式以审批 diff 写入合适的 CLAUDE.md。
- **Compound Engineering** — [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)
  plan/build/review/learn 循环，把经验写回仓库。
  - `/ce-plan` —— 把特性想法转成详细实施计划。
  - `/ce-work` —— 用 worktree + 任务追踪执行计划。
  - `/ce-compound` —— 沉淀经验让未来工作更轻松。
- **Hindsight** — [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
  会随时间学习的 agent 记忆（Retain/Recall/Reflect）。
  - `Recall` —— 并行语义 + 关键词 + 图 + 时间检索，再重排。
  - `Reflect` —— 从既有记忆的连接生成洞察。

## 8 · 演示与分享

- **Frontend Slides** — [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides)
  从零或由 PPTX 生成单文件 HTML 演示稿。
  - `/frontend-slides` —— 生成动画丰富的 HTML 演示；把 `.pptx` 转为响应式 web。

## 9 · 扩展工具链

- **Skill Creator** — [Anthropic](https://claude.com/plugins/skill-creator)
  创建、评估并迭代 skill。
  - `/skill-creator` —— 交互式 Q&A，脚手架出完整的 `SKILL.md` 目录。
  - 评估与迭代 —— 生成 skill 结构并帮助打磨触发条件与边缘情况。
- **Plugin Dev** — [anthropics/claude-code](https://github.com/anthropics/claude-code/tree/main/plugins/plugin-dev)
  构建并验证插件的官方工具包。
  - `/create-plugin` —— 8 阶段引导式插件创建工作流。
  - `plugin-validator`（agent）—— 对插件文件做结构化验证。
  - `skill-development`（skill）—— 如何写出触发良好的 skill。

---

*精简版。完整的逐组件说明与用法见 [Plugin_List_zh.md](Plugin_List_zh.md)。*
