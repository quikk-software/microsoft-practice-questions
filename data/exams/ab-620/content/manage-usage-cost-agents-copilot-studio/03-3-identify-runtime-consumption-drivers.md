---
title: "Identify runtime consumption drivers"
url: "https://learn.microsoft.com/en-us/training/modules/manage-usage-cost-agents-copilot-studio/3-identify-runtime-consumption-drivers"
uid: "learn.wwl.manage-usage-cost-agents-copilot-studio.identify-runtime-consumption-drivers"
module: "manage-usage-cost-agents-copilot-studio"
moduleTitle: "Manage usage and cost for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-configure-agents-github-copilot-copilot-studio"
---
# Identify runtime consumption drivers

On the GitHub Copilot harness, runtime consumption scales with how much work an agent does, and how much work it does comes down to how it's designed. This unit walks through four levers you control, each one independently raising or lowering what an agent consumes.

## Four levers that drive consumption

The four levers below each shape how much work an agent does, and each is a design choice you control.

### Lever 1: The model powering each task

The model that runs a task is a primary lever. Agents draw on language models to reason, generate, and plan, and models differ in how much they consume for the same request. More capable models do more work per response, and that work shows up as higher consumption. Reasoning models sit at the top of this range: because they think through a problem across multiple internal steps before answering, they meter premium tokens rather than standard ones, so a task handled by a reasoning model costs more than the same task on a lighter model. Selecting the agent's primary model to match its workload, rather than defaulting to the most capable option, keeps consumption aligned with what the work actually needs.

### Lever 2: How much organizational context the agent draws in

The next lever is how much organizational context an agent pulls into each turn. Agents become useful by grounding responses in real content, such as emails, files, meeting details, and past interactions, and every piece of that context becomes part of what the model processes, so processing more context consumes more. An agent configured to draw broadly from organizational sources on every turn does more work per response than one that pulls a focused, relevant slice. Scoping context to what a task actually needs keeps consumption tied to the work the task requires.

### Lever 3: How many tools and actions it calls

Another lever is the number of tools and actions an agent invokes, and how often. Tools extend what an agent can do beyond generating text, letting it look up knowledge, call an action, or reach an external system through a Model Context Protocol (MCP) connection, and each of those calls is additional work that adds to consumption. An agent that resolves a request with one focused tool call consumes less than one that fans out to several tools per turn, or calls the same tool repeatedly across a conversation. Designing a lean tool set, and how eagerly the agent reaches for it, sets how much this driver contributes.

### Lever 4: Task and orchestration complexity

The final lever is the overall complexity of the work an agent orchestrates. Simple, single-step tasks consume modestly, while multistep, long-running, and adaptive work consumes more, because reaching the outcome involves more reasoning, more context, and more tool calls chained together. This driver often amplifies the other three, since a complex task tends to route to a capable model, pull in more context, and call more tools along the way. The scope of the job you ask an agent to orchestrate is itself a consumption decision.

## Estimate agent consumption

These four levers rarely act alone. A single task can combine all of them at once: a multistep job that routes to a reasoning model, grounds itself in several organizational sources, and calls a handful of tools to reach its result. Because the drivers stack this way, no single per-turn rule of thumb predicts what an agent consumes.

To account for this stacking, you estimate consumption from **representative scenarios** rather than a fixed rate. Copilot Studio supports that approach with a **Copilot Credits estimator** for the GitHub Copilot harness: you model an agent's expected demand and the complexity of the tasks it handles (the models, knowledge, and tools each one draws on) to project consumption before the agent has any usage history. Treat the results as directional, and once an agent runs, compare them against its actual consumption to sharpen future estimates.

Across all four levers, the pattern is consistent: consumption follows the amount of work an agent does, and the design choices that determine that work are yours to make. On this harness, agent design is the primary cost lever a maker controls.

> **Reflect:** Think of an agent you plan to build. Of the four levers, which one do you think you'd need to pay the most attention to, and why?
