---
title: "Connect an agent to Work IQ for Microsoft 365 context"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-microsoft-iq-github-copilot/5-connect-work-iq-microsoft-365-context"
uid: "learn.wwl.connect-agents-microsoft-iq-github-copilot.connect-work-iq-microsoft-365-context"
module: "connect-agents-microsoft-iq-github-copilot"
moduleTitle: "Connect agents to Microsoft IQ in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Connect an agent to Work IQ for Microsoft 365 context

After you decide that Work IQ fits the requests that depend on a person's work in Microsoft 365, you connect the agent to that context. In this unit, you learn how to prepare for Work IQ with your administrators, add Work IQ to an agent powered by the GitHub Copilot harness, and verify the tool call in the activity trace.

## Prepare to connect Work IQ

Work IQ (preview) grounds your agent in real-time, shared context across your organization, drawn from files, email, meetings, and chats in Microsoft 365. With that context, the agent can give more relevant and personalized responses. You add Work IQ to an agent as a Model Context Protocol (MCP) tool. Work IQ gives the agent one set of tools for context and actions across Microsoft 365 services. You don't add a separate tool for each service.

Work IQ depends on tenant-level setup that administrators own. Before you connect, confirm with your administrators that:

*   A Global Administrator completed the one-time Work IQ setup for the tenant. The admin steps are in [Enable your tenant for Work IQ](/en-us/microsoft-365/copilot/extensibility/work-iq/enable-work-iq).
*   The tenant has a usage-based billing plan set up in Copilot Studio, with an Azure subscription and resource group assigned. Work IQ uses Copilot Credits.
*   An administrator created a separate spending policy for Work IQ usage.

Administrators also control what Work IQ can change. They manage the Work IQ MCP server in the Microsoft 365 admin center. Work IQ is read-only unless an administrator explicitly turns on write operations there. Scope the agent's use of Work IQ to reading context, such as summarizing meetings or finding email. Plan requests that change data, such as sending email, only if an administrator turned on write operations.

In the sales operations scenario, sellers ask the agent about their recent customer meetings and email so they can prepare for follow-ups. Those requests only read context, so they fit the read-only default and don't depend on write operations.

## Add Work IQ to an agent

Besides Work IQ, the tool catalog might show separate workload-specific tools, such as **Mail**, **Teams**, **OneDrive**, **SharePoint**, **User** or **User profile**, **Copilot**, **Search**, **Calendar**, and **Word**. These tools belong to a legacy experience that remains available for testing and backward compatibility. They aren't a new label for Work IQ. They also use a different runtime and billing model: the standard harness with standard Copilot Studio licensing and billing. Work IQ uses the GitHub Copilot harness and Copilot Credits. Don't select the workload-specific tools in place of **Work IQ (Preview)**.

To add Work IQ to your agent:

1.  Open your agent in Copilot Studio.
2.  From **Tools** on your agent, select **Add Tool**.
3.  On the **Add a tool** page, select **MCP** to see **Work IQ (Preview)** and other tools.
4.  Select **Work IQ (Preview)**, expand the **Connection** list, and then select **Create new connection**.
5.  Select **Create**.
6.  Enter your credentials, and then complete the sign-in process.
7.  Select **Add and Configure**.

For the sales operations agent, this one tool covers both kinds of context that sellers ask about: their meetings and their email.

## Guide orchestration to the Work IQ tool

Enhanced orchestration decides when to invoke a tool based on the conversation, your agent's instructions, and the tool's name and description. As with any tool, keep the purpose of Work IQ distinct from the purposes of the agent's other tools, so orchestration has a clear basis for choosing between them.

For the sales operations agent, the boundaries are:

*   **Work IQ**: Requests about recent customer meetings and email
*   **Foundry IQ**: Questions about pricing and discount policy
*   **Fabric IQ** (preview): Questions about sales results and performance against target

Your agent's instructions can reinforce these boundaries. For example, the instructions can state that requests about the user's meetings, email, and files need Microsoft 365 context. If the agent doesn't call Work IQ when you expect it to, refine your agent's instructions.

Tool count matters too. Work IQ connects to your agent as an MCP server, and each MCP server counts toward the total number of tools your agent can host. The number of MCP server instances that can run concurrently in one conversation is also capped. If an agent has more MCP servers than the cap allows and tries to use them all in the same turn, the agent skips the extra servers for that turn. Keep the number of attached MCP servers small, and remove servers that you no longer use.

## Verify the Work IQ tool call in the activity trace

To test Work IQ:

1.  Select the **Preview** tab.
2.  Keep the **End user preview** toggle off so the activity trace appears alongside the chat.
3.  Enter a prompt that requires Microsoft 365 context. Choose a request that reads context, such as a question about your own recent meetings or email, so the test works with the read-only default.
4.  If a prompt asks you to allow Work IQ to connect and use services, select **Allow**.

For the sales operations agent, you might ask, "Summarize my customer meetings from the past week and the email I received about them." The request draws on both meetings and email, so it shows whether the single Work IQ tool handles both kinds of context.

In the activity trace, find the step where the agent called Work IQ. Select that step to review the input that the agent sent and the result that Work IQ returned. When the trace doesn't show what you expect, look for one of these patterns:

*   **No Work IQ call**: Check that Work IQ appears among your agent's tools, and then refine your agent's instructions.
*   **A call to a workload-specific tool**: A tool such as **Mail** or **Calendar** belongs to the legacy experience. Confirm that your agent uses **Work IQ (Preview)** for Microsoft 365 context.
*   **An error in the trace**: Select the error to view its details. Authentication failures are a common cause of tool errors, so check the Work IQ connection.

**Reflect**: Think of a request that users might make of an agent you work on that needs Microsoft 365 context. Does the request only read work context, or does it change data? What would you confirm with your administrators before the agent handles it?
