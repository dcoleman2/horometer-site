---
layout: default
title: File formats
description: The CSV files Horometer exports and imports, column by column.
---

# File formats

Horometer Pro exports three kinds of CSV file and imports clients and projects from one.
This page describes each file column by column, so you can open them in a spreadsheet,
feed them to an invoicing or timesheet tool, or prepare a file to import.

- [Exporting](#exporting): [Billing Summary](#billing-summary) ·
  [Timesheet](#timesheet) · [Entry Detail](#entry-detail)
- [Importing clients and projects](#importing-clients-and-projects)

## Exporting

Open **Reports**, choose the period, then:

- **On iPhone:** tap **⋯** at the top right and choose a file under **Export CSV**.
- **On Mac:** click **Export CSV…** for the Billing Summary, or the arrow beside it for
  the Timesheet or Entry Detail.

Every file covers exactly the period shown in Reports.

### What all three have in common

- **Comma-separated, UTF-8,** with the column names in the first row. Numbers, Excel and
  Google Sheets open them directly.
- **Dates** are written `2026-11-23` (year-month-day), whatever your region settings.
- **Hours** are decimal hours with two decimal places and a full stop, for example `1.75`
  for 1 hour 45 minutes, whatever your region settings, so a spreadsheet can add them up.
- **Text with a comma, quote mark or line break** is wrapped in double quotes, with any
  quote marks doubled, as spreadsheets expect: `"Smith, Jones & Co."`.
- **Each entry counts on the day it started,** even if it ran past midnight.
- **Voided entries and unassigned time** (entries whose project was deleted) are left
  out. Reports shows unassigned time separately.
- **File names** say what's inside and the period:
  `billing-summary-2026-11-23-to-2026-11-29.csv`, or `timesheet-2026-11-30.csv` for a
  single day. The detail file starts with `detail-`.

### How billed hours are worked out

Rounding happens **per project, per day**: Horometer adds up all your time on a project
for the day, then rounds that total using the increment and method in Settings. So two
20-minute entries on the same project and day, with 15-minute rounding up, bill as
`0.75`, not `1.00`. The examples below use 15-minute rounding, rounding up.

### Billing Summary

**What to invoice.** One row per billable project, per day you worked on it.

| Column | Contains |
|---|---|
| `Date` | The day |
| `Client` | Client name |
| `Project` | Project name |
| `Actual` | Hours actually tracked that day |
| `Billed` | Those hours after rounding: the figure to invoice |

**Non-billable projects aren't included,** since this is the file you bill from. Rows
are sorted by client, then project, then date.

```
Date,Client,Project,Actual,Billed
2026-11-25,Brightwater Studio,Brand Guidelines,2.17,2.25
2026-11-23,Brightwater Studio,Website Redesign,2.75,2.75
2026-11-24,Harbor & Pine Legal,Contract Review,1.67,1.75
2026-11-23,Northlight Analytics,Weekly Check-in,0.50,0.50
2026-11-24,Summit Outdoor Co.,Mobile App,3.25,3.25
```

### Timesheet

**For timesheet and invoicing tools** that want one hours figure and a description per
line. One row per project, per day you worked on it, **including non-billable
projects**.

| Column | Contains |
|---|---|
| `Date` | The day |
| `Client` | Client name |
| `Project` | Project name |
| `Billable` | `TRUE` or `FALSE` |
| `Hours` | Rounded hours, the same figure as the Billing Summary's `Billed` |
| `Notes` | The notes from that day's entries on the project, separated by `; ` (empty notes left out, a repeated note included once) |

Rows are sorted by client, then project, then date.

```
Date,Client,Project,Billable,Hours,Notes
2026-11-25,Brightwater Studio,Brand Guidelines,TRUE,2.25,Colour palette
2026-11-23,Brightwater Studio,Website Redesign,TRUE,2.75,Homepage layout
2026-11-24,Harbor & Pine Legal,Contract Review,TRUE,1.75,Vendor agreement
2026-11-25,Internal,Admin & Invoicing,FALSE,0.75,November invoices
2026-11-23,Northlight Analytics,Weekly Check-in,TRUE,0.50,Status call
2026-11-24,Summit Outdoor Co.,Mobile App,TRUE,3.25,Onboarding screens
```

A Timesheet can be imported straight back into Horometer: the import reads its `Client`,
`Project` and `Billable` columns and ignores the rest. Handy for setting up a new device
or a colleague.

### Entry Detail

**Where the hours came from.** One row per time entry, in the order they started,
**including non-billable projects**.

| Column | Contains |
|---|---|
| `Date` | The day the entry started |
| `Client` | Client name |
| `Project` | Project name |
| `Start` | Start date and time, 24-hour: `2026-11-24 14:00` |
| `End` | End date and time, including any adjustment |
| `Actual` | Hours tracked, including any adjustment, not rounded |
| `Notes` | The entry's note |

There's deliberately **no billed column**: rounding applies to a project's whole day,
not to single entries, so a per-entry billed figure wouldn't add up to the invoice.
Instead, the `Actual` hours for a project and day add up to that row's `Actual` in the
Billing Summary.

```
Date,Client,Project,Start,End,Actual,Notes
2026-11-23,Brightwater Studio,Website Redesign,2026-11-23 09:00,2026-11-23 11:45,2.75,Homepage layout
2026-11-23,Northlight Analytics,Weekly Check-in,2026-11-23 13:00,2026-11-23 13:30,0.50,Status call
2026-11-24,Summit Outdoor Co.,Mobile App,2026-11-24 09:15,2026-11-24 12:30,3.25,Onboarding screens
2026-11-24,Harbor & Pine Legal,Contract Review,2026-11-24 14:00,2026-11-24 15:40,1.67,Vendor agreement
2026-11-25,Brightwater Studio,Brand Guidelines,2026-11-25 10:00,2026-11-25 12:10,2.17,Colour palette
2026-11-25,Internal,Admin & Invoicing,2026-11-25 16:00,2026-11-25 16:45,0.75,November invoices
```

## Importing clients and projects

Set up many clients and projects at once from a CSV file, for example a client list
exported from your invoicing tool. In **Manage**, tap or click the **Import** button
(at the top right on iPhone, and above the client list on Mac) and choose the file. Horometer shows a preview of what each row will do before
anything is saved.

**[Download a sample import file](sample-import.csv)** to start from.

### Columns

The first row names the columns. Only these are read; any others are ignored.

| Column | Required | Contains |
|---|---|---|
| `Client` | Yes | Client name |
| `Project` | Yes | Project name |
| `Billable` | No | Whether the project is billable: `TRUE` or `FALSE` |

- Column names can be in **any order** and any capitalisation.
- **`Billable`** also accepts `yes`/`no`, `y`/`n` and `1`/`0`. If it's blank, or the
  column is missing, the project is billable.
- Spaces around names are ignored.

```
Client,Project,Billable
Brightwater Studio,Website Redesign,TRUE
Brightwater Studio,Brand Guidelines,TRUE
Harbor & Pine Legal,Contract Review,TRUE
Internal,Admin & Invoicing,FALSE
```

### What happens to each row

The preview lists every row, numbered as your spreadsheet numbers them (the column
names are row 1), with what it will do:

| Preview says | Meaning |
|---|---|
| New client | Neither the client nor the project exists yet; both are created |
| New project | The client exists, or is created by an earlier row; the project is added to it |
| Exists | Already in Horometer, and left exactly as it is, including whether it's billable |
| Skipped | Not imported, with the reason: a missing client or project name, a `Billable` value Horometer doesn't recognise, or the same client and project as an earlier row |

Names are matched ignoring capitalisation, so `acme co` and `Acme Co` are the same
client. **An import only ever adds:** it never renames, changes or deletes anything, so
importing the same file twice is harmless.

### Saving a CSV from a spreadsheet

- **Numbers:** File → Export To → CSV.
- **Excel:** File → Save As, then **CSV UTF-8** (plain **CSV** works too).
- **Google Sheets:** File → Download → Comma Separated Values.

If the import says it can't find the `Client` or `Project` column, check that the first
row holds the column names, spelled as above.
