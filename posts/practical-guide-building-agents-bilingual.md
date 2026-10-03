---
title: 构建 Agent 实用指南：OpenAI 中英对照阅读笔记
date: 2026-10-03
tags: [AI, Agent, 阅读笔记]
summary: 中英对照梳理 Agent 的模型、工具、编排、护栏与人工接管。
---

> **Bilingual reading companion / 中英对照阅读笔记**<br>
> Source / 原文：[OpenAI — A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)<br>
> This file paraphrases the guide by topic. It is not a line-by-line reproduction or translation; use the source for its full examples, diagrams, and code. / 本文按主题概述指南内容，不是逐句复刻或全篇翻译；完整示例、图示和代码请参阅原文。

## 1. What counts as an agent?｜什么算 Agent？

**EN** — An agent carries out a user's task by deciding how to move through a workflow. It uses a model to choose actions, recognizes when the task is complete, and can recover or hand control back when it cannot proceed. It also uses tools to read from or act on external systems within defined limits.

**中文** — Agent 代用户执行任务，并在过程中决定工作流如何推进。它用模型选择行动、判断任务何时完成；遇到问题时可修正做法，无法继续时可交还控制权。它还会在规定范围内使用工具，读取外部信息或对外部系统采取行动。

**EN** — Merely placing an LLM inside an application does not make that application an agent. The model needs a role in controlling task execution.

**中文** — 应用里加入 LLM，并不自动意味着它是 Agent；关键在于模型是否参与控制任务的执行过程。

## 2. When to build one｜何时适合构建 Agent？

**EN** — Look for tasks where ordinary rules or fixed automation are hard to maintain: decisions depend on context, exceptions are frequent, or the inputs are mostly unstructured documents and conversation. Confirm that the use case truly needs this flexibility before accepting the added complexity.

**中文** — 优先考虑规则和固定自动化难以胜任的任务：判断高度依赖上下文、例外情况较多，或输入主要是文档和对话等非结构化内容。先验证场景确实需要这种灵活性，再承担 Agent 带来的额外复杂度。

| Signal / 判断信号 | Example / 例子 |
|---|---|
| Context-sensitive judgment / 依赖上下文的判断 | Deciding whether a refund request qualifies / 判断退款申请是否符合条件 |
| Rules that keep growing / 规则不断膨胀 | Reviewing a vendor against many security requirements / 按大量安全要求审核供应商 |
| Unstructured information / 非结构化信息 | Understanding an insurance claim from documents and dialogue / 从文档与对话中理解保险理赔申请 |

## 3. Three foundations｜三个基础要素

**EN** — The guide organizes an agent around three parts: a **model** for decisions, **tools** for gathering information and taking action, and **instructions** that specify its job and boundaries. Their quality matters more than architectural sophistication at the start.

**中文** — 指南将 Agent 的基础归纳为三部分：负责决策的**模型**、用于获取信息和执行操作的**工具**，以及规定任务与边界的**指令**。在初期，这三部分的质量比复杂的架构更重要。

## 4. Selecting models｜选择模型

**EN** — First establish a quality baseline with a model capable of handling the hardest parts of the task. Build evaluations around the required level of accuracy. Then test whether smaller, faster models can handle simpler steps without dropping below that standard.

**中文** — 先用能够处理任务难点的模型建立质量基线，并用评测明确所需准确度。之后再测试较小、较快的模型能否承担简单步骤，同时维持质量标准。

**EN** — Different stages can use different models. Treat cost and latency optimization as an evidence-based second step, guided by task-level results.

**中文** — 不同阶段可以使用不同模型。成本与延迟优化应以各阶段的实际评测结果为依据，在质量达标后再做。

## 5. Defining tools｜定义工具

**EN** — Tools connect an agent to the world outside the model. The guide groups them into **data tools** that retrieve context, **action tools** that change external state, and **orchestration tools** that call another agent. Make definitions consistent, reusable, well documented, and tested.

**中文** — 工具让 Agent 能够与模型之外的系统交互。指南将它们分为三类：获取上下文的**数据工具**、修改外部状态的**操作工具**，以及调用其他 Agent 的**编排工具**。工具定义应统一、可复用、有清晰文档，并经过测试。

**EN** — If a legacy system lacks an API, interface-based computer use may be another way to interact with it. As tools multiply, inspect whether their purpose or parameters overlap enough to confuse tool selection.

**中文** — 如果旧系统没有 API，也可以考虑通过界面操作与之交互。工具增多时，应检查它们的用途或参数是否过于相似，以免模型选错工具。

## 6. Writing instructions｜编写指令

**EN** — Turn existing policies and procedures into instructions that describe concrete actions. Break dense material into manageable steps, state the expected output of each step, and spell out how to handle missing information or common exceptions.

**中文** — 把现有政策和操作流程转成指向具体行动的指令。将密集资料拆成易执行的步骤，写清每一步应产生什么结果，并说明信息缺失或常见例外出现时该怎么办。

**EN** — A useful instruction says what the agent should do next, not only what principles it should remember. For example, it may direct the agent to request an order number before looking up an account.

