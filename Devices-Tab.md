# Devices Tab

The Devices tab shows every device in the local database in a searchable, filterable table. Use it to inspect individual devices, audit coverage status, and check write-back results.

---

## Search

Type any text in the search bar to filter the table in real time. The search matches against:

- Serial number
- Jamf device name
- Model name and model identifier (Jamf model or AxM model string)
- Jamf username
- Jamf ID
- AppleCare agreement number
- MDM server name
- Order number *(all six added in v2.4)*

Search is case-insensitive and matches anywhere in the field (not just from the start).

---

## Filter chips

The row of filter chips below the search bar narrows the table by dimension. Multiple filters combine (AND logic — a device must match all active filters to appear).

### Source filter

| Chip | Shows |
|------|-------|
| **In Both** | Devices found in both ABM/ASM and Jamf |
| **AxM Only** | Devices only in ABM/ASM |
| **Jamf Only** | Devices only in Jamf |

### Coverage filter

| Chip | Shows |
|------|-------|
| **In Warranty** | Coverage status = ACTIVE |
| **Out of Warranty** | Coverage status = INACTIVE, EXPIRED, or CANCELLED |
| **No Coverage Info** | Coverage status = NO_COVERAGE |
| **Not Fetched** | Coverage has never been checked for this device |

### Jamf Update filter

| Chip | Shows |
|------|-------|
| **Synced** | Warranty data was successfully written to Jamf |
| **Failed** | Write-back failed (PATCH returned an error) |
| **Pending** | Coverage fetched but write-back not yet attempted |
| **Skipped** | Device skipped (no Jamf ID, or AxM-only) |

> The Jamf Update filter only matches devices that are **In Both** or **Jamf Only** — AxM-only devices are never eligible for write-back and are excluded from all WB filter results.

### Device type filter

| Chip | Shows |
|------|-------|
| **Macs** | MacBooks, iMacs, Mac minis, Mac Studios, Mac Pros |
| **Mobile Devices** | iPads, iPhones, Apple TVs, iPod touches |

Device type is derived from the ABM `productFamily` field when available (most reliable), with Jamf `deviceType` as a fallback.

### MDM Server filter

| Option | Shows |
|--------|-------|
| **All MDM Servers** | All devices (no filter) |
| **Unassigned** | AxM devices not assigned to any MDM server |
| *(server name)* | Devices assigned to that specific MDM server |

The MDM Server dropdown is populated after the first sync that includes a live orgDevices fetch. The Unassigned option is always available once any AxM data exists. Jamf-only devices are excluded from all MDM filters.

> MDM assignment data refreshes with the device cache. If Device Cache (days) is set to a long interval, MDM assignments may be stale until the next full device fetch or Force Refresh Devices.

### Clearing filters

Click any active chip again to deselect it. All filters are independent — clearing one does not affect the others.

The filter row scrolls horizontally if the window is too narrow to show all chips at once.

---

## Device table columns

| Column | Source | Description |
|--------|--------|-------------|
| **Serial Number** | Both | Normalised to uppercase |
| **Source** | Merged | In Both / AxM Only / Jamf Only badge |
| **Device Name** | Jamf | Device name as it appears in Jamf |
| **Model** | Jamf / AxM | Jamf model string, or AxM device model if Jamf is absent |
| **AxM Status** | ABM/ASM | ACTIVE or RELEASED |
| **Coverage** | Apple API | In Warranty / Out of Warranty / No Coverage Info / Not Fetched |
| **Coverage End** | Apple API | Warranty end date (YYYY-MM-DD) |
| **Agreement #** | Apple API | AppleCare contract number (null for Limited Warranty) |
| **Jamf Update** | Sync result | Synced / Failed / Pending / Skipped badge |
| **MDM Assignment** | Apple API | MDM Server / Type / Server ID / Unassigned |

---

## Device detail panel

Click any row to open a detail panel on the right showing all fields for that device, split into sections:

- **Apple Manager** — all fields from ABM/ASM including device class, purchase source, fetched timestamp
- **AppleCare Coverage** — status, end date, agreement number, coverage fetched timestamp, raw JSON toggle
- **Activation Lock** (v3.2) — MDM Locked / User Locked / Not Locked / Unknown, shown in the device header next to coverage once the device has been checked
- **MDM Assignment** — MDM server name, server type (MDM or Apple Configurator), and server ID. Unassigned devices show an explanatory message. Only shown for AxM devices
- **Jamf Pro** — all Jamf fields including OS version, FileVault status, MAC address, last contact, last enrolled, existing warranty fields
- **Jamf Update** — write-back status, push timestamp, any error note

---

## Multi-select & quick actions (v2.4)

The device list supports macOS's standard multi-select gestures — ⌘-click to add one row, ⇧-click to select a range, or drag across rows. Selecting more than one device swaps the detail pane on the right for a summary panel showing the selection count and two actions:

- **Copy Serial Numbers** — copies every selected serial number to the clipboard, one per line
- **Export Selection…** — exports just the selected devices as a CSV, using your current column selection from the Export tab

For a single device — selected in the list, or via right-click on any row — three actions are available (row context menu, and as a button row at the top of the detail panel):

- **Copy Serial**
- **Copy Jamf ID** (only when the device has one)
- **Open in Jamf Pro** — deep-links straight to that device's inventory record in your Jamf Pro web console (only when the device has a Jamf ID and a Jamf URL is configured)

## Source badge colours

| Colour | Source |
|--------|--------|
| 🟢 Green | In Both |
| 🔵 Blue | AxM Only |
| 🟠 Orange | Jamf Only |

## MDM assignment

**As of v2.4**, MDM assignment moved off the row's badge stack into a small subtitle line under the model name (row badges are now just Coverage + Source, plus a "WB Failed" badge when relevant — four stacked badges was pushing rows too tall):

| Row subtitle | Meaning |
|--------------|---------|
| **Server name** | Device is assigned to this MDM server |
| **MDM: Unassigned** | Device is in AxM but not assigned to any MDM server |
| *(no subtitle)* | Jamf-only device — Apple has no MDM assignment data |

---

## Coverage status colours

| Colour | Status |
|--------|--------|
| 🟢 Green | In Warranty (ACTIVE) |
| 🔴 Red | Out of Warranty (INACTIVE / EXPIRED / CANCELLED) |
| 🟠 Orange | No Coverage Info |
| ⚫ Grey | Not Fetched |

---

## Tips

- Use **Source = In Both** + **Coverage = Not Fetched** to find matched devices that still need a coverage check — these will be processed on the next Run Sync
- Use **Source = In Both** + **Jamf Update = Failed** to identify write-back failures worth investigating — open each device's detail panel to see the error note
- Use **Device type = Mobile** to verify iPad and iPhone warranty data is syncing correctly via the separate mobile API endpoint
