---
title: "Module assessment"
url: "https://learn.microsoft.com/en-us/training/modules/design-multi-agent-solutions-copilot-studio/5-knowledge-check"
uid: "learn.wwl.design-multi-agent-solutions-copilot-studio.knowledge-check"
module: "design-multi-agent-solutions-copilot-studio"
moduleTitle: "Design multi-agent solutions in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-build-connected-agent-solutions-github-copilot-copilot-studio"
---
# Module assessment

1.

A maker is designing an employee service solution where three business units (HR, IT, and Finance) each maintain their own procedures and need to evolve their agent components independently. Which characteristic of this scenario best justifies a multi-agent architecture?

Independent team ownership across three business domains means each team can build, update, and release their agent component without affecting the others.

Each business unit uses its own terminology, so a single agent's instructions can't describe all three domains.

The IT team's procedures are more complex than the HR and Finance procedures.

2.

A maker's agent handles employee IT requests with a handful of tools. The maker wants to move one small procedure into its own connected agent to improve accuracy. The same team owns the procedure, and no other agent reuses it. What should the maker do first?

Publish the procedure as a separate agent and connect it to the primary agent.

Use the workflow-oriented pattern to run the procedure as a separate agent in a fixed sequence.

Keep the procedure in the agent and review its descriptions and instructions to make them more distinct.

3.

A procurement team needs to validate vendor contracts through three mandatory compliance checks in a defined order, then route approved contracts to a legal reviewer before final sign-off. No step can be skipped or reordered. Which orchestration pattern is most appropriate?

Orchestrator/subagent, because the orchestrator can evaluate each compliance agent's output and decide which agent to call next.

Workflow-oriented, because the process is deterministic with strict step ordering and a human approval gate.

A hybrid pattern: concurrent compliance checks for speed, followed by dynamic routing to the legal reviewer.

4.

A support organization's primary agent receives open-ended requests that might need a billing, technical support, or account management agent. Which agent a request needs isn't known until the user asks. Which coordination approach fits best?

A serial workflow that runs the billing, technical support, and account management agents in a fixed order for every request.

A concurrent workflow that runs all three agents in parallel and combines their outputs.

The orchestrator/subagent pattern, where the primary agent decides at runtime which connected agent handles each request.

5.

Two makers in the same environment are designing multi-agent solutions, one on the standard harness and one on the GitHub Copilot harness. Each wants its primary agent to delegate to a capability that another team owns and publishes as a Copilot Studio agent. Which delegation option do both harnesses support?

A connected Copilot Studio agent

A Microsoft Foundry agent connection

An Agent2Agent (A2A) protocol connection

You must answer all questions before checking your work.

You must answer all questions before checking your work.
