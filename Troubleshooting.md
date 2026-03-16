# Troubleshooting

---

## Authentication problems

### "Test Auth" fails for Apple Manager

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTP 400 | Wrong scope (ABM key used with ASM, or vice versa) | Check Account Type matches the account where you created the key |
| HTTP 400 | Wrong Client ID or Key ID | Double-check both values in ABM/ASM Settings → API |
| HTTP 401 | Private key does not match the Key ID | Delete the key in ABM/ASM and create a new one; re-download the `.p8` file |
| Network error | No internet or firewall blocking `account.apple.com` | Test connectivity to `https://account.apple.com` from your Mac |

### "Test Auth" fails for Jamf Pro

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTP 401 | Expired client secret | Regenerate the secret in Jamf Pro → API Roles and Clients |
| HTTP 404 | Wrong server URL or path | Confirm the URL (no trailing slash; include port if non-standard) |
| Connection refused | Firewall or VPN required | Check whether Jamf requires VPN access from your network |
| `invalid_client` | Wrong Client ID | Copy the Client ID from Jamf Pro → API Clients |

---

## Sync step failures

### Step 1 (AxM Devices) shows 0 devices

- Confirm your ABM/ASM organisation has devices enrolled
- Check that the API key in ABM/ASM is **Enabled** (not revoked or expired)
- Look at the sync log for the specific error — HTTP 403 usually means the key was revoked

### Step 2 (Jamf) shows 0 devices

- Verify the API Role has **Read Computers** and **Read Mobile Devices**
- Check the client has not expired (Jamf clients can have an expiry date)
- Try reducing the **Page Size** to 500 if you see timeout errors

### Step 3 (Coverage) fetches 0 devices

- Devices must be **In Both** (matched by serial number) and have an AxM Device UUID before coverage can be fetched
- If **Do Not Refetch Cached Warranty** is on and all devices already have a result, Step 3 is skipped — this is normal
- Check that Step 1 completed successfully; without AxM Device UUIDs there is nothing to look up

### Step 4 (Jamf Update) shows all Failed

- The most common cause is missing **Update Computers** or **Update Mobile Devices** privilege on the API Role
- HTTP 404 means Jamf can't find the computer by the ID returned in Step 2 — can happen if devices were deleted from Jamf between Step 2 and Step 4
- Check the log for the specific error per device

---

## Data issues

### "In Both" count is 0 after a sync

Both Step 1 and Step 2 must complete successfully in the same sync run for devices to be matched. If either step was skipped (from cache) on a fresh database, wipe the cache and run a full sync with both cache flags set to 0.

### Coverage end date looks wrong

The app picks the coverage record with the **latest** end date when a device has multiple records (e.g. Limited Warranty + AppleCare Protection Plan). If the date looks unexpectedly far in the future, check whether there is an extended warranty plan on the device in ABM.

### Jamf warranty date doesn't match coverage end date

- Step 4 writes the date during the sync — if you are checking Jamf immediately after Step 3 completes, Step 4 may not have run yet
- Check the **Jamf Update Status** column in the Devices tab. If it shows **Failed**, look at the error note in the device detail panel
- If it shows **Pending**, click Run Sync again — Step 4 will pick it up

### Some devices show "No Coverage Info"

This means Apple's API returned no coverage record for that device. Common causes:
- Device was purchased from a reseller and the serial was never registered with Apple
- Device is a refurbished or replacement unit whose serial is not associated with a coverage plan
- The device has genuine no AppleCare — the Limited Warranty has expired and no plan was purchased

Export the **No Coverage Info Found** preset from the Export tab to get a list to investigate.

---

## Performance

### Step 3 is very slow

- Apple's coverage API has an undocumented rate limit. The app uses 3 concurrent requests by default — this is conservative but safe
- Enable **Do Not Refetch Cached Warranty** to skip already-checked devices on repeat runs
- Use **Coverage Fetch Limit** to cap each run to a manageable number (e.g. 500), spreading the load across multiple runs

### Step 2 times out fetching Jamf devices

Reduce the **Page Size** slider to 500 or even lower. Large pages on a busy Jamf server can exceed the 30-second request timeout.

---

## App behaviour

### The account type switched back to ABM after relaunching

The active scope (ABM vs ASM) is saved to both UserDefaults and Keychain on every sync and every credential save. If it reverted, either:
- You were using ASM credentials but the saved scope was ABM — go to Setup, switch to ASM, tick Save to Keychain, and the scope will be persisted correctly
- The cache was deleted — deleting the cache resets the scope to ABM (the default). Switch back to ASM after the cache wipe.

### The app asks for Keychain access permission

This is expected on first launch or after the app is updated. Click **Always Allow** to let the app read and write its Keychain items without prompting every time. If you click **Deny**, credentials cannot be loaded and syncs will fail.

### Sync runs immediately after launch

This does not happen — the app never runs a sync automatically. Click **Run Sync** in the Sync tab to start. The app always starts with the Sync panel in an idle state.

---

## Log files

All sync activity is logged to `~/Library/Logs/AxMJamfSync/sync.log`. The file has `0600` permissions (only your user can read it). Open it with:

- **In-app:** Help → Open Sync Log in Console
- **In Finder:** Help → Show Sync Log in Finder (⌘⇧L)
- **Terminal:** `open ~/Library/Logs/AxMJamfSync/sync.log`

The log rotates automatically at 10 MB, keeping `sync.log` (current) plus `sync.1.log` through `sync.5.log` as archives.

When reporting a bug, please attach the relevant section of `sync.log` — it contains step-by-step detail including HTTP status codes and retry attempts.

---

## Reporting issues

Please [open an issue](../../issues) on GitHub and include:

1. macOS version and app version (visible in About AxMJamfSync under the Apple menu)
2. Which step failed and what the Sync tab showed
3. The relevant section of `~/Library/Logs/AxMJamfSync/sync.log`
4. Whether the issue is reproducible or intermittent

Do **not** include your private key, Client Secret, or full bearer tokens in the issue.
