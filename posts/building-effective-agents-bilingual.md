---
title: 构建有效 Agent：Anthropic 中英对照阅读笔记
date: 2026-10-03
tags: [AI, Agent, 阅读笔记]
summary: 按主题中英对照梳理 Anthropic 的 Agent 架构与工作流模式。
---

> **Bilingual reading companion / 中英对照阅读笔记**<br>
> Source / 原文：[Anthropic Engineering — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)（2024-12-19）<br>
> This file paraphrases the article section by section; it is not a line-by-line reproduction or translation. / 本文按原文结构概述要点，不是逐句复刻或全篇翻译。阅读时可点击原文查看图示及完整论证。

## 1. Core idea｜核心观点

**EN** — Start with the least complicated design that can meet the task's quality bar. A single model call with good context may be enough. Add multiple steps or autonomy only when evaluation shows a real benefit that justifies extra time, cost, and failure modes.

**中文** — 从能够达到质量要求的最简单方案开始。给单次模型调用提供合适的上下文，可能已经足够。只有评测证明收益确实存在、值得承担额外的耗时、费用和故障风险时，才增加多步骤流程或自主性。

## 2. Workflow vs. agent｜工作流与 Agent

**EN** — In a *workflow*, application code sets the sequence of model and tool calls in advance. In an *agent*, the model chooses its next steps and tools while working toward a goal. The key architectural question is who controls the path through the task.

**中文** — **工作流**由程序预先规定模型调用、工具调用和步骤顺序；**Agent**则由模型在完成目标的过程中选择下一步及所需工具。两者的关键区别在于：任务路径由程序控制，还是由模型动态决定。

| Situation / 情况 | Likely starting point / 建议起点 |
|---|---|
| Clear, short task / 清晰且简短的任务 | One model call / 单次模型调用 |
| Stable sequence of subtasks / 步骤固定的任务 | Workflow / 工作流 |
| Unpredictable steps requiring decisions / 步骤难以预知、需要动态决策 | Agent / Agent |

## 3. Frameworks｜框架

**EN** — Frameworks can speed up initial development by packaging model calls, tool definitions, and orchestration. Their abstractions can also hide the prompts and intermediate responses that you need for debugging. Understand the underlying behavior, and consider direct API calls when the pattern is simple.

**中文** — 框架把模型调用、工具定义和流程编排封装起来，有助于快速起步；但抽象层也可能遮住调试时最需要看的提示词与中间结果。应弄清框架底层的实际行为；模式简单时，可以直接使用 API。

## 4. Foundation: augmented LLM｜基础：增强型 LLM

**EN** — The common building block is a model with access to retrieval, tools, and memory. The model may formulate a search, select a tool, or decide what information should persist. These capabilities work best when their interfaces and descriptions are clear for the model to use.

**中文** — 常见基础单元是具备检索、工具和记忆能力的模型。模型可以自行组织搜索、选择工具，并判断哪些信息值得保留。要让这些能力真正发挥作用，接口和说明必须足够清晰，便于模型正确使用。

## 5. Five workflow patterns｜五种工作流模式

### 5.1 Prompt chaining｜提示词串联

**EN** — Split a task into ordered model calls, each using the previous result. Add checks between steps when useful. This fits work that naturally has a fixed sequence, such as outlining, validating the outline, and then writing.

**中文** — 将任务拆成有先后顺序的模型调用，每一步接收上一步的结果；必要时在步骤之间设置检查。适合可以自然拆成固定阶段的工作，例如先列提纲、核验提纲，再写正文。

### 5.2 Routing｜路由

**EN** — Classify an incoming request and send it to the process best suited to that category. This is useful when different request types need different prompts, tools, or models, and the initial classification is reliable.

**中文** — 先判断请求属于哪一类，再送往最适合该类别的处理流程。当不同类型的请求需要不同提示词、工具或模型，而且分类足够可靠时，这种模式很有用。

### 5.3 Parallelization｜并行化

**EN** — Run independent subtasks at the same time, or run multiple attempts on the same task and combine their judgments. Parallel work can reduce elapsed time; multiple perspectives can improve confidence when the extra computation is worthwhile.

**中文** — 可以同时处理互不依赖的子任务，也可以让多个模型调用分别尝试同一任务，再汇总判断。前者可缩短总耗时；后者在值得付出额外计算成本时，可提高结论的可信度。

### 5.4 Orchestrator and workers｜统筹者与执行者

**EN** — A central model decides how to break down the current task, assigns the resulting work to other model calls, and combines their outputs. This helps when the necessary subtasks depend on the specific input and cannot be fully listed beforehand.

