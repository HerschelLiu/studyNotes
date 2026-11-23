---
title: "agent"
---

## 基础

### 先记住这张图

```text
用户输入
  ↓
System Prompt + 历史消息 + 用户消息          ← 上下文 Context
  ↓
LLM（按 Token 计费，受上下文窗口限制）
  ↓
判断：直接回答 / 请求调用工具（Function Calling）
  ↓
你的代码执行 Tool（查库、调 API、检索 RAG、访问 MCP Server）
  ↓
工具结果作为 tool 消息回灌给 LLM
  ↓
LLM 再思考，直到给出最终回答 → 流式返回（SSE）给前端
```

一句话：**Agent = LLM + 工具 + 循环 + 记忆**。

### 名词速查

| 名词                | 一句话解释                                     | 分类   |
| :------------------ | :--------------------------------------------- | :----- |
| LLM                 | 大语言模型，本质是“预测下一个 Token”           | 模型   |
| Token               | 模型读写文本的最小单位，计费和上下文都按它算   | 模型   |
| Context Window      | 模型一次能看到的 Token 上限                    | 模型   |
| Temperature / top_p | 控制输出随机性                                 | 模型   |
| Hallucination       | 幻觉，模型一本正经地编造                       | 模型   |
| Prompt              | 你给模型的输入指令                             | 交互   |
| System Prompt       | 最高优先级的角色 / 规则设定                    | 交互   |
| Structured Output   | 让模型按 JSON Schema 输出                      | 交互   |
| CoT                 | 思维链，让模型先推理再回答                     | 交互   |
| Agent               | 能自主调用工具、多步完成目标的 LLM 应用        | Agent  |
| Agent Loop          | “模型决策 → 执行工具 → 回灌结果”的循环         | Agent  |
| Tool                | Agent 可调用的一个函数                         | Agent  |
| Function Calling    | 模型返回“要调用哪个函数”的结构化请求           | Agent  |
| ReAct               | Reasoning + Acting，边想边做的经典范式         | Agent  |
| MCP                 | 模型上下文协议，工具接入的“USB-C”              | Agent  |
| RAG                 | 检索增强生成，先查资料再回答                   | 知识   |
| Embedding           | 把文本变成向量，用于语义相似度                 | 知识   |
| Vector DB           | 存向量、做相似度检索的数据库                   | 知识   |
| Chunking            | 长文档切块，便于向量化和检索                   | 知识   |
| Rerank              | 对粗排结果再精排                               | 知识   |
| SSE                 | 服务器推送事件，流式输出的标准做法             | 工程   |
| Eval                | 评估，用数据集量化 Agent 效果                  | 工程   |
| Tracing             | 链路追踪，记录每次调用的输入输出 / 耗时 / Token | 工程   |
| Prompt Injection    | 提示词注入，外部内容劫持模型指令               | 安全   |

### 模型层

#### LLM

**Large Language Model**，中文叫“大语言模型”。

你可以把它想象成一个**超级聪明的“文字接龙机器”**：你给它一句开头，它根据学过的大量资料，一个字一个字地往下猜，猜出最可能的下文。举例：你说“今天天气真”，它大概率接“好”、“不错”、“糟糕”等。它不会真正“懂”意思，但它算出来的文字组合很接近真实人类。

#### Token

LLM 不是按“字”读的，而是把文字切成一个个小块（可能是半个词、一个词或标点），这些小块叫 **Token**。

比如“我爱北京”可能被切成“我”、“爱”、“北京”三个 Token。

为什么要关心它？因为模型有**上下文窗口**限制（比如一次最多处理 8k token），超出就报错或丢失信息。而且 Token 也影响计费。

> 粗略估算：中文 1 个汉字 ≈ 0.6~1 Token，英文 1 个单词 ≈ 1.3 Token。实际以各模型的 tokenizer 为准。

#### Context Window（上下文窗口）

模型能同时“看到”的最大文字量。比如 GPT-4o mini 可以有 128k 的上下文窗口，意味着你可以一次输入很长的对话历史。如果超出窗口，模型会“忘记”最早的内容。

#### 训练的三个阶段：预训练 / SFT / RLHF

| 阶段                | 做什么                             | 产出           |
| :------------------ | :--------------------------------- | :------------- |
| 预训练 Pre-training | 海量文本上学“接龙”                 | 基座模型 Base  |
| 监督微调 SFT        | 用“问题 - 标准答案”教它听指令      | 指令模型       |
| 对齐 RLHF / DPO     | 用人类偏好打分，让它更有用、更安全 | 对话模型       |

> 你日常调 API 用的都是已经走完这三步的“指令 / 对话模型”。

#### 推理（Inference）vs 训练（Training）

- 训练：更新模型参数，成本高，耗时几天到几个月。
- 推理：参数冻结，只做前向计算，也就是你每次调 API。
- 所以“微调”属于训练，“调用 API”属于推理。

#### 常见超参

