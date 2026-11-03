---
title: "Add an MCP server and configure authentication"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-mcp-servers-github-copilot/3-add-mcp-server-configure-authentication"
uid: "learn.wwl.connect-agents-mcp-servers-github-copilot.add-mcp-server-configure-authentication"
module: "connect-agents-mcp-servers-github-copilot"
moduleTitle: "Connect agents to MCP servers in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Add an MCP server and configure authentication

After you decide that an MCP server fits the system your agent needs to reach, the next part of the job is to connect the agent to that server. In this unit, you learn how to add an MCP server to an agent, configure the authentication that the server requires, and review the tools that the server exposes.

## Prepare to add an MCP server

Before you add an MCP server to an agent (preview), make sure that you have the following items:

*   An agent powered by the GitHub Copilot harness
*   The URL of an MCP server that Copilot Studio can reach
*   Any credentials that the server requires, such as an API key, or a client ID and secret for a supported authentication scheme

Get the server URL, the authentication method that the server requires, and the credentials for that method from the server's owner.

For the customer-service agent, you get all three items from the platform team that runs the server.

## Add the server as a custom tool

You add tools to an agent from the **Add a tool** dialog on the **Build** tab. To browse MCP tools that already exist, select the **Model Context Protocol (MCP)** tab, which filters the dialog by tool type. If the tab doesn't include the server you need, add the server as a custom tool:

1.  Sign in to Copilot Studio, open your agent, and select the **Build** tab.
2.  In the components panel on the right, select **Tools**.
3.  In the **Add a tool** dialog, select **Add** next to the search bar, and then select **Model Context Protocol (MCP)**.
4.  On the **Add MCP server** page, enter the **Name**, **Description**, and **Server URL**, and then configure **Authentication**.
5.  Select **Add** to connect to the server.
6.  Review the list of tools that the server exposes.
7.  Select **Save** to finish adding the server.

Your organization can use data policies to block tools. A blocked tool appears disabled in the **Add a tool** dialog, and you can't select it. To see why, hover over the cross icon next to the tool. The message identifies the policy restriction. If you need a blocked tool, contact your administrator.

## Describe the server for the agent

On the **Add MCP server** page, three fields identify the server:

*   **Name**: A short, descriptive name. The agent sees this name, and it helps the agent decide when to use the server's tools.
*   **Description**: A one- or two-sentence summary of what the server does and when the agent should use it.
*   **Server URL**: The HTTPS endpoint of the MCP server.

You write the server's name and description. Because the agent uses both to decide when to call the server's tools, describe the requests that those tools handle.

For the customer-service agent, you might name the server "Customer and loan services." A matching description might read: "Provides tools for internal systems, including customer records and loan application status. Use it when a customer asks about their account or the status of a loan application." For **Server URL**, you enter the HTTPS endpoint that the platform team provides.

## Configure the authentication the server requires

For **Authentication**, choose the authentication method that the server requires. Then enter the credentials or configuration values that the method needs. For example, a server might require an API key, or a client ID and secret for a supported authentication scheme.

For the customer-service agent, you choose the method that the platform team names and enter the credentials that the team provides.

If the credentials expire after you add the server, select the server in the tools list below the **Tools** button on the **Build** tab, and update its authentication credentials.

## Review the discovered tools

When you select **Add** on the **Add MCP server** page, Copilot Studio contacts the MCP server, negotiates the protocol handshake, and then lists the tools that the server exposes. Review the list before you select **Save**. For each tool, check that:

*   The name clearly and specifically describes the tool.
*   The description explains when to use the tool and what it returns.
*   The description doesn't overlap with another tool's description.

Recall that the server's owner writes these names and descriptions, so raise any unclear description with the owner before you rely on the tool in production.

After your review, select **Save**. The server appears in the agent's **Tools** list on the **Build** tab, and the agent can invoke every tool that the server exposes.

For the customer-service agent, the list includes the customer records and loan application status tools, along with tools for other internal systems. You check each description, save the server, and note which tools the agent doesn't need.

**Reflect**: Think of an MCP server that an agent you're planning or building needs. What name and one- or two-sentence description would help the agent decide when to use that server's tools?

Later in this module, you explore how to choose which of the server's tools the agent uses.
