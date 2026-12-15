---
layout: default
title: Reports
description: Billed and actual hours by client and project, rounding, and sharing a report.
---

# Reports

**Reports** shows what you worked and what to bill, for any period, client by client.

## Choosing a period

At the top of Reports, choose **Today**, **Yesterday**, **This Week**, **Last Week** or
**Custom...** for any start and end date. The dates covered show underneath.

Which days count as a week is up to you: set **Week Starts On** in
[Settings]({{ '/features/settings/' | relative_url }}).

## Reading a report

For each **client**, you'll see:

- the client's **billed** total, from its billable projects;
- each **project**, with its colour, its billed hours and, underneath, the actual time
  tracked.

At the bottom:

- **Total Billable Time**: what to invoice for the period, with the actual time in
  brackets.
- **Non-billable Time**: time on projects that aren't billable, shown separately and
  never added to the billable total. Those projects are labelled **Non-billable** in the
  list.

Voided entries are never counted. If there's **unassigned** time in the period (from a
deleted project), Reports says how much, so it isn't silently left out; assign it to a
project in History or Entries to make it count. See
[Entries and History]({{ '/features/entries/#unassigned-time' | relative_url }}).

## How rounding works

Billed hours are rounded **per project, per day**: Horometer adds up all your time on a
project for the day, then rounds that total. With 15-minute increments, rounding up:

| Time on the project that day | Billed |
|---|---|
| 2h 10m | 2.25h |
| 0h 40m (two 20-minute entries) | 0.75h |
| 3h 15m | 3.25h |

Rounding each day's total, not each entry, means short entries don't each get rounded
up. Choose the **increment** (none, 15 minutes, 30 minutes or 1 hour) and the
**method** (up, to nearest, or down) in
[Settings]({{ '/features/settings/#time-rounding' | relative_url }}). You can also change
the increment from the picker at the top of Reports. With rounding set to **None**,
billed hours are the actual time.

## Sharing a report

- **Copy to Clipboard** puts the report as plain text on the clipboard, ready to paste
  into an email or invoice. Free.
- **Export CSV** saves a spreadsheet file: a **Billing Summary**, a **Timesheet** or an
  **Entry Detail**. With [Horometer Pro]({{ '/features/pro/' | relative_url }}). What's
  in each file is on the [File formats]({{ '/file-formats/' | relative_url }}) page.

Where to find them:

- **On iPhone:** tap **⋯** at the top right of Reports.
- **On Mac:** use the bar at the bottom of the Reports tab. **Export CSV…** saves the
  Billing Summary; the arrow beside it offers the Timesheet and Entry Detail.
