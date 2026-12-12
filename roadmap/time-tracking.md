# Time Tracking

A developer needs to track time spent in a work day according to corporate needs.

For example, a corporate Jira system may be used as the system to record developer time tracking, "Log Work" in the Jira vocabulary.

When working with SpecDriven, the sessions with the tool can be used to collect time spent relevant to that session.

Both sessions and specs are relevant for time tracking.

The application may suggest an amount of work to log, but the developer may confirm or adjust the time.

## Broader Relevant Work Types
- Calendaring
- Priorities (urgent, non-urgent; important, non-important)
- What time of day to do types of work, what are user's preference.

See: Joel Spolsky's "Evidence-Based Scheduling" article.

## What Tracking Categories Do We Use?

### Category Flow
In order to know about activities for tracking, should SpecDriven originate activities, or should SpecDriven query activities by way of the Jira API or Jira MCP server?

Based on a particular situation, there may be different preferred sources for what corporate tracking system categories are relevant. In some cases, the MCP server under agentic control may be preferred. In some cases, the Jira API may be relevant.

## Mechanisms for Tracking Within SpecDriven

### SpecDriven Task Plugin

The Task Plugin may be used for logging work against a SpecDriven task, which may be rolled up at the appropriate level for the corporate system of record, or may be tracked for local review and reporting.

A developer may choose to log work against a SpecDriven Task.

Work logging may be available as a report for review before being published to the corporate time tracking system.

### Integration with SpecDriven Pomodoro

A session of agentic development or a pomodoro interval may conclude with a summary capture of "x time on y activity" matching how the session or pomodoro interval was started.

### Periodic Prompting

The developer might be prompted to confirm "x time on y activity".

### Periodic Screencaps with Reminder

Similarly to Microsoft Recall, Time by Ping, or Laurel.ai, capturing workstation activity may help the developer reflect on what they have worked on during a day. The capture might end up being a literal screen shot for review by the developer, a blurred sample at low resolution, or might be a verbal or symbolic of what the screencap sees or what it sees changing.

## References

https://help.laurel.ai/en/articles/11675409-all-about-collecting-your-work-activity#h_f245ef0155
