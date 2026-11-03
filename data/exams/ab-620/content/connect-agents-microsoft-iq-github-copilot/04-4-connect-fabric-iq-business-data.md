---
title: "Connect an agent to Fabric IQ business data"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-microsoft-iq-github-copilot/4-connect-fabric-iq-business-data"
uid: "learn.wwl.connect-agents-microsoft-iq-github-copilot.connect-fabric-iq-business-data"
module: "connect-agents-microsoft-iq-github-copilot"
moduleTitle: "Connect agents to Microsoft IQ in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Connect an agent to Fabric IQ business data

After you decide that Fabric IQ fits the analytical questions your agent answers, you connect the agent to the business data that another team already models in Microsoft Fabric. In this unit, you learn how to add Fabric IQ to an agent powered by the GitHub Copilot harness, describe the tool so orchestration uses it for the right questions, and confirm the tool call in the **Preview** tab.

## Prepare to connect Fabric IQ business data

Fabric IQ (preview) connects your agent to business data and analytics in Microsoft Fabric. It grounds the agent's answers in your organization's semantic model. The semantic model is where your organization defines the measures, hierarchies, and dimensions that it reports on. Because the agent uses that model, you don't rebuild the same metrics or data models in Copilot Studio.

The team that owns the Fabric workspace and semantic model prepares the Fabric side. In Copilot Studio, you connect the agent to what that team maintains and make sure the agent calls it for the right questions.

Before you connect, confirm that you have:

*   An agent powered by the GitHub Copilot harness.
*   Access to the Microsoft Fabric workspace and semantic model that you want the agent to query. Only the items that you have access to appear for selection.
*   Any authentication credentials that your Fabric configuration requires.

In the sales operations scenario, the analytics team maintains the semantic model for sales performance. Before you connect, confirm with that team that you have access to its workspace and semantic model, and ask which credentials the connection needs.

## Add Fabric IQ to an agent

You add Fabric IQ through the same flow that you use to add other tools on the **Build** tab. The steps are:

1.  Open your agent in Copilot Studio, and select the **Build** tab.
2.  In the components panel, select **\+ Add tool** to open the **Add tool** dialog.
3.  Select **Fabric IQ** to view its details, and then select **Add**.
4.  If you're prompted to sign in or provide credentials, follow the authentication prompts.
5.  Review the tool's name and description, and make sure they accurately reflect what the tool does.
6.  Select **Save**.

After you save, the **Tools** section of the **Build** tab lists the Fabric IQ connection as a connected tool. The name and description from step 5 play a large part in when the agent calls that tool.

## Describe the Fabric IQ tool for orchestration

Enhanced orchestration decides when to invoke a tool based on the conversation context, your agent's instructions, and the tool's name and description. For Fabric IQ, the description tells orchestration which questions need business data from the semantic model. The tips are the same as for any tool: use a clear, specific name, explain when to use the tool and what it returns, and avoid vague or overlapping descriptions.

Overlap is most likely when the agent also has a tool for policy content, such as Foundry IQ. Analytical questions and policy questions can share vocabulary. A question about discounts might ask what the pricing policy allows, or it might ask how much discount sellers actually gave.

For the sales operations agent, you might set a name and description like these:

*   **Name**: Sales performance data
*   **Description**: Queries the analytics team's sales performance semantic model in Microsoft Fabric. Use for questions about revenue, results against target, and sales trends by region, product, or period. Returns sales figures from the semantic model. Don't use for questions about pricing or discount policy.

The final sentence mirrors the boundary in the description of the Foundry IQ tool for pricing and discount policy. When both descriptions state which questions they don't handle, orchestration has a clearer basis for choosing between the two tools.

## Verify the tool call in the activity trace

To test the connection, select the **Preview** tab and ask a question that the semantic model covers. Keep the **End user preview** toggle off, which is the default maker view. In that view, the activity trace appears alongside the chat. The trace shows how the agent processed your message, including which tools it invoked and what results they returned. Check that the trace shows a call to the Fabric IQ tool. To open that tool on the **Build** tab, select it in the trace.

For the sales operations agent, you might ask, "How did each region's sales compare to target last quarter?"

When the trace doesn't show what you expect, look for one of these patterns:

*   **No Fabric IQ call**: Check that Fabric IQ appears in the **Tools** section of the **Build** tab, and review its description. A vague description can prevent orchestration from selecting the tool.
*   **A call to a different tool**: Compare the descriptions of both tools, and make the boundary between them clearer.
*   **An error in the trace**: Select the error to view its details. Authentication failures are a common cause, so check that the tool's credentials are current.

Each test message might consume Copilot Credits. The **Preview** chat shows a running estimate of the credits used in the current test session.

If you later remove the Fabric IQ connection from your agent, the removal doesn't delete or change anything in Microsoft Fabric.

**Reflect**: Think of an analytical question that users might ask an agent you work on. Which words in that question signal that the answer comes from business data and not from a policy document? How could the tool description capture that signal?
