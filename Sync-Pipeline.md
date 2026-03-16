# How the Sync Pipeline Works

Each time you click **Run Sync**, the app executes four steps in sequence. Steps that are still fresh (within the cache window) are skipped automatically unless you force a refresh.

---

## Step 1 — Fetch AxM Devices

**What it does:** Downloads the complete list of devices enrolled in your ABM or ASM organisation using Apple's `/v1/orgDevices` API.

**What it captures per device:**
- Serial number (normalised to uppercase, whitespace stripped)
- AxM device UUID (used for the coverage lookup in Step 3)
- Device status (`ACTIVE` or `RELEASED`)
- Purchase source type (`APPLE`, `RESELLER`, etc.)
- Product family (`Mac`, `iPad`, `iPhone`, `AppleTV`)
- Device model string and device class

**Cache behaviour:** Controlled by **Device Cache (days)** in Setup. If the last AxM sync is within that window, Step 1 is skipped. Set to `0` to always re-fetch, or enable **Force Refresh Devices** for a one-shot re-download.

**Authentication:** Uses an ES256 JWT client assertion built from your private key, Client ID, and Key ID. The JWT has a 10-minute lifetime. An OAuth access token (1-hour TTL) is obtained from Apple's token endpoint and cached in the Keychain so back-to-back runs don't hit Apple's rate limit.

**Pagination:** Requests 1,000 devices per page. Follows `meta.paging.nextCursor` until all pages are downloaded.

**If this step fails:** The sync continues with whatever AxM data is already in the local cache. A warning is logged.

---

## Step 2 — Fetch Jamf Devices

**What it does:** Downloads all computer and mobile device inventory from Jamf Pro using two endpoints:

| Device type | Endpoint |
|-------------|----------|
| Mac computers | `GET /api/v3/computers-inventory` |
| iPads, iPhones, Apple TVs | `GET /api/v2/mobile-devices/detail` |

**What it captures per device:**
- Serial number (from `hardware.serialNumber` for all devices)
- Jamf device ID (integer)
- Device name, model, model identifier
- Managed status, OS version, FileVault status
- Last contact date, last enrolled date
- Existing warranty date, vendor, AppleCare ID from Jamf's purchasing record

**Page size:** Configurable with the **Page Size** slider in Setup (500 / 1000 / 1500 / 2000). Lower values reduce timeout risk on slower Jamf servers. Default is 1000.

**Authentication:** Uses OAuth2 client credentials flow (`grant_type=client_credentials`). The access token has a ~30-minute TTL and is cached in Keychain.

**Cache behaviour:** Same as Step 1 — controlled by **Device Cache (days)**.

**After both steps complete:** Devices are merged into a unified table by serial number. Each record gets a **Device Source** badge:

| Badge | Meaning |
|-------|---------|
| **In Both** | Serial found in both ABM/ASM and Jamf |
| **AxM Only** | Found in ABM/ASM but not enrolled in Jamf |
| **Jamf Only** | In Jamf but not in ABM/ASM (e.g. personally-owned or decommissioned) |

---

## Step 3 — Fetch AppleCare Coverage

**What it does:** For each device that has an AxM Device UUID, calls Apple's coverage endpoint:

```
GET {baseURL}/v1/orgDevices/{deviceId}/appleCareCoverage
```

**What it captures:**
- Coverage status (`ACTIVE`, `INACTIVE`, `EXPIRED`, `CANCELLED`)
- Coverage end date (YYYY-MM-DD)
- Agreement number (AppleCare contract number, null for Limited Warranty)
- Raw JSON response (stored for reference)

**How status is determined:** A device can have multiple coverage records (e.g. Limited Warranty + AppleCare Protection Plan). The app picks the record with the latest `endDateTime`, so the displayed status always reflects the best coverage the device has.

**HTTP 404:** Means Apple has no coverage record for that device — displayed as **No Coverage Info**.

**Which devices are checked:** Only devices with a valid AxM Device UUID are eligible. By default, devices that already have a coverage result are skipped (**Do Not Refetch Cached Warranty** = on). Devices with no result yet are always checked.

**Concurrency:** Three coverage requests run in parallel, each with its own URLSession, to stay well within Apple's undocumented rate limit. A 500ms pause separates each chunk of three.

**Coverage Fetch Limit:** If set, caps the number of devices checked per run. The next run picks up exactly where the last one stopped. Set to `0` for no limit.

**Cache behaviour:** Controlled by **Coverage Cache (days)**. When all eligible devices have been checked and the cache is fresh, Step 3 is skipped entirely.

**If this step is stopped mid-run:** All coverage fetched so far in that run is saved. The next sync resumes from the first device that still has no result.

---

## Step 4 — Jamf Update (Write-back)

**What it does:** For every device that is **In Both** (matched in both ABM/ASM and Jamf) and has a coverage result, sends a PATCH request to Jamf Pro to update the purchasing record.

| Field written to Jamf | Source |
|-----------------------|--------|
| `warrantyExpiresDate` | Coverage end date from Apple's API |
| `appleCareId` | Agreement number from Apple's API |
| `vendor` | Purchase source from ABM/ASM |

**Endpoints used:**

| Device type | Endpoint |
|-------------|----------|
| Mac | `PATCH /api/v3/computers-inventory-detail/{id}` |
| Mobile | `PATCH /api/v2/mobile-devices/{id}` |

**Concurrency:** Eight concurrent PATCH requests to maximise throughput. A single Jamf OAuth token is fetched once before the loop and shared across all workers to avoid fetching a new token per device.

**Write-back status per device:**

| Status | Meaning |
|--------|---------|
| **Synced** | PATCH succeeded — Jamf record updated |
| **Failed** | PATCH returned an error (HTTP 4xx/5xx) |
| **Skipped** | Device has no Jamf ID, or is AxM-only |
| **Pending** | Coverage fetched but write-back not yet attempted |

**Devices with No Coverage Info** are also written to Jamf (with a null warranty date) so that Jamf accurately reflects that no AppleCare exists — rather than showing a stale old date.

---

## Stopping a sync mid-run

Click **Stop Sync** during any step. A confirmation dialog asks you to confirm. After confirmation:

- Any coverage data fetched in Step 3 during this run is saved immediately
- Any Jamf write-backs completed in Step 4 are retained
- The last-run summary in the Sync tab shows the partial results with a **(stopped)** suffix on the coverage count
- The next **Run Sync** resumes from the earliest incomplete step
