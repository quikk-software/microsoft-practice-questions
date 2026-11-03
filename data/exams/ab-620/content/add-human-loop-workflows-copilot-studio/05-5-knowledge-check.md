---
title: "Module assessment"
url: "https://learn.microsoft.com/en-us/training/modules/add-human-loop-workflows-copilot-studio/5-knowledge-check"
uid: "learn.wwl.add-human-loop-workflows-copilot-studio.knowledge-check"
module: "add-human-loop-workflows-copilot-studio"
moduleTitle: "Add human-in-the-loop steps to workflows in Microsoft Copilot Studio"
learningPath: "learn.wwl.automate-workflows-agents-github-copilot-copilot-studio"
---
# Module assessment

1.

A workflow submits an expense reimbursement on behalf of the employee who initiated the request. Company policy states that any reimbursement above $5,000 must be signed off by the employee's manager before it posts. Which human-in-the-loop pattern fits the sign-off step?

The employee confirms the amount in the conversation before the agent calls the workflow.

An in-workflow decision that pauses the workflow and asks the employee's manager a Yes/No question before the reimbursement posts.

An in-workflow request for a value that pauses the workflow to collect the reimbursement amount from the employee before proceeding.

2.

A reimbursement workflow requests a manager's decision through a **Yes/No** input named `Approved`. Which design keeps the reimbursement from posting without approval?

Post the reimbursement after the request email is sent and use the answer only to update the claim record.

Place the posting action on the No branch so the workflow runs it when the manager hasn't replied.

Add a branching step after the request that checks whether Approved is Yes, and post only on the Yes branch.

3.

A reimbursement workflow needs a valid project code before it can post the expense. The employee submitting the expense knows the project by name but doesn't have the approved code, which a finance team member maintains. Which design fits the missing-value problem?

The workflow pauses and uses a **Request for information** action to ask the finance team member who maintains project codes for the approved code.

The agent asks the employee for the project code during the conversation before calling the workflow.

The workflow accepts whatever the employee types by exposing a text input on the trigger and passes it through unchanged.

4.

A maker wants an approval workflow where all five members of a review board must approve before the workflow continues. The maker adds a **Request for information** action with a **Yes/No** input and lists all five reviewers in the **Assigned to** field. What happens when the workflow runs?

All five reviewers must respond Yes for the workflow to continue, and any No response cancels the request.

The workflow uses the response from whoever answers first, and later responses aren't processed.

The workflow waits until every reviewer responds, then branches on the majority result.

You must answer all questions before checking your work.

You must answer all questions before checking your work.
