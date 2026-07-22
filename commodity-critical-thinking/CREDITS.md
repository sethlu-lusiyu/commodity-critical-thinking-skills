# 致谢与来源说明 (CREDITS)

本文档说明 `commodity-critical-thinking` 技能中，哪些机制是从公开来源移植/借鉴而来，哪些是本项目的原创架构。目的是避免把移植的机制误标为原创，也避免把原创设计误标为"业界标准做法"。

---

## 一、原创架构（本项目设计，非移植）

- **7层框架 (L0框架 → L6主体)**：本项目基于 Toulmin 式论证结构（一个论点可拆解为框架/证据/假设/推理/对抗/转化/主体 七个可检验层面）原创设计，用于系统化拆解商品期货研究观点。这不是任何已发表框架的移植。
- **交叉命中升级规则 (cross-hit escalation)**：当同一个薄弱环节被多个独立层级（如 L1证据 与 L4对抗 同时命中）时，自动升级严重度。经过研究（见下文"审查过但未采用"部分），**没有找到任何现成框架实现了这个"多命中→自动升级严重度"的具体机制**——最接近的类比是 `agent-review-panel` (MIT) 的 `[CONSENSUS]` 标签，但那只是一个"置信度"标注，不会自动改变严重度评级。因此，交叉命中升级规则是本项目的原创设计，仅在思路上受到该置信度标注机制的启发。
- **反宿命/让步协议的具体规则**（"仅当反驳直接命中核心论点且提供证据时才能让步"、"禁止连续无理让步"）：研究未找到任何论文或仓库逐字提出这两条具体规则。这是本项目基于以下两个来源做出的原创综合：(1) `agent-review-panel` (MIT) 中"若超过50%的立场变化没有新证据支撑则介入"的机制；(2) 论文 arXiv:2509.16533 关于 LLM 在对话式反驳下从56.5%跳升到86.0%让步率、以及"更愿意接受有说理但说理本身有问题的反驳"的实证发现。
- **技术路线切换规则**（"未发布观点用预验尸法、已完稿报告用全层扫描"）：研究未找到任何来源明确提出这一"按素材成熟度切换批判技术"的路由规则。这是本项目基于 Gary Klein 的预验尸法（见下文）与产品开发领域"评审严格度应匹配项目阶段"的通行惯例（如 PDR/CDR 分级评审）做出的原创综合，而非移植自某个单一命名框架。
- **三档严重度分级的具体命名与校准**（致命/重要/建议深挖，及"验证成本：小时级 vs 需等数据"这一维度）：三档严重度的*形式*受到 `devils-advocate.md` (MIT, alirezarezvani) 的 CRITICAL/HIGH/MEDIUM 三档启发，但具体的中文术语、判定标准，以及"验证成本"这个额外维度，是本项目针对商品期货研究场景的原创适配。

---

## 二、移植/借鉉的具体机制（含来源与许可）

### 领域方法论层（Phase 1 公开资料研究）

以下方法论概念来自公开的交易所教育资料、学术文献与财经报道，非任何人的私有成果，按学术/新闻引用惯例标注来源，不涉及"许可证"问题：

- **供需平衡表构造与"蛛网模型"缺陷**：CME Group 教育课程；Poitras, *Journal of the History of Economic Thought*（蛛网模型）；USDA WASDE/NASS 方法论文档。
- **基差与期限结构（Contango/Backwardation、便利收益）**：CME Group 教育课程与白皮书；Macrosynergy 研究笔记。
- **库存周期四阶段框架**：MacroMicro、Penpoin 等公开分析文章（"被动去库→主动补库→被动补库→主动去库"的表述）。
- **压榨/裂解/加工利润 (crush/crack/PTA margin)**：CME Group 大豆压榨利润与裂解价差官方指南；S&P Global Commodity Insights 关于 PTA 加工利润的报道。
- **季节性的统计检验方法**（样本量、样本内外检验、置换检验）：arXiv:1801.07941（虚假季节性检验方法）；Petrella et al. (Warwick working paper)。
- **交割/仓单机制案例**：
  - 2020年WTI原油负价格事件：CFTC 官方中期报告；MIT Sloan 与 Wharton 的事件研究。
  - 2022年LME镍逼仓事件：LME 委托 Oliver Wyman 撰写的独立调查最终报告（2023年1月）。
  - 2021年中国动力煤限价干预：Oxford Institute for Energy Studies 报告；彭博社报道。
  - 2022年印尼棕榈油出口禁令、印度小麦出口禁令：路透社、FAO GIEWS、USDA FAS 官方报告。
