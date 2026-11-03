---
title: "Test and troubleshoot workflow behavior"
url: "https://learn.microsoft.com/en-us/training/modules/automate-agent-tasks-workflows-copilot-studio/5-test-troubleshoot-workflow"
uid: "learn.wwl.automate-agent-tasks-workflows-copilot-studio.test-troubleshoot-workflow"
module: "automate-agent-tasks-workflows-copilot-studio"
moduleTitle: "Automate agent tasks with workflows in Microsoft Copilot Studio"
learningPath: "learn.wwl.automate-workflows-agents-github-copilot-copilot-studio"
---
# Test and troubleshoot workflow behavior

Testing a workflow tool requires more than verifying that the happy path works. You also need to confirm that the agent handles missing information correctly, respects user cancellation, and provides enough workflow activity to diagnose a failure. In this unit, you learn how to run each test path and use the **Activity** panel to investigate problems.

Priya tests her task notification agent against four scenarios: a successful notification, a missing required input, the user cancelling at the confirmation prompt, and a controlled failure that she inspects in the **Activity** panel.

## Define success criteria before testing

Before you run any test, write down what you expect to observe. Testing against defined criteria is more reliable than testing until the result "feels right."

For the notification workflow, success criteria include:

*   The agent asks for any missing inputs before presenting the confirmation prompt.
*   The confirmation prompt shows the user what is about to happen.
*   After approval, the email arrives in the recipient's inbox with the correct subject, body, and formatting.
*   The agent's response uses the workflow outputs to confirm the action.
*   When the user cancels, no email is sent.

## Choose a designer test scope

The workflow designer supports two test scopes:

*   **Node test**: Select an action and open its **Test** tab or play button. Provide sample values for the upstream outputs the action references, run the test, and inspect the **Output** section. This runs only the selected action against the connector, not the rest of the workflow.
*   **Whole-workflow test**: Select **Test** in the top command bar to run the complete workflow. For an agent-callable workflow, enter the trigger inputs and select **Run**. Inspect the resulting run in the **Activity** panel.

The following screenshot shows the node-test surface, not the whole-workflow test:

![Screenshot of the workflow node test panel showing the Inputs, Configure, and Output sections with the Test button highlighted.](media/node-test.png)

Warning

Designer tests use live connectors and can send real email. Use a test mailbox you control and sample task data. A whole-workflow test can automatically save and publish changes before it runs; a node test doesn't publish the workflow.

## Test the success path

Open **Preview** in Copilot Studio and start a new conversation. Submit a message that provides all required details:

> Send a task notification to `<your email address>` for the task "Server Patch Update." The task involves applying monthly security patches to production servers. It's due October 15, 2027.

Observe the agent's behavior at each stage:

1.  **Tool selection**: The agent identifies that a notification workflow is needed and begins collecting inputs.
2.  **Input collection**: The agent extracts the recipient email, task title, task details, and due date from the message.
3.  **Confirmation prompt**: The agent presents the confirmation message and waits for approval.
4.  **Workflow execution**: After you approve, the agent calls the workflow. The workflow runs and returns the `Status` and `Confirmation` outputs.
5.  **Response**: The agent uses the outputs to confirm the action in a natural response.

Verify that the email arrives in the recipient's inbox with the correct subject line, the task details in the body, and the due date as specified.

## Test the missing-information path

Start a new conversation and submit a message that omits required inputs:

> Send a task notification for "Backup Validation."

The agent should recognize that required inputs are missing, including the recipient email and due date, and ask for them before presenting the confirmation prompt. Verify that:

*   The agent asks for the missing information rather than guessing or skipping it.
*   After you provide the missing details, the agent presents the confirmation prompt with complete information.
*   After you approve, the workflow runs successfully.

If the agent skips the missing-information check and calls the workflow with an empty or incorrect input, review the input descriptions in the tool configuration. A more specific description helps the agent recognize when a required value is absent.

## Test cancellation at the confirmation prompt

Start a new conversation and provide complete task details. When the agent presents the confirmation prompt, decline it:

> No, don't send it.

Verify that:

*   The agent acknowledges the cancellation without running the workflow.
*   No email is sent.
*   The agent remains ready for the next request in the same conversation.

Cancellation should be a clean exit. If the agent restarts the confirmation loop or sends the email despite the cancellation, inspect the **Ask the end user before running** setting in the tool configuration.

## Test a controlled failure path

A controlled failure helps you understand how the workflow handles errors and how to use the **Activity** panel to diagnose them.

Create a controlled failure with a **whole-workflow test** in the designer using a deliberately malformed recipient value. This tests the workflow's connector error handling without teaching the agent to accept an invalid address.

1.  Open the workflow and select **Test** in the top command bar.
2.  Enter valid sample values for the task title, details, and due date.
3.  For **Recipient Email**, enter `not-an-email-address`.
4.  Select **Run**.

If input validation blocks the test before it starts, inspect the validation message; no failed workflow run is created. If the run starts, verify that **Send an email (V2)** rejects the malformed address and that the workflow doesn't report success.

For a failed workflow run, review the workflow activity to understand what happened:

1.  In Copilot Studio, select **Workflows** in the left navigation.
2.  Select the workflow to open the designer.
3.  In the **Activity** panel, filter the runs by **Failed**.
4.  Select the failed run to load its step-by-step details on the canvas.
5.  Identify which step failed and read the error message.

The selected run shows the step that encountered the error, the inputs that step received, and the error returned by the connector. Use this information to:

*   Confirm that the test inputs received by the action match what you entered.
*   Identify whether the failure was caused by an invalid input, a connection error, or a connector service issue.
*   Decide whether to tighten the input description so the agent is less likely to pass a malformed address.

After inspecting the failed run, restore normal operation by starting a new conversation with a valid email address and verifying that the success path works again.

## Diagnose common problems

Use the following table to map observed behavior to a likely cause and starting point:

Observed behavior

Likely cause

Where to look

Agent doesn't select the workflow

Tool name or description is too vague or conflicts with another tool

Tool description in the configuration panel

Agent calls the workflow with a missing or incorrect input

Input description doesn't help the agent extract the correct value

Input description in the tool configuration

Agent skips the confirmation prompt

Confirmation is not enabled for this tool

**Ask the end user before running** setting

Workflow runs but email doesn't arrive

Connection error, invalid recipient, or connector service issue

**Activity** panel and connector action details

Workflow status shows Error

Publishing or connector authentication issue

Workflow **Overview** tab, connection settings

## Use activity details in Preview

In **Preview**, expand the activity details for a completed conversation turn to see which tools the agent selected, the inputs it sent, and the outputs it received. This view helps you verify tool selection and input values without opening the workflow designer.

If the agent selects the wrong tool, compare the tool's description with the user's message and with the descriptions of other available tools. The most common cause is a description that is too broad, causing it to match requests that belong to a different tool.

Note

After completing all four test paths, review what you learned. Did any input description need to be more specific? Did the confirmation prompt give the user enough context? The answers inform how you tune the agent and workflow before releasing them to users.
