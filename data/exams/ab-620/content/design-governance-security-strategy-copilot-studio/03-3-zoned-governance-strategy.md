---
title: "Apply a zoned governance strategy"
url: "https://learn.microsoft.com/en-us/training/modules/design-governance-security-strategy-copilot-studio/3-zoned-governance-strategy"
uid: "learn.wwl.design-governance-security-strategy-copilot-studio.zoned-governance-strategy"
module: "design-governance-security-strategy-copilot-studio"
moduleTitle: "Design a governance and security strategy for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Apply a zoned governance strategy

With the tenant, environment, and agent control levels in place, the next decision is how much governance a specific agent needs before it reaches production. In this unit, you explore the three governance zones, how to classify an agent into one of them, the controls each zone applies, and how environment groups carry zone policy across many environments.

## Identify the three governance zones

Zoned governance segments environments and applies different governance policies based on each agent's purpose and risk level. A zone takes effect through the environment an agent lives in and the policies on that environment.

Agent creation falls into three zones:

*   **Zone 1, the citizen development zone**: Anyone can build personal and team productivity agents from content they already have access to. These agents have read-only permissions and stay private. Builder tools include Agent Builder in Microsoft 365 Copilot and SharePoint agents.
*   **Zone 2, the partnered development zone**: IT-approved makers build agents for other teams and departments and use a wide range of capabilities. These makers are trained citizen developers who work with formal assistance and oversight from a coach. Their agents follow IT-managed review processes and deploy to secure, IT-managed environments. Builder tools include Copilot Studio.
*   **Zone 3, the professional development zone**: Professional developers and IT build large, mission-critical, enterprise-grade agents for use across the organization. Development follows organizational standard application lifecycle management (ALM) practices and the strongest security controls, and these agents can have service-level agreements. Builder tools include Microsoft Foundry Agent Service and Copilot Studio.

Each zone definition combines the same few traits: who builds the agent, who uses it, what it can reach, and how critical it is. Those traits give you the questions for classifying an agent.

## Classify an agent into a zone

To place an agent in a zone, answer these questions about it:

*   **Builder**: Is the builder any employee, an IT-approved maker who works with a coach, or a team of professional developers and IT?
*   **Audience**: Is the agent for its maker, for other teams and departments, or for the whole organization?
*   **Data and permissions**: Does the agent only read content its maker already has access to, or does it need approved data sources that teams share?
*   **Criticality**: Does the agent support personal productivity, a team or department need, or a mission-critical process that might need a service-level agreement?

Use Zone 1 for a private, read-only agent built from content its maker can already access. If the agent serves other people or needs shared data sources, assess it against the Zone 2 and Zone 3 descriptions instead.

Zone 2 and Zone 3 agents both serve people beyond their builders. An agent moves to Zone 3 when it's large and mission-critical, professional developers and IT build it, and it serves the whole organization.

Consider the HR benefits agent. You build it in Copilot Studio as an IT-approved maker, employees across departments use it, and it answers questions from HR policies and benefits data. It supports a department service and has no service-level agreement.

The answers place the agent in Zone 2. Employees in other departments use it, so it can't stay private. It draws on HR data sources that need approval for shared use. You build it with IT approval for a department service, which fits the partnered development model.

Now compare a personal agent that someone on the HR team builds with Agent Builder in Microsoft 365 Copilot to summarize HR policy documents they can already open. It only reads, it stays private, and its builder is its only user, so it belongs in Zone 1. The two agents share a department and a subject, and their zones still differ, because the zone follows purpose and risk.

If your organization later makes the HR benefits agent a mission-critical system with a service-level agreement and hands development to professional developers and IT, reassess it for Zone 3 and the controls on its environment.

## Plan for the controls each zone applies

An agent's zone sets the controls around it. Each zone uses three kinds of controls. Secure controls cover connectors and data access. Govern controls cover environments, sharing, versioning, and approvals. Monitor controls cover where admins track usage and security posture.

Control type

Zone 1

Zone 2

Zone 3

Secure

Only Microsoft 365 and Power Platform connectors, and agents run in the user's context only

Zone-specific advanced connector policies, shared access to approved data sources, and environment groups and rules to apply settings at scale

Zone-specific advanced connector policies and Microsoft Purview

Govern

Developer environments for personal use, environment routing that keeps agents isolated to their maker, and sharing turned off

Admin-approved environment provisioning, scoped roles and sharing policies, ALM pipelines for agent versioning, and IT-admin approval to publish

Sharing managed through Integrated apps in the Microsoft 365 admin center

Monitor

Agent usage reviewed in the Copilot area of the Power Platform admin center

Usage and security posture tracked in the Microsoft 365 admin center, Microsoft Purview, and the Power Platform admin center

Usage and security posture tracked in the same three places as Zone 2

Most of these controls belong to admins at the environment and tenant levels. As a maker, your part is to build in the environment your agent's zone calls for and to plan around the approvals that zone requires. Plan for review and sign-off before every production release of a Zone 2 or Zone 3 agent, including later updates.

For the HR benefits agent, Zone 2 means an admin approves the IT-managed environment you build in. Zone-specific advanced connector policies decide which HR data connectors the agent can use, and IT approves the agent before you publish it. Admins then track its usage and security posture in the Microsoft 365 admin center, Microsoft Purview, and the Power Platform admin center.

## Recognize how environment groups apply zone policy

A zone's policies need to reach every environment in that zone, and an organization can have hundreds of environments or more. Zone 2's secure controls include environment groups and rules for applying settings at that scale.

An environment group is a collection of environments that admins organize by criteria such as business unit, project, region, or purpose. Each environment belongs to only one group, and groups can't overlap or nest.

Rules carry the policy. Tenant admins define rules for a group in areas such as agent sharing, generative AI settings, and access to conversation transcripts. When a tenant admin publishes a rule, every environment in the group inherits it, and the matching setting becomes read-only in each environment. Environment admins can't override the rule locally, so any change goes through a tenant admin at the group level.

Admins can also pair environment groups with environment routing. With that pairing, each new personal developer environment starts in a designated group, such as one for personal productivity, with the group's rules already applied. A rule that restricts agent sharing in that group keeps each maker's work private, which matches the Zone 1 controls. A separate group for production environments can carry stricter rules, such as blocking preview features.

For the HR benefits agent, suppose the admin-approved environment belongs to a group that holds your organization's Zone 2 environments. If a sharing option is locked there, the request goes to a tenant admin, because the group rule owns that setting.

> **Reflect**: Think about an agent you build or plan to build. Which zone does it belong in, and which of your answers to the classification questions decides it?
