<div align="center">

## Hi, I'm hyyy 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&duration=2600&pause=900&color=2F81F7&center=true&vCenter=true&width=520&lines=AI+Application+Engineer;Agent+Developer;Building+in+Public" alt="Typing SVG" />

**AI 应用开发工程师 / Agent 开发工程师**

<sub>把大模型能力，做成真正能用的产品。</sub>

[![个人主页](https://img.shields.io/badge/个人主页-bRight-2F81F7?style=flat-square&logo=googlechrome&logoColor=white)](http://1.15.132.167)
[![抖音](https://img.shields.io/badge/抖音-AIGC--向前-000000?style=flat-square&logo=tiktok&logoColor=white)](https://www.douyin.com/search/AIGC-%E5%90%91%E5%89%8D)

</div>

---

### 🌱 正在做 / 想做的事

- 🤖 **AI 应用落地** — 把大模型能力做成真正能用的产品与工作流，而不是 Demo
- 🧩 **Agent 系统** — 记忆管理、工具调用闭环（MCP）、多智能体协同与任务编排
- 📚 **RAG 全链路** — 文档解析、切分、向量化、混合检索、重排与评测
- 🕸️ **GraphRAG 全链路** — 实体关系抽取、知识图谱构建、图上推理与可追溯问答
- 🔧 **正在精进** — 后端工程化、Agent 系统设计、部署与运维

### 🧰 技术栈

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,vue,ts,postgres,neo4j,redis,docker,git,linux,vscode&perline=11" alt="Tech Stack" />

</div>

| 类别 | 代表 |
| :--- | :--- |
| **编程语言** | Python · TypeScript · SQL |
| **AI / Agent** | LangGraph · MCP · RAG / GraphRAG · LoRA 微调 |
| **应用框架** | FastAPI · Celery · Vue 3 |
| **数据存储** | PostgreSQL · pgvector · Neo4j · Redis |
| **部署运维** | Docker · Linux · Nginx |
| **开发工具** | VS Code · Git |
| **AI 辅助工具** | Codex · Muse |

---

### 🔬 研究专题 / Research

> 针对真实问题做小而完整的研究：自己实现、实测验证、结论带数据。每个专题持续更新。

| 专题 | 研究 | 一句话结论 |
| :--- | :--- | :--- |
| 🧠 **知识与记忆** | [chinese-memory-recall](https://github.com/bright1233/chinese-memory-recall) | 中文记忆召回实测（360 条记忆 · 142 查询）：英文默认空格分词 Recall@1≈0，单字 BM25 常规查询 100% 全对，jieba 全程垫底，同义改写下向量胜出 |
| 🛠️ **工具调用闭环** | [mcp-context-cost](https://github.com/bright1233/mcp-context-cost) | MCP 工具定义实测 7 个官方服务器（典型组合 14,277 tokens），裁剪省约 69% 且选工具准确率不降（24/24 对照） |
| 📚 **RAG 全链路** | [chinese-chunking-rag](https://github.com/bright1233/chinese-chunking-rag) | 中文切分实测（40 篇 · 120 问 · 8 策略）：按段落切召回最高且成本最低，固定 200 字切碎 12.5% 答案句，重叠防切碎但不涨召回 |
| 🕸️ **知识图谱** | [chinese-entity-alias](https://github.com/bright1233/chinese-entity-alias) | 中文实体别名消歧实测（316 提及全配对）：向量相似 F1 仅 0.277 不能拍板合并，拼音是关键信号，规则组合 F1 0.822 |
| 🤝 **多智能体系统** | [agent-orchestration-cost](https://github.com/bright1233/agent-orchestration-cost) | 并行编排模拟实测：下游 4 并发时加速天花板约 3.1×，小任务拆太细反而比串行慢一倍，先摸清配额再拆 Agent |
| 📏 **Agent 评测** | [llm-judge-bias](https://github.com/bright1233/llm-judge-bias) | LLM-as-Judge 偏差实测：事实型问答交换位置零翻转、长度对照不被带偏；主观质量判断未覆盖，不能外推 |
| 🚀 **AI 应用落地与部署** | [small-server-agent-capacity](https://github.com/bright1233/small-server-agent-capacity) | 2C4G 容量压测：50 并发流式零错误、内存峰值 131MB，瓶颈是 CPU 排队不是内存，一个阻塞调用毁整机 |
| 💻 **Coding-agent 工作流** | [coding-context-dilution](https://github.com/bright1233/coding-context-dilution) | 上下文稀释实测：无关文件加到 20 个，改 bug 准确率仍 30/30，代价是上下文涨 7.8 倍——先约束你的是 token 成本 |

---

### 🏗️ 工程选型与架构

> 综述公开资料 + 量化实验 + 决策表，把“怎么选、怎么做”说清楚。

| 课题 | 研究 | 一句话结论 |
| :--- | :--- | :--- |
| 🧱 **Harness 工程** | [agent-harness-engineering](https://github.com/bright1233/agent-harness-engineering) | 七层骨架，确定性代码管不变量、模型管判断；无重试成功率仅 16.9%，压缩 70% 触发是拐点 |
| 🧠 **记忆管理** | [agent-memory-management](https://github.com/bright1233/agent-memory-management) | 记忆全存预算越大冲突越高，只合并留最新最优；写入一刀切有害，巩固要门控 |
| 🗄️ **数据库选型** | [ai-database-selection](https://github.com/bright1233/ai-database-selection) | 默认 PostgreSQL+pgvector 一库打天下，先数清查询形状，再决定养几个系统 |
| 🤖 **模型选型** | [model-selection-guide](https://github.com/bright1233/model-selection-guide) | 单价不等于单任务成本；按难度路由成本降到 22%，五步选型流程加测算模板 |
| 🤝 **多智能体协作** | [multi-agent-collaboration](https://github.com/bright1233/multi-agent-collaboration) | 耦合度决定协作模式；多 Agent 买的是延迟和上限，性价比最高永远是单 Agent |

---

### 💭 我对 Agent 和 AI 应用的一些看法

- **机会比焦虑多。** 模型每强一分，能做的应用就多一圈。与其担心被替代，不如先动手把新能力变成产品。
- **Agent 的瓶颈不在模型，在工程。** 记忆召回、工具定义、上下文成本、评测闭环——这些“脏活”决定 Agent 是 Demo 还是能上线。上面的研究专题，测的全是这类问题。
- **中文场景要自己测。** 英文框架的默认参数（空格分词、固定切分、jieba）搬到中文经常直接失效，信教程不如信自己的数据。
- **先聊透，再动手。** 用 Coding Agent 也好、做产品也好，需求没对齐就开写，返工最贵。
- **小而完整的实测 > 大而空的架构图。** 一个能跑、带数据的实验，比十页方案更说明问题。

---

### ⭐ 精选项目

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [geo-graph-rag-public](https://github.com/bright1233/geo-graph-rag-public) | 地质矿产 GraphRAG 知识管理与溯源问答：多格式文档解析、实体关系抽取、证据门控 | `Neo4j` `pgvector` `FastAPI` |
| [finance-agent-public](https://github.com/bright1233/finance-agent-public) | A 股金融投研多智能体平台：基本面/技术面/估值/新闻协同分析与报告生成 | `LangGraph` `MCP` `LoRA` |
| [AssistGenAgent-public](https://github.com/bright1233/AssistGenAgent-public) | 智能知识管理与客服系统：RAG/GraphRAG 混合检索 | `FastAPI` `Vue3` `Neo4j` |
| [xiaoying-short-video-script-agent](https://github.com/bright1233/xiaoying-short-video-script-agent) | 短视频脚本 Agent：素材检索、事实溯源、时长估算 | `LangGraph` `FastAPI` `Qwen` |
| [yolo_detect](https://github.com/bright1233/yolo_detect) | 行人检测与人流量统计：视频/摄像头实时输入 | `YOLOv5` `DeepSORT` `FastAPI` |
| [Todo-be-better](https://github.com/bright1233/Todo-be-better) | 个人效率管理：待办、习惯打卡、专注与复盘 | `Vue3` `Express` `SQLite` |

<div align="center">

<sub><i>喜欢 vibe coding，想到什么就动手做出来。</i></sub>

</div>