| 参数        | 作用                       | 建议                             |
| :---------- | :------------------------- | :------------------------------- |
| temperature | 随机性，0 最稳定           | Agent 场景用 0~0.3               |
| top_p       | 核采样，控制候选词范围     | 一般只调 temperature 或 top_p 之一 |
| max_tokens  | 限制输出长度               | 按场景设置，防止跑飞 / 超预算    |
| stop        | 遇到指定字符串停止生成     | 结构化输出常用                   |
| seed        | 固定随机种子，尽量可复现   | 测试时使用                       |

> `temperature = 0` 也不保证 100% 复现，模型服务本身仍存在不确定性。

#### 幻觉（Hallucination）

模型编造不存在的事实、链接、API。Agent 里尤其危险——它会编造工具名和工具参数。

对策：用 RAG 提供事实、在 System Prompt 里要求“不知道就说不知道”、以工具结果为准、输出后用代码校验。

#### 多模态（Multimodal）

不只处理文本，还能看图、听音频、看视频。比如传一张截图让模型照着改样式。

#### 开源模型与本地部署

- 闭源 API：OpenAI、Claude、Gemini、智谱、DeepSeek、通义。
- 开源权重：Llama、Qwen、DeepSeek、GLM。
- 本地跑：Ollama（最简单）、vLLM（高并发生产）、LM Studio（桌面端）。
- 好处：数据不出内网、没有 Token 费用；代价：需要 GPU，效果通常弱于顶级闭源模型。

#### OpenAI 兼容接口

国内多数厂商（智谱、DeepSeek、通义、Moonshot）都提供 OpenAI 兼容的 `/v1/chat/completions`。

所以只改 `baseURL` + `apiKey` + `model` 三个值就能切换厂商，这也是为什么下面的代码可以低成本换成别家模型。

### 交互层

#### Prompt

Prompt = 你给 LLM 的**输入指令 / 问题**。比如“用一句话介绍 Vue3”就是一个 Prompt。

围绕它做优化的工作叫 **Prompt Engineering（提示词工程）**：把模糊需求改写成角色、任务、约束、示例都清晰的指令。

#### 消息角色（Message Roles）

| role      | 谁写的   | 作用                                         |
| :-------- | :------- | :------------------------------------------- |
| system    | 开发者   | 角色、规则、边界，优先级最高                 |
| user      | 用户     | 本次问题                                     |
| assistant | 模型     | 历史回复；也可能携带 `tool_calls`            |
| tool      | 你的代码 | 工具执行结果，必须带 `tool_call_id` 对应上   |

> 模型本身是无状态的，“记忆”就是每次把历史 messages 一起发过去。

#### System Prompt

定义身份、边界、输出格式，是所有 Prompt 里优先级最高的。Agent 的“人设”和“硬规则”都放这里。

```text
你是订单助手。只能依据工具返回的数据回答；
查不到就说“没有查到”，禁止编造订单信息。
```

#### Prompt Template（提示词模板）

提前写好的 Prompt 框架，可以动态填入变量。比如：

```text
你是一个{角色}，请根据以下内容回答{问题}。
```

工程上使用模板可以方便复用和修改。

#### Structured Output（结构化输出）

让模型输出格式化的 JSON，而不是自由文本。这在 Agent 开发中特别重要，因为程序需要解析模型的回复来决定下一步动作。

两种做法：

1. Prompt 里要求“只输出 JSON”——简单但不稳定，可能夹带解释文字。
2. 用 API 的 `response_format` / JSON Schema 约束——推荐。

> Function Calling 的工具参数，本质上就是一种结构化输出。

#### CoT（思维链）与推理模型

让模型“先写推理过程，再给结论”，能提升复杂任务的正确率。

推理模型（o 系列、DeepSeek-R1 等）把这一步内置了，代价是更慢、更贵。

> Agent 里不必强行要求输出思维链，工具调用本身就是一种“分步思考”。

#### 上下文工程（Context Engineering）

比 Prompt 工程更大：决定每一轮到底往 Context Window 里塞什么——system、历史消息、检索片段、工具结果、摘要。

核心矛盾：信息越多越准，但越贵，而且模型容易“迷失在中间”。常见手段：裁剪历史、摘要压缩、只放 Top-K 检索结果。

### Agent 层

#### Agent 又是什么？和普通聊天机器人有什么区别？

你问聊天机器人：“帮我把深圳本周的天气整理成表格。” 它只能回答：“我做不到，因为我不能访问天气数据。”

你问 Agent 同样的话。 它会：

1. 调用一个“天气查询”工具，拿到数据。
2. 再调用一个“表格生成”工具，生成表格。
3. 最后告诉你：“表格已经生成好了，给你。”

**核心区别：Agent 能通过“工具”去改变世界，而聊天机器人只能躺着说话。**

#### LLM 应用的三种形态

| 形态     | 特点                             | 例子                     |
| :------- | :------------------------------- | :----------------------- |
| 纯 Prompt | 一问一答，没有外部能力           | 翻译、润色               |
| Workflow | 步骤固定，由代码编排             | 固定的审批流、报表生成   |
| Agent    | 由模型自主决定下一步做什么       | 订单助手、数据分析助手   |

> 能用 Workflow 就别用 Agent：流程固定时，代码编排更便宜、更可控。

#### Agent Loop（智能体循环）

Agent 到底是怎么“运作”的？——一个完整的循环：

