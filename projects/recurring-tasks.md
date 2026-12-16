# Recurring task tracking and escalation

**December 2026 · n8n, JavaScript, Google Sheets and Gmail**

I built this prototype for a small team that handles recurring tasks. I wanted employees to be able to see what was due and record the work in the same place.

## How it works

- **Task Master** stores the owner, deadline and schedule for each task. The sample tasks repeat daily or every 7, 15 or 30 days.
- **Task Tracker** gives each occurrence its own row. I combine the task ID and due date so n8n can check whether that cycle already exists before adding it.
- **Manager dashboard** shows overdue work and records when the manager was alerted, when they acknowledged it and whether it went to leadership.
- **Activity log** keeps a history of alerts, acknowledgements and escalations.

## Two examples from my tests

For a weekly portal task, I entered the sample ticket ID `TKT-1001` in the tracker. The workflow marked the cycle complete, recorded the employee and time, and calculated the next due date. For a daily update, the employee can enter `Done`. That records their confirmation. It does not independently verify a WhatsApp message.

For another task, I left the ticket blank past noon. The dashboard recorded the manager alert at 3:50 pm and the acknowledgement at 4:22 pm. The task still showed **Overdue**. I kept these states separate because a manager can review a delay while the employee is still working on it.

If a review is missed or the task stays unresolved beyond the configured time, the workflow routes it to leadership. It checks the recorded alert times to avoid repeating the same email on each run.

[Back to my portfolio](https://pxrvvvv.github.io/#work)
