# DComEasy FAQ

[Home](../README.md) · [Client and server setup](client-server.en.md) · [User guide](usage.en.md) · [简体中文](faq.md)

**Client A** requests data. **Server B** runs the OPC DA server. Find the symptom below and check which PC needs attention before changing settings.

[Accounts and configuration](#accounts-and-configuration) · [Network and firewall](#network-and-firewall) · [Connecting and reading tags](#connecting-and-reading-tags) · [Templates and reports](#templates-and-reports)

## Accounts and configuration

### Q　Why has the password expired if the account never expires?

**A**　Windows tracks account and password expiration separately. DComEasy sets passwords for newly created local OPC users to never expire. Upgrading preserves existing account settings. Windows may also require a password change at the next sign-in.

**Example**　A new account passes validation on the same PC where an older account reports an expired password.

**Check and retry**　On the affected PC, open **Diagnostics → Quick help → Common issues and solutions**. Follow the account checks. If policy requires password changes, update the password and the programs using it. Recreating the account under the same name gives it a different SID.

### Q　Why did the repair script leave the account unchanged?

**A**　The message “仅检查，未修改” means the script only inspected the account. Applying a repair requires `-Apply`.

**Example**　After you enter the username, the script lists the expiration date and ends with the check-only message.

**Check and retry**　Use this repair only for an older account created by DComEasy and where local policy permits non-expiring passwords. In Quick help, select **Open install folder**. Press **Alt + D**, type `powershell` and press **Enter**. In DComEasy select **Copy repair command**. In PowerShell press **Ctrl + V**, then **Enter**. Follow the prompts. After “已修复并复查” (repaired and verified), click the status icon beside the credentials in **Configuration**. Contact an administrator if the creation marker is missing or Windows requires a password change. [Detailed instructions](usage.en.md#faq)

### Q　Why is access denied when local checks pass and permissions show as saved?

**A**　The saved status applies to the PC where you made the change. B also checks the connecting identity, machine restrictions and application permissions. Running DComEasy as administrator on A cannot grant the test account access on B.

**Example**　The user passes validation on A. B allows remote access, yet remote activation fails.

**Check and retry**　Check the failed stage on A. On B, review the identity, remote access, remote launch, remote activation and application-specific settings for OPCEnum or the vendor server. Press **Win + R**, enter `eventvwr.msc`, press **Enter** and check **Windows Logs → System** at the test time. Grant only the missing, approved permissions and retest from A. [Microsoft guidance on launch permissions](https://learn.microsoft.com/en-us/windows/win32/com/defaultlaunchpermission)

### Q　Why are some environment issues still present after applying configuration?

**A**　Environment repairs lists options based on local diagnostics. Manual steps, unselected repairs and problems on the other PC require separate attention.

**Example**　A’s automation component has been repaired, but OPCEnum on B is still stopped.

**Check and retry**　On the affected PC, run **Diagnostics → Start diagnosis**. Open the blue recommendation or select the relevant item under **Configuration → Environment repairs**. Preview and confirm the change, run diagnostics again and retest from A.

## Network and firewall

### Q　Does a Ping timeout mean OPC is unavailable? Does a local test prove remote access?

**A**　Ping, TCP 135, RPC and reading a tag test different parts of the connection. A local check covers only that PC.

**Example**　Ping gets no reply, yet TCP 135 and RPC pass and a tag returns a value.

**Check and retry**　On A, open **Network**, enter B’s address, keep port `135` and click **Check**. Inspect the RPC result, then read a known readable tag on **Connection**. B can receive the basic checks without installing DComEasy.

### Q　Why does TCP 135 pass while the connection times out or reports `0x800706BA`?

**A**　TCP 135 reaches the RPC endpoint mapper. Subsequent calls may use dynamic ports. The error alone cannot identify which service or network policy caused the failure.

**Example**　The initial RPC check passes. Server lookup stops at OPCEnum, and the OPCEnum dynamic port check times out.

**Check and retry**　Validate the OPC user on A. In **Network**, enter B’s address and the server ProgID or CLSID, then check again. Review the separate OPCEnum and OPC server rows. Read the explanation for any skipped test. For a timeout, check the affected service, inbound rules on B and the network path. Retry on **Connection**. [RPC port guidance](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure)

### Q　Do I need to add each dynamic port or disable the firewall?

**A**　No. OPC client rules cover TCP 135 and dynamic RPC ports for specified sources. Limit the sources because these rules may also allow access to other RPC services.

**Example**　After a service restart on B, a previously observed port changes. A rule tied to that single port no longer matches.

**Check and retry**　If an inbound rule is required, open **Network → Local firewall → OPC clients** on B. Select B’s local IP, add the trusted client source and save. Repeat the network check and read a tag from A. Saving rules requires Pro or Enterprise. [Step-by-step instructions](client-server.en.md#allow-specific-clients-on-b)

### Q　Why does the server remain unreachable after I save a firewall rule on the client?

**A**　Local firewall affects only the PC where you save the rule. The target host above selects the destination of the check. With multiple adapters, choose the address used for the connection.

**Example**　A needs access to B, but someone entered B as a source on A or selected an unrelated virtual adapter on B.

**Check and retry**　On B, select B’s service address and enter A as the source. Add another row for client C if needed. Save and test from each client. Use **Remove → Save changes** to withdraw a saved rule. **Cancel add** discards an unsaved new row.

### Q　How do I tell whether a rule was saved after a generic invocation error?

**A**　A generic exception hides the underlying error. A pending row does not confirm that a rule was applied.

**Example**　An earlier test build showed the same invocation error when saving a rule on either PC.

**Check and retry**　Use the official release and reopen **Network → Local firewall** on the PC receiving connections. Select the correct local IP and tab. Look for the source before adding it again. Save if necessary and review the status after the rules are read back. If it fails again, keep the sanitized error and reproduction steps.

## Connecting and reading tags

### Q　Why does another application open when I click Test?

**A**　Windows may start an OPC DA server on demand. The vendor’s program controls its window and how long it stays open.

**Example**　A simulator opens for a test, exits when the connection is released and opens again on the next test.

**Check and retry**　Verify the host, ProgID and CLSID. For continuous operation, use the vendor’s supported startup mode on B, load the configuration and run two consecutive tests. Clear the old CLSID when changing servers.

### Q　Can I test a known server if the discovery list is empty?

**A**　Yes. The magnifier starts discovery. The drop-down shows existing results. A ProgID alone may still require OPCEnum to resolve it.

**Example**　The list is empty, but the vendor supplied an exact CLSID.

**Check and retry**　Click the magnifier, then open the list. You can also test directly with the confirmed CLSID, which takes precedence over ProgID. If direct activation works but discovery fails, check OPCEnum on B. Record the two results separately.

### Q　Where should I look if the test times out without an error code?

**A**　The remote call may still be waiting for a reply when the test stops. Check the last stage, completed checks and elapsed time.

**Example**　User validation finished, but the test stopped while connecting to the OPC server. It received no error code.

**Check and retry**　Review the current result or reopen it in connection history. A test waits up to 30 seconds. **Cancel test** and **Cancel check** stop the connection and network operations independently. Configuration has a 60-second limit excluding confirmation time. Wait for any installation or rollback to finish, then rerun diagnostics.

### Q　Why does the first local test succeed but browsing or reconnecting reports `0x800703FA`?

**A**　The first test read the server status successfully. Browsing makes a separate call. The cause of this same-PC issue is still under investigation.

**Example**　The server process stays open. The first connection succeeds, but loading the tree and testing again fail.

**Check and retry**　Record the first test, browsing and retry separately. If possible, compare with a server on a second PC or a separate Windows VM. Keep the account and user profile intact. [Known issue and diagnostic steps](known-issues/opc-da-local-0x800703fa.en.md)

### Q　Why is the monitoring list empty or a single tag unreadable after a successful connection?

**A**　Browsing does not read every tag automatically. An incorrect ItemID, a write-only tag or a missing read permission may affect a single tag.

**Example**　A readable tag returns a value while a write-only tag fails on every sample.

**Check and retry**　Right-click a known readable tag and choose **Add to monitoring**. Right-click it in the list and choose **Read once**. Check the value, quality, server timestamp and read error. For isolated failures, confirm the full ItemID and read access.

## Templates and reports

### Q　Does importing a configuration template transfer another PC’s IP or firewall rules?

**A**　No. A `.dc` file fills the Configuration draft. The TCP/IP protocol name in a template does not identify any host.

**Example**　After importing a template from A on B, B keeps its existing connection target. The available repairs may differ because the PCs have different components.

**Check and retry**　Run diagnostics on B. Review the proposed changes, protocol order and permissions before applying. Set connection targets and allowed sources on their own pages. Templates contain credentials. Keep them out of issue reports.

### Q　Why do trend times differ from server timestamps and why do the CSV row counts differ?

**A**　Trends and the sample table align readings by client sampling time. Each tag has its own server timestamp. The table uses one row per round. The event CSV stores one record per tag per round.

**Example**　For the same 13 complete rounds and 3 tags, the table has 13 rows and the event CSV has 39 records, excluding headers. The PDF summary shows up to three rounds on each side of the trigger plus the trigger round.

**Check and retry**　Hover over the trend to inspect each tag’s timestamp and quality code. Match event records by sample round and ItemID. Check for missing data, read errors or bad quality before treating any blank as zero.

---

**Before reporting a problem**　Include the version, one-PC or two-PC setup, failed stage, error code and sanitized steps. Replace addresses, hostnames, accounts and tag names with roles. Omit passwords, templates and raw logs.
