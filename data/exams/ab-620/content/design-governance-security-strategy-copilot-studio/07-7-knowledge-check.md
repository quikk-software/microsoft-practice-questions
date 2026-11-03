---
title: "Module assessment"
url: "https://learn.microsoft.com/en-us/training/modules/design-governance-security-strategy-copilot-studio/7-knowledge-check"
uid: "learn.wwl.design-governance-security-strategy-copilot-studio.knowledge-check"
module: "design-governance-security-strategy-copilot-studio"
moduleTitle: "Design a governance and security strategy for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Module assessment

## Module assessment

1.

A maker opens the authentication settings for a new agent on the standard harness and finds that the No authentication option isn't available. What's the most likely explanation?

The agent hasn't been published yet, and the option becomes available only after the first publish.

The agent uses a connector that requires every agent in the environment to authenticate users.

An admin policy, such as a data policy, requires authentication for agents in its scope.

2.

A maker is building an agent that answers employees' benefits questions. It's intended for internal employees in Teams and Microsoft 365 Copilot. Which authentication option fits this agent on either the standard or GitHub Copilot harness?

Authenticate with Microsoft, because employees are already signed in with Microsoft Entra ID and the standard and GitHub Copilot harnesses both support it for Teams and Microsoft 365 Copilot.

Authenticate manually with Microsoft Entra ID V2, because Teams requires a registered app for every agent.

No authentication, because Teams and Microsoft 365 Copilot are only available inside the organization.

3.

An IT-approved maker who isn't a professional developer is building an agent in Copilot Studio that looks up employee performance review records for HR managers across the organization, deployed through Teams. The agent isn't mission-critical. Which governance zone fits this agent?

Zone 1, because the agent only reads records and doesn't change them.

Zone 2, because an IT-approved maker builds it for users beyond the maker, it draws on shared HR data, and it isn't mission-critical.

Zone 3, because any agent that reads confidential data requires professional developers and Microsoft Foundry Agent Service.

4.

A maker tries to publish an HR agent on the standard harness, but the Publish button is unavailable. The error banner's Details show that a connector the agent uses is blocked by a data policy. The agent needs that connector to meet its business requirement. What should the maker do?

Rebuild the agent in a personal developer environment where the data policy doesn't apply, and publish it from there.

Publish anyway, because a data policy violation on the built-in test channel doesn't block publishing.

Contact the environment or tenant admin with the business need, so the admin can decide whether to update the policy.

5.

A Power Platform admin wants to review Copilot Studio agents across environments for unauthenticated access and see which harness each agent uses. Which tool should the admin use?

Agent inventory in the Power Platform admin center, which lists agents across environments with metadata such as authentication mode, channels, and harness.

Microsoft Agent 365 telemetry in Microsoft Defender, which records every agent session.

The agent settings page in Copilot Studio, which shows the authentication setting for the current agent.

You must answer all questions before checking your work.

You must answer all questions before checking your work.
