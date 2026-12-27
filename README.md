# Awesome AI Agent Frameworks [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
	<img src="assets/robots.webp" alt="Awesome AI Agent Frameworks: friendly clay robots with medals on a sunny lawn under a red eyes balloon">
</p>

> Last updated: 2026-11-29

Maintained by the [NeuroAPI](https://neuroapi.neurobro.ai) team at [Neurobro](https://neurobro.ai). NeuroAPI plays by the same [rules](CONTRIBUTING.md) as every other entry, with no pinning and no special placement.

## Description
This repository lists AI agent frameworks we've battle-tested or reviewed while building production systems for 40+ clients. The list is sorted by our preference. It covers real trade-offs, what each framework is good at, and when to reach for it. After the ranked list, a community table covers other frameworks worth exploring.

## How we evaluate
- Reliability: state management, retries, determinism, type safety
- Ergonomics: DX, tooling, validation, tracing, testability, etc.
- Deployment: ease of deployment, observability, failure recovery
- Ecosystem fit: language support, community, ease of maintainability

---

## Table of Contents
1. 🥇 [Pydantic AI](#pydantic)
2. 🥈 [OpenAI Agents SDK](#openai-agents)
3. 🏅 [CrewAI](#crewai)
4. [LlamaIndex Agents](#llamaindex)
5. [LangGraph](#langgraph)
6. [AutoGen](#autogen)
7. [Haystack Agents](#haystack)
8. [Other frameworks to explore](#otherframeworks)
- [Contributing](#contributing)

---

### 🥇 1. [Pydantic AI](https://pydantic.dev/docs/ai/) <a name="pydantic"></a>

Type-first agent framework with tools, validators, and structured outputs. Provider-agnostic, with optional graph-style control and Logfire observability.

**Key Facts**
- Open Source: Yes
- Language: Python

**Why we like it** (from our production experience)
- Type safety and validators mean fewer runtime surprises and cleaner contracts
- Logfire gives real-time traces, usage, and failure context
- Shared context primitives replace weeks of ad-hoc "memory/utils" code
- Multi-LLM support that ships: OpenAI, Anthropic, Gemini, Groq, Mistral, Cohere, Ollama
- FastAPI-inspired design: small, typed, easy to onboard
- Fast tool swapping and mocking eases testing and vendor changes
- Optional graph support for explicit plan, act, observe control

**Where it shines**
- Production agents with many tools and strict output requirements
- Multi-provider setups that need model swaps and fallbacks
- Teams that need traceability and cost control

**Takeaways**
1. Treat your Pydantic models as the contract, and design them before prompts and tools
2. Start with a tight output schema; add tools once it is stable
3. Keep tools small, typed, and mockable
4. Turn on Logfire on day one (we run 80+ tools in a multi-agent system)
5. Use context primitives instead of custom "memory managers"; add the graph only when needed

---

### 🥈 2. [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) <a name="openai-agents"></a>

Lightweight agent orchestration with a few primitives (Agents, Tools, Handoffs, Guardrails, Sessions), built-in tracing, and built-in tools (retrieval, web search, computer use). Provider-agnostic by design.

**Key Facts**
- Open Source: Yes
- Languages: Python, TypeScript

**Why we like it**
- Small surface area keeps orchestration readable
- Handoffs and "agents as tools" make multi-agent designs practical
- Built-in traces and usage metrics catch regressions and keep cost visible
- Sessions remove boilerplate memory handling for multi-turn apps
- Works best on the OpenAI stack, but other LLMs can be mixed in

**Where it shines**
- Production apps that need observability with little overhead
- Multi-agent workflows (planner → specialist → reviewer) with explicit handoffs
- Assistants that need web search or computer use out of the box
- Realtime/voice agents

**Takeaways**
1. Start with one agent and 2-3 critical tools; enable tracing and add light guardrails
2. Use handoffs only once specialization is proven; prefer "agents as tools"
3. Persist context with Sessions, and log usage against token budgets
4. For multi-provider setups, keep model config abstracted

---

### 🏅 3. [CrewAI](https://github.com/crewAIInc/crewAI) <a name="crewai"></a>

Role-based "crews" of agents that run defined tasks with tools and memory. Two process modes, sequential or hierarchical with a manager, keep orchestration simple.

**Key Facts**
- Open Source: Yes
- Language: Python

**Why we like it**
- Fast mental model: Agents (roles) + Tasks (goals) + a simple process
- Multi-agent by default: "manager + specialists" maps to planner → doer → reviewer
- Official tools cover browsing, search, and RAG-style lookups
- One memory system with sensible defaults, tunable as needs grow

**Where it shines**
- Practical assistants shipped fast (researcher → analyst → writer)
- Workflows where a manager delegates tasks (hierarchical mode)
- Coding and analysis assistants that run code in an external sandbox (E2B, Modal)

**Watch-outs**
- Less low-level control than graph frameworks; checkpointing exists but needs setup
- Hierarchical mode adds indirection and is overkill for linear flows
- Memory needs configuration (embedder, storage), so plan it early

**Takeaways**
1. Start sequential with a 3-agent crew and clear Task specs (objective, inputs, success criteria, output)
2. Add a manager only when the task graph branches or needs dynamic delegation
3. Use the official tools first; add custom tools only where they beat them
4. Enable memory with defaults first; tune scoring and storage once you have a retention plan

---

The list below is sorted by quality, ease of use, and production readiness in our experience. Every framework here could still reach the top.

---

### 4. [LlamaIndex Agents](https://developers.llamaindex.ai/python/framework/) <a name="llamaindex"></a>

Data-centric agents built on RAG primitives: FunctionAgent and ReAct-style agents, typed Tools, memory, and LlamaHub connectors. Event-driven Workflows cover heavier flows, and LlamaParse handles document parsing, extraction, and ingestion.

**Key Facts**
- Open Source: Yes (MIT)
- Language: Python (the TypeScript version is archived)

**Why we like it**
- LlamaHub connectors wire enterprise sources without custom glue
- Clean upgrade path: start with a RAG app, then wrap it in an agent
- Typed Tools let agents call query engines and APIs predictably
- Workflows fill the "agentic but reproducible" gap for multi-step plans and routing

**Where it shines**
- Knowledge assistants over mixed corpora (reports, SOPs, tech docs)
- Multi-document agents that plan, rerank, and call specialized tools
- Document workflows that combine parsing, retrieval, and orchestration

**Takeaways**
1. Build your index and retriever, and test retrieval in isolation (small gold set + evals)
2. Expose 2-3 high-value Tools with narrow, typed I/O
3. For messy docs (tables, figures, scans), add LlamaParse before tuning prompts
4. For branching or multi-stage jobs, move the core into a Workflow and keep the agent as the front door

**Watch-outs**
- The company now focuses on LlamaParse; the framework still ships releases, but less often

---

### 5. [LangGraph](https://github.com/langchain-ai/langgraph) <a name="langgraph"></a>

Graph and state-machine framework for stateful, recoverable agent loops, with optional checkpointing. Best when auditability matters more than "auto" magic. Quite heavy.

**Key Facts**
- Open Source: Yes
- Languages: Python, TypeScript

**Why we like it**
- Precise control over tool-use loops, branching, and retries
- Checkpoint and resume for long-running tasks and failure recovery
- Separate nodes keep complex flows readable and testable

**Where it shines**
- Regulated or high-SLA workflows that need traceability and resumability
- Multi-step decision pipelines (plan → act → observe) with human approval gates

**Watch-outs**
- Memory semantics are nontrivial
- Prebuilt helpers get deprecated (e.g. create_react_agent), so plan migrations
- Heavy multi-agent abstractions are hard to keep up with

---

### 6. [AutoGen](https://microsoft.github.io/autogen/) <a name="autogen"></a>

Event-driven multi-agent framework where agents (human, assistant, tool, evaluator) converse and call tools. Includes GroupChat patterns and a visual Studio for orchestration and inspection.

**Key Facts**
- Open Source: Yes
- Primary Language: Python (with a .NET variant)

**Why we like it**
- Multi-agent patterns out of the box (planner/solver/reviewer, debate, supervisor)
- Studio makes agent interactions observable and tweakable
- Easy human-in-the-loop checkpoints before execution or external calls
- "Agents as chat participants" scales from two roles to larger teams

**Where it shines**
- Research and prototyping of collaborative agent behavior
- Tasks that benefit from peer review or committee-style decisions
- Teams that want a GUI (Studio) to iterate with stakeholders

**Watch-outs**
- Heavier than minimal SDKs, with a learning curve
- Microsoft has archived the repository (no bug or security fixes). The successor is [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)

---

### 7. [Haystack Agents](https://docs.haystack.deepset.ai/) <a name="haystack"></a>

Pipeline framework for RAG and agents, with an Agent component that calls tools until an exit condition is met.

**Key Facts**
- Open Source: Yes
- Language: Python

**Why we like it**
- Mature retrieval and search stack that fits the agent loop
- "Exit conditions" make agent behavior predictable, for SLAs and cost control
- Documented production path: tracing, logging, and cloud-native deployment

**Where it shines**
- Enterprise RAG with observability and on-prem or cloud portability

**Watch-outs**
- Verbose: start small and add conditional routing only when needed
- Quite difficult to maintain
- Easy to over-engineer when you add too many nodes early

---

### 8. Other frameworks to explore <a name="otherframeworks"></a>

This part of the list is community-driven. These frameworks aren't ranked or reviewed in depth here, but they come up often and are worth a look. Anyone can add one through the [contribution guidelines](CONTRIBUTING.md).

| Framework | Language | What it is | Good for |
| --- | --- | --- | --- |
| [AgentScope](https://github.com/agentscope-ai/agentscope) | Python, Java | Framework for building and running agents and multi-agent apps you can trace and inspect | Large multi-agent apps that need evaluation |
| [Agno](https://github.com/agno-agi/agno) | Python | Agent platform with an SDK for agents, teams and workflows, and AgentOS to run them as services | Agents and their runtime in one project |
| [Atomic Agents](https://github.com/Eigenwise/atomic-agents) | Python | Lightweight framework that builds agent pipelines from small, atomic components | Smaller projects that value simplicity |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | Agent platform with a visual builder, hosted or self-hosted, plus the original agent as AutoGPT Classic | Automating tasks with low-code agent workflows; watch API costs |
| [Camel-AI](https://github.com/camel-ai/camel) | Python | Multi-agent framework with role-playing agents, data generation and simulation | Research on structured multi-agent interaction |
| [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) | Python, TypeScript | Anthropic's SDK that runs the Claude Code agent loop, with built-in tools, permissions and sessions | Agents built on Claude |
| [DSPy](https://github.com/stanfordnlp/dspy) | Python | Framework for programming language models in code, with prompt and weight optimizers and agent modules such as ReAct | Pipelines tuned with data instead of hand-written prompts |
| [Google ADK](https://adk.dev/) | Python, TypeScript, Java, Go, Kotlin | Google's code-first toolkit for building, evaluating and deploying agents | Gemini-first agents that can still switch models |
| [LangChain](https://www.langchain.com/) | Python, TypeScript | Modular framework for LLM apps with chains, tools and agents | Rapid prototyping and wide integrations |
| [LangChain4j](https://github.com/langchain4j/langchain4j) | Java | Java library for LLM apps, from model calls to agents and RAG | Teams on the JVM |
| [Letta](https://github.com/letta-ai/letta-code) | TypeScript | Stateful agent harness with long-term memory, formerly MemGPT | Agents that keep memory across sessions |
| [Lindy](https://www.lindy.ai/) | Hosted | Closed-source platform for building business agents from prompts | Startups that want no-code automation |
| [Mastra](https://github.com/mastra-ai/mastra) | TypeScript | Framework for agents and workflows, with built-in evals and observability | Agents inside a Node or Next.js app |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | Python | Multi-agent "company-as-code" framework with team roles (PM, engineer, QA) | Prototyping collaborative workflows |
| [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/) | Python, C#, Go (preview) | Microsoft's agent framework and the successor to AutoGen and Semantic Kernel | Teams moving off AutoGen or Semantic Kernel |
| [n8n](https://n8n.io/) | TypeScript | Fair-code workflow automation platform with AI features | Connecting APIs and automating business processes with little code |
| [OpenHands](https://github.com/OpenHands/OpenHands) | Python, TypeScript | Open-source platform for running and automating AI coding agents, including its own, Claude Code and Codex | Automating software development tasks |
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) | Python, TypeScript | Framework for agents, agent teams and workflows, with memory, tools and local-model support | Agents that run on your own machines, including fully offline |
| [Rig](https://github.com/0xPlaygrounds/rig) | Rust | Rust library for LLM apps and agents, which also ships a terminal coding agent | Rust services that need agents |
| [smolagents](https://github.com/huggingface/smolagents) | Python | Hugging Face's small library where agents write their actions as Python code | Minimal agents on open or hosted models |
| [Strands Agents](https://strandsagents.com/) | Python, TypeScript | Model-driven agent SDK that uses Amazon Bedrock by default and supports other providers | Agents on AWS, or on any supported model |
| [Vercel AI SDK](https://ai-sdk.dev/docs) | TypeScript | Provider-agnostic toolkit for AI apps and agents in Next.js, React, Svelte, Vue and more | Agents inside web apps |
| [ZAL](https://github.com/ZerologCH/zal) | ZAL, Rust | Statically typed agent language and Rust VM (early-stage; BSL 1.1 source-available, Apache 2.0 after 4 years) with compile-time capabilities, budgets and sealed secrets | Agents needing compile-time capability checks and append-only JSONL logs |

---

## Contributing

Know a framework that should be here, or spotted a broken link? Here is how to submit it.

**Suggest a framework**
1. Check it against the [rules](CONTRIBUTING.md#1-check-that-the-framework-fits): an open-source or documented agent framework or SDK, maintained in the last 12 months, not a thin wrapper, and not listed yet.
2. Add one row to the [Other frameworks to explore](#otherframeworks) table, in alphabetical order.
3. Open a PR titled `Add <Name>` and fill in the checklist. One framework per PR.

**Fix something**: open a PR or an issue with a link to the source, for example the new repo URL or the archive notice.

The ranked list (1-7) is based on our own production use, so only maintainers edit it. AI agents may submit too, but must follow the [agent instructions](CONTRIBUTING.md#instructions-for-ai-agents). PRs that skip the checklist are closed without review.

Full details are in the [contribution guidelines](CONTRIBUTING.md).
