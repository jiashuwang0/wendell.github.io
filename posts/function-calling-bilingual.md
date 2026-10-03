---
title: Function Calling：OpenAI API 中英对照阅读笔记
date: 2026-10-03
tags: [AI, API, 工具调用, 阅读笔记]
summary: 中英对照梳理函数调用流程、Schema、严格模式与流式处理。
---

> **Bilingual reading companion / 中英对照阅读笔记**<br>
> Source / 原文：[OpenAI API — Function calling](https://developers.openai.com/api/docs/guides/function-calling)<br>
> This is a topic-by-topic paraphrase, not a complete translation of the documentation or its code samples. / 本文按主题概述文档，不是完整翻译，也不复刻其中的代码示例。实现时请以实时更新的官方文档为准。

## 1. What function calling does｜函数调用的作用

**EN** — Function calling gives a model a way to request data or an action from code that your application controls. The model selects a tool and supplies arguments; your application executes the corresponding function and can send its result back for the model to use in a response.

**中文** — 函数调用让模型能够请求由应用程序控制的代码来获取数据或执行操作。模型选择工具并提供参数；应用程序执行相应函数，再把结果发回模型，供其形成后续回复。

**EN** — A tool call is a request from the model, not evidence that the function has already run. Execution and permission checks remain the application's responsibility.

**中文** — 模型发出的工具调用只是**请求**，不代表函数已经执行。实际执行和权限检查仍由应用程序负责。

## 2. The five-step loop｜五步调用循环

| Step | English | 中文 |
|---|---|---|
| 1 | Send the user input and available tool definitions to the model. | 将用户输入和可用工具定义发给模型。 |
| 2 | Read any tool call returned by the model. | 读取模型返回的工具调用。 |
| 3 | Validate its arguments and run the corresponding application code. | 校验参数并运行对应的应用程序代码。 |
| 4 | Return each tool result with the matching call identifier. | 使用匹配的调用标识返回每个工具结果。 |
| 5 | Let the model answer or request another tool call. | 让模型给出答复，或继续请求调用工具。 |

**EN** — A single model response may contain no calls, one call, or several calls. Code that handles tool calling should therefore be ready to process multiple results and continue the loop when necessary.

**中文** — 一次模型响应可能没有工具调用，也可能有一个或多个。处理代码应能接收多个调用结果，并在需要时继续循环。

## 3. Tool definitions｜工具定义

**EN** — A function tool supplies a name, a description, and a JSON Schema for its inputs. The schema describes fields, types, required values, enumerations, and nested structures. The description should tell the model when and how the function should be used.

**中文** — 函数工具包含名称、说明，以及描述输入参数的 JSON Schema。Schema 可规定字段、类型、必填值、枚举和嵌套结构；说明则应告诉模型何时使用这个函数、如何使用。

| Field | 中文含义 | Purpose / 用途 |
|---|---|---|
| `type` | 类型 | Identifies the tool as a function / 标识这是函数工具 |
| `name` | 名称 | Names the callable operation / 标识可调用的操作 |
| `description` | 说明 | Explains purpose and usage conditions / 解释用途与使用条件 |
| `parameters` | 参数 | Defines input with JSON Schema / 用 JSON Schema 定义输入 |
| `strict` | 严格模式 | Requests adherence to the schema / 要求调用符合 Schema |

**EN** — For large tool collections, related functions can be grouped by namespace. Tool search can keep less frequently needed functions out of the initial context and load them when needed, subject to model support.

**中文** — 工具集合较大时，可以用命名空间归类相关函数。支持该能力的模型还可以借助工具搜索，在需要时才加载不常用的函数，减少初始上下文负担。

## 4. Designing reliable functions｜设计可靠的函数

**EN** — Make names and parameter descriptions explicit. Prefer input shapes that rule out invalid combinations, and keep the function's behavior predictable. If your code already knows a value, fill it in there instead of making the model guess or repeat it.

**中文** — 名称和参数说明应明确；输入结构最好能排除无效组合，函数行为也应可预测。如果代码已经掌握某个值，就由代码填入，不要让模型猜测或重复提供。

**EN** — Test tool selection with realistic cases. Exposing fewer relevant functions at once often makes selection easier; a large set of overlapping functions can add both ambiguity and input-token cost.

**中文** — 应用真实案例测试模型如何选工具。同一轮只提供相关的少量函数，通常更容易选对；大量用途重叠的函数还会增加歧义和输入 token 成本。

## 5. Handling calls and results｜处理调用与结果

**EN** — Parse the arguments for each returned function call, verify that the requested operation is allowed, run the function, and send its output back under the call's identifier. That identifier is what associates a tool result with the request that produced it.

**中文** — 对每个返回的函数调用解析参数，确认操作被允许，再执行函数，并使用对应的调用标识返回结果。这个标识用于把工具结果与最初的调用请求关联起来。

**EN** — The guide shows both Responses API and Chat Completions forms. Their message shapes differ, so use the examples for the API your application actually calls. When managing a Responses conversation manually, preserve the relevant prior items required by that flow.

**中文** — 文档同时展示 Responses API 和 Chat Completions 的写法，两者消息结构不同。应选择与应用实际使用的 API 对应的示例；手动维护 Responses 对话时，还需保留该流程要求的相关前序内容。

## 6. Choosing when tools may be called｜控制工具调用方式

**EN** — `tool_choice` can leave the decision to the model, require tool use, force a named function, restrict the callable subset, or disable tool use for a turn. Use it to express the workflow's actual constraints.

**中文** — `tool_choice` 可以让模型自行决定是否调用工具、要求至少调用工具、指定某个函数、限制可调用的工具子集，或在某一轮禁用工具。它应反映工作流的真实约束。

**EN** — The model may request several functions in one turn. Set `parallel_tool_calls` to `false` when you need to limit a turn to at most one tool call.

**中文** — 模型可能在一轮中请求多个函数。如果需要把每轮限制为最多一个工具调用，可以把 `parallel_tool_calls` 设为 `false`。

## 7. Strict mode｜严格模式

**EN** — With `strict: true`, function arguments are constrained to follow the declared schema. Each object in the parameter schema needs `additionalProperties: false`, and every listed property must appear in `required`. A field that may be absent in meaning can instead accept `null`.

**中文** — 设置 `strict: true` 后，函数参数会受到所声明 Schema 的约束。参数 Schema 中的每个对象都需设置 `additionalProperties: false`，列出的属性也都要写入 `required`。语义上可选的字段可通过允许 `null` 来表达。

**EN** — Defaults differ between Responses and Chat Completions when `strict` is omitted. State the setting explicitly if your application depends on a particular behavior.

**中文** — 未指定 `strict` 时，Responses 与 Chat Completions 的默认行为不同。如果应用依赖某种特定行为，应显式设置。

## 8. Streaming calls｜流式接收调用

**EN** — With streaming, a function call and its arguments can arrive in pieces. Accumulate argument fragments for each call, using its index or identifier to keep simultaneous calls separate. Treat the completed call as the point where the full argument value is available.

**中文** — 使用流式输出时，函数调用及其参数可能分片到达。应按调用的索引或标识分别累积参数片段，避免多个调用混在一起；等调用完成后再使用完整参数。

## 9. Custom tools｜自定义工具

**EN** — A function tool uses a JSON Schema for its arguments. A custom tool can accept free-form text instead; the guide also describes constraining that text with a supported grammar when a specific format is needed.

**中文** — 函数工具用 JSON Schema 描述参数。自定义工具则可以接收自由文本；若输入需要特定格式，文档还介绍了用受支持的语法规则约束输出的方法。

## Quick glossary｜速查术语

| English | 中文 | Meaning / 含义 |
|---|---|---|
| Function tool | 函数工具 | A callable operation with schema-defined arguments / 参数由 Schema 定义的可调用操作 |
| Tool call | 工具调用请求 | The model's request to use a tool / 模型提出的工具使用请求 |
| Tool output | 工具结果 | The application's response to a call / 应用程序对调用返回的结果 |
| `call_id` | 调用标识 | Links output to the matching call / 将结果与对应调用关联 |
| JSON Schema | JSON 结构定义 | Describes the permitted argument shape / 描述允许的参数结构 |
| Strict mode | 严格模式 | Constrains arguments to the declared schema / 限制参数符合所声明的 Schema |

---

**Reading note / 阅读提示：** API capabilities, model support, defaults, and sample code can change. Verify implementation details in the [current OpenAI Docs](https://developers.openai.com/api/docs/guides/function-calling). / API 能力、模型支持、默认行为及示例代码都可能变化；实际实现请核对最新的 OpenAI 官方文档。
