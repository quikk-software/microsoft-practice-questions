---
title: "Understand the Copilot Studio governance model"
url: "https://learn.microsoft.com/en-us/training/modules/design-governance-security-strategy-copilot-studio/2-governance-model"
uid: "learn.wwl.design-governance-security-strategy-copilot-studio.governance-model"
module: "design-governance-security-strategy-copilot-studio"
moduleTitle: "Design a governance and security strategy for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Understand the Copilot Studio governance model

Choosing an agent's zone, authentication method, or channel depends on knowing which decisions you own and which require an admin. In this unit, you explore governance at the tenant, environment, and agent levels and compare agent-level controls across the standard and GitHub Copilot harnesses.

## Environments as the governance container

You always create and manage Copilot Studio agents inside Power Platform environments, and each agent belongs to one environment. An environment is a logical container that sets these boundaries for every agent in it:

*   Where the agent's data lives
*   Who can build or edit the agent
*   Which connectors and integrations the agent can use
*   How development, test, and production work stay separate

Many controls apply to an environment, so where you build the agent affects what it can do. Admins can enable environment routing to send makers to their own personal developer environments instead of the default environment.

For an HR benefits agent, the environment controls whether the agent can use connectors to look up HR policies. It also controls who else can edit the agent.

## Tenant-level controls

Tenant-level controls apply across every environment in your organization. Tenant admins can:

*   Enforce data policies that allow or block unauthenticated usage, channels, knowledge sources, and connectors. On the standard harness, policies can also restrict connecting skills and Application Insights integration
*   Allow or block publishing of agents that use generative AI features
*   Control access to Copilot Studio authoring through Copilot Studio User or Microsoft 365 Copilot user licenses
*   Manage pay-as-you-go author access through Copilot Author settings
*   Allow or block self-service trials and access to the Copilot Studio Teams app

You see the effect of these controls inside the agent itself. Suppose you open the authentication setting for the HR benefits agent on the standard harness and **No authentication** isn't available. A data policy that requires authentication removes that option, so the decision belongs to an admin.

## Environment-level controls

Environment-level controls apply only to the agents and makers in one environment. At the environment level, admins can:

*   Scope data policies to include or exclude specific environments
*   Allow or block the public data source, such as Bing
*   Configure network isolation through virtual network support and IP firewall
*   Allow or block environment access for specific security groups
*   Assign security roles that grant or restrict permission to create, read, update, or delete agents

For the HR benefits agent, an environment admin can limit access to a security group of HR makers. The admin can grant update permission only to the people who maintain the agent.

## Agent-level controls by harness

Makers set agent-level controls in Copilot Studio as they configure each agent. The harness determines where these controls appear and which options each control offers.

Control

Standard harness

GitHub Copilot harness

Security settings location

**Settings** > **Security**

**…** menu in the agent designer toolbar > **Settings** > **Safety & access**

Authentication

**No authentication**, **Authenticate with Microsoft**, or **Authenticate manually**

**No authentication** or **Authenticate with Microsoft**

Web channel security

**Require secured access** with Direct Line secrets or tokens

**Web channel security** with **Secret 1** and **Secret 2**

Generative AI features

Configure generative orchestration, AI knowledge, generative answers, and intelligent topic authoring

The standard-harness feature toggles aren't listed in this harness's agent settings

Sharing

Share for chat with users, security groups, or the organization. Invite collaborators to author the agent

Share for viewing and testing, or grant organizational end-user access. Environment security roles control editing rights

On the GitHub Copilot harness, agent settings include **Allow other agents to connect** on the **AI & behavior** tab. This setting lets other agents in your organization invoke the agent as a tool. The GitHub Copilot harness also runs each task in a secure sandbox that Copilot Studio governs.

A few agent-level controls stay with admins. Users with the System Administrator role can read and update every agent and its transcripts. Admins can set a monthly Copilot Credit limit on an individual agent.

Agent-level controls work inside the limits that the tenant and environment levels set. If a data policy blocks a connector, an agent that uses the connector can't be published, and only an admin can change the policy.

## Shared responsibility across the levels

Each level has a different owner, and each owner answers a different question about the agent.

Level

Who sets the controls

Question the controls answer

Tenant

Tenant admins

What can any agent in the organization do, and who can build agents?

Environment

Environment admins

Who can work in this environment, and what can agents in it reach?

Agent

Makers, plus some admin-owned controls

How does this agent authenticate users, protect its channels, and share access?

Your role as a maker is to make informed decisions within those boundaries. That role includes recognizing when a decision sits above the agent level and bringing it to the admin who owns it. Suppose the HR benefits agent needs a knowledge source that a data policy blocks. Changing the agent's settings doesn't unblock the source, so you take the business reason and the data involved to the admin who owns the policy.

> **Reflect**: Think about an agent you build or plan to build. Which of its controls can you change yourself, and which ones do you need to request from an environment admin or a tenant admin?