- **持仓与"price-in"分析（COT持仓、期权偏度）**：CFTC 官方 COT 报告方法论说明；期权行业委员会 (OIC) 公开教育材料。

### 批判方法论层（Phase 1 SOTA 机制研究）

以下为可合法复用（宽松许可证）并已核实许可证类型的开源项目，具体移植内容如下：

| 来源 | 许可证 | 移植的具体机制 |
|---|---|---|
| [`agent-review-panel`](https://github.com/wan-huiyan/agent-review-panel) (Huiyan Wan) | MIT | 严重度分级需以"已存在缺陷"证据支撑才能评为最高级；反修辞/反宿命检测思路（>50%立场变化无新证据时介入）；盲评（各评审独立打分后再对比，防止从众） |
| [`devils-advocate`](https://github.com/brandonsimpson/devils-advocate) (Brandon Simpson) | MIT | "禁止为显得严谨而制造问题"的止损规则；强制列出"未核实项"清单 |
| [`devils-advocate.md`](https://github.com/alirezarezvani/claude-skills) (Alireza Rezvani) | MIT | 三档严重度分级的形式；"不允许不提出风险就通过"的强制规则 |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) ([论文](https://arxiv.org/abs/2412.20138), Xiao et al. 2024) | Apache-2.0 | 多头/空头研究员辩论 + 组合经理作为最终裁决者的角色架构，启发本技能"裁定"环节的设计思路 |

**特别说明**：[`claude-devils-advocate`](https://github.com/richiethomas/claude-devils-advocate) (GPLv3) 仅作为思路参考（作者/评审多轮辩论、每轮必须提出实质性质疑），**未复制其任何文本或代码**，因其 GPLv3 许可证为著佐权性质，不适合在不触发相应义务的情况下直接移植进本项目。

### 反宿命/让步协议的研究支撑（非移植，仅为实证依据）

- Irving, Christiano, Amodei (2018), *AI Safety via Debate*, arXiv:1805.00899 — 辩论式验证的理论基础。
- Khan et al. (2024), *Debating with More Persuasive LLMs Leads to More Truthful Answers*, ICML 2024 Best Paper, arXiv:2402.06782。
- *Challenging the Evaluator: LLM Sycophancy Under User Rebuttal*, arXiv:2509.16533 — 本项目"评分者与作者需在独立上下文中"这一评测方法论的核心依据（论文明确建议"将互动重新设定为一个新会话中的评估任务"）。
- Panickssery et al. (2024), *LLM Evaluators Recognize and Favor Their Own Generations*, arXiv:2404.13076 — 支撑"批判不能由创作者自己完成"这一原则。
- Bai et al. (2022, Anthropic), *Constitutional AI: Harmlessness from AI Feedback*, arXiv:2212.08073 — "依据明确写下的准则做自我批判再修正"这一思路的背景参考。

### 技术路线切换的研究支撑（非移植，仅为实证依据）

- Klein, G. (2007), *Performing a Project Premortem*, *Harvard Business Review* — 预验尸法（prospective hindsight）原始出处。
- Mitchell, Russo, Pennington (1989) — "假设结果已经发生"可提升约30%的正确归因率，这一发现是预验尸法的实证基础。

---

## 三、明确排除的内容

- 本技能的 `references/` 与 `SKILL.md` 中**不包含任何研报原文**，也不包含任何付费数据源（隆众资讯、卓创资讯、钢联等）的具体数据内容——这些仅作为"应去哪里核实"的数据源指引出现在 `references/data-sources.md` 中，不转载其数据本身。
- Phase 1 研究中被明确"未找到可靠移植来源"的机制（详见上文各节的"原创架构"标注）不会被误标为移植自某个具体框架。
