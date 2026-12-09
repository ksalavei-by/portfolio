# Batch update management

*Writing sample: User guide*

- *Audience: Business users who monitor and update scheduled batch jobs*
- *Purpose: Show how to document a multi-step bulk action*
- *Skills: Task-based writing and user interface documentation*

## Overview

Batch update management is a single screen in Batch Manager where you can review, filter, and update scheduled batch jobs. Use it to change run times, pause jobs during maintenance, or review recent changes without opening each job individually.

With batch update management, you can:

- View multiple batch jobs in one table.
- Filter jobs by status, modification date, or job group, and sort them by any column.
- Apply an action to multiple jobs at the same time.
- Review changes that were made in batch update management, including each job's previous values.

## Before you begin

Your role determines what you can do in batch update management:

| Permission | What you can do |
|---|---|
| **Batch update management (View)** | View jobs and change history. |
| **Batch update management (Edit)** | View jobs and change history, and apply bulk actions. |

The **Edit** permission doesn't extend your access to individual jobs. Bulk actions skip jobs that you can view but not edit.

If you don't have the permission you need, ask your administrator to assign it in **Settings** > **Role Permissions**.

## Open batch update management

- Go to **Batch Manager** > **Batch update management**.

!!! note "Note"
    If **Batch update management** doesn't appear in the menu, your role doesn't include a batch update management permission, or the feature isn't turned on for your organization. For more information, see [Before you begin](#before-you-begin), or contact your administrator.

## View your jobs

The table lists the batch jobs you can view. All dates and times appear in the time zone that's set in your Batch Manager profile.

| Column | Description |
|---|---|
| **Job name** | The name of the scheduled batch job. |
| **Status** | The current job status: **Scheduled**, **Running**, **Paused**, **Failed**, or **Disabled**. |
| **Last modified** | The date and time of the most recent change that a user made to the job, including status changes such as pause and resume, and the user who made it. Changes made by the system, such as a failed run, don't update this column. |
| **Next run** | The date and time of the next scheduled run. **Failed** and **Disabled** jobs have no next run. |
| **Dependencies** | The number of predecessor jobs (jobs that must finish before this job runs) and dependent jobs (jobs that wait for this job), shown as predecessors / dependents. For example, **2 / 3** means two predecessor jobs and three dependent jobs. The numbers include only direct links. To see the job names, select the value. |

## Filter and sort jobs

Use the filter bar above the table to filter jobs by:

- **Status**
- **Last modified** date range
- **Job group**

To sort the table, select a column heading. To reverse the sort order, select the heading again.

Changing a filter clears your selection, so jobs that the new filter hides can't be updated by mistake.

Before a regular review, filter by **Last modified** to find jobs that changed since your previous review.

## Update multiple jobs

!!! warning "Important"
    You can't undo a bulk action, and applying the opposite action doesn't always restore the previous state. For example, **Resume selected** also resumes jobs that were already paused before your bulk pause. To reverse a change, use **Change history** to find each job's previous value, and then apply it. If the jobs had different previous values, update them in groups or one at a time. If a previous run time has already passed, choose a new one.

!!! warning "Before you pause jobs"
    **Pausing a job doesn't pause its dependent jobs.** They keep the **Scheduled** status and show a **Next run** time, but they don't run until you resume the paused job. The delay also reaches jobs further down the chain, which the **Dependencies** column doesn't count. Before you select jobs to pause, select the **Dependencies** value for each one to see which jobs will be delayed.

    **Pause jobs before a maintenance window starts.** Running jobs finish their current run first, so a job paused at the start of the window can still be running during it.

1. Select the checkbox for each job that you want to update.

    To select all jobs that match the current filters, including jobs on other pages, select the checkbox in the table header. If no filter is applied, this selects every job you can view, so check the number of selected jobs that appears above the table.

2. In the toolbar, select **Bulk actions**, and then select one of the following actions.

    | Action | Applies to | Result |
    |---|---|---|
    | **Pause selected** | **Scheduled** and **Running** jobs | Changes the status of each job to **Paused**. Paused jobs don't run until you resume them. A running job finishes its current run first: its status shows **Running** until the run ends, and then **Paused**. Pausing doesn't stop a run that's already in progress. |
    | **Resume selected** | **Paused** jobs | Changes the status of each job to **Scheduled**. If a job's next run time passed while it was paused, the job skips that run and runs at its next scheduled time. |
    | **Reschedule selected** | **Scheduled**, **Paused**, and **Failed** jobs | Changes the next run of each job. The job's recurring schedule doesn't change. A **Failed** job gets a next run and returns to **Scheduled**. Fix the cause of the failure first, or the job may fail again at its new run time. |
    | **Change owner selected** | Jobs with any status | Makes another user the owner of each job. The new owner receives the job's notifications. The account that the job runs as doesn't change. |

    No bulk action returns a **Disabled** job to **Scheduled**. To do that, open the job and select **Enable**.

3. If the action requires more information, enter it:

    - **Reschedule selected**: Enter a new date and time, or an offset that moves each job's next run forward or back.
        - A new date and time uses the time zone in your profile. It applies to all selected jobs, so they all run at the same time, which can increase system load.
        - An offset keeps each job's run time relative to the others. Use **h** for hours, **m** for minutes, and **d** for days, for example `+2h`, `-30m`, or `+1d`.
        - **Failed** jobs need a new date and time. An offset doesn't apply to them, because they have no next run to move.
    - **Change owner selected**: In the **New owner** list, select a user. The list includes only users who can edit all the selected jobs. If the list is empty, no user can edit all of them: select fewer jobs, or ask your administrator to give the new owner access.

4. Review the confirmation summary. It lists the jobs that will be updated and the jobs that will be skipped, with the reason for each. Skipped jobs aren't changed. A job is skipped if:

    - The action doesn't apply to its status.
    - You can view the job but not edit it.
    - For **Reschedule selected**, its new run time would be in the past.
    - For **Reschedule selected** with an offset, the job has no next run, as with **Failed** jobs.

5. Select **Apply**.

Batch update management updates each job separately. A job fails if it can't be updated after you select **Apply**, for example because another user changed it at the same time. The other jobs are still updated. When the action finishes, a message shows how many jobs were updated and how many failed. To see the failed jobs and the reason for each, select **View results**. Fix the cause, select **Select failed jobs** to select them in the table, and then apply the action again.


## Review recent changes

Select the **Change history** tab.

The change history lists updates made in batch update management, starting with the most recent. Each entry shows the date and time, the user who made the change, and each job's previous and new values. Use this list to confirm that a bulk action was applied correctly, to find the cause of an unexpected job status, or to find the values you need to reverse a change.

!!! note "Note"
    Changes made by editing a single job outside batch update management don't appear here. To see them, open the job and select **History**.

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
