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

---

## What AxM Jamf Sync does

AxM Jamf Sync bridges two Apple enterprise systems that don't talk to each other by default:

- **Apple Business Manager (ABM)** or **Apple School Manager (ASM)** — the authoritative source for device ownership, purchase source, and AppleCare coverage
- **Jamf Pro** — the MDM that manages the same devices day-to-day but has no direct feed for warranty data

The app runs a four-step sync: downloads device records from both platforms, matches them by serial number, fetches AppleCare coverage from Apple's API, and writes the warranty data back to Jamf Pro automatically.

Everything runs on your Mac. No cloud relay, no third-party server.

## What's new in v2.0

**Multi-Environment support** — create isolated environments for different clients or tenants, each with its own ABM/ASM credentials, Jamf Pro server, device cache, and log file. Switch instantly from the sidebar. Existing v1 data migrates automatically.

**New Jamf fields** — PO Number, PO Date, and Vendor (with purchaseSourceId) are now written to Jamf purchasing records.

**External change detection** — if warranty or purchasing fields are edited in Jamf after a sync, the next run detects and restores them automatically.

**Sync Device Types** — choose Mac + Mobile, Mac Only, or Mobile Only per environment.