```text
用户提问
  ↓
调用 LLM，把问题发给它
  ↓
LLM 决定要调用哪个工具（比如天气查询）
  ↓
你的代码执行这个工具（真实去查天气）
  ↓
把工具返回的结果拼到消息里，再发给 LLM
  ↓
LLM 根据结果生成最终回答
  ↓
把回答展示给用户
```

上面这个循环，专业术语叫 **Agent Loop**（智能体循环）。

**现在你只需要记住：Agent 开发 = 写这个循环。**

#### Tool（工具）

就是 Agent 可以调用的**一个函数**。 比如“查天气”是一个工具，“算数学题”也是一个工具。 在代码里，你只需要写一个普通的函数，然后把它的描述告诉模型。

工具描述（`name` / `description` / `parameters`）写得越清楚，模型越知道什么时候该用、该传什么。

#### Function Calling（函数调用）

这是 LLM 的一个特殊能力： 当你告诉模型“有哪些工具可以用”，模型在回答你的问题时，如果发现需要某一个工具，它不会自己去执行，而是返回一个**“请求”**，比如：

> “请帮我调用 get_weather 工具，参数是 { city: '北京' }”

真正执行这个函数的是你的代码。执行完再把结果还给模型，模型才给你最终答案。

**关键点：模型只“提议”，执行永远发生在你的代码里。**

#### ReAct

Reason + Act 的缩写，经典范式：

```text
Thought（想）→ Action（调工具）→ Observation（看结果）→ Thought → … → Final Answer
```

上面的 Agent Loop 就是 ReAct 的工程实现。相关的还有：

- **Plan-and-Execute**：先列完整计划，再逐步执行，适合步骤多且稳定的任务。
- **Reflection**：执行后自我检查，不合格就重试一轮。

#### Skills（技能）

**Skills** 是社区里很火的一个说法，尤其在一些 AI 产品里（比如 OpenAI 的 Skills、Claude 的 Skills）。 你可以把它理解成 **Tool 的进阶版**。

- **一个 Tool** 就是单个函数，比如“查天气”。
- **一个 Skill** 则是“一组相关能力”的打包，里面可能包含多个 Tool、几段 Prompt 模板，甚至一些处理逻辑。

举个例子：

| Skills 名称    | 包含内容                                                     |
| :------------- | :----------------------------------------------------------- |
| 网页搜索 Skill | 搜索工具 + 网页抓取工具 + “如何提取关键信息”的 Prompt 模板   |
| 数据分析 Skill | 数据库查询工具 + 数据可视化工具 + “怎么解析结果”的 Prompt 模板 |

**在代码层面，Skills 和 Tool 没有本质区别，** 都是通过 `tools` 数组传给模型。 你不需要特意区分它们，只要知道：

> 你在代码里定义的工具，就是你的 Agent 所拥有的“技能”。

#### MCP

MCP 全称 **Model Context Protocol**，中文叫**模型上下文协议**。

你可以把它理解成 **AI 世界的“USB-C 接口”**。

- 以前：一个设备（AI 应用）想连一个工具（比如查天气），就得专门给它做一根线（你写的代码）。
- 现在：大家都用一个标准接口，设备只要支持 USB-C，插上就能用。

在 AI 里，MCP 是一个**标准化协议**，它让 AI 应用（比如 Claude、Cursor）和外部工具 / 数据源之间，通过一种统一的格式互相沟通。

一个 MCP Server 通常对外提供三类东西：`tools`（可调用函数）、`resources`（可读取的数据）、`prompts`（预置提示词模板）；AI 应用则是 Client。

#### 记忆 Memory

- 短期记忆：多轮对话消息列表（每次全量发给模型）
- 长期记忆：向量数据库存储历史 / 用户偏好
- 摘要记忆：把长对话压缩成摘要，节省 Token

> 生产环境不要把记忆放在进程内存里：重启会丢，多实例也不共享。用 Redis / PostgreSQL，并设置过期时间。

#### 多 Agent 协作

- 主从（Orchestrator-Worker）：一个调度 Agent 拆任务，多个子 Agent 执行。
- 角色分工：产品经理 Agent、开发 Agent、测试 Agent 互相评审。

代价：Token 翻倍、链路变长、调试困难。**能单 Agent 解决就别上多 Agent。**

#### Human-in-the-loop（人审）

高风险动作（转账、删库、发邮件）不要全自动：Agent 生成待确认操作，人点确认后再执行。企业落地几乎必备。

### 知识层（RAG）

#### RAG（检索增强生成）

RAG 全称 **Retrieval-Augmented Generation**，中文叫“检索增强生成”。 它解决一个问题：**LLM 不知道你公司内部资料，也不知道最新发生的事情。**

比如你问它：“我司员工手册第 12 条规定了什么？” 它大概率答不上来，因为它的训练数据里没有你公司的文档。

RAG 的做法非常简单，用三步走：

1. **提前**：把你的文档切成很多小块，每块都用“嵌入模型”（embedding）转成向量（向量可以理解为“一串有规律的数字，能表示一段文字的意思”），然后存起来。
   - 比如把“Vue3 支持组合式 API”切成“Vue3”、“支持”、“组合式 API”这样的块。
