# User guide

[Project home](../README.md) · [简体中文](usage.md) | English · [License](licensing/LICENSE.en.txt) · [Client and server setup](client-server.en.md) · [FAQ](faq.en.md)

## Startup and language

Run the offline `DComEasy-Setup-v2.1.2.exe` as an administrator. On first installation, setup suggests a `DComEasy` subfolder next to the installer. You can choose another empty directory. Use a local directory that all relevant Windows accounts can read and execute; a private Downloads or Desktop directory may still cause cross-account connection probes to fail. The target directory must be empty. If an all-users Desktop or Start menu shortcut named DComEasy already exists, inspect and rename or move it first; setup will not overwrite it. To install a newer release, close DComEasy and run the newer installer as an administrator without uninstalling first. Setup still shows the directory page and defaults to the registered installation directory. Keep that directory for an in-place upgrade, or choose another empty directory for the new version. When another directory is selected, registration and managed shortcuts point to it; files in the previous directory are retained. To uninstall DComEasy, use Installed apps in Windows Settings. Avoid running an uninstaller left in the previous directory. License state, ProgramData logs and backups, per-user connection history, and user-owned files are preserved. Launch DComEasy from the all-users Desktop or Start menu shortcut as an administrator. A normal launch only displays “Please open this application with administrator privileges.” and exits after acknowledgment; it does not elevate itself. The installer includes the .NET runtime and needs no network access on the target PC. It does not automatically install OPC Core Components; the application still installs or repairs them on demand. An old copy extracted under Downloads or another private-user directory is not migrated—do not keep launching that copy.

If the installation registration remains but its directory or `Uninstall.exe` is missing, setup shows the previous path and lets you choose a directory. Select the old path to repair program files, the uninstaller, and missing shortcuts, or select a new empty path; after a successful install, the registration and installer-created shortcuts point to the new path. Files in the old directory are neither deleted nor moved. Manual registry cleanup is unnecessary. A normal uninstall removes DComEasy's installation registration; if the old directory was deleted manually, the uninstaller cannot run and this repair flow handles the leftover registration.

The Desktop shortcut is created on the all-users Desktop. Uninstall removes it only if it still matches the shortcut created by setup; a shortcut replaced or modified later is retained.

The interface supports Simplified Chinese and English. The initial selection follows the Windows interface language. You can change it in the sidebar, and the application remembers your choice. Switching languages does not clear inputs or unapplied changes, or repeat diagnosis or connection testing.

