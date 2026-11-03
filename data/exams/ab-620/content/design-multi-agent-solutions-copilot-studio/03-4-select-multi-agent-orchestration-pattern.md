---
title: "Choose a coordination pattern"
url: "https://learn.microsoft.com/en-us/training/modules/design-multi-agent-solutions-copilot-studio/4-select-multi-agent-orchestration-pattern"
uid: "learn.wwl.design-multi-agent-solutions-copilot-studio.select-multi-agent-orchestration-pattern"
module: "design-multi-agent-solutions-copilot-studio"
moduleTitle: "Design multi-agent solutions in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-build-connected-agent-solutions-github-copilot-copilot-studio"
---
# Choose a coordination pattern

How agents coordinate shapes how predictable a multi-agent solution is and how you keep control of it. In this unit, you learn how to choose between the orchestrator/subagent and workflow-oriented patterns based on how much of the process path is known before runtime, and how to govern agents in either pattern.

## Decide how much of the path is known

One question separates the two main coordination patterns: how much of the process path do you know before runtime? When a process has known start and end points and a defined sequence of steps, a workflow can control the path. Agents then handle the individual steps that need reasoning or judgment. When the path depends on what each user asks, an agent decides the path at runtime and calls well-structured, repeatable steps as it needs them.

Many processes mix predictable and variable parts, and you can combine the two approaches. Agents can call workflows as tools, and workflows can call agents to complete a step. One process can also mix sequential and parallel work. For example, a document generation workflow might pick a template and generate grounded content in sequence, and then run several compliance checks in parallel. Choose the pattern based on what controls the overall path, and then use the other approach where individual steps need it.

## Route requests with an orchestrator

In the **orchestrator/subagent pattern**, the primary agent is the orchestrator, and the agents it delegates to, such as connected agents, are its subagents. The primary agent receives the user's input and decides at runtime which connected agent is best suited to handle it. It manages the overall conversation, while the connected agents do the specialized work. Runtime routing, with no fixed flowchart, is the defining characteristic of the pattern.

When the primary agent delegates, it hands the connected agent a task. The primary agent sends the user's message and relevant conversation history. The connected agent works on the task in its own orchestration context and returns its response to the primary agent, which continues the conversation with the user. Routing depends partly on each agent's description. Give connected agents descriptions that don't overlap, so the primary agent can tell which one fits each task.

Fabrikam's support solution fits this pattern. Users arrive with different needs, such as billing questions, technical issues, and account changes. The primary agent decides which connected agent to engage based on each request.

The pattern works best when:

*   The use case is open-ended, with no predetermined process flow.
*   Connected agents are already available and optimized for reuse.

The pattern is the wrong choice when:

*   The process needs a consistent success rate, or it has well-defined steps with strong dependencies. For example, runtime routing adds variability to a legal contract review that must pass compliance checks in a defined order.
*   The connected agents need long response windows, or requests and responses larger than the primary agent's limits allow.

For processes that need consistency and strict ordering, the workflow-oriented pattern fits better.

## Run agents in a defined workflow

In the **workflow-oriented pattern**, a workflow engine calls agents as steps in a predefined process. The workflow defines the path explicitly. For example, it calls one agent, then a second agent, and then routes the result to a person for approval. You model each step with clear preconditions and post-conditions, and you can add approval gates and other human review steps.

The workflow controls which agents run and when, so agent invocation is deterministic. Interactions vary less than with runtime routing, and compliance-sensitive processes need that consistency. For example, Fabrikam's quarterly vendor contract review validates each contract against several policy agents in a defined sequence, and then routes it to a legal reviewer before sign-off. Each step is explicit, so there's no ambiguity about which step comes next or which agents ran.

A workflow runs in one of two forms:

*   **Serial workflow**: Agents run in sequence, and each step completes before the next begins. This form suits processes that need quality gates at each step or strict ordering, and that can tolerate longer completion times.
*   **Concurrent workflow**: Several agents run in parallel, and the workflow combines their outputs. This form suits quorum or voting decisions and processes that benefit from parallel processing.

Use the workflow-oriented pattern when your process requires strict ordering, enforces business rules such as an approval chain, or needs auditability.

## Compare the two patterns

The following table summarizes the factors that separate the two patterns.

Factor

Orchestrator/subagent

Workflow-oriented

Path known before runtime

Little (the path depends on each request)

Most (start and end points and steps are known)

Process structure

Open-ended, dynamic

Predefined, deterministic

Routing decision

Primary agent decides at runtime

Workflow defines upfront

Consistency

Some variability accepted

Higher (the workflow controls which agents run and in what order)

Typical use cases

Solutions that break naturally into domains or functional areas

Multistage approvals, compliance and evidence collection, incident triage

## Govern how agents work together

Adding agents to a solution is a governance decision as well as a technical one, whichever pattern you choose. Apply least privilege to every agent and tool call, pass only the context the receiving agent needs, and require human approval for high-impact cross-agent actions. Plan for auditability and end-to-end traceability so that you can follow a request across every agent it touches.

**Guiding question**: Think about a capability in your solution that another team owns or that exists as a separately published agent. Does your solution call it based on user intent, or as a step in a predefined workflow? What approval controls need to be in place before another agent or workflow calls it?

After you choose a coordination pattern, you can identify which building blocks each harness offers to implement it.
