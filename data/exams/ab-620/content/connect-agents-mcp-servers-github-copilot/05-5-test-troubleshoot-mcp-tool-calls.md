---
title: "Test and troubleshoot MCP tool calls"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-mcp-servers-github-copilot/5-test-troubleshoot-mcp-tool-calls"
uid: "learn.wwl.connect-agents-mcp-servers-github-copilot.test-troubleshoot-mcp-tool-calls"
module: "connect-agents-mcp-servers-github-copilot"
moduleTitle: "Connect agents to MCP servers in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Test and troubleshoot MCP tool calls

After you choose which of the server's tools the agent uses, the last part of the job is to confirm that the agent calls the right tool with the right inputs and gets the result you expect. In this unit, you learn how to test MCP tool calls and troubleshoot authentication, connection, and discovery problems.

## Verify a tool call in the activity trace

After you add an MCP server to an agent (preview), test the server before you publish the agent. Review the agent's response, and then use the activity trace to confirm how the agent produced it. The trace shows each step that the agent takes to process a message.

To test a tool call:

1.  Open your agent in Copilot Studio and select the **Preview** tab.
2.  Make sure that the **End user preview** toggle is off. With the toggle off, which is the default maker view, the activity trace appears alongside the chat.
3.  Ask the agent a question that requires one of the server's tools.
4.  In the trace, find the node for the tool call, and select it to expand its details.

The node details can include the input that the agent sent, the output that the tool returned, the processing time, and error details if the step failed. Use the details to check three things:

*   **Tool**: The node shows the tool that you expected the agent to call.
*   **Inputs**: The input parameters hold the values from your question.
*   **Result**: The output is the result that you expect for those inputs.

For the customer-service agent, you ask about the status of a loan application. You expect a call to the loan application status tool, with the application number as input and the application's current status as output.

Learn more in [Use the activity trace to debug your agent](/en-us/microsoft-copilot-studio/agents-experience/authoring-activity-trace).

## Match a symptom to what to check

When a test doesn't go as you expect, start from what you see in the activity trace or in the server's tool list. The following table connects common symptoms with what to check.

Symptom

Where you see it

What to check

The trace shows no call to the tool for a question that needs it

Activity trace

Confirm that the tool is turned on and that the agent doesn't use more MCP servers than it needs. Then refine the server name, server description, or agent instructions.

The trace shows a call to a different tool than you expected

Activity trace

If the two tools' descriptions overlap and the agent needs only one of them, turn off the other. Otherwise, refine the agent instructions, or ask the server's owner to clarify the descriptions.

An error node shows an authentication failure

Error node details in the activity trace

Confirm that the server's credentials are current, and update them if they changed or expired.

An error node shows a timeout for a long-running tool call

Error node details in the activity trace

Confirm that the MCP server is available, and contact the server's owner if it isn't.

Expected tools don't appear after you select **Add**

Tool list on the **Add MCP server** page

Confirm that Copilot Studio can reach the server URL and that the credentials are current.

A tool that the server's owner added or changed is missing or out of date

Server details on the **Build** tab

Edit the server entry in the **Tools** dialog to refresh the connection and re-read the tool list. Then check each tool's toggle.

To go from the trace to a fix, select the tool in the trace. Copilot Studio goes to the corresponding component on the **Build** tab. Make your change, return to the **Preview** tab, and ask the same question again to confirm the fix.

## Fix a tool that the agent doesn't call

When the trace shows no call to an MCP tool for a question that needs it, first check whether that tool was available to the agent. Recall two facts about MCP tools:

*   A tool that you turn off can't be called.
*   If you attach more MCP servers than the cap allows and the agent tries to use them all in the same turn, the extra servers are skipped. Their tools aren't available for that turn.

If the tool is turned on and the agent uses only the servers it needs, the tool was available, and the orchestrator didn't select it. The orchestrator selects a tool based on the conversation context and the tool's description. The agent's instructions also influence when tools run. Refine the parts that you control:

*   **Server name and description**: The **Name** that you set on the **Add MCP server** page helps the agent decide when to use the server's tools, and the **Description** states when the agent should use the server. Make sure that both describe the requests that the server's tools handle.
*   **Agent instructions**: State when the agent uses the tool, such as when a customer asks about the status of a loan application.

The tool's own name and description come from the server's owner. Review the tool's description in the server's details on the **Build** tab. If the description doesn't make clear when to use the tool, ask the server's owner to improve it.

After each change, ask the same question again, and check the trace for the tool call.

Learn more about writing agent instructions in [Configure agent details and instructions](/en-us/microsoft-copilot-studio/agents-experience/authoring-instructions).

## Update credentials after an authentication failure

When an error occurs during processing, the trace highlights it. Select the error node to see the error message and its context. Common issues include authentication failures for tools and timeouts for long-running tool calls.

For an authentication failure, check that the server's credentials are current. You update the credentials on the **Build** tab:

*   If the credentials expired, select the server in the tools list below the **Tools** button, and update its authentication credentials.
*   If the server's owner changed the server's authentication, edit the server entry in the **Tools** dialog and enter the new values. Editing the entry also refreshes the connection.

Suppose the platform team changes the server's credentials, so the credentials that you entered no longer work. You ask the customer-service agent about a loan application, and the trace shows an error node with an authentication failure. You get the new credentials from the platform team and enter them in the server entry. When you ask the same question again, the trace shows the call to the loan application status tool with the application number as input and the application's current status as output.

**Reflect**: Think of an MCP tool that an agent you're planning or building needs to call. What question would you ask on the **Preview** tab to test it, and which tool, inputs, and result would you expect in the trace?