After [offline activation](#offline-activation), the License page and startup reminder show the last valid local date (`yyyy-MM-dd`) on the device.

Drag the title or blank area at the top of the window to move it. The top-right controls minimize, maximize/restore, or close the window. Inputs, buttons, and tables are not drag regions and retain their editing, clicking, and text-selection behavior.

## Offline activation

Free features need no code. You can activate Pro or Enterprise without an internet connection.

1. Copy one full 32-character code from the right column of the [free Pro codes table](../README.md#complimentary-pro-activation-codes) or use the code you received separately. The license ID in the left column is for reference.
2. Open **License** and press `Ctrl+V` in any box. The app fills eight boxes with four characters each. It ignores hyphens when pasting. If you type the code, enter just the letters and digits.
3. Select **Activate** and check the edition, license ID, and expiry date under **Current license**. Repeat these steps to replace a code.

The first-activation deadline applies only to new devices. An activated device can use the license through the end of its expiry date. It expires at the start of the next day in the device’s local time. Permanent licenses have no usage expiry date.

If the app reports an invalid format, copy a single code again and check that all eight boxes are full. If it reports an expired code, check the device date and the license dates. Replace an expired code with a valid one.

## Configuration diagnosis

The application opens on **Diagnostics** without running an inspection automatically. Click **Start diagnosis** to load or refresh the results. No OPC username or password is required. Run a diagnosis before applying configuration.

Diagnosis covers:

- The account running the assistant, which may differ from the Windows desktop user after elevation.
- DCOM default properties, default protocols, and role permissions.
- OPC DA Runtime checks cover the core component version, 32-bit discovery interface registration and server discovery service.
- OPC DA Automation Access checks Graybox and OPC Foundation separately. If one shows “Read failed”, check file locks and access permissions, then run diagnostics again.
- OPCEnum AppID mapping, application access/launch/activation ACLs, and authentication settings. Application, machine-registry and Windows system defaults are identified separately; listed rules do not establish effective access for a remote caller.

Diagnosis reads local state without applying settings or starting services. Repeating diagnosis preserves unapplied edits. The application warns about remaining unapplied changes when exiting.

The main table shows diagnostic findings: missing OPCEnum AppID mappings, empty/unrestricted DACLs and read failures remain visible. Open Details for ordinary configuration reference, including allow/deny rule counts, authentication level, full sources, SIDs and selectable SDDL. No remote-identity or authentication placeholders are added without evidence. Reference material is excluded from local check counts and exported in separate appendices; they do not establish remote connectivity.



## OPC user

Enter a local OPC username and password on **Configuration**. The visibility button inside the password field toggles plain-text display. Validation runs once when you leave the fields or press Enter in the password field. Complete saved credentials are also validated when the window opens. The status icon shows the result; click it or press Enter to retry with the current inputs. Right-click the status text to view or copy the full diagnostic.

- **Existing user**: the supplied credentials are validated automatically. An incorrect password produces error 1326 and full diagnostic details in the status area. The existing password is not overwritten, reset, or changed.
- **Missing user**: once automatic validation confirms that the local user does not exist, **Create user** becomes available in the **Manage user ▾** menu; creation requires confirmation. New local OPC accounts created by DComEasy have passwords that never expire. Applying DCOM configuration does not implicitly create a user.
- **Saved credentials**: successfully validated credentials are stored through Windows Credential Manager. A failed password validation retains only the username, not the incorrect password.
- **User management**: open the **Manage user ▾** menu. It always shows **Create user**, **Delete local account…**, and **Clear credentials**; **Create user** is enabled only after validation confirms that the local account is missing. **Clear credentials** only clears the inputs and stored credentials. **Delete local account…** works only for local OPC users created by DComEasy. It confirms the account name and SID before deletion; you can then recreate the user from the menu with the current inputs. The recreated account gets a new SID, so existing DCOM permissions and file access may need to be configured again.

Changing either credential clears the previous validation result. Validation runs automatically after input is complete. Unchanged inputs are not retried repeatedly, avoiding excessive Windows logon attempts. An existing account, incorrect password, or disabled account leaves **Create user** visible but disabled. Validation does not overlap with another operation. Right-click the status text to view or copy the full diagnostic.

### FAQ

For timeouts after TCP 135 passes, access denied after saving permissions, or unreadable tags after a successful test, see the [FAQ with examples](faq.en.md). The three questions below cover older accounts.

#### Q Why has the OPC password expired if the account never expires?

**A** Windows tracks account and password expiration separately. DComEasy now sets passwords for new local OPC users to never expire. Upgrading leaves existing accounts unchanged. The message `user.must-change-password` can also mean that Windows requires a password change at next sign-in. In that case, follow your administrator’s instructions to change the password, then update the credentials in DComEasy.

**Example**　A new account passes validation on the same PC where an older one reports an expired password.

#### Q How do I keep the account and its DCOM permissions?

**A** If the password of a local account created by an older DComEasy release has expired and local policy allows non-expiring passwords, use the included script. It preserves the password, account SID and existing permissions.

**Example**　The existing account has remote access permissions that should survive a password repair.

1. Open **Diagnostics → Quick help → Common issues and solutions** and select **Open install folder** under “How do I keep my account?”
2. In File Explorer, press **Alt + D** to select the address bar. Type `powershell` and press **Enter** to open PowerShell in the current installation folder.
3. In DComEasy, select **Copy repair command**. Paste into PowerShell with **Ctrl + V** and press **Enter**. The command includes the full script path and `-Apply`. Approve the administrator prompt if shown and enter the existing username in the new window.
4. After the script reports “已修复并复查” (repaired and verified), click the status icon beside the credentials in **Configuration** to retry. If the creation marker is missing or the password still appears expired, ask an administrator to check the account and password policy.

If you already have **an administrator PowerShell window** open in the installation folder, run this command and enter the username when prompted.

```powershell
.\tools\Repair-DComEasyOpcUser.ps1 -Apply
```

For a **read-only check**, omit `-Apply`. The status “仅检查，未修改” means the account settings were left unchanged.

#### Q Can I delete the account and recreate it with the same name?

**A** Yes. Deletion is permanent, and Windows assigns a new SID even when you reuse the name. Keep the original account if DCOM or file permissions depend on its SID.

**Example**　The recreated account has the same name. File permissions previously granted to its old SID need checking.

First confirm that you can grant access again and that Pro or Enterprise is active. In **Configuration → Manage user**, select **Delete local account…** and verify the username and SID before confirming. Once DComEasy confirms the account is missing, enter a new password and choose **Create user**. Check DCOM permissions and file access, restore any missing grants, and test the connection.

## Apply configuration

DCOM default properties and permissions are machine-wide settings, not a separate configuration saved for each logged-in user. The permission table grants operations to the corresponding users or groups; connection testing uses the specified OPC user's identity.

### DCOM permissions

The permission table covers four groups corresponding to Windows COM Security settings:

| Permission type | Settings | Available rights |
| --- | --- | --- |
| Access permissions | Edit Limits, Edit Default | Local Access, Remote Access |
| Launch and activation permissions | Edit Limits, Edit Default | Local Launch, Remote Launch, Local Activation, Remote Activation |

**Diagnostics** uses status icons to show existing rights; **Configuration** uses blue checkboxes to edit selections, with user/group and status columns describing the current configuration. Checkbox color alone does not identify a newly proposed change; review **Preview changes** for that distinction. Gray dashes indicate unavailable choices. Click a permission-column header to select or clear its applicable items.

Selecting a right retains or adds its Allow permission. Clearing an existing selection removes its Allow permission when applied. Select the rights your environment needs; all roles and permissions do not need to be enabled.

### Default authentication level

The initial choice is **Keep Current**, which leaves the existing level unchanged. Available choices include None, Connect, Call, Packet, Packet Integrity, and Packet Privacy. The level is written only when you explicitly choose another setting.

### Default protocols

The list includes configured and system-available protocols. Select the protocols to enable and drag a protocol's name row to change priority. A moving row preview and insertion indicator provide feedback during dragging.

Keep at least one protocol selected. Applying configuration writes the chosen protocols in their selected order; deselecting a configured protocol removes it from the configuration.

### Confirmation and results

On **Configuration**, select individual items under **Environment repairs**. Depending on the local diagnosis, you can repair OPC components, start OPCEnum, restore the default protocol or register DLLs. Select **Preview changes** to review the selected repairs and DCOM changes without applying them. **Apply** recalculates the plan and asks for confirmation if there are changes. The results show which steps succeeded, failed, were skipped or were rolled back.

You can review the current stage, elapsed time and operation log during configuration. The 60-second timeout excludes time spent waiting for confirmation. A timeout stops subsequent steps. Any installation or rollback in progress may still need to finish. Run diagnostics again to check which changes took effect.

## Component deployment and OPCEnum

When OPC Core Components are missing, outdated, or have damaged registration, the application uses the bundled OPC Foundation 3.1.4.132 installer for silent installation, upgrade, or repair as needed. The installed product appears in the Windows installed-apps list.

When you select the OPCEnum start action and apply the change, DComEasy starts the service, waits up to 30 seconds and checks its state. If only a service start is needed, the application does not reinstall the components or additionally change the service to automatic startup. A failed start reports the Windows error or timeout reason.

If the installer requires a restart, the application retains a reminder without restarting the computer automatically; connection testing remains independently available. Apply configuration again after restarting to verify the service state. MSI installation is not forcibly terminated merely because it takes a long time; detailed installer logs are available in `%ProgramData%\DComEasy\Logs`.

If an existing OPC Automation DLL has the same name but different contents from the bundled version, its replacement is included in the configuration confirmation. After confirmation, the application backs it up, replaces it, registers it, and verifies the result. DLL registration has a timeout safeguard.

## Connection testing

1. Under **Configuration → OPC Credentials**, enter the local username and password, then press Enter in the password field to validate them.
2. On **Connection**, enter the target host and check port. Select the search icon beside ProgID to query OPCEnum on this computer or the specified host as the validated OPC test account. Discovery only refreshes the candidates; it does not open the list or fill any field. The separate arrow only opens existing candidates and never starts discovery. Selecting a server then fills ProgID and CLSID, while ProgID remains directly editable. CLSID takes precedence when both are supplied. If no server is found, the application reports that no registered OPC DA Server was discovered. DA 1.0/2.0/3.0 registration categories and the version used by a successful connection are written to the log instead of being repeated in the list.
3. Click **Test** and check the status and elapsed time in **Connection summary**.

Enter the host manually. Press Tab in an empty ProgID or port field to fill in its default. When the field has a value, Tab moves focus. Check that the ProgID matches your actual server.

The test button is available whenever the application is idle; missing credentials are explained in the result area on click. Enter user credentials and target parameters to test directly, without running diagnostics or applying configuration first. Each test validates the specified user, checks the network, then performs OPC DA activation and status retrieval under that user's identity. It neither runs configuration diagnostics nor uses existing diagnostic results as a prerequisite. You can edit the parameters and retry after a failure. Local Automation component issues, remote activation failures, and timeouts are reported separately.

Before OPC activation, the test checks name resolution, Ping and TCP 135. If you specify a different port, DComEasy checks it after TCP 135 succeeds. A missing Ping reply does not block the TCP checks. A failed TCP check stops activation. The port field controls the extra check. Windows still negotiates DCOM ports.

Connection tests time out after 30 seconds. Click **Cancel test** to stop a running test. You can retry immediately. After a successful test, **Test Result** shows the node browser and monitor list. Full details remain available in **History**.

For failures and timeouts, read the reason and recommended steps first. Network checks, connection parameters, the original error and execution details follow when available. Some errors also offer **View troubleshooting steps**. A cancelled test shows **Cancelled**, its last stage and elapsed time. Failed, timed-out and cancelled attempts show the same details in the current result and in history.

Passing local configuration checks does not establish remote connectivity. A connection test does not continuously collect data.

**History** saves the target inputs, username, time and details for successful, failed, timed-out and cancelled attempts. History excludes passwords. Restarting the app restores the latest target inputs and preserves saved credentials. Right-click a history row and choose **Restore connection inputs** to reuse that test target. **Delete this record** removes the saved record without changing the current connection form. Switching usernames clears any password belonging to another user. Restoring inputs does not start a test. Records are stored under the current Windows user's `%LOCALAPPDATA%\DComEasy\connection-history`. Node browsing and refreshes do not create duplicate connection-test records. Storage errors appear in the operation log; the result remains available for the current session.

If Matrikon runs on the same PC and the tree fails to load after a successful connection, see [troubleshooting `0x800703FA` when browsing or reconnecting](known-issues/opc-da-local-0x800703fa.en.md).

### Browsing and monitoring

A successful connection loads only the first tree level on the left. Expand a folder to query its children. The right-hand monitoring list starts empty. Right-click a point and choose **Add to monitoring**; duplicate ItemIDs are ignored. A folder's context menu adds only its already loaded descendant points, without recursively browsing unopened folders.

The full ItemID query remains available at the top: enter an exact ItemID and press Enter to read it directly and add the point to monitoring, where failed reads are also shown. The current interface does not show a separate **Query ItemID** button. Typing also filters the loaded tree without filtering the monitoring list. **Refresh nodes** beside the search field and the refresh icon on the right of the node heading reload the first level while preserving monitored points, values and intervals.

Each monitoring row shows ItemID, value, quality, refresh interval, server timestamp and read errors. Boolean switch values appear as 0 or 1. Scroll horizontally to view all columns. Monitoring and connection-history cells support dragging to select text and copying with Ctrl+C. Monitoring also offers the **Copy** context-menu action. The fixed leftmost checkbox column selects points for batch actions; its header checks or clears all points. Text selection is for copying. New points start unchecked with polling off; unchecking does not stop existing polling. Right-click an unchecked point to set its interval directly, or right-click a checked point to act on all checked points. Choose a preset, disable polling, or set a custom 1–3600 second interval. **Read once** performs one read without enabling polling. **Select all** in the context menu checks every point. Right-click active points and choose **Stop monitoring** to stop only the selected points while retaining their rows and last values. Other points continue reading; late results for stopped points are ignored. Set a positive interval to resume. **Remove selected monitors** or Delete removes points and stops future polling.

Automatic polling reads only enabled monitored points and pauses away from the node page or when hidden. Requests run sequentially in the background, preserving selection, scrolling and toolbar button states while the page remains interactive. Manual queries, tree refreshes and reads take priority by cancelling the pending automatic request first. Failed reads show per-point errors; bad and uncertain quality remain explicit.

Changing the target or credentials clears the tree and monitoring session; test again to use the new target. Monitoring selections and intervals are session-only. Node operations do not overwrite saved connection-test results. Each directory query is limited to 10,000 direct children, a bounded result size and a timeout; partial results are indicated. Long values and large arrays are truncated for display.

## Multi-point monitoring tasks and trend reports

**Monitoring tasks** provide long-running collection for multiple items on one OPC DA server. Choose **Add to monitoring task…** from the node browser or monitoring list, or create a task on the task page. A monitoring-list action uses all checked rows when the context row is checked; otherwise it uses only that row. Duplicate ItemIDs are removed, and adding points never starts trigger detection.

A task reads 1–64 points at one shared integer interval from 1 to 3600 seconds. Every round uses one batch read on one OPC Group. Client sample time aligns the common trend axis; the original OPC timestamp is retained unchanged. Repeated server timestamps are not errors. Boolean switch values display and plot as false=0 and true=1, and can be used by numeric threshold rules; the raw type remains Boolean. A failed or bad-quality point becomes a gap without replacing its value, while the other points in that round remain available.

The **New task** dialog asks only for a name and saves an empty task. Use **Configure** on its row after creation to add points and set the interval, trigger rule and output folder. Creating from a point context menu still carries the selected points, without showing configuration fields during creation. Saving, loading and adding points never starts a task; application restart does not resume tasks. Connection and OPC credentials come from the existing Configuration and Connection test pages, not separate task inputs. Starting captures a fixed connection and identity; later page edits do not change that run. The server must match the task point source.

**Add points** automatically tests the configured server and credentials, then opens its node tree; no separate manual connection test is required. Branches load on expansion, and tags can be selected across branches. Left-click a tag name or checkbox to toggle it; right-click copying leaves checks unchanged, and branches cannot be sampled. Existing tags are marked and cannot be added again; a task accepts up to 64 tags. A server mismatch produces a prompt without switching servers. Connection failures show the reason, stage, error code and guidance in copyable text, without stack traces. The point table has checkboxes, a select-all header and consecutive row numbers starting at 1. **Remove points** removes checked tags only; text selection remains available for copying. **Set trigger point** uses the current row; removing that tag clears the selection. Interval and pre/post fields accept direct text entry without spinner arrows, with hover help for the supported integer ranges. Invalid input shows a copyable field/range message and blocks saving until corrected.

Enable the numeric trigger rule, select a trigger tag from the task, and set a valid comparison and threshold before using **Start** on the task row. An incomplete rule disables Start; hovering explains what is missing. A running task collects and checks all points at the shared interval across page changes, minimization and hiding, after the report folder passes preflight. **Trends** remains available without a rule: it temporarily collects all task tags without starting the task or generating reports. **Stop** ends collection and detection while retaining recent trends. Restarting creates a fresh buffer. During start preparation, queueing and collection, configuration changes, adding/removing points, deletion and duplicate starts are disabled. Trends, sample details and event reports remain viewable, and Stop remains available. Stop the task before editing its configuration.

Numeric rules support `<`, `≤`, `>`, `≥`, and `=`. Equality compares valid numbers exactly. A matching first sample triggers once; sustained matches do not repeat until a valid nonmatch arrives. Failed and bad-quality reads neither trigger nor re-arm. A new match during an earlier post-trigger window creates a separate overlapping event.

A failed preflight restores the prior idle/stopped state and retains a copyable error without opening an acquisition session or updating the task start time. It does not enable Stop; faults after real acquisition still support stopping. The trend window has two tabs, **Live Trends** and **Samples**.

Each pre/post window accepts 0–60 seconds. New tasks default to 30 seconds on each side. Legacy windows above 60 seconds load as 60 seconds without losing tasks; source files remain unchanged until saved. If a run started too recently, contains read gaps, or exits early, only real samples are saved and the shortage is identified—no samples are fabricated. **Live Trends** shows the latest minute by default. Choose a window of one to five minutes without reconnecting or clearing the buffer. The legend identifies tags by name, color and marker. Use the selector to isolate a tag. The threshold label identifies the trigger tag, comparison and threshold. Hover to see the client sampling time and each tag’s value, server timestamp and quality code. Click the chart to pause at the nearest round. Scroll through a long list of readings. **View samples** selects the matching row when that round is still available in the latest 1,000 records.

Each trigger generates two files. Both use the interface language selected when generation starts. Retries keep that language.

| File | Contents |
| --- | --- |
| `监测报告.pdf` | The trend chart uses a shared time axis, a color key, a trigger marker and a threshold. The summary under the chart or on the following pages shows client local time to milliseconds in the first column, one row per round and one column per tag. The orange row marks the trigger. Up to three actual rounds appear on each side. Larger tag sets are split into groups with the time column repeated. |
| `采样数据.csv` | The full event window, one row per tag per round. Columns in order are Round ID, Client sample time (with UTC offset), Tag name, ItemID, Raw data type, Value, Quality, OPC timestamp and Read error. The headers and missing-sample message follow the interface language. The original error text is preserved. |

Output is archived as `output/task name/trigger time/监测报告.pdf` and `采样数据.csv`. Invalid Windows filename characters are sanitized. Trigger directories use local time to the second; a collision adds milliseconds, then a sequence number if needed, without overwriting earlier reports. Configuration rejects archive names occupied by another task or existing file/directory, while an already configured task can reuse its archive. A failed generation retains the event snapshot and any completed file for retry. Tables and full errors support selection, Ctrl+C, and context-menu copying.

The page header contains only **New task**; the task-list card has **Refresh tasks** at the right of its heading. Refresh rereads task and report records from disk, synchronizing idle task additions, edits and deletions and the report count. If a running task's file was externally deleted, refresh leaves acquisition intact; stop it and refresh again to remove its row. A damaged task file shows a copyable reason instead of causing a partial read to remove tasks. Each row has five icons: Configure, Trends, Start, Stop and Delete, with action names on hover. Actions target that row; use Left/Right and Enter for keyboard access. **Configure** manages points, sampling and rules; stop before editing. **Trends** always opens live data for all tags. Idle tasks use temporary acquisition without changing task start state, evaluating rules or generating reports; closing the window stops temporary acquisition. Running tasks reuse their existing samples without opening another acquisition session. Starting, stopping or editing a task switches the view's data source accordingly. Empty tasks prompt to add tags; connection failures provide copyable errors and a retry action. The sample tab displays the latest 1000 rows; full event samples remain in CSV. Pausing view updates does not pause collection.

**Samples** keeps the **Time** column fixed and displays client sampling time to the millisecond. Each row represents one sampling round, with one column per tag. The header includes the ItemID when it differs from the tag name. Select a local date and filter tags by name or ItemID. The limit counts 1,000 individual tag readings, so some cells in the earliest row may be marked as outside the buffer.

- Selecting data pauses the display while acquisition continues. Choose **Resume view** to see the latest readings.
- Select cells and press Ctrl+C or choose **Copy selection** to paste them into a spreadsheet. The default includes the time column and selected tag headers. Clear **Headers** to copy only the selected cells.
- **Export CSV** saves all rows and columns matching the selected date and search, including data outside the visible area. The UTF-8 file always includes the time and tag headers. **Headers** affects copying only. Missing, failed and bad-quality readings leave empty cells. Actual zeros remain zero. For quality codes and original read errors, open `采样数据.csv` in the corresponding event folder.
- Hover over a cell or select it to check the quality code, local OPC timestamp and read error. A dash indicates a missing timestamp. Right-click and choose **Copy sample details** to copy the complete information.

Collection, Last trigger and Error details columns are removed. Actions are last; column widths adapt to the page, with point counts and intervals centered. **Task started** shows the actual start time, which remains after stopping and updates on restart. A task without a trigger rule cannot start, but Trends can still temporarily collect samples. **Reports** counts completed reports and opens the actual task archive, offering a directory picker and copyable list for multiple archives. Zero opens nothing. Failed reports can be retried from the context menu; **View error details** and **Copy error details** retain full diagnostics without a table column. Deleting removes configuration only, not reports.

The destination picker uses checkboxes to add selected points to multiple same-server tasks, deduplicating each task independently. Running tasks cannot be checked. A failed destination does not prevent other saves; failures appear in one copyable summary. All curves share one plotting area; adding tags does not add subplots. Connection-test polling follows fixed dispatch slots and displays responses immediately. Slow reads never overlap or cause catch-up bursts; communication and UI scheduling may still delay actual dispatch.

Starting detection checks that the output folder is writable. Stopping or exiting with unfinished events prompts before saving partial reports marked with a short post-trigger window. Persisted pending reports resume on the next launch without resuming detection. Failed snapshot writes retain their data in memory and must be retried successfully before exiting. At 32 failed snapshot writes, new trigger detection stops while collection continues to prevent unbounded memory growth. The rolling buffer is bounded according to point count, interval and event-window length; large configurations require more memory.

## Network checks and local port rules

Basic network and RPC checks on **Network** require no OPC credentials. Enter the other PC’s IP address or host name and click **Check**. Using the local computer name, a loopback address or this PC’s own IP tests this PC only. Click **Cancel check** to stop the current network check. If a connection test and a network check run at the same time, cancelling one leaves the other running.

Ping, TCP 135 and RPC are checked separately. If TCP 135 connects, DComEasy sends a DCOM `ServerAlive` request to that same IP. Only a valid success reply passes the RPC check. Choosing another port adds a separate TCP check. An unanswered Ping does not block RPC. If name resolution or TCP 135 fails, RPC is marked as untested.

To check dynamic OPC ports, first validate the OPC user in **Configuration**. Open **Network**, enter the target host, fill **OPC server** with the ProgID or CLSID and select **Check**. Once remote RPC succeeds, review the separate OPCEnum and OPC server results. A ProgID requires OPCEnum to resolve the CLSID. Entering a known CLSID lets the server check proceed even if OPCEnum fails.

If a check was skipped, read the explanation in that row. Observed port numbers apply to the current attempt. These checks cover the direction from this PC to the target. Use **Connection** to verify actual OPC access.

Local targets also show local TCP/UDP listeners, firewall status for each active network and counts of enabled inbound rules matching the port. DComEasy does not read remote firewall settings.

Saving firewall rules requires Pro or Enterprise. On the PC running the OPC service, open **Network → Local firewall** and select the **Local IP** clients will connect to. The host field above is for checks only. Click **Add rule** and enter one trusted client IPv4 address, range or CIDR subnet per row.

- **OPC clients** allows TCP 135 and Windows dynamic RPC ports without listing individual ports. The specified clients may also reach other RPC services on this PC.
- **Custom ports** lets you choose TCP or UDP and enter one port or a range such as `5000-5010` or `5000/5010`.

**Remove** marks a saved rule for deletion. Use **Cancel add** or **Undo removal** before saving. Click **Save changes** and confirm. DComEasy applies and verifies the inbound changes for the selected local IP, active network profiles and current tab. It leaves legacy rules with unrestricted sources and rules created by other applications untouched.

**Saved** confirms the stored rule. The service must be listening and block rules or domain policy may still prevent access. Repeat the network and connection checks from the client.

## Import and export encrypted configuration templates

Pro and Enterprise can export a **Configuration** draft to an encrypted `.dc` file. It contains the username, password, default authentication level, enabled protocols in priority order, DCOM permissions and selected environment repairs. You can export before validation or application.

**Templates are independent of IP addresses.** They exclude source and target addresses, network adapters, firewall rules, hostnames, ports, ProgID, CLSID and connection history. The protocol identifier `ncacn_ip_tcp` selects TCP/IP. Import leaves the addresses in connection tests and network checks unchanged.

1. On the source computer, open **Configuration → Templates**. Select **Export** and save the `.dc` file. No additional password is required.
2. On the target computer, open **Configuration → Templates**, choose **Import** and select the file. DComEasy validates the file and settings, fills the draft and opens **Changes**. Import does not apply the draft.
3. Run **Diagnostics** on the target computer before or after import. Current protocol status and existing permissions reflect that computer. Review the protocol order and permissions from the template. Only selected repairs that apply to the target are checked. Compatible older templates with a single repair switch select all available repairs when that switch is on.
4. Review the username and password and select **Preview changes**. If the local account is missing, DComEasy asks whether to create it. Once created, the account remains even if you cancel or configuration fails.
5. Review the preview and select **Apply**. If a step fails, DComEasy attempts to roll back reversible changes. The result lists execution and rollback details and identifies irreversible steps such as component installation.

DComEasy encrypts each `.dc` file and verifies its integrity automatically. A damaged or modified file is rejected, and no separate password is required. The template still contains sensitive credentials that can be used to create or configure a local account, so store and transfer it only through trusted channels.

## Export diagnostic reports

After diagnosis, click **Export report** at the top right of **Diagnostics**.

1. Choose a format. PDF is selected by default. Free exports a watermarked PDF. Pro and Enterprise can export a watermark-free PDF or HTML.
2. Choose a destination and filename. Replacing an existing file requires confirmation.
3. A brief notification appears at the top of the page after export, and the saved path is recorded in the operation log. The report is not opened automatically.

The report opens with the latest local diagnosis and counts by status. For items needing attention, the suggested actions identify **Configuration → Environment repairs**, list principals and missing permissions to review, or describe manual checks. Exporting a report makes no changes.

The details include the inspection time, computer, application version, running user, basic settings, DCOM role permissions and default protocols. Reference material appears in an appendix and is excluded from the counts. Remote connection results, passwords, raw logs and unapplied changes are excluded.

PDF reports use landscape A4 pages with selectable, copyable text, an embedded Chinese font, and repeated table headers across page breaks. HTML reports are self-contained files. Both formats use the interface language at export time. Export is unavailable before diagnosis completes or while another operation is running.

## Logs and backups

| Content | Location |
| --- | --- |
| Operation logs and detailed MSI logs | `%ProgramData%\DComEasy\Logs` |
| Binary backups, restore targets, and SHA-256 information | `%ProgramData%\DComEasy\Backups` |

The **Connection log** area at the bottom of **Connection** shows copyable connection-related information. **Clear log** clears the displayed content. The current interface does not show the former bottom-right toggle for the shared operation-log panel. Log files remain available in the directory above.

Before applying configuration, the application checks that the log directory is writable. A logging failure after a configuration write is reported separately; it does not misrepresent completed changes as unapplied.

When closing the window, you can choose to minimize or exit and remember that choice. There is no separate close-behavior setting in the sidebar.

## Release files and licensing

The installed program directory contains `DComEasy.exe`, `DComEasy.OpcRuntime.*.msi`, OPC Automation DLLs, and runtime dependencies. Launch the installed version from the Start menu; do not move or copy only its EXE. Uninstalling DComEasy keeps activation and user data by default. If you clear the option to keep that data, you will need a valid code within its first-activation period to activate again after reinstalling. Separately installed OPC Core Components remain in place.

The client always enforces offline licensing. An unactivated installation uses the Free edition; activation codes enable the features assigned to Pro or Enterprise. Deployment sites do not need internet access, and the License page shows the edition, license ID, and usage period.

Product license files are `LICENSE.txt` and `LICENSE.en.txt` in the release root. Third-party notices are in `notices`, including `notices/opc-core-components.md` for OPC Core Components.

Full product license in this repository: [English](licensing/LICENSE.en.txt) · [中文](../LICENSE).

When a ProgID is supplied, remote OPCEnum resolves the actual CLSID before direct OPC DA activation. An explicit CLSID connects directly. Connection and node operations no longer use the legacy OPC Automation wrapper.
