# 🤖 Gemini Multi-Agent Teams (Advisory Strategy)

Welcome to the **Gemini Multi-Agent Teams** skill repository. This is an advanced open-source AI agent operating protocol, built to orchestrate multiple AI agents utilizing the [Gemini CLI](https://github.com/google-gemini/gemini-cli) in an 'Advisory Strategy' structure. 

## 🌟 Overview

By combining the profound reasoning capabilities of a primary AI orchestrator (such as Gemini 3.1 Pro or Claude) with the parallel execution power of the Gemini CLI, this skill enables a high-performance, automated, Multi-Agent Swarm system capable of complex coding and research workflows.

### The Advisory Structure
1. **The Orchestrator**: Assumes the role of the master strategist. It breaks down complex user requests and assigns tasks to specialized sub-agents.
2. **The Execution Swarm**: Backed by Gemini CLI's `--experimental-acp` (Agent Control Protocol), multiple agents stream in the background terminal to search, edit, and create code concurrently, without colliding.
3. **The Synthesis Phase**: The Orchestrator reviews the sub-agents' outcomes using adversarial verification, ensuring the final result is flawless before presenting it to the user.

## 🚀 Getting Started

### 1. Prerequisites
- Gemini CLI installed: `npm i -g @google/gemini-cli`
- Node.js runtime environment

### 2. Installation
Drop the `SKILL.md` provided in this repository into your AI agent's skills directory (e.g. `.agents/skills/gemini-multiagent-teams`).
Alternatively, configure the `.gemini/agents/` and `.gemini/policies/` directories within your workspace according to the `examples/` provided here.

### 3. Usage Trigger
Instruct your primary AI assistant:
> "Execute the Gemini Multi-Agent Advisory strategy to implement this feature."

## 📁 Repository Structure
- `SKILL.md`: The core execution module injected into your AI agent's brain.
- `examples/.gemini/agents`: Templates for defining specialized agents (e.g., `@frontend-specialist`, `@reviewer`).
- `examples/.gemini/policies`: Policy engine configurations to sandbox the agents and prevent destructive collisions.

---
*Built for the next generation of autonomous development ecosystems.*
