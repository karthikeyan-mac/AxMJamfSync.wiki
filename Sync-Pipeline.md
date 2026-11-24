# How the Sync Pipeline Works

Each **Run Sync** executes four steps in sequence. Steps still within the cache window are skipped unless you force a refresh. All steps are scoped to the active environment.

---

## Step 1 — Fetch AxM Devices

Downloads the complete device list from your ABM or ASM organisation via `/v1/orgDevices`.

**Captured per device:** serial number, AxM device UUID, device status (ACTIVE/RELEASED), purchase source type and ID, order number, order date, product family, model string.

**Cache:** controlled by **Device Cache (days)**. When the cache has expired (or Force Refresh Devices is on) the full list is downloaded. While it's fresh:

- With **Quick-Sync New Devices** on (default, v3.2), Step 1 runs a *quick sync*: `/v1/orgDevices?filter[addedToOrgDateTime][GTE]=<last check − 1 day>`. Only devices not already known from Apple are saved; the rest of the response is ignored. If any are completely new to the cache, Step 2 refreshes Jamf in the same run even if the Jamf cache is fresh. A quick sync never resets the Device Cache timer and never uses the resume cursor
- With it off, Step 1 is skipped

Apple has no filter for release date or status change (`filter[status]` means MDM assignment, ASSIGNED/UNASSIGNED), so released devices only update at the next full download.

**Authentication:** ES256 JWT client assertion (10-min lifetime). OAuth access token (1-hour TTL) cached in Keychain per environment.

**Pagination:** 1,000 devices per page, follows cursor until all pages are downloaded. Supports cursor resume — if interrupted, the next run continues from the saved cursor rather than starting over.

---

## Step 1b — Fetch MDM Server Assignments

Fetches all MDM servers registered in the organisation and maps device serial numbers to their assigned server.

**Endpoints:**
```
GET {baseURL}/v1/mdmServers
GET {baseURL}/v1/mdmServers/{id}/relationships/devices
```

**Captured per device:** MDM server UUID, server name, server type (MDM or APPLE_CONFIGURATOR).

**Concurrency:** all server device lists are fetched in parallel using a task group.

**Gate:** only runs when Step 1 fetched live data (`rawABM` non-empty). A quick sync that finds new devices counts. If the device cache is fresh, Step 1b is skipped and existing MDM assignment data in CoreData is preserved unchanged. Force Refresh Devices triggers both Step 1 and Step 1b together.

**Result:** each device in the merged database is stamped with its MDM server name (or left as Unassigned if it does not appear in any server's device list).

---

## Step 2 — Fetch Jamf Devices

Downloads all computers and mobile devices from Jamf Pro.

| Device type | Endpoint |
|-------------|---------|
| Macs | `GET /api/v3/computers-inventory` |
| Mobile | `GET /api/v2/mobile-devices/detail` |

**Captured per device:** serial number, Jamf ID, name, model, OS version, FileVault status, managed status, last contact, last enrolled, existing warranty date, vendor, AppleCare ID, PO number, PO date.

**Authentication:** OAuth2 client credentials. Token cached in Keychain per environment.

After both steps, devices are merged by serial number into three groups:

| Badge | Meaning |
|-------|---------|
| **In Both** | Found in both ABM/ASM and Jamf |
| **AxM Only** | In ABM/ASM, not in Jamf |
| **Jamf Only** | In Jamf, not in ABM/ASM |

---

## Step 3 — Fetch AppleCare Coverage

For each device with an AxM Device UUID, calls:
```
GET {baseURL}/v1/orgDevices/{deviceId}/appleCareCoverage
```

**Captured:** coverage status, end date (YYYY-MM-DD), agreement number, raw JSON.

When a device has multiple coverage records, the record with the latest end date is used.

**HTTP 404** → No Coverage Info (no AppleCare plan on file).

**Concurrency:** 3 parallel requests, 500ms pause between chunks — conservative to respect Apple's rate limit.

**Which devices are checked:** Only devices with a valid AxM Device UUID. With **Do Not Refetch** on, already-checked devices are skipped. With a **Coverage Fetch Limit**, a maximum of N devices are checked per run; the next run resumes from where the last stopped.

**Scope:** respects the Sync Device Types setting — Mac Only or Mobile Only runs skip the other device type entirely.

---

## Step 3b — Activation Lock (optional, v3.2)

Runs only when **Fetch Activation Lock Status** is on. For each eligible device:
```
GET {baseURL}/v1/orgDevices/{deviceId}/activationLockStatus
```

**Captured:** `isLocked` and `lockType`, stored as MDM Locked / User Locked / Not Locked. HTTP 404 (Apple has no status for the device) is stored as Unknown.

**Which devices are checked:** devices never checked first, then devices whose result is older than **Activation Lock Cache (days)**, capped by **Activation Lock Fetch Limit**. Force Refresh Activation Lock checks every device.

**Concurrency:** one request at a time with a 500 ms pause, because Apple resets connections under overlapping requests on this endpoint.

**Skipped** while an interrupted Apple device download still has pages left. Display-only: nothing is written to Jamf.

---

## Step 4 — Jamf Update (Write-back)

For every **In Both** device with a coverage result, sends a PATCH to Jamf Pro.

**Fields written:**

| Jamf field | Source |
|-----------|--------|
| `warrantyDate` / `warrantyExpiresDate` | Coverage end date from Apple's API |
| `appleCareId` | Agreement number from Apple's API |
| `vendor` | `"purchaseSourceType (purchaseSourceId)"` from ABM/ASM |
| `poNumber` | Order number from ABM/ASM |
| `poDate` | Order date from ABM/ASM (YYYY-MM-DD) |

| Device type | Endpoint |
|-------------|---------|
| Mac | `PATCH /api/v3/computers-inventory-detail/{id}` |
| Mobile | `PATCH /api/v2/mobile-devices/{id}` *(dates require ISO 8601 format)* |

**Concurrency:** 8 parallel PATCH requests. A shared Jamf token is fetched once before the loop.

**External change detection:** if any of the above fields are cleared or modified in Jamf after a successful sync, the next run detects the mismatch and re-queues those devices for write-back automatically.

**Write-back statuses:**

| Status | Meaning |
|--------|---------|
| **Synced** | PATCH succeeded |
| **Failed** | PATCH returned an error |
| **Skipped** | No Jamf ID, or AxM-only |
| **Pending** | Coverage fetched, write-back not yet attempted |

---

## Stopping mid-run

Click **Stop Sync** at any time. Coverage fetched in Step 3 and write-backs completed in Step 4 are saved immediately. The next Run Sync resumes from the earliest incomplete step.