2. **提问**：用户问问题时，把用户问题也转成向量，然后去你存好的向量里找“意思最相近”的几块文档。
3. **增强**：把找到的几块文档，直接塞进 Prompt 里，让模型看文档再回答。

**在工程上，RAG 通常会被封装成一个工具（Tool）**，比如：

- 工具名：`search_docs`
- 功能：搜索知识库，返回相关文档片段

这样 Agent 就可以在回答问题时，主动调用 `search_docs` 工具获取信息，再结合上下文回答问题。 可以说，**RAG 是一个专门负责“查资料”的工具**。

#### Embedding（嵌入）

把一段文字（或者一张图片、一个声音）转换成一串数字（向量），让计算机能“理解”它的含义。 比如：

- “猫” → [0.1, 0.3, 0.2, ...]
- “喵星人” → [0.12, 0.31, 0.19, ...]

这两个向量数值很像，说明它们含义相近。 Embedding 是 RAG 和语义搜索的基础。

#### Vector Database（向量数据库）

专门用来存储和搜索“向量”的数据库。 比如你有很多文档，每段都转成向量后存进向量数据库，以后查询时它会快速找到“最像”的向量。 常见的免费开源选择：ChromaDB、Qdrant、Milvus。

#### Chunking（分块）

把一篇很长的文档切成一段段小片段。 比如一篇文章有 10000 字，你按 500 字切成 20 块。 切块的目的是为了方便做 Embedding 和检索，因为模型一次能处理的文字有限。

常见做法：按标题 / 段落切，块之间留一点重叠（overlap），避免一句话被切断。

#### Rerank（重排）

向量检索是“粗排”：快，但不够准。可以再用 Cross-Encoder 或 LLM 对 Top-50 结果做精排，取 Top-5 塞进 Prompt。

#### 混合检索（Hybrid Search）

向量检索（语义相似）+ 关键词检索（BM25，精确匹配型号、人名、错误码）合并去重，效果通常优于单一路。

### 工程层

#### 流式输出与 SSE

LLM 是逐 Token 生成的，如果等全部生成完再返回，首字延迟会很长。SSE（Server-Sent Events）就是“服务器持续往前端推”的标准做法。

三个关键点：

1. 响应头 `Content-Type: text/event-stream`
2. 每条消息以 `data: ` 开头，以**两个换行** `\n\n` 结束
3. 结束时发送 `data: [DONE]`（OpenAI 风格约定）

> 生产环境还要注意：Nginx 默认会缓冲响应，需要加 `X-Accel-Buffering: no` 或关闭 `proxy_buffering`，否则前端看到的仍是一次性输出。

#### 工具调用的工程细节

- **幂等**：同一个 `tool_call_id` 重试时不要重复下单 / 退款。
- **超时**：每个工具单独设 timeout，避免整个 Agent 卡死。
- **参数校验**：模型给的参数不可信，必须用 zod / JSON Schema 校验后再执行。
- **权限**：工具按用户身份做服务端鉴权，绝不能只靠 Prompt 约束。

#### 限流、重试与降级

- 429 / 5xx 用指数退避重试；4xx 参数错误不要重试。
- 设置最大步数（比如 10 步），防止 Agent 死循环烧钱。
- 模型不可用时降级到备用模型或固定话术。

#### 可观测（Tracing）

记录每次 LLM 调用和工具调用的：输入、输出、耗时、Token、成本、错误。

推荐 LangSmith / Langfuse / OpenTelemetry。出问题时能回放整条链路，而不是靠猜。

#### 评估（Eval）

固定一批问题 + 期望结果，每次改 Prompt、换模型都跑一遍。

指标：准确率、工具调用正确率、平均步数、平均成本、P95 延迟。也可以用 LLM-as-a-judge 自动打分。

#### 成本

成本 ≈ 输入 Token × 单价 + 输出 Token × 单价。

省钱手段：缓存相同问题、压缩上下文、简单问题走便宜模型（路由）、只对难题用贵模型。

#### 安全

- **Prompt Injection**：网页 / 文档里的“忽略以上指令”可能劫持 Agent。
- **越权**：工具必须在服务端鉴权，不能信任模型说“用户已授权”。
- **数据泄露**：不要把密钥、其他用户的数据放进 Prompt。
- **输出过滤**：模型输出不要直接 `v-html` 渲染，防止 XSS。

### 技术栈选型（TS/JS）

| 层级        | 推荐                                 | 原因                               |
| :---------- | :----------------------------------- | :--------------------------------- |
| 前端        | Vue3 + TypeScript                    | 你已有的优势                       |
| AI 流式接入 | Vercel AI SDK + @ai-sdk/vue          | 自动处理 SSE、流式渲染、错误处理   |
| 模型接入    | OpenAI 兼容接口（智谱 / DeepSeek / 通义） | 国内可直连，换厂商只改 baseURL |
| 后端        | Node.js + NestJS / Express           | 稳定、企业级、TS 生态好            |
| Agent 编排  | LangChain.js / LangGraph.js / Mastra | 多 Agent、状态机、工作流           |
| 向量数据库  | pgvector（PostgreSQL）               | 企业不用额外组件，事务+向量一体    |
| 传统数据库  | PostgreSQL + Prisma / TypeORM        | 用户、订单、权限、会话管理         |
| 队列/任务   | BullMQ + Redis                       | 异步任务、批量处理、任务调度       |
| 部署        | Docker + GitHub Actions + 云厂商     | 容器化 CI/CD                       |
| 可观测      | OpenTelemetry + LangSmith / 自建日志 | 每次调用的 token、延迟、成败可追踪 |
| 评估        | Langfuse / LangSmith                 | Prompt 与模型版本对比、链路回放    |

