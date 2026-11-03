---
title: "Decide when to use an MCP server"
url: "https://learn.microsoft.com/en-us/training/modules/connect-agents-mcp-servers-github-copilot/2-decide-when-use-mcp-server"
uid: "learn.wwl.connect-agents-mcp-servers-github-copilot.decide-when-use-mcp-server"
module: "connect-agents-mcp-servers-github-copilot"
moduleTitle: "Connect agents to MCP servers in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.integrate-agents-enterprise-systems-github-copilot-copilot-studio"
---
# Decide when to use an MCP server

Before you connect an agent to a Model Context Protocol (MCP) server, you need to know what the server gives the agent and whether an MCP server is the right tool type for the system you want to reach. In this unit, you learn how an MCP server supplies tools to the orchestrator, what you control about how the agent uses those tools, and how to choose between an MCP server, a connector, and a workflow.

## What an MCP server provides to an agent

Tools let an agent do more than answer from its instructions and knowledge sources. With tools, an agent can look up real-time data in external systems and take actions, such as creating records or updating data. MCP is a standard for exposing tools to an agent. An MCP server provides tools through this standard.

When you add an MCP server to an agent (preview), every tool that the server exposes becomes available for the agent to invoke during a conversation. One server can supply many tools.

For example, the platform team in your organization runs an MCP server that exposes tools for several internal systems, including customer records and loan application status. When you connect the customer-service agent to that server, the agent gets every tool on the server, including tools for systems it doesn't need.

## How the orchestrator chooses MCP tools

Agents powered by the GitHub Copilot harness use enhanced orchestration to decide when to invoke a tool, including a tool from an MCP server. The orchestrator evaluates each user message and selects a tool based on the conversation context and the tool's description. Well-described tools are invoked more accurately. The agent's instructions also influence when tools run.

For an MCP tool, the server's owner writes the tool name and description that the orchestrator relies on. If a tool doesn't have a clear description, agent responses that involve the tool are less reliable. When you find an unclear description, ask the server's owner to improve it before you rely on the tool in production.

You control the other elements that shape how the agent uses the server's tools. The following table shows who controls each element when you connect an agent to an MCP server.

Element

Who controls it

How it affects tool use

Tool names and descriptions

The server's owner

The orchestrator uses them to decide when to invoke each tool.

Server name

You

The agent sees this name, and it helps the agent decide when to use the server's tools.

Server description

You

It summarizes what the server does and when the agent should use it.

Tool toggles

You

Each toggle turns an individual tool on or off.

Agent instructions

You

Instructions influence when the agent uses tools.

For the customer-service agent, the platform team writes the descriptions for the customer records and loan application status tools. You name and describe the server for the agent, turn on only the tools it needs, and write instructions about when the agent looks up a loan application. If a tool's description doesn't make clear when to use it, you take that feedback to the platform team.

## When to choose an MCP server, a connector, or a workflow

Agents powered by the GitHub Copilot harness support connectors, MCP servers, and workflows as tool types. Choose a tool type based on the systems the agent needs to reach and the kind of work it performs.

Tool type

Best fit

What it provides

Connector

Well-known services that have prebuilt connectors

Actions that read from and write to hundreds of external services

MCP server

Custom or internal services that use the MCP standard

Tools that expose capabilities from custom services, databases, or internal APIs

Workflow

Multistep, automated, deterministic processes

A process built in the flow designer that the agent runs on demand

When no existing tool covers what the agent needs, you add a custom tool. On the GitHub Copilot harness, you can currently add two kinds of custom tools: MCP tools from an existing MCP server, and workflows that you create in the flow designer.

An MCP server fits when:

*   The agent needs data or actions from a custom service, database, or internal API.
*   No prebuilt connector covers the service.
*   An MCP server already exposes the service's capabilities, or your organization can create one.

For the customer-service agent, the customer records and loan application status systems are internal, and no prebuilt connector covers them. The platform team already exposes both systems through one MCP server, so an MCP server is the right tool type for this agent.

Learn more about when MCP fits better than a connector or a direct API call in [Use agent tools to extend, automate, and enhance your agents](/en-us/microsoft-copilot-studio/guidance/agent-tools#understand-when-to-use-mcp).

**Reflect**: Think of a system that an agent you're planning or building needs to reach. Which tool type fits that system, and which fact about the system decides it?

Later in this module, you explore how to add an MCP server to an agent and configure the authentication that the server requires.
