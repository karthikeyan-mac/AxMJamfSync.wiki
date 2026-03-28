# Setup Tab — Credentials & Settings

The Setup tab is where you configure everything the app needs before running a sync. All secrets are stored in the macOS Keychain and never written to disk in plain text.

---

## Apple Manager section

### Account Type

Choose whether your organisation uses **Apple Business Manager (ABM)** or **Apple School Manager (ASM)**.

> **Important:** The account type is locked once device data has been cached. If you need to switch, scroll down to **Cache Settings** and click **Delete Cache** first.

Each account type stores its credentials independently in Keychain — switching between ABM and ASM does not overwrite the other set.

---

### Client ID

The Client ID from the API key you created in ABM or ASM.

**Where to find it:**
1. Sign in to [business.apple.com](https://business.apple.com) or [school.apple.com](https://school.apple.com)
2. Go to **Settings → API**
3. Click the key name to open its detail page
4. Copy the **Client ID** shown at the top

---

### Key ID

The Key ID associated with your API key. This is used in the JWT header (`kid` field) that Apple uses to identify which public key to verify your assertion against.

**Where to find it:** Same API key detail page as the Client ID.

---

### Private Key (.p8 / .pem)

The secret key file Apple generated when you created the API key. This file is used to sign the JWT client assertion that authenticates every API request.

**How to load it:**
1. Click **Choose…** and select your `.p8` or `.pem` file
2. The file content is read once and stored in Keychain — the original file path is not saved
3. You do not need to keep the file on disk after it has been saved to Keychain

**Status indicators:**
- 🔒 **Loaded from Keychain** — the key is stored and ready
- 📄 **Loaded from file** — key was loaded this session but not yet saved to Keychain
- *No key loaded* — you need to choose a file before syncing

> Apple only lets you download the `.p8` file once. If you have lost it, you need to delete the key in ABM/ASM and create a new one.

---

### Save to Keychain

When ticked, your Client ID, Key ID, and private key content are encrypted and saved to the macOS Keychain. They will be automatically loaded the next time you open the app.

When unticked, credentials are only held in memory for the current session.

**Clear button:** Appears when Save to Keychain is ticked. Clicking it removes all saved ABM/ASM credentials from Keychain and blanks the fields. Also unticks Save to Keychain so you start fresh.

---

### Test Auth

Sends a real authentication request to Apple's token endpoint using your current credentials. If successful, a green ✓ badge appears and the app is ready to sync.

Click Test Auth after entering or changing any credential to confirm everything is working before running a full sync.

---

## Jamf Pro section

### Jamf URL

The base URL of your Jamf Pro server, without a trailing slash. Examples:

```
https://yourcompany.jamfcloud.com
https://jamf.internal.example.com:8443
```

---

### Client ID

The OAuth2 Client ID from your Jamf Pro API Client. Found in **Jamf Pro → Settings → API Roles and Clients → [your client] → Client ID**.

---

### Client Secret

The OAuth2 Client Secret generated when you created (or last regenerated) your API client. Jamf only shows this once — if you've lost it, regenerate it in the API Clients screen.

---

### Page Size

Controls how many device records are requested from Jamf Pro per API call.

| Value | Best for |
|-------|----------|
| **500** | Slow or heavily-loaded Jamf servers; reduces timeout risk |
| **1000** | Default — best balance of speed and safety |
| **1500** | Fast Jamf instances on low-latency networks |
| **2000** | Maximum throughput — avoid on older Jamf versions |

If you see timeout errors in the sync log during Step 2, reduce this value.

---

### API Privileges Required

Click this button to see the exact set of Jamf API Role permissions the app requires:

| Permission | Used for |
|------------|---------|
| **Read Computers** | Downloading Mac inventory in Step 2 |
| **Read Mobile Devices** | Downloading iPad/iPhone/Apple TV inventory in Step 2 |
| **Update Computers** | Writing warranty dates back to Mac records in Step 4 |
| **Update Mobile Devices** | Writing warranty dates back to mobile records in Step 4 |

The button also shows the five-step guide to creating the API Role and Client in Jamf Pro.

---

### Save to Keychain / Test Auth / Clear

Same behaviour as the Apple Manager section above, applied to Jamf credentials.

---

## Sync & Cache Options section

### Sync Device Types (Added in v1.2)

Found at the top of **Sync Options** in the Setup tab.

Controls which devices are included in the AppleCare coverage fetch and Jamf write-back. The Apple org devices fetch always runs in full.

| Option | Effect |
|---|---|
| **Mac + Mobile** | All devices (default) |
| **Mac Only** | Macs only — iPhone, iPad, Apple TV skipped |
| **Mobile Only** | iPhone, iPad, Apple TV only — Macs skipped |

Cached data for unselected device types is retained but not refreshed until included again.


### Device Cache (days)

How long the downloaded device list stays valid before the next sync re-fetches it from Apple and Jamf.

- **Default:** 1 day
- **Range:** 0 – 30 days
- **Set to 0** to always re-download on every sync
- **Disabled** when Force Refresh Devices is on (that setting takes priority)

Higher values speed up daily syncs by skipping Steps 1 and 2 when the data is still fresh.

---

### Coverage Cache (days)

How long coverage results stay valid before being re-fetched from Apple's coverage API.

- **Default:** 7 days
- **Range:** 0 – 90 days
- **Set to 0** to always re-check on every sync
- **Disabled** when Do Not Refetch Cached Warranty or Force Refresh Coverage is on

---

### Force Refresh Devices

Forces the very next sync to re-download all device records from both Apple and Jamf, even if the cache is still fresh.

- Automatically resets to **OFF** after the sync completes — it is a one-shot override
- Does not affect coverage fetching or the Jamf write-back step
- Useful when you know devices have been added or removed recently and want the table to reflect that immediately

---

### Force Refresh Coverage

Forces the next sync to re-check warranty coverage for every device from scratch, ignoring all previously saved results.

- Automatically resets to **OFF** after the sync completes
- Temporarily overrides **Do Not Refetch Cached Warranty** for that one run
- Use after a large device purchase or if coverage data looks wrong across many devices

---

### Coverage Fetch Limit

Caps the number of devices checked for warranty coverage in a single sync run.

- **0** = no limit (check all devices every time)
- **Any positive number** = check up to that many devices per run, then stop
- The next run automatically continues from the first device that still has no result

This is useful for large fleets where checking 5,000 devices in one run might take too long or trigger Apple's rate limiting. Setting a limit of 500 means you process the fleet in roughly 10 runs, with each run taking a more manageable amount of time.

---

### Do Not Refetch Cached Warranty

When **on** (recommended for most environments), devices that already have any coverage result — Active, Expired, or No Coverage Info — are skipped.

- Only devices that have never been checked (status = Not Fetched) are sent to Apple's API
- Dramatically reduces Apple API calls on repeat syncs
- Turn **off** only if you want every device re-checked from scratch every run

> This setting is automatically turned off when Force Refresh Coverage is enabled, and re-enabled when Force Refresh Coverage turns off.

---

### Cache Location

Shows the path to the folder where the app stores all device data (a CoreData SQLite database). Click the folder icon to open the location in Finder.

The default path is inside your app's sandbox container:
```
~/Library/Containers/com.karthikmac.axmjamfsync/Data/Library/Application Support/
```

---

### Delete Cache

Wipes all locally cached device records and clears all sync timestamps. After deletion:

- The device table, dashboard, and export will be empty
- The next Run Sync will re-download everything from Apple and Jamf from scratch
- Your credentials are **not** affected — only the device data is removed

Use this if your device list looks wrong or out of date and a fresh start is the cleanest fix.
