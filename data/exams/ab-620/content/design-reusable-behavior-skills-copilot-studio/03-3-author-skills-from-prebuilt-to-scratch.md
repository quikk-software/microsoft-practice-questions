---
title: "Add skills to your agent"
url: "https://learn.microsoft.com/en-us/training/modules/design-reusable-behavior-skills-copilot-studio/3-author-skills-from-prebuilt-to-scratch"
uid: "learn.wwl.design-reusable-behavior-skills-copilot-studio.author-skills-from-prebuilt-to-scratch"
module: "design-reusable-behavior-skills-copilot-studio"
moduleTitle: "Design reusable behavior with skills in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-configure-agents-github-copilot-copilot-studio"
---
# Add skills to your agent

There are two ways to equip an agent with a skill. You can upload a skill someone else already authored, or write a new one from scratch when no existing skill covers the behavior you need. This unit walks through both approaches, along with the design choices that make a skill worth reusing across agents.

## Add and refine a pre-built skill

The fastest way to add a behavior to an agent is to reuse a skill someone else already authored. Copilot Studio accepts two upload formats:

*   A **Markdown file** with YAML front matter (`name` and `description`) and the instructions as Markdown.
*   A **ZIP package** containing a `SKILL.md` file plus any supporting files the skill references, such as scripts, templates, or reference documents.

To add a pre-built skill, open the agent's **Build** tab, select **Skills**, and upload the file. Copilot Studio validates the file on upload and adds the skill to the agent's component panel. If the upload fails, the two most common causes are invalid YAML front matter and a missing or empty `name` or `description` value.

Before you rely on a pre-built skill, review the two teaching objects it ships with:

*   **The description.** Does it name the requests the skill is meant for in a way the orchestrator can match against real user language? A description that only names the internal task (`generate-monthly-report`) is weaker than one that also names the trigger surface (`Handles monthly reporting requests, including generating summary tables and formatting them for stakeholder review.`).
*   **The instructions.** Do they describe the task in enough detail for the agent to execute it consistently? Look for the inputs the agent should collect, the steps it should take, the format the response should follow, and the edge cases it should handle.

Test the skill against representative requests before treating it as production-ready. Two failure modes cover most of what you find, and each points to a different fix:

*   **The skill activates on requests it shouldn't handle, or fails to activate on requests it should.** Refine the **description**. The task steps are fine; the orchestrator needs a clearer signal about _when_ to route to the skill.
*   **The skill activates correctly but the response is wrong**, including wrong format, missing steps, or incorrect handling of an edge case. Refine the **instructions**. Activation is fine; the agent needs clearer guidance about _how_ to execute the task.

To refine a pre-built skill, edit the source file (Markdown or `SKILL.md` inside the ZIP) in your preferred editor, then use the **Replace** option on the skill in Copilot Studio to upload the updated version.

## Author a skill from scratch

When no existing skill covers the behavior you need, create one from blank in the same **Build** > **Skills** area. Copilot Studio prompts you for three fields:

*   **Name.** Use lowercase letters, numbers, and hyphens; no leading or trailing hyphen. Names must be unique in the agent. Choose a name that reads as the behavior, not the trigger phrase, so it stays recognizable when the skill moves to other agents.
*   **Description.** State what the skill does and when it should activate, in a single line. The orchestrator matches user requests against the description at runtime, so it needs to be specific enough to route correctly and broad enough to catch the request phrasings you see.
*   **Instructions.** Author the Markdown body that guides the agent through the task.

Save the skill when the three fields are complete, then test activation from the agent's **Preview** tab against representative requests.

**Try it yourself:** Pick a repeatable behavior in an agent you're planning or maintaining, such as an escalation pattern, a summarization routine, or a compliance check. Write the description you'd use for it.

## Write skill instructions that carry across agents

The difference between a skill that reuses well and one that only works inside its original agent is almost always in the instructions. A skill that depends on the host agent's identity, tone, or default guidance breaks the moment you upload it to a different agent. A skill that defines its own operating context inside the instructions travels cleanly.

Effective skill instructions include a consistent set of elements, adapted from the guidance in the product documentation:

*   **A clear description of the task or scenario the skill handles.** State the boundary of the skill's scope at the top of the instructions so the agent knows what falls inside it and what should fall through to other components.
*   **Step-by-step guidance.** Describe the sequence the agent follows, including what information it collects up front, what checks it runs, and how it decides between branches.
*   **Response formatting requirements.** Specify the structure the agent should return, such as headings, bullet lists, tables, or code blocks, so responses stay consistent across agents that use the skill.
*   **Edge cases and how to handle them.** Name the requests that look like the skill's scope but shouldn't be handled here (missing inputs, out-of-scope requests, requests that need human escalation), and describe the response the agent should give in each case.

Two portability disciplines separate reusable instructions from agent-specific ones:

*   **Restate context the skill depends on.** If the skill assumes the agent knows a particular tone, audience, or policy, restate it inside the instructions. Assumptions inherited from one agent's identity don't survive the trip to another agent.
*   **Avoid hard-coding references to a single agent's data or configuration.** If the skill needs a specific tool or knowledge source, state the requirement generically inside the instructions and refine it into a specific reference only in agents that have that component available. You explore the specific-tool-reference pattern later in this module.
