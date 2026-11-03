---
title: "Connect an agent to a Foundry IQ knowledge base"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-microsoft-iq-github-copilot/3-connect-foundry-iq-knowledge-base"
uid: "learn.wwl.connect-agents-microsoft-iq-github-copilot.connect-foundry-iq-knowledge-base"
module: "connect-agents-microsoft-iq-github-copilot"
moduleTitle: "Connect agents to Microsoft IQ in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Connect an agent to a Foundry IQ knowledge base

After you decide that Foundry IQ fits a kind of question your agent answers, the agent needs a connection to the knowledge base that holds those answers. In this unit, you learn how to connect an agent to a Foundry IQ knowledge base, describe the knowledge base so orchestration selects it, and verify retrieval in the activity trace.

## Prepare to connect a Foundry IQ knowledge base

A Foundry IQ knowledge base bundles one or more enterprise data sources with retrieval and relevance settings in a single, reusable asset. Connect to one when a team in your organization already built and tuned a knowledge base in Microsoft Foundry that fits your agent's domain. Your agent then uses that team's retrieval configuration. You don't model the same knowledge yourself in Copilot Studio.

Before you connect, confirm that you have:

*   An agent powered by the GitHub Copilot harness.
*   Access to at least one Foundry IQ knowledge base, granted in Microsoft Foundry. Only the knowledge bases you have access to appear for selection when you connect.

An agent can have only one Foundry IQ connection.

Each connection also uses one of four authentication types. Every type needs the Foundry IQ Search Service endpoint. The types differ in the credentials that you enter with the endpoint:

Authentication type

Values you enter

**API key**

Foundry IQ Search Service endpoint and API key

**Client Certificate Auth**

Foundry IQ Search Service endpoint, tenant ID, client ID, client certificate secret, and certificate password

**Service principal (Microsoft Entra ID application)**

Foundry IQ Search Service endpoint, tenant ID, client ID, and client secret

**Microsoft Entra ID Integrated**

Foundry IQ Search Service endpoint

Choose the type that matches how your organization grants access to the knowledge base, and have its values ready before you start.

In the sales operations scenario, the policy team's knowledge base for pricing and discount policy fits this pattern. The team already tuned it in Microsoft Foundry, and sellers ask the agent about discounts. Before you connect, confirm that you have access to that knowledge base in Microsoft Foundry.

## Create a Foundry IQ connection

You add Foundry IQ to an agent as a tool from the **Build** tab. The steps are:

1.  Open your agent in Copilot Studio, and select the **Build** tab.
2.  In the components panel, select **Tools** to open the **Add a tool** dialog.
3.  Select **Foundry IQ**, and then select **Create new connection**.
4.  Select the **Authentication type**, and enter the values that the type requires.
5.  Select **Create**. When the connection is ready, select **Next**.
6.  Select a knowledge base from the list, and then select **Add to agent**.
7.  Select **Save**.

After you save, the **Tools** section of the **Build** tab shows the Foundry IQ connection as a connected tool. The last part of the setup is the tool's name and description.

## Describe the knowledge base for orchestration

Enhanced orchestration uses a tool's name and description, along with the conversation and your agent's instructions, to decide when to call the tool. To set them, select the Foundry IQ connection in the **Tools** section, update its name and description, and then select **Save**. Make the description as detailed as possible.

A name and description guide orchestration well when they:

*   Use a clear, specific name that describes what the knowledge base covers.
*   Explain when the agent should use the tool, such as the topics and kinds of questions it answers.
*   State what the tool returns.
*   Stay distinct from the descriptions of the agent's other tools, so two tools don't claim the same questions.

For the sales operations agent, you might set a name and description like these:

*   **Name**: Pricing and discount policy
*   **Description**: Searches the policy team's knowledge base of pricing and discount policies. Use for questions about list prices, maximum discounts, and when a discount needs approval. Returns policy content that grounds the answer. Don't use for questions about sales performance or revenue results.

The last sentence of that description separates this tool from the tool that provides sales performance data. Without that sentence, a question about discounts given last quarter might match both tools.

## Verify retrieval in the activity trace

To test the connection, select the **Preview** tab and send a question that the knowledge base should be able to answer. Then open the activity trace for the response. The activity trace shows how the agent processed your message. For a Foundry IQ question, it shows that Foundry IQ handled the retrieval step and lists the items that Foundry IQ returned to your agent. Your agent uses those items to compose its answer.

When the trace doesn't show a Foundry IQ retrieval step, check for these causes:

*   The knowledge base isn't selected on the **Build** tab.
*   The question is out of scope for the data that the knowledge base covers.
*   The description doesn't clearly say when to use the tool. A vague description can keep orchestration from selecting it.

For example, you might ask the sales operations agent, "What's the largest discount I can offer on a three-year renewal without approval?" If the trace shows no Foundry IQ step, confirm that the knowledge base is selected and that the description mentions discount limits and approvals.

When the trace shows a Foundry IQ retrieval step but the returned items aren't what you expect, the knowledge base itself needs tuning. That tuning happens in Microsoft Foundry, not in Copilot Studio. Work with the knowledge base owner to adjust its sources, retrieval instructions, or ranking. In the scenario, you share the test question and the returned items with the policy team so they can see what the agent received.

The same division of ownership applies when you disconnect. To remove the connection, select **Tools** on the **Build** tab, select the connected knowledge base in the components panel, and then select the **x**. Removing the connection in Copilot Studio doesn't delete or change the knowledge base in Microsoft Foundry.

**Reflect**: Think of a knowledge base that an agent you work on could use. Which questions should the agent send to it, and which similar questions belong to another tool or knowledge source?
