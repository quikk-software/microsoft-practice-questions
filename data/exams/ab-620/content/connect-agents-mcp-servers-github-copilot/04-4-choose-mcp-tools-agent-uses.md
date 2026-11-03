---
title: "Choose which MCP tools the agent uses"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-mcp-servers-github-copilot/4-choose-mcp-tools-agent-uses"
uid: "learn.wwl.connect-agents-mcp-servers-github-copilot.choose-mcp-tools-agent-uses"
module: "connect-agents-mcp-servers-github-copilot"
moduleTitle: "Connect agents to MCP servers in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Choose which MCP tools the agent uses

After you connect an agent to an MCP server, the next part of the job is to decide which of the server's tools the agent uses. In this unit, you learn how to turn on only the tools that the agent needs, keep the number of MCP servers on an agent small, and refresh or remove a server when it changes.

## Turn on only the tools the agent needs

When you add an MCP server to an agent (preview), every tool that the server exposes becomes available for the agent to invoke. A server that supports several internal systems can expose more tools than one agent's job requires. Start from the agent's job, keep the tools that the job needs turned on, and turn off the rest. With fewer tools turned on, the orchestrator has fewer tools to choose from when it selects one for a request.

Check each tool against the requests that the agent handles. Keep a tool turned on when:

*   Its description matches a request that the agent handles.
*   It reaches a system that's part of the agent's job.
*   No other tool that the agent uses covers the same request.

The last check matters because the orchestrator selects tools by their names and descriptions. Avoid overlapping descriptions between the tools that an agent uses. If the descriptions of two of the server's tools overlap and the agent needs only one of them, turn off the other.

You manage a server's tools from the **Build** tab. To turn individual tools on or off:

1.  Sign in to Copilot Studio, open your agent, and select the **Build** tab.
2.  In the components panel on the right, find the tools list below the **Tools** button.
3.  Select the MCP server to view its details, including the descriptions of the tools that it exposes.
4.  Use the toggle on each tool to turn the tool on or off.

Turning a tool off means that the agent can't call it. If the agent's job changes later, turn the tool back on.

For the customer-service agent, the job is to answer questions about customers and their loan applications. You select the platform team's server, keep the customer records and loan application status tools turned on, and turn off the tools for the platform team's other internal systems.

## Keep the number of MCP servers small

An agent can connect to multiple MCP servers, but the number of MCP server instances that can run concurrently in a single conversation is capped. Servers beyond the cap are skipped when both of the following conditions are true:

*   You attach more MCP servers than the cap allows.
*   The agent tries to use all of those servers in the same turn.

A skipped server's tools aren't available for that turn, even if you turned them on. Each MCP server also counts against the total number of tools that an agent can host.

With both limits in mind, keep the number of MCP servers attached to any single agent small, and remove servers that the agent no longer uses. A small set of servers leaves the agent room to invoke the servers you care about. Before you attach another server, check whether a server that the agent already uses exposes the tools the agent needs.

For the customer-service agent, one server exposes both the customer records and loan application status tools. The agent needs only that server.

## Manage a server after you add it

A server's URL, authentication, or exposed tools can change after you add the server to an agent. When one of those details changes, edit the server entry in the same **Tools** dialog that you use to add a server. Editing the entry refreshes the connection and re-reads the tool list. After the refresh, review the tool list and each tool's toggle so that the agent still uses only the tools its job needs.

Suppose the platform team adds a tool for another internal system to its server. You edit the server entry to refresh the tool list, and then make sure that the new tool is turned off for the customer-service agent.

When an agent no longer needs a server, remove the server from the agent:

1.  On the **Build** tab, locate the server in the components panel under the **Tools** button.
2.  Select the **X** next to the server.
3.  When prompted, select **Remove** to confirm.

Removing a server from an agent doesn't delete the MCP server. It removes only the association between the server and this agent. To stop the agent from using some of a server's tools while keeping the server, turn off those tools instead.

**Reflect**: Think of an MCP server that an agent you're planning or building connects to. Which of the server's tools does the agent's job need, and which would you turn off?

Later in this module, you explore how to test MCP tool calls and troubleshoot calls that fail or don't run.