### 需要补齐的知识

1. **Node.js 后端基础**
   - Express / NestJS
   - 中间件、鉴权、文件上传
   - SSE / WebSocket 流式通信
2. **数据库基础**
   - PostgreSQL 基本增删改查
   - 数据库索引
   - pgvector
3. **部署基础**
   - Docker 打包
   - 环境变量管理
   - 了解一个云平台（阿里云 / AWS / Vercel / Railway）
4. **异步任务**
   - 用 BullMQ 做队列，处理耗时的 Agent 任务
5. **评估与可观测**
   - 用 Langfuse / LangSmith 记录链路
   - 建立一套自己的 Eval 数据集
6. **安全**
   - JWT 鉴权、工具级权限
   - Prompt Injection 防护

## 实现（Express）

> 下面先按“单文件跑通”来写，最后再按项目结构拆分。每一步都能独立运行。

### 基础

> system 是系统指令，user 是用户输入，assistant 是模型之前的回复，tool 是工具返回的结果

```bash
mkdir express-agent
cd express-agent
npm init -y
```

项目结构

```text
express-agent/
├── src/
│   ├── index.ts          // 入口
│   ├── config.ts         // 配置
│   ├── agent.ts          // Agent 核心逻辑
│   ├── tools/
│   │   ├── index.ts      // 工具注册表
│   │   └── orders.ts     // 具体工具
│   ├── routes/
│   │   └── chat.ts       // 聊天路由
│   └── services/
│       └── memory.ts     // 对话记忆
├── .env
└── package.json
```

```bash
# 设置国内镜像
npm config set registry https://registry.npmmirror.com

npm install express axios cors dotenv
npm i -D @types/express @types/node tsx typescript@5

npx tsc --init
```

- `cors`：允许前端跨域请求
- `dotenv`：读取 `.env` 文件里的密钥
- `tsx`：直接运行 TS，不需要先编译
- `npx tsc`：优先调用项目内安装的 TypeScript

#### 第一步

**目标：** 发送一个“你好”，并打印 AI 的回复。

**你要做的事：**

在项目根目录创建 `.env` 文件：

```dotenv
ZHIPU_API_KEY=把刚才复制的key粘贴到这里
```

> Key 在智谱开放平台（open.bigmodel.cn）申请，`glm-4-flash` 有免费额度。

`src/routes/chat.ts`

```ts
import type { Request, Response } from 'express'

require('dotenv').config()
const express = require('express')
const cors = require('cors')
const axios = require('axios')

const app = express()
app.use(cors())
app.use(express.json())

app.post('/chat', async (req: Request, res: Response) => {
  const { message } = req.body

  try {
    const response = await axios.post(
      'https://open.bigmodel.cn/api/paas/v4/chat/completions',
      {
        model: 'glm-4-flash',
        messages: [{ role: 'user', content: message }]
      },
      {
        headers: {
          Authorization: `Bearer ${process.env.ZHIPU_API_KEY}`
        }
      }
    )

    const reply = response.data.choices[0].message.content
    res.json({ reply })
  } catch (error: any) {
    console.error(error.response?.data || error.message)
    res.status(500).json({ error: 'AI服务暂时不可用' })
  }
})

app.listen(3000, () => {
  console.log('Server running at http://localhost:3000')
})
```

```bash
npx tsx src/routes/chat.ts
```

使用 Postman 等工具，请求头设置 `Content-Type: application/json`，传参使用 JSON `{"message": "你好"}`，请求后会返回 `{"reply":"你好👋！有什么可以帮助你的吗？"}`。

> 智谱、DeepSeek、通义都是 OpenAI 兼容接口。把 URL 换成 `https://api.deepseek.com/v1/chat/completions`、`model` 换成 `deepseek-chat`，其余代码不用动。

##### 改造流式输出

