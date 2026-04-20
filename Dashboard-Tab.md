# Dashboard Tab

The Dashboard gives you an at-a-glance summary of everything in your device database. It updates live as each sync step completes.

---

## Device source tiles

The top row shows four count tiles derived from the device merge:

| Tile | What it counts |
|------|---------------|
| **In Both** | Devices whose serial number was found in both ABM/ASM and Jamf Pro — these are the devices that get warranty data written back |
| **AxM Only** | Devices enrolled in ABM/ASM that have no matching record in Jamf (not yet enrolled, or decommissioned in Jamf but still in ABM) |
| **Jamf Only** | Devices in Jamf that have no matching serial in ABM/ASM (personally-owned BYOD, or devices removed from ABM but still managed) |
| **Total** | Sum of all three sources |

---

## Apple Manager breakdown

Shows stats for all devices that came from ABM or ASM (In Both + AxM Only):

| Row | Meaning |
|-----|---------|
| **Active** | Devices currently assigned to your organisation in ABM/ASM |
| **Released** | Devices that have been released from your organisation (still in the database from a previous sync) |
| **Last AxM sync** | Timestamp of the most recent successful Step 1 |

---

## Jamf Pro breakdown

Shows stats for all devices from Jamf (In Both + Jamf Only):

| Row | Meaning |
|-----|---------|
| **Managed** | Devices currently managed by Jamf (MDM profile active) |
| **Unmanaged** | Devices in Jamf inventory but MDM management is not active |
| **Last Jamf sync** | Timestamp of the most recent successful Step 2 |

---

## Jamf Update breakdown

Shows the outcome of Step 4 write-backs across all devices in the database:

| Row | Meaning |
|-----|---------|
| **Synced** | Devices whose Jamf record was successfully updated with warranty data |
| **Failed** | Devices where the PATCH request failed (check the log for error details) |
| **Skipped** | Devices that had no Jamf ID or were AxM-only (not eligible for write-back) |
| **Pending** | Devices with coverage data that haven't been written to Jamf yet |

---

## MDM Assignment

Shown when MDM assignment data exists (requires at least one sync with a live orgDevices fetch).

The left side shows two stat tiles as a proportion of all AxM devices:

| Tile | What it counts |
|------|---------------|
| **Assigned** | AxM devices enrolled in a Device Management Service |
| **Unassigned** | AxM devices not assigned to any MDM server |

The right side lists each MDM server by name with its device count, sorted largest first. Jamf-only devices are excluded — Apple has no MDM assignment information for them.

---

## Coverage tiles

The full-width coverage row shows the warranty status across all devices that have been checked:

| Tile | Meaning |
|------|---------|
| **In Warranty** | Devices with an `ACTIVE` AppleCare or Limited Warranty coverage record |
| **Out of Warranty** | Devices whose coverage status is `INACTIVE`, `EXPIRED`, or `CANCELLED` |
| **No Coverage Info** | Devices where Apple's API returned a 404 or empty record — no AppleCare plan on file |
| **Not Fetched** | Devices that have never had a coverage check (Step 3 not yet run, or device was skipped by the Coverage Fetch Limit) |

---

## Coverage ring chart

A proportional arc chart showing the split between In Warranty, Out of Warranty, No Coverage Info, and Not Fetched. Animates when new data arrives.

The legend below the chart shows exact counts and percentages for each segment.

---

## Last run stats

A summary row showing the results of the most recent sync run (persists across relaunches):

| Field | Meaning |
|-------|---------|
| **Last sync** | Date and time the most recent sync completed |
| **Duration** | How long the run took |
| **Coverage fetched** | How many coverage API calls were made in that run |
| **WB synced / failed** | Write-back results from that run |

---

## Sync timestamps

At the bottom of each breakdown section:

- **Last AxM sync** — when Step 1 last ran successfully
- **Last Jamf sync** — when Step 2 last ran successfully  
- **Last coverage sync** — when Step 3 last ran and checked all eligible devices

These timestamps control cache staleness — if a timestamp is within the Device Cache or Coverage Cache window, that step is skipped on the next run.