**中文** — 好的指令不仅告诉 Agent 要遵守什么原则，还会说明下一步具体做什么。例如，在查询账户前先向用户索取订单号。

## 7. Orchestration: start with one agent｜编排：先从单 Agent 开始

**EN** — A single agent with suitable tools and instructions can cover many tasks. It normally runs in a loop: inspect the current state, choose an action, observe the result, and continue until it reaches a defined exit condition. Exit conditions may include a final answer, a particular structured result, an error, or a turn limit.

**中文** — 一个配备合适工具和指令的 Agent 就能完成许多任务。它通常循环运行：查看当前状态、选择行动、观察结果，再继续，直到触发明确的退出条件。退出条件可以是最终答复、特定结构化结果、错误，或达到轮次上限。

**EN** — Prompt templates can help one agent serve related scenarios without maintaining a separate prompt for every variation. Begin splitting work only when the single agent's behavior shows a real problem.

**中文** — 提示词模板可以让单个 Agent 适应相近场景，而不必为每种变化维护独立提示词。只有单 Agent 的实际表现暴露出明确问题时，再考虑拆分。

## 8. When multiple agents help｜何时使用多 Agent？

**EN** — Multiple agents may help if instructions become full of branches or the agent repeatedly chooses the wrong tool, even after tool names and descriptions are improved. The number of tools alone is not the deciding factor; overlap and ambiguity matter.

**中文** — 如果指令充满分支，或者改进工具名称和说明后，Agent 仍持续选错工具，多 Agent 可能有帮助。工具数量本身并非决定因素；工具之间的重叠和歧义更重要。

### Manager pattern｜管理者模式

**EN** — One agent keeps control of the user interaction and calls specialist agents as tools. It is a good fit when a single point should coordinate work and combine results.

**中文** — 一个 Agent 持续掌控用户交互，把专业 Agent 当作工具调用。若需要统一协调任务并整合结果，这种模式较合适。

### Handoff pattern｜交接模式

**EN** — One agent transfers control to another specialist, which takes over the next part of the workflow and may interact with the user directly. It fits situations such as triaging a request to the team best equipped to handle it.

**中文** — 一个 Agent 把控制权交给另一个专业 Agent，由后者接手后续流程，也可能直接与用户交流。它适合将请求分流到最适合处理的专业角色等场景。

## 9. Guardrails｜护栏

**EN** — Combine safeguards that address the actual risks of the use case. Examples in the guide include scope checks, detection of malicious instructions, privacy filtering, content moderation, tool-level restrictions, deterministic rules, and output validation. These checks complement authentication, authorization, and ordinary application security.

**中文** — 应针对具体场景的实际风险组合护栏。指南中的例子包括范围检查、恶意指令识别、隐私信息过滤、内容审核、工具权限限制、确定性规则和输出校验。这些检查还需与身份认证、授权和常规应用安全措施配合。

**EN** — Assess tools by the consequences of using them: reading versus writing, reversibility, account permissions, and possible financial impact. Higher-risk actions deserve stronger checks and, when appropriate, human approval.

**中文** — 应按工具使用后果评估风险：是读取还是写入、能否撤销、涉及哪些账户权限、可能产生多大财务影响。高风险操作需要更严格的检查，并在适当情况下交由人工批准。

## 10. Human intervention and rollout｜人工接管与上线

**EN** — Provide a path for a person to take over when the agent repeatedly fails, reaches a retry limit, or faces a sensitive action. This is especially useful early in deployment, when real usage exposes cases missed by initial testing.

**中文** — 当 Agent 反复失败、达到重试上限，或即将执行敏感操作时，应有人工接管路径。上线初期尤其需要这种机制，因为真实使用会暴露初期测试遗漏的情况。

**EN** — Deploy gradually. Validate the initial agent with real users, collect failures as evaluation cases, and expand capability only after the foundations and safeguards prove dependable.

**中文** — 逐步上线：先让初始版本接受真实用户检验，把失败案例纳入评测，再在基础能力和护栏可靠之后扩展功能。

## Quick glossary｜速查术语

| English | 中文 | Meaning / 含义 |
|---|---|---|
| Agent | Agent／智能体 | A system that decides and acts through a workflow / 在工作流中自主决策并行动的系统 |
| Tool | 工具 | An interface for reading information or taking action / 读取信息或执行操作的接口 |
| Instruction | 指令 | Rules and procedures that shape agent behavior / 规范 Agent 行为的规则与流程 |
| Orchestration | 编排 | How one or more agents proceed and coordinate / 一个或多个 Agent 如何推进与协作 |
| Handoff | 交接 | Transfer of workflow control to another agent / 把工作流控制权转交给另一 Agent |
| Guardrail | 护栏 | A check or restriction around agent behavior / 对 Agent 行为施加的检查或限制 |
| Evaluation (eval) | 评测 | A repeatable way to measure whether behavior meets a target / 可重复衡量行为是否达标的方法 |

---

**Reading note / 阅读提示：** The guide contains product and code examples that may age; consult current official OpenAI documentation before implementing them. / 指南中的产品和代码示例可能随时间变化；实际实现时应以最新的 OpenAI 官方文档为准。
