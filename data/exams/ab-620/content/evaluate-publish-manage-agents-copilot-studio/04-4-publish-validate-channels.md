---
title: "Publish and validate in channels"
url: "https://learn.microsoft.com/en-us/training/modules/evaluate-publish-manage-agents-copilot-studio/4-publish-validate-channels"
uid: "learn.wwl.evaluate-publish-manage-agents-copilot-studio.publish-validate-channels"
module: "evaluate-publish-manage-agents-copilot-studio"
moduleTitle: "Evaluate, publish, and manage agents in Microsoft Copilot Studio"
learningPath: ""
---
# Publish and validate in channels

After the agent passes your tests, publish it and configure the channels that your users need.

Priya configures Microsoft Teams and Microsoft Copilot distribution as part of publishing the support policy agent. She tests the published agent with the permissions of a typical employee and follows her organization's approval process for wider use.

## Understand channel publishing

Select **Publish** on the **Build** tab to open the **Publish agent** dialog. Review and configure the channels in that dialog before confirming publication. Publishing creates a live version of the saved draft. Later draft edits don't affect users until you publish again.

Before publishing, confirm:

*   You've completed evaluation and addressed known quality issues.
*   All required knowledge sources, tools, and workflows are correctly configured.
*   You understand what permissions your users need to access the knowledge sources and tools the agent calls.
*   You know your organization's policies for channel availability and administrator approval.

## Publish to Teams and Microsoft Copilot

Use the publishing flow for agents powered by the GitHub Copilot harness:

1.  Save the agent changes that you want to release.
2.  Select **Publish**.
3.  In the **Publish agent** dialog, review the agent details and select and configure Microsoft Teams and Microsoft Copilot as the intended channels.
4.  Resolve any readiness issues, such as a missing name, description, or instructions. If a channel is unavailable because of authentication settings or data policies, review the restriction with your administrator.
5.  Select **Publish** to confirm, and wait for publication to finish.
6.  Use the confirmation options to share the agent or add it to the organization catalog, following your organization's approval process.

Publishing and distribution are separate checks. A successful publish creates the live version; users still need access through a configured channel and an allowed sharing or catalog path. Follow the installation or access steps presented for that channel, and verify availability in Teams and Microsoft Copilot separately if both are intended.

When you update the agent, select **Publish**, review the **Publish your changes** dialog, and confirm publication. Test the updated live version in its intended channels.

Note

Channel configuration and distribution options can vary by experience and tenant policy. Don't assume that standard-harness controls such as **Availability options** or **Built with Power Platform** discovery are present in this experience. Follow the options shown in your environment and contact your administrator to confirm the distribution path.

## Validate after publishing

Publishing doesn't prove that the agent works for everyone. Test it with an account that has the same permissions as its intended users.

Sign in with an account that has the same access level as a standard employee and test the following:

Validation area

What to confirm

**Authentication**

The agent loads and responds without sign-in errors or access-denied messages

**Knowledge retrieval**

The agent retrieves content from knowledge sources and returns accurate answers

**Citations**

Knowledge sources are cited correctly and links resolve to accessible content

**Tool and workflow execution**

Tools and workflows run without errors when the agent invokes them

**Scope and boundaries**

The agent declines out-of-scope requests as configured in its instructions

**Escalation**

The agent provides specific escalation contacts or paths when the user requests them

Most post-publish failures fall into one of three categories:

*   **Permission failures**: The published user can't access a SharePoint site, Dataverse table, or other resource the agent queries. Review and update the resource permissions for the users who need access.
*   **Connection failures**: A connector authenticates as the maker during authoring but requires re-authentication when invoked for a different user identity in a published channel. Review the connection reference and reconfigure authentication if needed.
*   **Configuration gaps**: A tool or workflow functions in the maker's environment but fails for users in a different configuration, such as a different environment, data region, or licensing tier.

Important

If your organization's tenant policy prevents you from installing the agent or submitting it to the catalog, do not treat the publish action as confirmation that the agent is available to users. Work with your administrator to understand the approval path. Complete validation only after the agent is accessible in its intended channel under a user account with standard permissions.

For more information, see [Publish an agent](/en-us/microsoft-copilot-studio/agents-experience/publication-publish-agent), [Available channels](/en-us/microsoft-copilot-studio/agents-experience/publication-channels-overview), and [Share agents with other users and makers](/en-us/microsoft-copilot-studio/agents-experience/authoring-share-agent).