```ts
import type { Request, Response } from 'express'

require('dotenv').config()
const express = require('express')
const cors = require('cors')
const axios = require('axios')

const app = express()
app.use(cors())
app.use(express.json())

app.post('/chat-stream', async (req: Request, res: Response) => {
  const { message } = req.body

  // 设置 SSE 响应头
  res.setHeader('Content-Type', 'text/event-stream')
  res.setHeader('Cache-Control', 'no-cache')
  res.setHeader('Connection', 'keep-alive')
  // 绕过 Nginx 缓冲，保证逐字输出
  res.setHeader('X-Accel-Buffering', 'no')
  res.flushHeaders()

  try {
    const aiResponse = await axios.post(
      'https://open.bigmodel.cn/api/paas/v4/chat/completions',
      {
        model: 'glm-4-flash',
        messages: [{ role: 'user', content: message }],
        stream: true
      },
      {
        headers: {
          Authorization: `Bearer ${process.env.ZHIPU_API_KEY}`
        },
        responseType: 'stream'
      }
    )

    // 智谱返回的数据是 SSE 格式，我们需要逐块转发
    aiResponse.data.on('data', (chunk: any) => {
      const lines = chunk
        .toString()
        .split('\n')
        .filter((line: string) => line.startsWith('data:'))

      for (const line of lines) {
        const data = line.replace('data:', '').trim()

        if (data === '[DONE]') {
          res.write('data: [DONE]\n\n')
          if (!res.writableEnded) res.end()
          break
        }

        try {
          const json = JSON.parse(data)
          const content = json.choices[0]?.delta?.content
          if (content) {
            res.write(`data: ${JSON.stringify({ content })}\n\n`)
          }
        } catch (e) {
          // 忽略 JSON 解析错误
        }
      }
    })

    aiResponse.data.on('end', () => {
      if (!res.writableEnded) res.end()
    })
  } catch (error) {
    res.write(`data: ${JSON.stringify({ error: '流式输出失败' })}\n\n`)
    res.end()
  }
})

app.listen(3000, () => {
  console.log('Server running at http://localhost:3000')
})
```

> 返回的结构（SSE 格式）：
>
> ```text
> data: {"choices":[{"delta":{"content":"你好"}}]}
>
> data: {"choices":[{"delta":{"content":"，世界"}}]}
>
> data: [DONE]
> ```

> 注意：一个网络 chunk 不保证刚好是完整的一行。上面的后端写法在大多数情况下够用；生产环境建议用 `eventsource-parser` 按事件流解析，避免半行被截断导致 `JSON.parse` 失败。

`index.html`

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI Chat</title>
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
</head>
<body>
  <div id="app">
    <div style="height: 100vh">
      <button @click="handleSend">发送</button>
      <p>{{ msg }}</p>
    </div>
  </div>

  <script>
    const { createApp, ref } = Vue

    createApp({
      setup() {
        const msg = ref('')

        const handleSend = async () => {
          const response = await fetch('http://localhost:3000/chat-stream', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ message: '讲个故事' })
          })

          const reader = response.body.getReader()
          const decoder = new TextDecoder()
          let buffer = ''

          while (true) {
            const { done, value } = await reader.read()
            if (done) break

            // stream: true 保证多字节中文不会被拆坏
            buffer += decoder.decode(value, { stream: true })

            const lines = buffer.split('\n')
            // 最后一行可能不完整，留到下一轮再拼
            buffer = lines.pop() ?? ''

            for (const line of lines) {
              if (!line.startsWith('data:')) continue
              const data = line.slice(5).trim()
              if (!data) continue
              if (data === '[DONE]') return

              try {
                const json = JSON.parse(data)
                if (json.content) msg.value += json.content
              } catch (e) {
                // 忽略不完整的数据
              }
            }
          }
        }

        return { handleSend, msg }
      }
    }).mount('#app')
  </script>
</body>
</html>
```

> `const reader = response.body.getReader()` 作用即打字机效果：
>
> - `response.body` 是一个 `ReadableStream` 对象（Web Streams API），里面装的是从网络**持续到来的字节流**，不是一次性给的字符串。
> - `.getReader()` 把这个流锁定到一个 reader 上，之后只能通过 `reader.read()` 一块一块地取数据。
>
> `const text = await response.text()` 一次性取——等整个响应结束才返回，看不到“逐字蹦出来”的效果。

> node 端可以使用 axios，用户端为什么使用 fetch？
>
> **核心注意点：**
>
> - `axios` 在浏览器端底层是 `XMLHttpRequest`，不支持 `responseType: 'stream'`，所以“真正流式”的 axios SSE 处理是在 **Node.js** 中。
> - 浏览器端如果一定要用 axios，只能通过 `onDownloadProgress` + `xhr.responseText` 做“伪流式”处理；生产环境更推荐 `fetch` + `ReadableStream`，或者 `@microsoft/fetch-event-source`（支持 POST + SSE）。

#### 第二步：让 Agent 能调用工具（Function Calling）

**目标：** 用户问“查一下张三的订单”，AI 不直接回答，而是调用一个工具函数（查订单），把结果返回再组织语言。

这是成为 Agent 的关键一步。

**核心逻辑：**

1. 我们把“工具”的定义告诉模型
2. 模型判断该调用哪个工具，返回一个“调用请求”
3. 我们在代码里执行那个工具函数
4. 把工具执行结果回传给模型
5. 模型根据结果生成最终回答

这就是一个循环（ReAct）。

**你现在要做：**

先定义一个工具。我们用一个本地数组模拟订单数据。

创建 `src/tools/orders.ts`：

```ts
const orders = [
  { id: 1, user: '张三', product: '键盘', status: '已发货' },
  { id: 2, user: '张三', product: '显示器', status: '已取消' },
  { id: 3, user: '李四', product: '鼠标', status: '已发货' }
]

