---
title: "Reference authored skills and plan reuse"
url: "https://learn.microsoft.com/en-us/training/modules/design-reusable-behavior-skills-copilot-studio/5-reference-authored-skills-plan-reuse"
uid: "learn.wwl.design-reusable-behavior-skills-copilot-studio.reference-authored-skills-plan-reuse"
module: "design-reusable-behavior-skills-copilot-studio"
moduleTitle: "Design reusable behavior with skills in Microsoft Copilot Studio"
learningPath: "learn.wwl.design-configure-agents-github-copilot-copilot-studio"
---
# Reference authored skills and plan reuse

After you author a skill, three more things determine whether it gets reused: an agent has to know when to call it, other agents have to be able to adopt it without rework, and the organization has to decide which behaviors are worth promoting from single-agent configuration to shared library material.

## Reference a skill from an agent's instructions

Once a skill is uploaded to an agent, the orchestrator can activate it whenever a user request matches the skill's description. Two objects work together at runtime to make that routing land correctly:

*   **The skill's description**, which names the requests the skill is meant to handle.
*   **The agent's own instructions**, which describe the agent's overall scope and can name the skill explicitly when the agent should always route certain requests to it.

For most skills, an accurate description is enough for the orchestrator to route on. When a skill's scope overlaps with something else the agent could do, for example when the skill handles a subset of requests the agent's default guidance would otherwise answer in a different way, the agent's instructions can reference the skill by name and describe when to hand off. That reference reinforces the description without replacing it.

A short reference inside the agent's instructions looks like this:

```
When a user asks about monthly reporting, activate the `monthly-report-generator` skill instead of answering directly. Follow the skill's instructions for the reporting workflow.
```

The two references (the skill's description and the agent's mention of the skill) compound. The skill's description is the primary signal for the orchestrator. The agent-level reference is the secondary signal that resolves ambiguity when the same request could reasonably route to more than one path.

## Test activation from the host agent

A skill that activates correctly in isolation isn't guaranteed to activate correctly once it's uploaded into an agent that already has other skills, tools, and instructions competing for the same request space. Test activation from the host agent's **Preview** tab against representative requests, and pay attention to two failure modes:

*   **The orchestrator activates the skill on requests it shouldn't handle.** The skill's description is too broad, or it overlaps with the description of another component the agent has available. Tighten the description to name the specific request shape the skill is meant for.
*   **The orchestrator doesn't activate the skill on requests it should handle.** The skill's description is too narrow, uses vocabulary the user's phrasing doesn't match, or is being outweighed by a competing component. Broaden the description to include the phrasings you see in real requests, or add an explicit reference in the agent's instructions to reinforce the routing.

Whichever way it fails, the change goes in the description first. Only edit the skill's instructions if the activation is correct but the agent's _behavior_ during the skill is wrong.

## Plan reuse across agents and environments

A skill is a portable artifact by design. Copilot Studio lets you download a skill you authored: from the skill's configuration panel, the download option produces the `SKILL.md` file (or ZIP package) that captures everything the skill needs. Any agent that has upload access can then adopt the same skill using the standard **Upload a skill** flow.

That upload-download cycle is the mechanism most reuse across agents relies on:

*   **Same environment.** A skill authored in one agent can be downloaded and uploaded into other agents in the same environment. Each agent maintains its own copy; updates to the source skill flow to the other agents through the download-and-replace cycle.
*   **Different environments.** The same `SKILL.md` file (or ZIP package) uploads to any agent on the GitHub Copilot harness that accepts skills. There's no environment-specific packaging step inside the skill file itself.

Because each agent maintains its own copy of the skill file, reuse at organizational scope depends on a source-of-truth pattern. Common approaches include:

*   **A shared skill library.** One team maintains the canonical version of each shared skill (source `SKILL.md` files or ZIPs in a versioned location, such as a documentation repository or a shared drive). Other teams pull from the library when adopting a skill and pull again when the source changes.
*   **A skill catalog with named owners.** For each skill the organization considers reusable, name the team that owns updates, the agents that currently use it, and the description the library version ships with. That catalog becomes the reference every consuming team checks before adopting the skill.

Not every skill is worth promoting to a shared library. When you decide whether to promote a skill, weigh three factors:

*   **Reuse target.** How many agents plausibly need the same behavior? A skill that only ever runs in one agent doesn't justify the library overhead.
*   **Portability of the skill's dependencies.** Skills that reference tools or knowledge sources by internal name are only reusable in agents that expose the same components. Skills that describe their dependencies generically travel further.
*   **Owner and maintenance cadence.** A shared skill only stays valuable if someone owns updates. If no team is willing to own the canonical version, keeping the skill agent-local is the safer choice.

Broader lifecycle mechanics sit outside the scope of this module. The mechanics covered here, including download, upload, replace, and the portability disciplines inside the skill file itself, are the foundation any lifecycle pattern builds on.

**Reflect:** Identify one skill you've authored or plan to author that at least two agents in your organization could benefit from. Name the owner who would maintain the canonical version, and identify the single portability change (for example, generalizing a tool reference or restating an assumed piece of context) that would make the skill easier for the second agent to adopt.
