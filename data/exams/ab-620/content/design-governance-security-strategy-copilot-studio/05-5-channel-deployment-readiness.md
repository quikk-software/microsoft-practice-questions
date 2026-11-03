---
title: "Evaluate channel options and pre-deployment readiness"
url: "https://learn.microsoft.com/en-us/training/modules/design-governance-security-strategy-copilot-studio/5-channel-deployment-readiness"
uid: "learn.wwl.design-governance-security-strategy-copilot-studio.channel-deployment-readiness"
module: "design-governance-security-strategy-copilot-studio"
moduleTitle: "Design a governance and security strategy for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Evaluate channel options and pre-deployment readiness

An agent can pass every test in the authoring experience and still not be ready for production, because its channels, authentication, and environment also have to fit your organization's policies. In this unit, you explore how to evaluate channel options on the standard and GitHub Copilot harnesses, recognize what Copilot Studio shows when a policy blocks publishing, and check an agent's readiness before release.

## Channel choice as a governance decision

Each channel you publish to puts the agent in front of a specific audience, so choosing channels is a governance decision as well as a design decision. A channel fits the agent when:

*   Its users match the agent's intended audience.
*   It supports the authentication option the agent uses.
*   It shows the agent's responses only to people who are allowed to see the data behind them.
*   Your organization's policies allow it.

Website channels need a closer look at exposure. On the standard harness, website channels can expose an agent to anyone with its link when you choose **No authentication** and don't require secured access. Web channel security limits that access. When you turn on **Require secured access**, websites and apps must present a secret or a token generated from one to connect through Direct Line. This channel protection doesn't replace user authentication when an agent handles user-specific information.

On the GitHub Copilot harness, web channel security provides two secrets, **Secret 1** and **Secret 2**, that authenticate requests from your web channel. The setting is required for compatibility with the Direct Line API. On the standard and GitHub Copilot harnesses, the **Demo website** is a prebuilt site for testing and demonstrating the agent, so keep it out of a production rollout.

For the HR benefits agent, Teams and Microsoft 365 Copilot support the chosen **Authenticate with Microsoft** option. You still need to confirm sharing, channel access, and approval for the intended employees. A public website with **No authentication** doesn't fit because benefits details are personal to each employee.

## Constraints on channel availability

Three constraints decide which channels you can select when you publish: the harness, the agent's authentication setting, and your organization's policies.

### The harness

The standard and GitHub Copilot harnesses offer different sets of channels.

Channel

Standard harness

GitHub Copilot harness

Microsoft 365 Copilot and Teams

Available

Available

SharePoint

Available

Not available

Demo website

Available

Available

Your own website or web app

Custom website

Web app, embedded through an iframe

Mobile or native apps through Direct Line

Available

Not available

Messaging platforms

Available

Not available

Customer service and contact center platforms

Dynamics 365 Customer Service

Not available

If a deployment plan depends on a channel that the GitHub Copilot harness doesn't offer, such as SharePoint or a mobile app, the harness becomes part of the readiness decision.

### Authentication

The authentication option you choose for the agent's audience also rules channels out. On both the standard and GitHub Copilot harnesses, you can't select a channel that the agent's authentication setting doesn't support. On the standard harness, any option other than **Authenticate with Microsoft** blocks the **Teams + Microsoft 365** channel, so confirm the channel list at publish time.

### Data policies and channel access settings

Admins can restrict channels in two places. Data policies in the Power Platform admin center can block publishing to specific channels, including the **Teams + Microsoft 365** channel, SharePoint, and Direct Line channels. Direct Line channels cover the **Demo website**, custom websites, and mobile apps. The same data policies can block the connectors, knowledge sources, and HTTP requests an agent uses, so a readiness check covers more than the channel itself.

Admins can also allow or block channels for an environment or an environment group with **Agent access channels (preview)**, under **Security** > **Identity and access** in the Power Platform admin center. Confirm which channels are available in your agent's publishing experience before release.

## Signals when a policy blocks publishing

Copilot Studio shows policy restrictions while you build and publish, so you find a block before the agent reaches users. The standard and GitHub Copilot harnesses show the restriction in different places.

Situation

Standard harness

GitHub Copilot harness

A channel is restricted

The channel appears disabled on the **Channels** page, and its information icon explains why

The channel can't be selected in the **Publish agent** dialog

The agent violates a data policy

An error banner with a **Details** button appears, and **Publish** is unavailable

The publish dialog shows the block and the connectors or channels that need attention

On the standard harness, the **Agent status** summary (preview) on the agent's **Overview** page gathers these issues in one place. It groups them by severity as Blocking, Warning, or Info, names the admin policy behind each blocking issue, and shows whether an issue affects the draft agent, the published agent, or both. An agent with no blocking or warning issues shows as ready. The summary helps you prepare to publish, but it doesn't replace admin-level governance or compliance reporting.

On the GitHub Copilot harness, every agent has a built-in test channel that powers the **Preview** pane. In the preview publish behavior, a data policy violation on only that channel doesn't block publishing. A blocked distribution channel can still prevent publishing, and the published agent still follows your organization's data policies. This exception isn't approval to use a blocked connector or to bypass your organization's release process.

When a policy blocks publishing on the standard or GitHub Copilot harness, you have two routes:

*   **Change the agent**: Remove the blocked connector or knowledge source, switch to a channel that policy allows, or change the authentication setting.
*   **Contact your admin**: Explain the business need when the agent genuinely requires the blocked capability. The admin owns the policy and decides whether to update it. On the standard harness, select **Details** on the error banner, and then download the violation details to share with the admin.

Don't move the agent to a less restricted environment, such as a personal developer environment, to get around a block. That move takes the agent out of the environment and approval path its zone requires.

## Pre-publish readiness checklist

Before you publish, confirm each area against your governance plan. The areas are the same on the standard and GitHub Copilot harnesses. Only the place where you find each signal differs.

Readiness area

What to confirm

Zone and environment

The agent is in the environment its zone requires, with the approvals that zone requires.

Authentication

The authentication option fits the audience and leaves the target channels available.

Channels

The harness offers the target channels, and data policies and channel access settings allow them.

Web channel security

Protect website access with the harness's web channel security setting and use user authentication when the agent handles user-specific information. Keep the **Demo website** out of production.

Connectors and knowledge

Data policies allow every connector, knowledge source, and HTTP request the agent uses.

Sharing

Only the people who need access can use or edit the agent.

Policy signals

No blocking issue remains in the publish dialog, the error banner, or, on the standard harness, the **Agent status** summary.

For the HR benefits agent, a passing check includes its Zone 2 environment and organizational approval, **Authenticate with Microsoft**, approved channels and data sources, and sharing scoped to the intended employees. These checks are decisions your team makes; a green readiness signal alone doesn't grant approval. After release, admins track the agent's configuration and activity.

> **Reflect**: Think about the channels you plan to use for an agent. Which one is most likely to be ruled out by the harness, the authentication setting, or a policy, and what's your fallback channel if it is?