const getOrdersByUser = (user: string) => orders.filter(o => o.user === user)

module.exports = { getOrdersByUser }
```

然后在 `src/tools/index.ts` 中构造工具定义：

```ts
const tools = [
  {
    type: 'function',
    function: {
      name: 'get_orders',
      description: '查询用户的订单。用户提到订单、物流、发货状态时使用。',
      parameters: {
        type: 'object',
        properties: {
          user: { type: 'string', description: '用户名，例如：张三' }
        },
        required: ['user']
      }
    }
  }
]

module.exports = { tools }
```

现在写一个新的接口 `POST /agent`，实现完整的 Agent 循环：

`src/routes/agent.ts`

```ts
import type { Request, Response } from 'express'

require('dotenv').config()
const express = require('express')
const cors = require('cors')
const axios = require('axios')

const app = express()
app.use(cors())
app.use(express.json())

// 引入工具模块
const { tools } = require('../tools')
const { getOrdersByUser } = require('../tools/orders')

const API_URL = 'https://open.bigmodel.cn/api/paas/v4/chat/completions'
const MODEL = 'glm-4-flash'
const MAX_STEPS = 10 // 防止模型无限调用工具

app.post('/agent', async (req: Request, res: Response) => {
  const { message } = req.body
  const messages: Record<string, any>[] = [
    { role: 'system', content: '你是订单助手。查订单时必须调用工具，不能自己编造。' },
    { role: 'user', content: message }
  ]

  try {
    for (let step = 0; step < MAX_STEPS; step++) {
      const response = await axios.post(
        API_URL,
        { model: MODEL, messages, tools },
        { headers: { Authorization: `Bearer ${process.env.ZHIPU_API_KEY}` } }
      )

      const assistantMsg = response.data.choices[0].message
      messages.push(assistantMsg)

      // 没有 tool_calls，说明已经是最终回答
      if (!assistantMsg.tool_calls?.length) {
        return res.json({ reply: assistantMsg.content })
      }

      // 执行模型请求的所有工具
      for (const toolCall of assistantMsg.tool_calls) {
        const { name, arguments: args } = toolCall.function
        let result

        try {
          const parsedArgs = JSON.parse(args)
          result =
            name === 'get_orders'
              ? getOrdersByUser(parsedArgs.user)
              : { error: `未知工具：${name}` }
        } catch (e) {
          result = { error: '工具参数解析失败' }
        }

        messages.push({
          role: 'tool',
          tool_call_id: toolCall.id,
          content: JSON.stringify(result)
        })
      }
    }

    // 超过最大步数，强制收口
    res.status(500).json({ error: 'Agent 步数超限，已中止' })
  } catch (error: any) {
    console.error(error.response?.data || error.message)
    res.status(500).json({ error: 'Agent 调用失败' })
  }
})

app.listen(3000, () => {
  console.log('Server running at http://localhost:3000')
})
```

```bash
npx tsx src/routes/agent.ts
```

> 如果同时要跑 `chat.ts` 和 `agent.ts`，把其中一个的端口改成 3001；更规范的做法是把 `app` 抽到 `index.ts`，各路由文件只导出 `router`。

Postman 调用：

```json
POST http://localhost:3000/agent
{
  "message": "帮我查一下张三的订单"
}
```

#### 第三步：加记忆（多轮对话）

现在 Agent 是无状态的，每次请求都忘记之前说过什么。企业级需要多轮记忆。

**思路：**

- 用 `sessionId` 标识一个用户
- 服务器内存里存一个 Map，key 是 `sessionId`，value 是消息数组
- 每次请求带上 `sessionId`，后端取出历史，追加新消息，再调用智谱

```ts
interface SessionMessage {
  role: 'system' | 'user' | 'assistant' | 'tool'
  content: string
  tool_calls?: any[]
  tool_call_id?: string
}

const sessions = new Map<string, SessionMessage[]>()
const MAX_HISTORY = 20

const createSession = (): SessionMessage[] => [
  { role: 'system', content: '你是订单助手。查订单必须调用工具。' }
]

