---
title: Claude 工具调用：中英对照阅读笔记
date: 2026-10-03
tags: [AI, API, 工具调用, 阅读笔记]
summary: 中英对照梳理 Claude 客户端与服务端工具的调用流程。
---

> **Bilingual reading companion / 中英对照阅读笔记**<br>
> Source / 原文：[Claude Platform Docs — Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)<br>
> This is a topic-by-topic paraphrase, not a complete translation or a copy of the code samples. / 本文按主题概述文档，不是完整翻译，也不复刻代码示例。

## 1. What tool use means｜工具调用是什么？

**EN** — Tool use lets Claude request functions that your application defines or use tools provided by Anthropic. Tool descriptions help Claude decide when a tool fits the user's request. The response contains a structured call that can be executed by your application or Anthropic's infrastructure.

**中文** — 工具调用让 Claude 请求应用程序定义的函数，或使用 Anthropic 提供的工具。工具说明帮助 Claude 判断何时调用；响应中的结构化调用可以由应用程序执行，也可以由 Anthropic 的基础设施执行。

## 2. Client tools and server tools｜客户端工具与服务端工具

| Type | English | 中文 |
|---|---|---|
| Client tool | Your application executes the operation and sends the result back. | 由你的应用执行操作，再把结果发回模型。 |
| Server tool | Anthropic executes the operation on its infrastructure. | 由 Anthropic 在其基础设施上执行。 |

**EN** — User-defined functions and some Anthropic-specified tools, such as shell or text editing, are client tools. Examples of server tools in the overview include web search, web fetch, code execution, and tool search. The place where a tool runs determines who must handle execution, access, and results.

**中文** — 用户自定义函数，以及部分由 Anthropic 提供结构定义的工具（如 shell、文本编辑）属于客户端工具。概览中的服务端工具例子包括网页搜索、网页获取、代码执行和工具搜索。工具运行的位置决定了谁负责执行、访问控制和结果处理。

## 3. The client-tool round trip｜客户端工具往返流程

| Step | English | 中文 |
|---|---|---|
| 1 | Send the user request and a tool definition with an input schema. | 发送用户请求和含输入 Schema 的工具定义。 |
| 2 | Claude may return a `tool_use` block and stop for execution. | Claude 可返回 `tool_use` 内容块，等待执行。 |
| 3 | Your code checks and executes the requested operation. | 你的代码检查并执行所请求的操作。 |
| 4 | Send a `tool_result` tied to the call's identifier. | 用调用标识关联 `tool_result` 并返回。 |
| 5 | Claude continues with a reply or further tool calls. | Claude 继续回复，或提出后续工具调用。 |

**EN** — A tool request is not proof that your function has run. Preserve the assistant's tool-use content and return the matching result in the conversation so Claude can continue with the right context.

**中文** — 工具请求不代表函数已经执行。应保留助手的工具调用内容，并在对话中返回相应结果，让 Claude 基于正确上下文继续处理。

## 4. When Claude calls a tool｜Claude 何时调用工具？

**EN** — With automatic tool choice, Claude decides each turn whether a described tool is needed or whether it can answer directly. Prompt instructions can influence this behavior, while `tool_choice` can impose a stronger requirement or restriction.

**中文** — 使用自动选择时，Claude 每轮判断是否需要所描述的工具，或能否直接回答。提示词可以影响这种行为，而 `tool_choice` 可以施加更明确的要求或限制。

**EN** — If required parameters are missing, model behavior may vary: it might ask for information or infer a value. Design the interface and instructions so that sensitive or consequential arguments are confirmed rather than guessed.

**中文** — 必填参数缺失时，模型的做法可能不同：它可能追问，也可能推断一个值。对敏感或影响较大的参数，应通过接口和指令要求确认，避免猜测。

## 5. Defining and handling tools｜定义与处理工具

**EN** — A custom client tool needs a clear name, description, and `input_schema`. Your application parses `tool_use` blocks, handles errors, and returns `tool_result` blocks. The overview points to dedicated documentation for schema design, call handling, and parallel calls.

**中文** — 自定义客户端工具需要清楚的名称、说明和 `input_schema`。应用程序解析 `tool_use` 内容块、处理错误，并返回 `tool_result`。概览还链接了 Schema 设计、调用处理和并行调用的专门文档。

**EN** — The SDK's Tool Runner can manage the execution-and-return loop for suitable client tools. A custom loop gives the application direct control over validation, permissions, and retries.

**中文** — SDK 的 Tool Runner 可以替合适的客户端工具管理“执行后返回结果”的循环。自行实现循环则能直接控制参数校验、权限与重试。

## 6. Strict and parallel use｜严格模式与并行调用

**EN** — Strict tool use asks Claude to conform to the declared schema. A single response may request multiple tools, so client code should account for every `tool_use` block. When a task must avoid several calls in the same turn, the overview demonstrates disabling parallel tool use through tool choice.

**中文** — 严格工具调用要求 Claude 遵守已声明的 Schema。单次响应可能包含多个工具请求，因此客户端代码应处理每个 `tool_use` 内容块。如果任务要求一轮最多调用一个工具，概览示例展示了通过工具选择配置关闭并行调用。

## 7. Choosing a tool family｜选择工具类型

**EN** — The overview separates tools you build yourself, Anthropic-schema client tools, and server tools. Choose based on where execution should happen and who should manage the environment. It also links to MCP options for connecting external tool servers.

**中文** — 概览将工具分为自定义工具、使用 Anthropic Schema 的客户端工具，以及服务端工具。选择时应考虑工具应在哪里运行、由谁管理运行环境；连接外部工具服务器时，还可查看其 MCP 方案。

## 8. Cost and implementation checks｜成本与实现检查

**EN** — Tool definitions, tool-use blocks, and tool results consume tokens. Some server tools also have separate usage charges. Before using examples in production, confirm current tool versions, model support, API behavior, and pricing in the official documentation.

**中文** — 工具定义、调用内容块和工具结果都会占用 token；部分服务端工具还会产生独立的使用费用。将示例用于生产前，应在官方文档中核对工具版本、模型支持、API 行为与价格。

## Quick glossary｜速查术语

| English | 中文 | Meaning / 含义 |
|---|---|---|
| Client tool | 客户端工具 | A tool executed by your application / 由应用程序执行的工具 |
| Server tool | 服务端工具 | A tool executed by Anthropic / 由 Anthropic 执行的工具 |
| `input_schema` | 输入结构 | The declared shape of a tool's arguments / 工具参数的声明结构 |
| `tool_use` | 工具调用块 | Claude's structured request to use a tool / Claude 的结构化工具请求 |
| `tool_result` | 工具结果块 | The returned result of a client tool / 客户端工具返回的结果 |
| `tool_choice` | 工具选择配置 | Controls whether or which tools may be called / 控制是否或可以调用哪些工具 |

---

**Reading note / 阅读提示：** The source is an overview. Its linked pages contain the detailed request shapes and error handling rules; consult the [current Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) when implementing. / 原文是概览，具体请求结构和错误处理规则见其链接的专题页面；实现时请核对最新 Claude Platform 文档。
