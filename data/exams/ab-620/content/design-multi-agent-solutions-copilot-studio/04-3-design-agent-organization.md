---
title: "Identify implementation options by harness"
url: "https://learn.microsoft.com/en-us/training/modules/design-multi-agent-solutions-copilot-studio/3-design-agent-organization"
uid: "learn.wwl.design-multi-agent-solutions-copilot-studio.design-agent-organization"
module: "design-multi-agent-solutions-copilot-studio"
moduleTitle: "Design multi-agent solutions in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-build-connected-agent-solutions-github-copilot-copilot-studio"
---
# Identify implementation options by harness

A multi-agent design is ready to implement only when each decision maps to a building block that your agent's harness supports. This unit covers the delegation and workflow options on the standard harness and the GitHub Copilot harness, and how to match a capability to an option.

## Compare building blocks by harness

The design questions are the same on the standard harness and the GitHub Copilot harness: whether a capability needs its own agent, and how the agents coordinate. The building blocks that implement your answers differ by harness and change as features ship. Before you commit to a design, confirm current availability, starting with [Harnesses in Copilot Studio](/en-us/microsoft-copilot-studio/harnesses-overview).

### Delegate to another agent in a conversation

Option

Standard harness

GitHub Copilot harness

Connected Copilot Studio agent

Yes

Yes (currently the only connection type)

Microsoft Foundry agent

Preview

Not currently

Microsoft Fabric data agent

Preview

Not currently

Microsoft 365 Agents SDK agent

Preview

Not currently

Agent2Agent (A2A) protocol agent

Yes

Not currently

On the standard harness, you can also add a child agent, which is a lightweight agent inside the primary agent that isn't published separately.

On both harnesses, a connected agent must be published, in the primary agent's environment, and set to allow other agents to connect. The primary agent's maker must own it or have it shared with them. On the GitHub Copilot harness, it must also be a GitHub Copilot harness agent.

### Call an agent from a topic, flow, or workflow

On the standard harness, three building blocks call an agent as a defined step:

*   A topic **Redirect** node hands off to a child or connected agent, and the topic resumes when the agent finishes.
*   The **Run an agent** action calls a published agent from an agent flow.
*   A Power Automate cloud flow calls a published agent through the Microsoft Copilot Studio connector, for example with the **Execute Agent and wait** action.

On the GitHub Copilot harness, a Copilot Studio workflow calls an agent through the agent node, which offers two options:

*   **An existing agent** calls a published agent.
*   **New agent for this workflow** builds an agent inside the node.

The Microsoft Copilot Studio connector in Power Automate doesn't support GitHub Copilot harness agents.

Note

On the standard harness, connections to Microsoft Foundry agents, Fabric data agents, and Microsoft 365 Agents SDK agents are in preview and aren't meant for production use. Fabric data agents also can't currently be called from a topic **Redirect** node, and they don't currently function when the primary agent is deployed to Microsoft 365 Copilot.

## Match a capability to an option

Use the same logic on either harness to decide where a capability belongs:

*   **Owned by the same team, used only by the primary agent, with no separate lifecycle**: Keep it inside the primary agent. On the standard harness, use a child agent. On the GitHub Copilot harness, use instructions, a skill, or a tool.
*   **Owned by another team, reused by other agents, or already published as an agent**: Use a connected Copilot Studio agent, available on both harnesses.
*   **Built on another platform**: Use the matching connection type, currently available on the standard harness.

For example, after Fabrikam splits its support agent, the account management team owns and maintains its own agent. Fabrikam's primary support agent uses it as a connected Copilot Studio agent instead of rebuilding that capability.
