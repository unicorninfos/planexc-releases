## PlanExc Build04CF (1.0.4.88), Trial (Beta)

Beta for trusted testers. Not the final V1. Replaces Build04CD. Try it on a copy of your project first.

### Install
1. Download and run `PlanExc_Setup_1.0.4.88.exe`.
2. If the installer says **"PlanExc needs Microsoft .NET 10 Desktop Runtime (64-bit)"**, click **Download**, run the downloaded file, then run the PlanExc installer again. (Direct link: https://aka.ms/dotnet/10.0/windowsdesktop-runtime-win-x64.exe — this is the only file needed.)

The installer and PlanExc's own files are now code-signed by UNICORN INFO SOLUTIONS.

### New in this build
- Quick Plan: delete activities, Gantt bars drawn to the day, distribution start date, Interval / Cumulative / Rundown views, whole values, print and print preview, cutoff-date captions, "Index was out of range" fixed, As On Date never assumed, paste past the last row, hide zeros, Total row, Calendar choice, Group 1-3 columns with grouping.
- Scheduling a Quick Plan project: F9 keeps the dates of activities without predecessors; linked activities are scheduled normally.
- Activity table: Delete Activities works for a multi-row selection; Ctrl+V past the last row adds new activities.
- Display preferences (from CE): resource unit decimals and Western / Indian number grouping.
- Installer checks for the .NET runtime first and offers the exact download.

### Not yet checked
Several Quick Plan screens driven by hand, printing on other printers, other screen sizes and scaling, and the installer on a clean PC.

### Checksums
See `SHA256SUMS.txt`.

Copyright © 2026 Unicorn Info Solutions. All Rights Reserved.