**中文** — 由中心模型根据当前任务动态拆分工作，交给其他模型调用执行，最后汇总结果。当所需子任务取决于具体输入、无法预先列全时，这种方式比较合适。

### 5.5 Evaluator and optimizer｜评估者与改进者

**EN** — One model produces a candidate; another assesses it against explicit criteria and offers feedback. The cycle repeats when the evaluation can identify meaningful improvements, as in nuanced writing or complex research.

**中文** — 一个模型生成候选结果，另一个依据明确标准进行评估并提出反馈；如果评估能发现有价值的改进，就继续迭代。这适用于讲究细节的写作、复杂检索等任务。

## 6. Autonomous agents｜自主 Agent

**EN** — An agent can plan, use tools, inspect results from the environment, and revise its next action until the task is done. This is useful for open-ended work with an unknown number of steps. Give it reliable feedback from the environment, sensible stopping rules, and opportunities for human judgment where needed.

**中文** — Agent 可以规划、调用工具、检查环境反馈，再决定下一步，直到任务完成。它适用于步骤数量事先无法确定的开放式工作。设计时应提供可靠的环境反馈、合理的停止条件，并在需要判断的节点引入人工参与。

**EN** — Greater autonomy can also raise cost and let small mistakes accumulate. Test agent behavior thoroughly in a controlled environment and define safeguards suited to the task.

**中文** — 自主性越高，成本也可能越高，小错误还可能在连续步骤中累积。因此应在可控环境里充分测试，并针对具体任务设置保护措施。

## 7. Combining patterns｜组合使用

**EN** — These patterns are building blocks, not a required ladder. A system can mix them as its task demands. Measure actual outcomes before adding architectural complexity.

**中文** — 这些模式是可组合的积木，并非必须逐级采用的阶梯。系统可以按任务需要组合它们；是否增加复杂度，应由实际效果决定。

## 8. Practical settings｜实践场景

**EN** — Customer support is promising because the work joins conversation, access to customer information, and concrete actions such as updating a case. Coding is promising because tests and other checks can give an agent feedback as it revises a solution. Human review still matters for requirements that automated checks cannot fully capture.

**中文** — 客户支持适合 Agent，是因为它同时涉及对话、客户信息查询和更新工单等实际操作。编程任务也适合，因为测试等检查能为 Agent 修改方案提供反馈。不过，对自动化检查无法完整表达的系统要求，仍需人工审查。

## 9. Designing tools for models｜为模型设计工具

**EN** — Tool definitions deserve the same care as user-facing interfaces. Choose inputs and output formats that are easy for a model to produce correctly. Descriptions should explain purpose, required parameters, examples, edge cases, and how similar tools differ. Run representative examples, inspect mistakes, and adjust the interface to make common errors less likely.

**中文** — 工具定义值得像面向人的界面一样认真设计。输入与输出格式应便于模型正确生成；说明应写清用途、必填参数、示例、边界情况，以及相似工具之间的区别。通过代表性案例观察错误，再调整接口，让常见失误更难发生。

**EN** — The article's concrete example concerns file paths: a tool that accepted relative paths caused errors after the working directory changed. Requiring absolute paths removed that ambiguity.

**中文** — 原文举了文件路径的例子：工作目录改变后，接受相对路径的工具容易出错；改为要求绝对路径，就消除了这一歧义。

## 10. Three design reminders｜三条设计提醒

1. **Keep the system simple. / 保持系统简洁。**
2. **Make the agent's reasoning process and actions visible. / 让 Agent 的计划过程与行动可见。**
3. **Treat tool interfaces and testing as core design work. / 把工具接口与测试视为核心设计工作。**

## Quick glossary｜速查术语

| English | 中文 | Meaning / 含义 |
|---|---|---|
| Agentic system | 智能体系统 | A broad term covering fixed workflows and autonomous agents / 包括固定工作流与自主 Agent 的统称 |
| Workflow | 工作流 | A predefined path through model and tool calls / 预先设定模型与工具调用路径的系统 |
| Agent | 自主 Agent | A model that dynamically chooses steps and tools / 动态选择步骤和工具的模型系统 |
| Retrieval | 检索 | Bringing relevant external information into context / 将相关外部信息引入上下文 |
| Tool use | 工具调用 | Letting a model request an external action or computation / 让模型请求外部操作或计算 |
| ACI (agent-computer interface) | Agent 与计算机交互界面 | The tool interface presented to the model / 提供给模型使用的工具界面 |

---

**Reading note / 阅读提示：** The source page notes that its tooling discussion reflects the state of December 2024 and points readers to newer materials for Anthropic's current approach. / 原页面提示：其中的工具生态介绍反映的是 2024 年 12 月的情况；Anthropic 在页面中另提供了了解当前做法的更新资料。
