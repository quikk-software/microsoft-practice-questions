---
title: "Monitor and govern agents using Agent 365 and agent inventory"
url: "https://learn.microsoft.com/en-us/training/modules/design-governance-security-strategy-copilot-studio/6-agent-365-inventory-observability"
uid: "learn.wwl.design-governance-security-strategy-copilot-studio.agent-365-inventory-observability"
module: "design-governance-security-strategy-copilot-studio"
moduleTitle: "Design a governance and security strategy for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Monitor and govern agents using Agent 365 and agent inventory

Governance continues after you publish an agent, because administrators still need to know which agents exist, how each one is configured, and what it does in production. In this unit, you explore how agent inventory in the Power Platform admin center and Microsoft Agent 365 give administrators that view after release, including how to separate agents by harness.

## Agent inventory in the Power Platform admin center

Agent inventory is a tenant-wide list of the agents created in Copilot Studio or in Agent Builder in Microsoft 365 Copilot. It spans every environment and includes both draft and published agents, so admins can find agents that are still in development as well as agents in production.

Admins open inventory in two places in the Power Platform admin center. **Manage** > **Inventory** shows agents alongside apps and flows, and **Manage** > **Copilot Studio** lists agents, agent flows, and workflows. The same data is available through the Power Platform API and Azure Resource Graph for recurring reports and automated checks. Viewing inventory requires a supported Microsoft Entra role, such as Power Platform administrator or AI administrator.

### What inventory records for each agent

For each agent, inventory records metadata that maps to the zone, authentication, channel, and sharing decisions made before release:

*   **Ownership and location**: The agent's name, creator, current owner, and environment.
*   **Publishing status**: When the agent was last published. The value is empty while the agent is still a draft.
*   **Authentication**: The authentication mode, such as None or Microsoft Entra.
*   **Channels**: The channels the agent is published to.
*   **Sharing**: How many users and groups can use or edit the agent, and whether it's shared with the entire tenant.
*   **Capabilities**: The connectors and operations the agent uses, and whether it can use web search for knowledge.

The authentication, channels, sharing, and capabilities fields are in preview, along with fields for the agent's orchestration mode and AI model.

Two details affect how you read these fields. Inventory reflects the published version of each agent, so changes a maker saves but doesn't publish appear only after the next publish. Some fields can also be empty, depending on how the agent is set up.

For the HR benefits agent, an admin can compare its environment and the published authentication mode and channels against its Zone 2 approval. Because the configuration fields are in preview and can be empty, admins also check the agent's current settings before drawing a conclusion from a missing field.

### How inventory identifies each agent's harness

Under **Manage** > **Copilot Studio**, the **Harness** column shows which harness each agent is built with: **Standard**, **GitHub Copilot**, or **Copilot Chat**. The Copilot chat harness extends Microsoft 365 Copilot Chat with your organization's knowledge. Admins can filter the column to list only the agents on one harness.

Filtering by harness helps because the harness decides which authentication options and channels an agent can offer. An admin reviewing agents on the GitHub Copilot harness can check them against that harness's smaller set of options. The same filter also finds the agents that use consumption-based billing for all activity, because only agents on the GitHub Copilot harness do.

The **Harness** column is part of the admin center view. It isn't currently returned as a harness field in programmatic inventory queries; check the inventory query guidance before building a harness-based report.

## Microsoft Agent 365

Inventory covers Power Platform resources. Microsoft Agent 365 works across the whole organization: it helps admins observe, govern, and secure agents from Copilot Studio and from other platforms in one place. Copilot Studio agents connect to Agent 365 automatically, with no setup from the maker.

Area

How it works for Copilot Studio agents

Registry

Agents appear in the Agent 365 registry automatically when they're created.

Approvals

Power Platform admin center policies restrict what agents can use. Adding an agent to the tenant-wide catalog for Teams or Microsoft 365 Copilot takes separate approval. Your organization's Zone 2 review is a separate decision.

Observability

Agents send telemetry to Agent 365 without any instrumentation from the maker.

Governance actions

Admins can block an agent or reassign its ownership from the registry. Deleting an agent built in Copilot Studio requires Power Platform environment admin permissions.

Data policies and advanced connector policies still restrict what a Copilot Studio agent can do. Policy compliance doesn't replace your organization's review and sign-off before a Zone 2 production release.

### Agent registry

The agent registry is a tenant-wide list of agents across platforms. Admins open it in the Microsoft 365 admin center under **Agent 365** > **Agent registry**, and they can filter it by platform, publisher, or status. A Copilot Studio agent appears in the registry when it's created, and its entry updates as the agent changes.

For each Copilot Studio agent, the registry shows its name and description, publisher, Power Platform connectors, environment, deployment status, and governance metadata such as the data policies that apply to it. Security and IT teams see Copilot Studio agents next to agents from other platforms, without searching each Power Platform environment.

From an agent's details page, admins can review its activity data and apply governance actions. Blocking stops everyone in the organization from using the agent until an admin unblocks it, and reassigning transfers ownership to another user or team. Microsoft Purview logs every governance action.

### Observability

Copilot Studio agents send telemetry to Agent 365 as they run. The telemetry records agent invocations, output, and tool activity, such as connector operations, along with timestamps and agent, tenant, and environment identifiers. The observability documentation describes redaction of sensitive data in messages and tool inputs and outputs. Admins should follow their organization's data-handling policies when reviewing activity.

The telemetry appears in three places, each with a different purpose:

Where telemetry appears

What it supports

Microsoft 365 admin center

Activity dashboards for usage patterns and performance

Microsoft Defender

Security alerts and threat detection

Microsoft Purview

Compliance audit logs and data loss prevention enforcement tracking

Before you rely on Agent 365 activity data, check these conditions:

*   At least one user has a qualifying Microsoft Agent 365 license to enable Agent 365 in your organization.
*   The session is authenticated.
*   The agent isn't a multitenant agent.

The authentication decision shows up here. An agent set to **No authentication** doesn't produce Agent 365 telemetry for unauthenticated sessions. The HR benefits agent uses **Authenticate with Microsoft**, so its authenticated sessions meet that condition. Admins still need to verify the organization's licensing and the available activity data before relying on it for oversight.

## How oversight feeds back into governance decisions

What admins observe after release feeds back into the decisions made before it. Each signal points to a specific decision to revisit:

What an admin observes

Decision to revisit

An agent in an environment that its zone doesn't allow

Zone and environment

An authentication mode of None on an agent that handles sensitive data

Authentication

A channel outside the channels approved for the agent

Channels

Sharing with the entire tenant for an agent meant for one team

Sharing and zone

Tool activity in telemetry that doesn't fit the agent's purpose

Connectors and data policies

An owner who left the organization

Ownership after release

Admins can also block a published agent directly from inventory in the Power Platform admin center, for example while they investigate a problem. Blocking is reversible. Makers can still open and test a blocked agent in Copilot Studio, but no one can use it in any other channel.

For the HR benefits agent, this loop means the Zone 2 approval is the start of its oversight. If a later publish adds a public website channel or changes authentication, inventory shows the change after that publish, and IT can take the agent back through the Zone 2 review.

> **Reflect**: Think about an agent you build or plan to build. Which inventory fields would an admin check to confirm that it still matches the zone, authentication, and channels you planned for it?
