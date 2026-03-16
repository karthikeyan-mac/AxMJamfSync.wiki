# AxM Jamf Sync — Wiki

Welcome to the AxM Jamf Sync wiki. Use the sidebar to navigate between topics, or start here for an overview of how the app works.

## Contents

- [How the Sync Pipeline Works](Sync-Pipeline)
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

The app runs a four-step sync that downloads device records from both platforms, matches them by serial number, fetches AppleCare coverage for every matched device from Apple's API, and writes the warranty end date, AppleCare agreement number, and vendor back to Jamf Pro automatically.

Everything runs on your Mac. No cloud relay, no third-party server, no data ever leaves your network except to Apple and your own Jamf instance.
