---
title: "Introduction"
url: "https://learn.microsoft.com/en-us/training/modules/design-multi-agent-solutions-copilot-studio/1-introduction"
uid: "learn.wwl.design-multi-agent-solutions-copilot-studio.introduction"
module: "design-multi-agent-solutions-copilot-studio"
moduleTitle: "Design multi-agent solutions in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-build-connected-agent-solutions-github-copilot-copilot-studio"
---
# Introduction

As a Copilot Studio solution takes on more work, how you divide that work between agents affects how reliably requests reach the right capability, how independently teams can maintain their parts, and how much testing and governance the solution needs. Before you build, you need to decide whether the solution warrants more than one agent and how those agents work together.

Consider Fabrikam, Inc., where the enterprise support team built one Copilot Studio agent to handle support requests. The agent covers billing, technical support, and account management, and a different team owns each area. As each team updates its part of the agent, the changes collide, and some requests reach the wrong capability. Fabrikam needs to decide whether to split the agent and, if it does, how the new agents coordinate. This module uses the fictional Fabrikam scenario to illustrate the design decisions.

In this module, you explore:

*   When to use multiple agents instead of one, and the tradeoffs that come with them
*   How to choose a coordination pattern
*   How to identify implementation options by harness

Note

This module applies to agents powered by the standard harness and the GitHub Copilot harness. The module compares implementation options where they differ. For more information, see [Harnesses in Copilot Studio](/en-us/microsoft-copilot-studio/harnesses-overview).

By the end of this module, you'll be able to decide whether a solution needs multiple agents, choose how those agents coordinate, and identify the implementation options your agent's harness supports.
