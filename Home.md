# AxM Jamf Sync — Wiki

Welcome to the AxM Jamf Sync wiki.

## Contents

- [How the Sync Pipeline Works](Sync-Pipeline)
- [Environments (v2.0)](Environments)
- [Setup Tab — Credentials & Settings](Setup-Tab)
- [Sync Tab — Running & Monitoring](Sync-Tab)
- [Dashboard Tab](Dashboard-Tab)
- [Devices Tab](Devices-Tab)
- [Export Tab](Export-Tab)
- [Signing & Notarizing for Release](Signing-and-Notarizing)
- [Troubleshooting](Troubleshooting)
- [Release Notes](Release-Notes)

---

## What AxM Jamf Sync does

AxM Jamf Sync bridges two Apple enterprise systems that don't talk to each other by default:

- **Apple Business Manager (ABM)** or **Apple School Manager (ASM)** — the authoritative source for device ownership, purchase source, and AppleCare coverage
- **Jamf Pro** — the MDM that manages the same devices day-to-day but has no direct feed for warranty data

The app runs a four-step sync: downloads device records from both platforms, matches them by serial number, fetches AppleCare coverage from Apple's API, and writes the warranty data back to Jamf Pro automatically.

Everything runs on your Mac. No cloud relay, no third-party server.

## What's new in v2.2

**Serial Sync Queue** — all syncs now run through a single serial queue, preventing parallel Apple API calls across environments.

- **Sync All** button in the sidebar header — select environments from a checklist and add them to the queue in one step
- **Run Sync** on any environment enqueues rather than triggering immediately — if another sync is running it waits its turn automatically
- While an environment is waiting, its Run Sync button shows **In Queue**
- A progress banner in the header shows which environment is syncing and how many remain
- **Stop & Save** stops the current sync and saves progress; the queue advances to the next environment
- **Cancel All** clears the entire queue — both actions show a confirmation dialog
- Browse Dashboard, Devices, and Export freely on any environment while the queue runs

## What's new in v2.1

**MDM Server Visibility** — devices now show which MDM server they're assigned to in the device list, detail panel, and dashboard. Devices in AxM but not enrolled in any MDM server are marked Unassigned. Filter, export, and browse by MDM server assignment.

**Scope auto-detection** — environment account type (ABM/ASM) is now set automatically from credentials. The New Environment sheet no longer asks you to choose upfront.

**AppleCare date format** — coverage dates in the device detail now follow your regional format from System Settings → General → Language & Region.

**Bug fixes** — Force Refresh Coverage now correctly respects Sync Device Types; environment scope mismatches are auto-corrected on launch; credential data no longer appears in error logs.

---

## What's new in v2.0

**Multi-Environment support** — create isolated environments for different clients or tenants, each with its own ABM/ASM credentials, Jamf Pro server, device cache, and log file. Switch instantly from the sidebar. Existing v1 data migrates automatically.

**New Jamf fields** — PO Number, PO Date, and Vendor (with purchaseSourceId) are now written to Jamf purchasing records.

**External change detection** — if warranty or purchasing fields are edited in Jamf after a sync, the next run detects and restores them automatically.

**Sync Device Types** — choose Mac + Mobile, Mac Only, or Mobile Only per environment.
