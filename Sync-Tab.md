# Sync Tab — Running & Monitoring

The Sync tab is your control centre for running syncs and watching progress in real time.

---

## Before you can sync

The **Run Sync** button is only enabled once both Apple Manager and Jamf Pro authentication have been verified (green ✓ on both Test Auth buttons in Setup). If either shows red or idle, go to Setup and test auth first.

---

## Running a sync

Click **Run Sync** to add this environment to the sync queue. If no other sync is running, it starts immediately. If another environment is already syncing, the button changes to **In Queue** and this environment waits its turn.

Once the sync is active, the button changes to **Stop Sync** (red) and the progress panel appears.

### Running multiple environments

Click **Sync All** in the sidebar header to open the queue popover. Select environments, click **Add to Queue** — they run one at a time in the order shown. See [Environments](Environments) for full details.

### Queue progress banner

While any sync is queued or running, a banner appears at the top of the app showing:

- Which environment is currently syncing and its position in the queue (e.g. *Syncing 2 of 4 — Acme Corp*)
- How many environments are still waiting
- **Stop & Save** — stops the current environment's sync, saves all progress, and advances the queue
- **Cancel All** — stops the current sync and clears the entire queue

Both banner buttons show a confirmation dialog before acting.

The progress panel in the Sync tab shows:

- The current step name (e.g. *Fetching Apple Coverage [894/1348] FLXDF4772F*)
- A progress bar with the current count and total
- Time remaining for the current step (bottom-right, e.g. *~3m 49s remaining*)
- Step elapsed time displayed next to the step label
- Log entries appearing in real time as the sync runs

### Dock badge

The Dock icon shows a step badge (`1/4`, `2/4`, `3/4`, `4/4`) so you can track progress while the app is in the background.

---

## Stopping a sync

Click **Stop Sync** at any time. A confirmation dialog asks:

> **Stop Sync?**  
> Any coverage data already fetched this run will be saved. The next sync will resume from where this one stopped.

Click **Stop & Save Progress** to confirm, or **Keep Running** to continue.

After stopping:
- Coverage fetched so far in Step 3 is saved to the local database
- Completed Jamf write-backs in Step 4 are retained
- The last-run summary updates immediately with partial counts
- If stopped from the queue banner, the queue advances to the next environment automatically

---

## Switching environments mid-sync

You can switch to any environment at any time — even while a sync is running on another. The sync continues uninterrupted in the background. When you switch back to the syncing environment its Run Sync button correctly shows **Stop Sync** and the log window shows live output.

---

## Progress indicators

### Step label

Shows the current operation in detail. Examples:
- `Fetching AxM org devices — page 3`
- `Fetching Jamf computers — page 7 / 14`
- `Fetching Apple Coverage [312/1348] C02FN4P0DF91`
- `Jamf Update [240/1348]`

### Progress bar

Fills as items complete. Blue during normal operation, green when the step completes, red on error.

### Time remaining

Shown bottom-right below the bar once enough data has been processed to estimate the rate. Updates every chunk.

---

## Last run summary

After each sync (or after a stop), the summary card shows:

| Field | What it means |
|-------|--------------|
| **Completed** | Date and time the sync finished |
| **Duration** | Wall-clock time from start to finish |
| **AxM devices** | Number of devices downloaded from ABM/ASM |
| **Jamf devices** | Number of devices downloaded from Jamf |
| **From cache** | 1 = device lists were served from cache (Steps 1 & 2 skipped) |
| **Coverage fetched** | Number of devices sent to Apple's coverage API this run |
| **Active / Inactive / No Info** | Coverage breakdown across all devices |
| **WB Synced / Failed** | Jamf write-back results |

The summary persists across app restarts so you can always see when the last sync ran and what it did.

---

## Live log

The log panel below the progress bar shows every `INFO`, `WARN`, and `ERROR` event from the current session in real time. Debug messages are written to the log file but not shown in the UI.

**Log toolbar buttons:**
- **Copy All** — copies the entire session log to the clipboard
- **Open in Console** — opens `~/Library/Logs/AxMJamfSync/sync.log` in macOS Console.app

### Log levels

| Icon | Level | Shown in UI |
|------|-------|-------------|
| ✓ | INFO | Yes |
| ⚠ | WARN | Yes |
| ✗ | ERROR | Yes |
| · | DEBUG | File only |

### Log file

Logs are written to `~/Library/Logs/AxMJamfSync/sync.log` with `0600` permissions (owner read/write only). The file rotates automatically at 10 MB, keeping the last 5 archived copies (`sync.1.log` … `sync.5.log`).

To open the log directory in Finder: **Help → Show Sync Log in Finder** or press **⌘⇧L**.

---

## Warning count badge

If any warnings were logged during the sync, a yellow ⚠ badge appears on the Sync tab showing the count. This draws your attention to devices that failed to update or coverage fetches that were retried. Check the log for details.

---

## Notifications

When a sync completes, AxM Jamf Sync sends a macOS notification:

- **Sync complete ✓** — shows the device count, coverage fetched, and write-backs synced
- **Sync failed ✗** — shows the error message

The Dock icon also bounces once on completion (informational) or bounces continuously on error (critical) until you focus the app.

macOS may ask for notification permission the first time — allow it to receive these alerts when the app is in the background.

> A scheduled run (see [Scheduling](Scheduling)) additionally sends a **Scheduled Sync Starting** notification when it begins and a **Scheduled Sync Complete** summary once every environment in that run has finished — the per-environment Sync complete/failed notifications above still fire individually as each one finishes.
