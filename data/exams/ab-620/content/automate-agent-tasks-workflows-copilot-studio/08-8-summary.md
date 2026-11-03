---
title: "Summary"
url: "https://learn.microsoft.com/en-us/training/modules/automate-agent-tasks-workflows-copilot-studio/8-summary"
uid: "learn.wwl.automate-agent-tasks-workflows-copilot-studio.summary"
module: "automate-agent-tasks-workflows-copilot-studio"
moduleTitle: "Automate agent tasks with workflows in Microsoft Copilot Studio"
learningPath: "learn.wwl.automate-workflows-agents-github-copilot-copilot-studio"
---
# Summary

In this module, you explored how to build and connect a standalone workflow to an agent in Microsoft Copilot Studio, and how to test it across the full range of expected behaviors. You can now:

*   Decide when to use agent reasoning and when to use a deterministic workflow, and apply a clear decision framework to new agent designs.
*   Design a workflow contract with named trigger inputs, precise descriptions, and response outputs that the agent uses after the workflow runs.
*   Create a standalone workflow in the Copilot Studio Workflows experience, configure the agent-callable trigger, and navigate the draft-to-published lifecycle.
*   Add or remove a connector action between the trigger and response steps, manage its dynamic content references, and configure the response outputs.
*   Add a published workflow to an agent as a tool, configure input filling, require end-user confirmation before consequential actions run, and reference the tool in the agent's instructions.
*   Test a workflow tool across success, missing-information, cancellation, and failure paths, and use workflow activity to diagnose connector-level problems.

In the exercise, you created the **Contoso Task Alert Agent**, a notification agent, and the **Send Task Notification Email** workflow. The workflow uses the Office 365 Outlook connector to send a structured email notification with four defined inputs and a confirmation output. You added the workflow as a tool with end-user confirmation enabled and verified the full test coverage required before releasing a consequential action.

## What you learned

*   **Plan workflow automation**: Choose a workflow when execution must be consistent or auditable, and define clear trigger inputs and response outputs before building it.
*   **Build and publish a standalone workflow**: Add or remove connector actions, and update any affected dynamic content references. Agent-callable workflows must use **When an agent calls the flow**, respond in real time, and be published.
*   **Add and configure a workflow tool for an agent**: Use a clear tool description to guide tool selection and end-user confirmation to protect users from consequential actions.
*   **Test and troubleshoot workflow behavior**: Run all four test paths before releasing a tool. Use the **Activity** panel to identify the exact step and error when a workflow fails.

## Learn more

*   [Workflows overview](/en-us/microsoft-copilot-studio/workflows-experience/flows-overview)
*   [Add a workflow as a tool to an agent](/en-us/microsoft-copilot-studio/workflows-experience/flow-agent)
*   [Edit and manage your workflow in the designer](/en-us/microsoft-copilot-studio/workflows-experience/flow-designer)
*   [Office 365 Outlook connector reference](/en-us/connectors/office365/)
