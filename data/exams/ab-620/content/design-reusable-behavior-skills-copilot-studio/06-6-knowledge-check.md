---
title: "Module assessment"
url: "https://learn.microsoft.com/en-us/training/modules/design-reusable-behavior-skills-copilot-studio/6-knowledge-check"
uid: "learn.wwl.design-reusable-behavior-skills-copilot-studio.knowledge-check"
module: "design-reusable-behavior-skills-copilot-studio"
moduleTitle: "Design reusable behavior with skills in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-configure-agents-github-copilot-copilot-studio"
---
# Module assessment

1.

A maker's agent needs a repeatable behavior for generating monthly stakeholder reports. The behavior is defined by a set of instructions and edge cases, doesn't need a new data source, and two other agents in the organization will need the same behavior next quarter. Which Copilot Studio component best fits this need?

A tool, because the report generation needs to be exposed as a callable action.

A skill, because the behavior is a reusable instruction pattern that the same agent, and later other agents, can adopt as a portable artifact.

A connected agent, because the reporting workflow warrants its own agent scope and lifecycle.

2.

A maker uploaded a skill and finds that the orchestrator activates it on requests the skill isn't intended to handle. Where should the maker make the first change?

Rewrite the skill's instructions to add exclusion rules that reject unrelated requests.

Increase the number of tools the agent has configured so the orchestrator has more options to choose from.

Refine the skill's description to name the specific request shape the skill handles.

3.

A maker is packaging a skill that ships with a reference document the skill's instructions direct the agent to consult during every activation. Which packaging format is appropriate?

A ZIP package containing a SKILL.md file and the reference document, because the skill has supporting files the instructions rely on.

A single SKILL.md file, because the reference document can be pasted verbatim into the instructions.

A single SKILL.md file, because Copilot Studio doesn't support supporting files inside a skill artifact.

4.

A team wants a skill they authored to be adopted by three other agents owned by different teams. The skill's instructions currently reference a tool by its internal name in the source agent. Which change best supports reuse?

Leave the internal tool name in the skill and instruct each adopting team to configure a tool with the same internal name in their agent.

Rewrite the tool reference in the skill's instructions to describe the tool by its role (for example, 'the tool that retrieves support tickets'), and note the tool dependency in the skill's description.

Move the tool reference out of the skill's instructions and put it directly into every adopting agent's own instructions.

You must answer all questions before checking your work.

You must answer all questions before checking your work.