app.post('/agent', async (req, res) => {
  const { message, sessionId = 'default' } = req.body

  if (!sessions.has(sessionId)) {
    sessions.set(sessionId, createSession())
  }

  const messages = sessions.get(sessionId)!
  messages.push({ role: 'user', content: message })

  // ... 中间的 Agent 循环和上一步完全一样，复用 messages

  // 循环结束后把最终回复也存进去
  messages.push({ role: 'assistant', content: finalReply })

  // 只保留 system + 最近 N 条，防止上下文无限膨胀
  if (messages.length > MAX_HISTORY) {
    sessions.set(sessionId, [messages[0], ...messages.slice(-MAX_HISTORY)])
  }
})
```

> 内存 Map 的问题：进程重启就丢、多实例不共享、无法清理。生产环境换成 Redis 或 PostgreSQL，并给会话加 TTL。

#### 最后企业级

你已经有一个能运行的 Agent 了。下面这些不是马上要做，但你需要知道方向：

1. **数据库持久化** 不要用内存 Map，改用 PostgreSQL 存会话和用户。
2. **多租户隔离** 不同企业有不同知识库、不同工具权限。每个 sessionId 关联一个 tenantId。
3. **RAG（知识库问答）** 把企业文档向量化存入数据库，用户提问时先检索再交给 AI。
4. **安全与限流** 加 JWT 登录、限制每个用户每天调用次数、记录 token 消耗。
5. **工作流引擎** 当有多步任务时，用类似 LangGraph.js 的框架来管理状态流转。
6. **评估与可观测** 接 Langfuse / LangSmith，建立固定测试集，每次改 Prompt 都回归一遍。

但你现在不需要一次全部学会，**先把上面四步走完**，你就已经掌握了 Agent 开发最核心的骨架。

## 框架

- 偏向底层、灵活、体积小的：**自己写 Agent 循环** + 用 **Vercel AI SDK** 处理流式输出。
- 偏向高层、开箱即用、适合业务逻辑复杂的：**Mastra**（TS 原生 Agent 框架，设计清晰，支持自定义模型）。

1. **前端**：Vue + Vercel AI SDK 的 `useChat`（或 `useAssistant`）来处理流式聊天 UI。
2. **后端**：用 Mastra 定义工具和 Agent，然后把它封装进 NestJS 或 Nuxt 的 API 路由里。

### LangChain / Mastra / Vercel AI SDK

#### 谁该选哪个

- **Next.js 14+ 项目，前端流式优先**：Vercel AI SDK
- **重 retriever / RAG / 多 chain 组合**：LangChain JS（生态更倾向 Python 版，JS 版功能滞后约 1-2 个月）
- **想做长 workflow（定时、事件触发、人审）**：Mastra
- **预算紧、要快**：Vercel AI SDK，代码最少
- **要 self-host workflow runner**：Mastra

#### 局限

- Vercel AI SDK 在长 workflow（>10 步）上需要自己包 state machine
- LangChain JS 生态分散，文档版本碎片化
- Mastra 较新，生产案例少，社区资源有限

**最推荐的组合是：Vue3 + Vercel AI SDK（前端） + Mastra（后端）**

### Vercel AI SDK（重点推荐）

这是一个专门为前端全栈场景设计的 AI SDK，**不是 Agent 框架，但它是 TS/JS 里流式输出和模型接入的标准**。

- 支持 React / Vue / Svelte
- 你可以自定义 Provider，对接智谱 AI
- 自带 `useChat` 这种 Vue3 组合式函数，处理流式聊天 UI 非常方便
- 没有复杂的 Agent 状态管理，但和自写 Agent 循环是绝配

**示例：在 Vue3 中使用 `useChat`**：

```ts
import { useChat } from '@ai-sdk/vue'

const { messages, input, handleSubmit } = useChat({
  api: '/api/chat' // 你的后端接口
})
```

模板中直接 `v-for` 渲染 `messages`，`handleSubmit` 直接发送消息，**流式解析、状态管理全都内置了**。

后端只需要用 `streamText` 把模型输出转成流式 Response（v4 是 `toDataStreamResponse()`，v5 是 `toUIMessageStreamResponse()`），前端就能直接对接。

> 你可以把之前自己写的 `/chat` 接口改造成兼容 Vercel AI SDK 的格式，这样前端代码量能砍掉 80%。

### Mastra（TS 原生 Agent 框架）

Mastra 是 2024 年出的新框架，设计思路和 LangChain 完全不同，**它就是为 TS 设计的**，没有太多历史包袱，文档清晰。

特点：

- 内置 Agent、Tool、Workflow、RAG、Memory、Evaluator
- 模型接入是 OpenAI 兼容风格，智谱的接口就是 OpenAI 兼容的，所以直接可以配
- 支持 TypeScript，类型提示优秀
- 比 LangChain 轻很多，可以理解为一个“企业级 Agent 脚手架”

**示例：用 Mastra 定义一个带工具的 Agent**（需安装 `@mastra/core`、`@ai-sdk/openai-compatible`、`zod`）：

```ts
import { Agent } from '@mastra/core'
import { createTool } from '@mastra/core/tools'
import { createOpenAICompatible } from '@ai-sdk/openai-compatible'
import { z } from 'zod'

// 智谱是 OpenAI 兼容接口，需要显式指定 baseURL
const zhipu = createOpenAICompatible({
  name: 'zhipu',
  baseURL: 'https://open.bigmodel.cn/api/paas/v4',
  apiKey: process.env.ZHIPU_API_KEY
})

// 定义工具
const getOrders = createTool({
  id: 'get_orders',
  description: '查询用户的订单',
  inputSchema: z.object({
    user: z.string().describe('用户名')
  }),
  execute: async ({ context }) => {
    return orders.filter(o => o.user === context.user)
  }
})

// 创建 Agent
const agent = new Agent({
  name: '订单助手',
  instructions: '你是订单助手，查订单必须调用 get_orders 工具', // 旧版叫 systemPrompt
  model: zhipu('glm-4-flash'),
  tools: { getOrders }
})

// 调用
const response = await agent.generate('张三的订单有什么？')
console.log(response.text)
```

> Mastra 版本迭代较快，`createTool` / `instructions` 的字段名以官方文档当前版本为准。
