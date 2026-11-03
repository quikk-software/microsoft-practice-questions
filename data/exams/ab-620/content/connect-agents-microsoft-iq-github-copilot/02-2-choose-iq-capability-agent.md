---
title: "Choose a Microsoft IQ capability for an agent"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-microsoft-iq-github-copilot/2-choose-iq-capability-agent"
uid: "learn.wwl.connect-agents-microsoft-iq-github-copilot.choose-iq-capability-agent"
module: "connect-agents-microsoft-iq-github-copilot"
moduleTitle: "Connect agents to Microsoft IQ in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Choose a Microsoft IQ capability for an agent

Before you connect an agent to Microsoft IQ, you decide which capability, if any, fits each kind of question the agent needs to answer. In this unit, you learn how to distinguish Microsoft IQ capabilities from other ways to ground and extend an agent, and how to choose one based on the data source and the workload.

## What Microsoft IQ adds to an agent

Foundry IQ, Fabric IQ (preview), and Work IQ (preview) are part of Microsoft IQ, a set of capabilities that give agents context about an organization. Each capability provides a different kind of context:

*   **Foundry IQ** provides curated knowledge, such as policies and authoritative documents, through knowledge bases built in Microsoft Foundry.
*   **Fabric IQ** provides context on business entities and data in Microsoft Fabric. It grounds the agent in the organization's semantic model, a curated analytics layer with business measures, hierarchies, and dimensions.
*   **Work IQ** provides context on how people work across Microsoft 365, drawn from files, email, meetings, and chats.

Each capability is standalone, and you can use them together. In every case, the context already exists outside Copilot Studio. Your agent reuses that context, so you don't re-create it.

On an agent powered by the GitHub Copilot harness, you add each Microsoft IQ capability as a tool in the **Tools** section of the **Build** tab. As with other tools, enhanced orchestration decides when to call the tool based on the conversation context, the tool's name and description, and your agent's instructions. A description that explains when to use the tool and what it returns helps the agent call it for the right questions.

## How Microsoft IQ capabilities differ from other agent components

An agent powered by the GitHub Copilot harness can draw on several kinds of components. To tell them apart, ask what each one gives the agent and where it's set up.

Option

What it gives the agent

Where it's set up

Knowledge source

Content that you add at design time, such as uploaded files, public websites, or SharePoint

In Copilot Studio, by you

Microsoft IQ capability

Context that already exists in Microsoft Foundry, Microsoft Fabric, or Microsoft 365

On that platform, outside Copilot Studio

Connector, Model Context Protocol (MCP) server, or workflow

Actions and data from a service or an internal system, or a multistep process that runs the same way every time

In the service or MCP server, or in the Copilot Studio flow designer for a workflow

Connected agent

A specialist agent that handles requests in its domain

In that Copilot Studio agent, with its own instructions, knowledge, and tools

The choice between a knowledge source and a Microsoft IQ capability comes down to who shapes the retrieval. With a knowledge source, you pick the content in Copilot Studio. With a Microsoft IQ capability, you reuse a setup that someone else maintains on another platform. For example, if a Foundry IQ knowledge base returns unexpected results, you work with its owner to tune it in Microsoft Foundry.

## What each Microsoft IQ capability connects to

The three capabilities differ in where the data lives, who maintains it, and what access you need before you connect.

Capability

Connects the agent to

Where it's maintained

Access you need

Foundry IQ

A knowledge base that bundles one or more enterprise data sources with retrieval and relevance settings

Microsoft Foundry, by the knowledge base owner

Access to the knowledge base, granted in Microsoft Foundry

Fabric IQ

Business data and analytics, grounded in the organization's semantic model

Microsoft Fabric, by the team that manages the semantic model

Access to the Fabric workspace and semantic model, plus any credentials your Fabric configuration requires

Work IQ

Microsoft 365 work context, through MCP tools

Microsoft 365, where administrators manage Work IQ in the Microsoft 365 admin center

A tenant that's enabled for Work IQ, plus a connection that you sign in to

A few more details affect the choice:

*   When you connect Foundry IQ or Fabric IQ, you can select only the knowledge bases or Fabric items that you have access to. Confirm your access before you plan around a specific knowledge base or semantic model.
*   An agent can have only one Foundry IQ connection.
*   Work IQ is read-only unless an administrator turns on write operations in the Microsoft 365 admin center.
*   A Global Administrator enables Work IQ once for the tenant. The tenant also needs a usage-based billing plan in Copilot Studio.

In the sales operations scenario, each kind of seller question points to a different owner. The policy team owns the Foundry knowledge base for pricing and discounts, so that team makes any changes to how the knowledge base retrieves discount rules. The analytics team owns the semantic model in Fabric, so the agent's answers about performance rest on the measures that the team maintains. Customer meetings and email live in Microsoft 365, and Work IQ provides that work context.

## Match each question to a source of context

A single agent can combine Microsoft IQ capabilities, knowledge sources, other tools, and connected agents. Make the choice for each kind of question the agent answers. For each one, identify where the answer lives and who keeps it accurate. Then use this table as a starting point:

If the answer depends on

Consider

Reference content, such as policies, that a team already tuned in a Microsoft Foundry knowledge base

Foundry IQ

Business data and measures modeled in a Microsoft Fabric semantic model

Fabric IQ

Work context in Microsoft 365, such as email and meetings

Work IQ

Specific documents or other content that you own and add yourself

A knowledge source

A domain that another Copilot Studio agent already handles with its own instructions, knowledge, and tools

A connected agent

An action in a specific system, or a fixed multistep process

A connector, MCP server, or workflow

For the sales operations agent, a question about the largest discount allowed on a multiyear deal fits Foundry IQ. A question about quarterly sales against target fits Fabric IQ. A request to summarize recent email with a customer fits Work IQ. A few product sheets that you write and update yourself fit better as uploaded files in a knowledge source, because no other team maintains them.

Before you commit to a choice, check cost. Administrators create a separate spending policy for Work IQ usage.

Note

Building, testing, and using an agent powered by the GitHub Copilot harness might consume Copilot Credits.

**Reflect**: Think of a question that users often ask an agent you work on. Where does the information that answers it live today, and who keeps it accurate?
