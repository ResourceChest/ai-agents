# AI Agents

[![License: MIT](https://img.shields.io/github/license/ResourceChest/ai-agents)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/ResourceChest/ai-agents)](https://github.com/ResourceChest/ai-agents/commits/main)
[![GitHub Stars](https://img.shields.io/github/stars/ResourceChest/ai-agents)](https://github.com/ResourceChest/ai-agents/stargazers)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](https://github.com/ResourceChest/.github/blob/main/CONTRIBUTING.md)
[![Link Check](https://github.com/ResourceChest/ai-agents/actions/workflows/link-check.yml/badge.svg)](https://github.com/ResourceChest/ai-agents/actions/workflows/link-check.yml)

A curated list of practical AI agents, agentic frameworks, and tools for developers and power users. This list focuses on tools you can actually use today to build, automate, and ship — not research papers or vaporware.

## Contents

- [Agent Frameworks](#agent-frameworks)
- [Protocols & Standards](#protocols--standards)
- [Coding Agents](#coding-agents)
- [Browser & Computer-Use Agents](#browser--computer-use-agents)
- [General Purpose Agents](#general-purpose-agents)
- [Research & Data Agents](#research--data-agents)
- [Automation & Workflow Agents](#automation--workflow-agents)
- [Open Source & Self-Hosted Agents](#open-source--self-hosted-agents)
- [Guides & Patterns](#guides--patterns)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

## Agent Frameworks

- [**LangChain**](https://github.com/langchain-ai/langchain) — Python and JS framework for building applications powered by LLMs, with composable chains and tool integrations.
- [**LangGraph**](https://github.com/langchain-ai/langgraph) — Stateful agent orchestration framework built on LangChain for building reliable, controllable multi-step agents.
- [**CrewAI**](https://github.com/crewAIInc/crewAI) — Multi-agent orchestration framework that lets you define roles, goals, and backstories for cooperating AI agents.
- [**Microsoft Agent Framework**](https://github.com/microsoft/agent-framework) — Microsoft's production framework for building, orchestrating, and deploying agents and multi-agent workflows in Python and .NET. The official successor to AutoGen.
- [**AutoGen**](https://github.com/microsoft/autogen) — Microsoft's original multi-agent conversation framework. *(Archived: Microsoft recommends Microsoft Agent Framework for new projects.)*
- [**Semantic Kernel**](https://github.com/microsoft/semantic-kernel) — Microsoft's open-source SDK for integrating LLMs into apps with plugins, planners, and memory across C#, Python, and Java.
- [**Haystack**](https://github.com/deepset-ai/haystack) — End-to-end LLM framework by deepset for building retrieval-augmented generation pipelines and custom NLP applications.
- [**Claude Agent SDK**](https://code.claude.com/docs/en/agent-sdk/overview) — Anthropic's SDK (Python and TypeScript) that exposes the same agent loop, tools, and context management that power Claude Code.
- [**OpenAI Agents SDK**](https://github.com/openai/openai-agents-python) — OpenAI's lightweight framework for multi-agent workflows with handoffs, guardrails, sessions, and built-in tracing.
- [**Google Agent Development Kit (ADK)**](https://github.com/google/adk-python) — Google's open-source, code-first toolkit for building, evaluating, and deploying agents, with tight Gemini and Google Cloud integration.
- [**Pydantic AI**](https://github.com/pydantic/pydantic-ai) — Type-safe Python agent framework from the Pydantic team, with structured outputs, dependency injection, and model-agnostic support.
- [**Mastra**](https://github.com/mastra-ai/mastra) — TypeScript framework for agents and AI applications, with workflows, memory, evals, and tool integrations.
- [**LlamaIndex**](https://github.com/run-llama/llama_index) — Framework for building agents and workflows over your own documents and data, with a large ecosystem of connectors.
- [**smolagents**](https://github.com/huggingface/smolagents) — Hugging Face's minimal agent library where agents write and execute Python code to call tools.

## Protocols & Standards

- [**Model Context Protocol (MCP)**](https://modelcontextprotocol.io/) — Open standard for connecting agents to tools, data sources, and services. Supported by nearly every major agent, IDE, and framework on this list.
- [**Agent2Agent (A2A)**](https://github.com/a2aproject/A2A) — Open protocol for communication and interoperability between agents built on different frameworks and by different vendors.
- [**AGENTS.md**](https://agents.md/) — Simple, open file format for giving coding agents project-specific instructions, read by most coding agents.
- [**Agent Skills**](https://agentskills.io/) — Open format for packaging instructions, scripts, and resources that agents load on demand to perform specialized tasks.

## Coding Agents

- [**Claude Code**](https://code.claude.com/docs) — Anthropic's agentic CLI tool for coding tasks, capable of editing files, running commands, and managing entire projects.
- [**GitHub Copilot**](https://github.com/features/copilot) — AI pair programmer that suggests code completions, generates functions, and answers questions inline in your editor.
- [**Cursor**](https://cursor.com/) — AI-native code editor built on VS Code with inline editing, codebase-aware chat, and multi-file generation.
- [**Devin Desktop**](https://devin.ai/desktop) — Cognition's AI code editor, formerly Windsurf, built around an agent command center for running and supervising local and cloud agents.
- [**Devin**](https://devin.ai/) — Cognition's autonomous cloud software engineer that plans, writes, tests, and opens pull requests for delegated tasks.
- [**Aider**](https://github.com/Aider-AI/aider) — CLI-based AI coding assistant that pairs with your local git repo to make coordinated edits across multiple files.
- [**OpenHands**](https://github.com/OpenHands/OpenHands) — Open-source AI software engineer (formerly OpenDevin) that can write code, run tests, and browse the web autonomously.
- [**SWE-agent**](https://github.com/SWE-agent/SWE-agent) — Princeton's autonomous agent for resolving real-world GitHub issues, built on top of language models.
- [**Codex CLI**](https://github.com/openai/codex) — OpenAI's open-source CLI coding agent that runs locally and can write, refactor, and explain code.
- [**Gemini CLI**](https://github.com/google-gemini/gemini-cli) — Google's open-source terminal agent powered by Gemini, with a generous free tier and MCP support.
- [**OpenCode**](https://github.com/anomalyco/opencode) — Open-source, provider-agnostic terminal coding agent that works with models from any vendor, including local ones.
- [**Cline**](https://github.com/cline/cline) — Open-source autonomous coding agent available as an IDE extension and CLI, with human-in-the-loop approval for every step.
- [**Goose**](https://github.com/aaif-goose/goose) — Open-source, extensible local agent originally from Block that automates engineering tasks with any LLM and MCP servers.

## Browser & Computer-Use Agents

- [**Browser Use**](https://github.com/browser-use/browser-use) — Open-source Python library that lets LLM agents navigate, click, and extract data from websites.
- [**Stagehand**](https://github.com/browserbase/stagehand) — Browser automation SDK by Browserbase that mixes natural-language actions with deterministic Playwright-style code.
- [**Playwright MCP**](https://github.com/microsoft/playwright-mcp) — Microsoft's MCP server that gives any agent a real browser through structured accessibility snapshots.

## General Purpose Agents

- [**ChatGPT**](https://chatgpt.com/) — OpenAI's conversational AI with tool use, code execution, web browsing, and image generation.
- [**Claude**](https://claude.ai/) — Anthropic's AI assistant with large context windows, strong reasoning, and careful instruction following.
- [**Gemini**](https://gemini.google.com/) — Google's multimodal AI with deep Google ecosystem integration and long context support.
- [**Perplexity**](https://www.perplexity.ai/) — AI-powered answer engine that combines search with synthesis for sourced, up-to-date responses.
- [**Manus**](https://manus.im/) — General-purpose AI agent that can browse the web, write code, and complete multi-step tasks autonomously.

## Research & Data Agents

- [**Elicit**](https://elicit.com/) — AI research assistant that finds relevant papers, extracts key claims, and helps synthesize findings across studies.
- [**Consensus**](https://consensus.app/) — AI-powered academic search engine that surfaces evidence-based answers from peer-reviewed research.
- [**Grok**](https://grok.com/) — xAI's conversational AI with real-time access to X (Twitter) data and current events.
- [**NotebookLM**](https://notebooklm.google.com/) — Google's AI-powered notebook that grounds responses in your uploaded documents for focused research.
- [**ReMynd**](https://remyndai.com) — macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

## Automation & Workflow Agents

- [**n8n**](https://github.com/n8n-io/n8n) — Open-source workflow automation platform with AI agent nodes, LLM integrations, and a visual builder.
- [**Zapier AI**](https://zapier.com/ai) — AI-powered automation that connects thousands of apps with natural language workflow creation.
- [**Make**](https://www.make.com/) — Visual automation platform with AI modules for building complex, branching workflows across services.
- [**Activepieces**](https://github.com/activepieces/activepieces) — Open-source business automation tool with a growing library of AI-powered pieces and integrations.
- [**Relevance AI**](https://relevanceai.com/) — Platform for building AI agents and workforce tools that handle business tasks like sales, support, and research.

## Open Source & Self-Hosted Agents

- [**OpenClaw**](https://github.com/openclaw/openclaw) — Open-source personal AI agent that runs on your own machine and acts through the chat apps you already use. Review its permissions carefully before granting broad access.
- [**Ollama**](https://github.com/ollama/ollama) — Run large language models locally with a simple CLI, supporting a wide range of open-weight models.
- [**Jan**](https://github.com/janhq/jan) — Open-source ChatGPT alternative that runs entirely on your machine with a clean desktop interface.
- [**Open WebUI**](https://github.com/open-webui/open-webui) — Self-hosted web interface for LLMs with support for Ollama, OpenAI-compatible APIs, and multi-user setups.
- [**LocalAI**](https://github.com/mudler/LocalAI) — Drop-in replacement for the OpenAI API that runs models locally on consumer hardware without a GPU.
- [**GPT4All**](https://github.com/nomic-ai/gpt4all) — Desktop application by Nomic AI for running local LLMs privately with no data leaving your device.

## Guides & Patterns

- [**LLM Wiki Pattern**](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — Andrej Karpathy's design pattern for building persistent LLM-powered knowledge bases instead of traditional RAG. Describes a three-layer architecture (raw sources, wiki, schema) for incremental knowledge synthesis.
- [**Building Effective Agents**](https://www.anthropic.com/engineering/building-effective-agents) — Anthropic's practical guide to agent architectures, covering workflows, tool use, and when to use autonomous agents vs. simpler patterns.
- [**A Practical Guide to Building Agents**](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) — OpenAI's guide covering agent design, orchestration patterns, and guardrails for production deployments.
- [**Effective Context Engineering for AI Agents**](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Anthropic's guide to managing what goes into an agent's context window: compaction, note-taking, sub-agents, and just-in-time retrieval.
- [**Writing Effective Tools for Agents**](https://www.anthropic.com/engineering/writing-tools-for-agents) — Anthropic's guide to designing, describing, and evaluating the tools you hand to agents.
- [**12-Factor Agents**](https://github.com/humanlayer/12-factor-agents) — Principles for building LLM-powered software that is reliable enough to put in front of production customers.

## More from ResourceChest

| Repository | Description |
|:--------|:------|
| [Chrome Privacy Extensions](https://github.com/ResourceChest/chrome-privacy-extensions) | Curated Chrome extensions for privacy and security |
| [FinOps Tools](https://github.com/ResourceChest/finops-tools) | Vendor-neutral tools for cloud cost optimization |
| [Local-First Tools](https://github.com/ResourceChest/local-first-tools) | Local-first, offline-capable, privacy-respecting tools |
| [Dev Tools (No Signup)](https://github.com/ResourceChest/dev-tools-no-signup) | Free developer tools that work instantly without an account |
| [AI & LLM Papers](https://github.com/ResourceChest/ai-llm-papers) | Foundational and frontier AI/LLM research papers reading list |

> **[Follow ResourceChest](https://github.com/ResourceChest)** for more curated resource collections.

---

## Contributing

Want to add or suggest a new AI agent or tool? Check out our [CONTRIBUTING.md](https://github.com/ResourceChest/.github/blob/main/CONTRIBUTING.md) for guidelines. Pull requests are welcome.

## Disclaimer

All tools and frameworks listed here are based on personal research and community feedback. We are not affiliated with any of the projects or their developers. Please conduct your own evaluation before adopting any tool in production.
