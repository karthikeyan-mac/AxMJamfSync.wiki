# Export Tab

The Export tab lets you download the device database as a CSV file. Choose a preset to target a specific subset, customise which columns to include, and preview the data before exporting.

---

## Export presets

Presets are quick filters that scope the exported data. Each tile shows a live count.

| Preset | What it exports |
|--------|----------------|
| **All Devices** | Every device in the database regardless of status |
| **Active Only** | Devices with AxM device status = `ACTIVE` |
| **Released Only** | Devices with AxM device status = `RELEASED` |
| **No Coverage Info Found** | Devices where Apple returned no coverage record — useful for following up purchases |
| **Coverage Info Found** | All devices with any coverage result (Active, Inactive, Expired, or Cancelled) |
| **Coverage Active** | Devices currently In Warranty only |
| **Out of Warranty** | Devices with Inactive, Expired, or Cancelled coverage |
| **Current Filter** | Whatever is currently showing in the Devices tab (respects your active search and filter chips) |

Click a preset tile to select it. The count badge updates in real time as the database changes.

---

## Column picker

The column picker on the right controls which fields appear in the exported CSV. Tick or untick any column. The picker shows how many columns are currently enabled out of the total available.

**Default enabled columns:**

| Column | Field |
|--------|-------|
| Serial Number | Device serial (always uppercase) |
| Device Source | In Both / AxM Only / Jamf Only |
| AxM Device Status | ACTIVE or RELEASED |
| MDM Assignment | Assigned / Unassigned / blank (Jamf-only devices) |
| MDM Server | MDM server name (e.g. ProdJamf\|Pro) — blank if unassigned or Jamf-only |
| Coverage Status | In Warranty / Out of Warranty / No Coverage Info / Not Fetched |
| Coverage End Date | Warranty end date (YYYY-MM-DD) |
| AppleCare Agreement # | AppleCare contract number |
| Purchase Source | APPLE, RESELLER, etc. |
| Jamf Update Status | Synced / Failed / Pending / Skipped |
| Jamf Device Name | Device name from Jamf |
| Managed | Yes or No |
| Model | Model string from Jamf |
| Last Contact | Last Jamf check-in timestamp |
| Jamf AppleCare ID | AppleCare ID as stored in Jamf (post-write-back) |
| MDM Server Assignment | Assigned / Unassigned |
| MDM Server | Name of the MDM Server (Empty for Unassigned) |
| MDM Server Type | MDM or Apple Configurator |

**Available but off by default:**

| Column | Notes |
|--------|-------|
| Jamf Update Pushed At | Timestamp of last successful write-back |
| Jamf Update Note | Error message for failed write-backs |
| MDM Server Type | MDM or Apple Configurator — off by default |
| Model Identifier | e.g. MacBookPro18,3 |
| MAC Address | Wi-Fi MAC address from Jamf |
| Report Date | Jamf inventory report date |
| Last Enrolled | Jamf enrolment date |
| Jamf Warranty Date | Warranty date as stored in Jamf (post-sync matches Coverage End Date) |
| Jamf Vendor | Vendor as stored in Jamf |
| Jamf ID | Internal Jamf device integer ID |
| MDM Server Type | MDM or Apple Configurator |

Column selections are saved automatically and persist across app restarts.

---

## Preview

Click **Preview** to open a sheet showing the first 10 rows of the selected preset with the chosen columns. Use this to verify the data looks correct before exporting.

---

## Exporting

Click **Export CSV** to open a save dialog. The file is named `axm-jamf-devices-YYYY-MM-DD.csv` by default.

The CSV uses standard RFC 4180 formatting:
- First row is the header with column labels
- Fields containing commas, double-quotes, or newlines are quoted
- Double-quotes inside fields are escaped as `""`
- Line endings are `\n` (Unix)
- Encoding is UTF-8

---

## Tips

- Export **No Coverage Info Found** after each sync to get a list of devices to investigate in ABM — these may need an AppleCare purchase or a purchase source correction
- Export **Out of Warranty** to plan upcoming AppleCare renewals
- Use **Current Filter** after searching the Devices tab for a specific model to export just that subset
- The column picker state is global — changes in the Export tab affect all future exports regardless of which preset you use
