---
title: "Review production health on the Monitor tab"
url: "https://learn.microsoft.com/en-us/training/modules/monitor-agents-github-copilot/2-review-production-health-monitor-tab"
uid: "learn.wwl.monitor-agents-github-copilot.review-production-health-monitor-tab"
module: "monitor-agents-github-copilot"
moduleTitle: "Monitor and improve agents in Microsoft Copilot Studio (GitHub Copilot)"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Review production health on the Monitor tab

Improving a published agent starts with evidence about where it needs attention in real use. In this unit, you learn how to read the signals on the **Monitor** tab and decide which one to follow up first.

## Compare summary metrics across periods

The **Monitor** tab gives you a summary-level view of a single agent's production health.

### Set the reporting period

To open the **Monitor** tab and set the period:

1.  Open your agent in Copilot Studio.
2.  Select **Monitor**.
3.  Use the date filter at the top of the page to select the reporting period.

The summary metrics then report on that period. Percentage indicators compare each metric with the previous period, so you can see which values rose or fell.

Check the data before you read a change as a trend. If you haven't published the agent, **Monitor** shows empty metrics and a prompt to publish. Production data appears after people start using the published agent. After a session ends, its data can take up to an hour to appear. A period that ends today might not include the latest activity yet.

### Read the overview metrics together

The **Overview** section summarizes usage and outcomes. Along with autonomous runs and a fail rate, it shows these metrics:

*   **Total sessions**: The number of conversational sessions in the period. A _session_ is one conversation between a user and your agent.
*   **Total users**: The number of users who interacted with the agent in the period.
*   **Average duration**: The average length of sessions and runs.
*   **Success rate**: How successfully the agent completed sessions and runs.

Read the metrics together. A rise in total sessions with a steady success rate means the agent handles more conversations with the same level of success. A falling success rate with steady sessions points to a change in how interactions end while demand stays similar.

### Check where credit usage comes from

The **Total estimated credits used** card shows the Copilot Credits the agent consumed in the period and the change from the previous period. The **Preview** tab and the **Evaluate** tab (preview) show near-real-time estimates while you build and test. The **Monitor** value reflects all events processed so far and is the source-of-truth number used for billing. Final processing takes time. The value updates a few times a day and might not include the most recent activity yet.

When a breakdown is available, it shows an estimated split of consumption by experience, such as production usage, testing on the **Preview** tab, and evaluations. Check the breakdown before you treat a credit increase as a production signal, because testing and evaluation runs also add to the total.

## Investigate user reactions

The **Reactions** card counts the thumbs-up and thumbs-down reactions that users select on agent responses. A _reaction_ is one user's positive or negative rating of a single response. The card shows each total and how it changed from the previous period.

If the card prompts you to turn on feedback, the **User feedback** setting is off and users can't react to responses. To find the setting, select the three dots (**…**) in the agent designer toolbar, select **Settings**, and then select **Safety & access**.

Totals show direction, and the details show the responses behind them. To investigate reactions:

1.  On the **Reactions** card, select **See details**.
2.  Review the totals for positive reactions, negative reactions, agent responses, and comments.
3.  Filter the list by date, reaction, or whether a response has a comment.
4.  Search for a response, or select **Clear filters** to reset the list.
5.  Select an agent response to review its conversation context and reaction details.

The response details can include the session date, duration, number of messages, channel, selected response, response time, reaction, and comment. A thumbs-down shows that a user rated a response negatively. A comment, when present, adds the user's own words about that response. Filtering to negative reactions that have comments is a quick way to find the responses users explained.

Your access affects what you can review. Response text and session details depend on your permissions and your administrator's data-access settings.

## Find the sessions behind a signal

Summary metrics and reactions show that something changed. The **Tool use** view and the sessions list help you find where it changed.

The **Capabilities** section helps you understand how users interact with your agent and where answer reliability can improve. Its **Tool use** view shows which tools the agent invoked.

The sessions list shows individual sessions from the past 28 days only. Depending on the interaction, a session entry can show the user's name, date, channel or Copilot Studio surface, number of messages, duration, and credits used. Sessions also carry a status, such as completed, failed, or in progress, and list the tools the agent invoked. Filter by status to find sessions that need attention, or use the channel filter to focus on one source.

For a wider view, select **See all** to open the sessions details page. On that page, you can:

*   Review total sessions, average duration, and average messages.
*   Filter by date, reaction, or comment availability.
*   Search the session list.
*   Download session data.

Select a session to view its full transcript, including the user's messages, the agent's responses, and details about tool invocations and knowledge source usage. The transcript is where the investigation of a single session continues. Because the list covers only the past 28 days, follow up on a signal while its sessions are still in the list.

## Choose which signal to follow first

Before you act on a change, confirm that it's a signal worth following:

*   **Complete data**: The period doesn't end so recently that sessions or credits are still arriving.
*   **Enough volume**: The percentage change reflects more than a few individual sessions.
*   **Production source**: For credits, the breakdown shows that the increase comes from production usage.

Next, match the signal to the place that holds its evidence. The following table pairs common signals with where to look next.

Signal

Where to look next

What to look for

Success rate falls compared with the previous period

The sessions list, filtered to failed sessions

A tool, channel, or kind of request that the failed sessions share

Negative reactions rise

**See details** on the **Reactions** card, filtered to negative reactions with comments

Responses that users explained in their comments

One tool appears in many failed sessions

The transcripts of those sessions

Tool invocation details for each call to that tool

Credits rise faster than sessions

The credit breakdown, then **Credits used** in the sessions list

The experience that consumed the credits, and the sessions that consumed the most

When several signals move at once, start with one that leads to specific sessions or responses you can open. A rising total doesn't show what happened in any one conversation. Session details and transcripts hold that evidence, and they're where your investigation continues.

> **Reflect**: Think about an agent you manage or plan to publish and the people who rely on it. Which change on the **Monitor** tab would concern you most for that agent, and how large would it need to be before you investigate? Where would you look first to find the sessions behind it?
