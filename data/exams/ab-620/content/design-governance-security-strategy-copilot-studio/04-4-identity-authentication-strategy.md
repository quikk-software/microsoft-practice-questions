---
title: "Design an identity and authentication strategy"
url: "https://learn.microsoft.com/en-us/training/modules/design-governance-security-strategy-copilot-studio/4-identity-authentication-strategy"
uid: "learn.wwl.design-governance-security-strategy-copilot-studio.identity-authentication-strategy"
module: "design-governance-security-strategy-copilot-studio"
moduleTitle: "Design a governance and security strategy for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Design an identity and authentication strategy

After you classify an agent's zone, you decide how its users sign in, and that decision connects the agent's audience, its channels, and your organization's policies. In this unit, you learn how to compare the authentication options on the standard and GitHub Copilot harnesses, recognize the admin policies that limit them, choose an option from an agent's audience and channels, and explain how Microsoft Entra agent identities extend identity governance to the agent itself.

## Authentication options by harness

End-user authentication decides whether people sign in before they chat with an agent, and whether the agent can identify each user. You set it for each agent under **Settings** > **Security** > **Authentication** on the standard harness, and on the **Safety & access** tab of the agent's **Settings** on the GitHub Copilot harness. The GitHub Copilot harness offers two options, and the standard harness offers those two plus a third.

Option

What users do

What the agent knows about the user

Available on

**No authentication**

Chat without signing in

Nothing that identifies the user

Standard and GitHub Copilot harnesses

**Authenticate with Microsoft**

Sign in with their Microsoft Entra ID account

The user's Microsoft Entra ID identity

Standard and GitHub Copilot harnesses

**Authenticate manually**

Sign in through Microsoft Entra ID or another OAuth 2.0 identity provider

The user's identity from that provider, plus an access token that topics can use

Standard harness only

Each option fits a different kind of agent:

*   **No authentication**: Fits public-facing agents that don't need the user's identity. On the standard harness, anyone who has the link can chat with the agent. Don't use this option for an agent that returns user-specific information.
*   **Authenticate with Microsoft**: Fits internal agents whose users have Microsoft Entra ID accounts. On the standard harness, it's the default for new agents, and it sets up Microsoft Entra ID authentication for Teams without manual configuration, so users in Teams aren't prompted to sign in unless the agent requires an expanded scope. On the GitHub Copilot harness, it's the recommended option for internal agents that need user-specific data.
*   **Authenticate manually**: On the standard harness, supports agents whose users need to sign in through Microsoft Entra ID V2 or another OAuth 2.0 provider. It requires identity-provider configuration and credentials; confirm that the intended channel supports it before choosing it.

The option you pick also decides which channels stay open. On the standard harness, the **Teams + Microsoft 365** channel supports only **Authenticate with Microsoft**, and any other option blocks that channel. On the GitHub Copilot harness, a channel that your authentication setting doesn't support can't be selected when you publish.

Publish changes to agent settings before expecting them to reach users. Settle the authentication option and channel list before the first release.

## Admin policies that limit the options

Admins can restrict authentication options at the environment level through data policies and **Authentication for agents** (preview). The options you can select depend on your agent's harness and the policies in its environment. Check the available options before you plan its channels.

### Data policies that require authentication

A data policy that blocks the **Chat without Microsoft Entra ID authentication in Copilot Studio** connector restricts unauthenticated agents in its scope. On the standard harness, **No authentication** is then unavailable. An agent that doesn't comply shows an error banner with a **Details** button and can't publish until the maker changes authentication or an admin changes the policy.

### Environment-level authentication control

**Authentication for agents** (preview) is an admin control in the Power Platform admin center, under **Security** > **Identity and access**. Admins apply it to an environment or an environment group. On the standard harness, the admin's setting decides which options makers can choose:

Admin setting

Options makers can choose

No authentication (Publicly available)

Any option, including **No authentication**

Require Microsoft authentication

**Authenticate with Microsoft** only

Require Entra authentication

**Authenticate with Microsoft**, or **Authenticate manually** with Microsoft Entra ID

