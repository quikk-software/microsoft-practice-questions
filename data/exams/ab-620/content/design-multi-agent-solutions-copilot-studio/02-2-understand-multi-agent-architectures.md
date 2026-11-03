---
title: "Decide when to use multiple agents"
url: "https://learn.microsoft.com/en-us/training/modules/design-multi-agent-solutions-copilot-studio/2-understand-multi-agent-architectures"
uid: "learn.wwl.design-multi-agent-solutions-copilot-studio.understand-multi-agent-architectures"
module: "design-multi-agent-solutions-copilot-studio"
moduleTitle: "Design multi-agent solutions in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-build-connected-agent-solutions-github-copilot-copilot-studio"
---
# Decide when to use multiple agents

Whether a solution needs more than one agent is the first decision in designing a multi-agent solution. In this unit, you learn what a multi-agent architecture is, which structural signals justify separate agents, and how to weigh the tradeoffs they introduce.

## How a multi-agent architecture works

In a multi-agent architecture, a **primary agent** delegates parts of the work to other agents. Each of those agents has its own instructions, knowledge, and tools, so it can focus on one area of the solution. The primary agent is a single front door that routes requests to the right agent.

A **connected agent** is a separately published agent that a primary agent delegates to. When a request falls within a connected agent's domain, the primary agent hands the request to it. The connected agent then runs its own orchestration to decide how to handle the request with its own instructions, knowledge, and tools.

The primary agent decides when to delegate by considering:

*   Each agent's name and description
*   The user's message and the conversation context
*   The primary agent's own instructions

Clear, distinct descriptions help the primary agent route each request to the right agent. Overlapping descriptions make that routing decision harder.

## Start with one agent

Start with a single agent. Add agents only when you can name a structural boundary that one agent can't handle well, such as parts that different teams own and update independently. A single agent gives you one set of instructions to maintain, one agent to test, and one agent to publish and govern. For example, if one small team manages a solution that responds to a single intent or completes a single task, that solution usually belongs in one agent.

When an agent's behavior falls short, try the smallest change that makes it reliable before you split the agent. If requests reach the wrong capability, start by reviewing your descriptions and instructions to see whether you can make them more distinct. If the agent needs a new capability, consider adding it to the same agent as a tool or knowledge source. A separate agent is a larger change, so save it for problems that smaller changes don't solve.

## When a structural boundary justifies separate agents

Look for these signals that part of a solution needs its own agent:

*   **Team ownership**: Different teams own and maintain different parts of the solution independently.
*   **Distinct domains**: The solution spans large, distinct domains that each need their own instructions, knowledge, and tools.
*   **Reuse**: More than one primary agent needs the same capability.

One of these signals on its own can be enough reason to consider a separate agent.

At Fabrikam, the billing, technical support, and account management teams each own part of one support agent, and their updates collide. Team ownership gives Fabrikam a clear boundary to split along.

**Guiding question**: Think about an agent you own or plan to build. Does its scope span distinct domains or involve different teams owning different parts, or is it a focused, single-purpose solution one agent can handle? What signal would tell you it's time to reconsider the architecture?

## How the harness affects the decision

On the standard harness, three more considerations apply:

*   **Separate configuration**: A part needs its own settings, such as which model it uses or how it authenticates.
*   **Separate lifecycle**: A part needs its own application lifecycle management (ALM) process, or you need to publish it separately and make it available on its own channels.
*   **Routing accuracy**: As a rule of thumb, routing precision can start to degrade when the primary agent has more than 30–40 choices of action (tools, topics, and other agents), or sooner when choices have similar descriptions. Review your descriptions and test the agent against your own evaluations before you split.

The way you keep a capability inside one agent also differs by harness. On the standard harness, child agents, which are lightweight agents inside the primary agent, group instructions, tools, and knowledge for a specific purpose. On the GitHub Copilot harness, you keep the capability in the agent as instructions, a skill, or a tool. A skill is a reusable, task-specific set of instructions that the agent activates when a request matches its purpose.

## Weigh the tradeoffs of adding agents

Every agent you delegate to adds an orchestration hop. The primary agent's orchestration first identifies which agent can handle the request, and then that agent runs its own orchestration to decide how to handle it. These extra hops can increase latency, and depending on the use case, that delay can affect the user experience.

Each added agent also increases the testing, management, and governance surface of the solution. Weigh these costs against the structural benefit you identified. A clear boundary, such as independent team ownership, can justify the added latency and oversight. When you can't name a boundary, keep one agent.

Once you decide that a solution needs more than one agent, the design question becomes how those agents coordinate to handle each request.
