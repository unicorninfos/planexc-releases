## PlanExc Build04CD (1.0.4.86), Trial (Beta)

Beta for trusted testers. Not the final V1. Try it on a copy of your project first.

### Install
Run `PlanExc_Setup_1.0.4.86.exe` (wizard) or `PlanExc_Setup_1.0.4.86.msi`. Needs the .NET 10 Desktop Runtime (x64). Installers are not yet code-signed, so SmartScreen may warn.

### New in this build
- Stage dates skip the suspend period, like the master schedule. Actuals can still be recorded in the gap.
- Review lists before the resource Excel imports and the space template import. Nothing changes until you apply, and nothing is saved until you save.
- Diagnostic log (`%LOCALAPPDATA%\PlanExc\Diagnostics.log`) and optional timed backup (File > Backup Settings, off until you turn it on).
- Import Blocks for the Object Library, with red / amber / green review.
- Distribute by weight from the resource pane; Object Library viewer; IWP grouped view and two-part A4 print.
- Actuals can exceed the Budgeted Units; the forecast never goes below actuals.
- WF Group removed from the activity and baseline columns. The resource pane can be widened further.
- Label Locations page shows a live map (OpenStreetMap) with a pin per scanned label and a summary by collection. The map needs internet for its tiles.
- Licence: the server is asked at start and every 15 minutes, so a revoked or shortened key makes PlanExc read-only without a restart. Offline use has a 7-day grace.
- New logos, copyright line in About and the licence window, and the PlanExc licence agreement (EULA).

### Not yet checked
Printing on other printers, other screen sizes and display scaling, and the new installers on a clean PC.

### Checksums
See `SHA256SUMS.txt`.

Copyright © 2026 Unicorn Info Solutions. All Rights Reserved.