Allow all supported authentication methods

**Authenticate with Microsoft**, or **Authenticate manually** with any supported provider; **No authentication** remains blocked

On the standard harness, the setting also reaches agents that are already published. If a published agent's authentication option is no longer allowed, the agent can't publish updates and stops responding to users until its setting meets the requirement.

## Choose an option by audience and channel

Start from who uses the agent and where they reach it, and then check the result against the options your admin policy leaves. Work through these questions:

*   Does the agent need to know who each user is, for example to return data that's specific to them?
*   Where do users reach the agent: Microsoft surfaces such as Teams and Microsoft 365 Copilot, or a custom website or app?
*   Do all users sign in with a Microsoft Entra ID account in your organization?
*   Do you need to limit which people in your organization can chat with the agent?

On the standard harness, the last question also narrows the choice. Agent sharing controls who can chat only when the agent uses **Authenticate with Microsoft**, or **Authenticate manually** with Microsoft Entra ID and **Require users to sign in** turned on. With **No authentication** or a generic OAuth 2.0 provider, you can't limit which users chat.

The following table matches common situations to an option on each harness:

Situation

Standard harness

GitHub Copilot harness

Employees use the agent in Teams or Microsoft 365 Copilot

**Authenticate with Microsoft**

**Authenticate with Microsoft**

Employees use the agent on a custom website or app, and the agent must identify them

Check the website channel's supported authentication configuration; manual Microsoft Entra ID V2 is one standard-harness option

Confirm in the publish dialog that your authentication setting supports the web channel

Users sign in with an identity provider other than Microsoft Entra ID

**Authenticate manually** with a generic OAuth 2.0 provider

Neither option supports another identity provider

The agent shares only public information and doesn't need to know the user

**No authentication**, if admin policy allows it

**No authentication**, if admin policy allows it

For the HR benefits agent, **Authenticate with Microsoft** fits on both the standard and GitHub Copilot harnesses. Employees already have Microsoft Entra ID accounts, they reach the agent in Teams and Microsoft 365 Copilot, and each answer depends on who's asking. On the standard harness, it also lets you control who can chat through sharing.

Settle the channel list at the same time as the authentication option. On the standard harness, switching from **Authenticate with Microsoft** to **Authenticate manually** blocks the **Teams + Microsoft 365** channel, so check the website's authentication requirements before making that trade-off.

> **Reflect**: Think about an agent you're planning. Based on its audience and channels, which authentication option fits, and does your environment's admin policy leave that option available?

## Agent identity in Microsoft Entra ID

End-user authentication identifies the person in the conversation. On the standard harness, the agent also has an identity of its own in Microsoft Entra ID, called a Microsoft Entra Agent ID, which gives identity admins a view of the agent itself.

Copilot Studio automatically creates a Microsoft Entra Agent ID for each new agent, and admins view and manage these identities in the Microsoft Entra admin center. Older agents that use an app registration keep it until they're migrated, and admins can migrate them manually. Governance capabilities work with both identity types.

For IT and security teams, the agent identity provides:

*   **Visible connector permissions**: When you publish, Copilot Studio attaches API permissions for supported first-party and certified Power Platform connectors configured on an Entra Agent ID. These permissions don't cover custom connectors, MCP servers, or REST API tools. Admins can review the listed permissions in Microsoft Entra ID.
*   **Sign-in logs**: Microsoft Entra ID logs the agent's authentication activity, and admins review sign-in events in the Microsoft Entra admin center.
*   **Conditional Access**: Admins can target the connector permissions with Conditional Access policies, such as requirements for network location, device compliance, or risk level.

The permissions can't be used to bypass your governance policies, because the Power Platform connector runtime revalidates each call against advanced connector policies and data policies.

Conditional Access on the agent identity is enforced only when the agent runs in Microsoft Teams, because Teams is the only channel that authenticates end to end with the agent identity token. For the HR benefits agent, this control applies when it runs in Teams. In Microsoft 365 Copilot, admins can still see supported connector permissions on the agent identity, but Conditional Access on that identity isn't evaluated for those calls.
