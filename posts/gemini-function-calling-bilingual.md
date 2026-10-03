---
title: Gemini API 函数调用：中英对照阅读笔记
date: 2026-10-03
tags: [AI, API, 工具调用, 阅读笔记]
summary: 中英对照梳理 Gemini 函数调用流程、模式与组合工具。
---

> **Bilingual reading companion / 中英对照阅读笔记**<br>
> Source / 原文：[Google AI for Developers — Function calling with the Gemini API](https://ai.google.dev/gemini-api/docs/function-calling)（页面标注更新于 2026-09-23）<br>
> This is a topic-by-topic paraphrase, not a complete translation or a copy of the code samples. / 本文按主题概述文档，不是完整翻译，也不复刻代码示例。

## 1. Why use function calling?｜为什么使用函数调用？

**EN** — Function calling connects Gemini to capabilities outside the model. It can help an application take actions, retrieve information that is not in the prompt, or perform work such as calculation and chart generation.

**中文** — 函数调用把 Gemini 与模型之外的能力连接起来。应用可以借此执行操作、读取提示词里没有的信息，或完成计算、绘图等任务。

**EN** — The model proposes a function name and arguments. Your application remains responsible for deciding whether that request is allowed and for running the function.

**中文** — 模型提出函数名称和参数；应用程序仍需判断请求是否被允许，并负责实际执行。

## 2. The interaction loop｜交互循环

| Step | English | 中文 |
|---|---|---|
| 1 | Describe available functions and their inputs. | 描述可用函数及其输入。 |
| 2 | Send the user request and declarations to Gemini. | 将用户请求和函数声明发给 Gemini。 |
| 3 | Read the proposed call and validate its arguments. | 读取模型提出的调用并校验参数。 |
| 4 | Execute the function in your application. | 在应用程序中执行函数。 |
| 5 | Return the result so Gemini can continue or answer. | 返回结果，让 Gemini 继续处理或给出答复。 |

**EN** — The loop may repeat. One turn can also produce several calls if they can be handled together.

**中文** — 这个循环可以重复；如果多个调用能够一起处理，模型也可能在同一轮提出多个调用。

## 3. Function declarations｜函数声明

**EN** — A declaration gives the model a function's unique name, a description of its purpose, and a schema for its parameters. Clear field descriptions, specific types, and required-field rules help the model produce usable arguments.

**中文** — 函数声明向模型提供唯一名称、用途说明和参数结构。清楚的字段说明、明确的类型与必填规则，有助于模型生成可用参数。

**EN** — Treat the schema as an interface, not a substitute for validation. Before calling an external system, verify values and permissions in application code.

**中文** — Schema 是接口说明，不能代替应用端校验。在调用外部系统之前，应由代码检查参数值和权限。

## 4. Conversation state｜对话状态

**EN** — The guide shows a stateful interaction flow, where later requests can refer to a previous interaction. It also describes stateless use: the application keeps the history itself and sends the context needed for the next step.

**中文** — 文档展示了有状态的交互方式，后续请求可以引用前一次交互；也说明了无状态用法，此时应用程序自行保存历史，并在下一步提供所需上下文。

**EN** — For Gemini 3 thinking models, the SDK handles the associated thought signatures automatically. When managing messages manually, follow the documentation's state requirements rather than dropping intermediate items.

**中文** — 对 Gemini 3 思考模型，SDK 会自动处理相关的 thought signatures。若自行管理消息历史，应遵守文档中的状态要求，不要随意丢弃中间内容。

## 5. Parallel and compositional calls｜并行与连续调用

**EN** — Independent functions can be requested in parallel, such as several unrelated lookups. Dependent functions can be chained: the result of one call supplies information needed for the next.

**中文** — 互不依赖的函数可以并行请求，例如几项独立查询。有依赖关系的函数则可连续调用：前一个结果为后一个调用提供所需信息。

**EN** — Your application should collect every proposed call, run each one under the appropriate checks, and return results in a form the model can associate with the corresponding request.

**中文** — 应用程序应收集每个调用请求，逐一执行相应检查，再以模型能够正确关联的形式返回结果。

## 6. Function calling modes｜函数调用模式

| Mode | English | 中文 |
|---|---|---|
| `auto` | The model chooses between a function call and a direct answer. | 模型自行选择调用函数或直接回答。 |
| `any` | The model is directed to make a function call. | 模型被要求发起函数调用。 |
| `none` | Function calls are disabled. | 禁止函数调用。 |
| `validated` | The model is guided to follow the function schema. | 引导模型遵循函数 Schema。 |

**EN** — The configuration can also restrict which functions are eligible. Choose the mode from the task's actual needs rather than relying on prompting alone.

**中文** — 配置还可以限制允许调用哪些函数。应根据任务的实际约束选择模式，而不仅依靠提示词表达要求。

## 7. Combining tools｜组合工具

**EN** — The documentation describes requests that combine declared functions with built-in tools. It also covers structured output alongside function calling and connecting remote MCP servers through the Interactions API. Check the model and API support for each combination before implementing it.

**中文** — 文档介绍了在同一请求中组合自定义函数与内置工具，也介绍了函数调用与结构化输出配合，以及通过 Interactions API 连接远程 MCP 服务器。实际实现前，应核对所用模型和 API 对每种组合的支持情况。

## 8. Design and limits｜设计建议与限制

**EN** — Give functions descriptive names and parameters, keep the active tool set focused, validate calls before execution, handle errors, and use suitable authentication for external APIs. The page notes that schema support is a subset of OpenAPI, and very large or deeply nested schemas can be problematic in some modes.

**中文** — 函数及参数应命名清楚，当前开放的工具集合应保持精简；执行前校验调用，妥善处理错误，并为外部 API 使用合适的身份认证。页面也提醒：支持的 Schema 是 OpenAPI 的一个子集；在某些模式下，过大或过深的结构可能带来问题。

## Quick glossary｜速查术语

| English | 中文 | Meaning / 含义 |
|---|---|---|
| Function declaration | 函数声明 | Name, description, and parameter schema shown to the model / 提供给模型的名称、说明和参数结构 |
| Function call | 函数调用请求 | The model's proposed function and arguments / 模型提出的函数及参数 |
| Function response | 函数结果 | Data returned after the application executes a call / 应用执行调用后返回的数据 |
| Parallel calls | 并行调用 | Independent calls proposed together / 一起提出的独立调用 |
| Compositional calls | 连续组合调用 | A later call depends on an earlier result / 后续调用依赖前一步结果 |
| MCP | 模型上下文协议 | A standard for connecting tools and external services / 连接工具与外部服务的标准 |

---

**Reading note / 阅读提示：** API behavior and supported combinations may change. Check the [current Gemini documentation](https://ai.google.dev/gemini-api/docs/function-calling) before implementing code. / API 行为与可用组合可能变化；动手实现前请核对最新 Gemini 官方文档。
