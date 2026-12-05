# Batch Update Management

*Writing sample: User guide*

- *Audience: Business users who monitor and update scheduled batch jobs*
- *Purpose: Show how to write a task-based guide for a screen with bulk actions*
- *Skills: Task-based writing and user interface documentation*

## Overview

Batch Update Management is a single screen in Batch Manager where you can review, filter, and update scheduled batch jobs. Use it to change run times, pause jobs during maintenance, or review recent changes without opening each job individually.

With Batch Update Management, you can:

- View multiple batch jobs in one table.
- Filter and sort jobs by status, modification date, or job group.
- Apply an action to multiple jobs at the same time.
- Review changes that were made in Batch Update Management.

## Before you begin

Your role determines what you can do in Batch Update Management:

| Permission | What you can do |
|---|---|
| **Batch Update Management (View)** | View jobs and change history. |
| **Batch Update Management (Edit)** | View jobs and change history, and apply bulk actions. |

If you don't have the permission you need, ask your administrator to assign it in **Settings** > **Role Permissions**.

## Open Batch Update Management

- Go to **Batch Manager** > **Update Management**.

!!! note "Note"
    If **Update Management** doesn't appear in the menu, your role doesn't include a Batch Update Management permission. For more information, see [Before you begin](#before-you-begin).

## View your jobs

The table lists the batch jobs you can view. All dates and times appear in the time zone that's set in your Batch Manager profile.

| Column | Description |
|---|---|
| **Job name** | The name of the scheduled batch job. |
| **Status** | The current job status: **Scheduled**, **Running**, **Held**, **Failed**, or **Disabled**. A paused job has the **Held** status. |
| **Last modified** | The date and time of the most recent configuration change, and the user who made it. |
| **Next run** | The date and time of the next scheduled run. |
| **Dependencies** | The number of predecessor jobs (jobs that must finish before this job runs) and dependent jobs (jobs that wait for this job). To see the job names, select the value. |

## Filter and sort jobs

Use the filter bar above the table to filter jobs by:

- **Status**
- **Last modified** date range
- **Job group**

To sort the table, select a column heading. To reverse the sort order, select the heading again.

## Update multiple jobs

!!! warning "Important"
    You can't undo a bulk action. To reverse a change, apply the opposite action: resume paused jobs, reschedule jobs back with the opposite offset or their original run time, or reassign them to the previous owner. Change history shows each change.

1. Select the checkbox for each job that you want to update.

    To select all jobs that match the current filters, including jobs on other pages, select the checkbox in the table header. The number of selected jobs appears above the table.

2. In the toolbar, select **Bulk actions**, and then select one of the following actions.

    | Action | Result |
    |---|---|
    | **Pause selected** | Changes the status of each job to **Held**. Held jobs don't run until you resume them. If a job is running, the current run finishes first. |
    | **Resume selected** | Changes the status of each held job to **Scheduled**. |
    | **Reschedule selected** | Changes the next run of each job. The job's recurring schedule doesn't change. |
    | **Reassign owner selected** | Makes another user the owner of each job. |

3. If the action requires more information, enter it:

    - **Reschedule selected**: Enter a new date and time, or enter an offset to move each job's next run forward or back—for example, **+2 hours** or **-30 minutes**.
    - **Reassign owner selected**: In the **New owner** list, select a user. The list includes only users who have the **Batch Update Management (Edit)** permission.

    !!! warning "Caution"
        **Pausing a job doesn't pause its dependent jobs.** Dependent jobs keep the **Scheduled** status, but they don't run until you resume the predecessor job. Before you pause a job, check the **Dependencies** column to see which jobs will be delayed.

        **A new date and time applies to all selected jobs.** All the jobs then run at the same time, which can increase system load. To keep each job's run time relative to the others, use an offset.

4. Review the confirmation summary. It lists the jobs that will be updated and any jobs that will be skipped, with the reason for each. For example, **Resume selected** skips jobs that have the **Disabled** status.

5. Select **Apply**.

Batch Update Management updates each job separately. If a job can't be updated, the other jobs are still updated. When the action finishes, a message shows how many jobs were updated and how many failed. To see the details, select **View results**.

## Review recent changes

Select the **Change history** tab.

The change history lists updates made in Batch Update Management, starting with the most recent. Each entry shows the date and time, the user who made the change, and what changed. Use this list to confirm that a bulk action was applied correctly or to find the cause of an unexpected job status.

!!! note "Note"
    Changes made by editing a single job outside Batch Update Management don't appear here. To see them, open the job and select **History**.

## Tips

- Before a regular review, filter by **Last modified** to find jobs that changed since your previous review.
- To move jobs that have different run times by the same amount, use **Reschedule selected** with an offset. Each job keeps its run time relative to the others.

## Related articles

- Configure job dependencies
- Set up role permissions for Batch Manager
- Understand job status definitions

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
