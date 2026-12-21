# DComEasy

![DComEasy — Windows OPC DA / DCOM configuration and diagnostics](assets/banner-en.svg)

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://lifangti.chat/dcomeasy/"><strong>DComEasy official website</strong></a>
  · <a href="https://lifangti.chat/dcomeasy/download/windows">Official download</a>
  · <a href="https://github.com/Todayos/DComEasy-Releases/releases/download/v2.1.2/DComEasy-Setup-v2.1.2.exe"><strong>GitHub download · v2.1.2</strong></a>
  · <a href="RELEASE_NOTES-v2.1.2.en.md">Release notes</a>
  <br>
  <a href="docs/usage.en.md">User guide</a>
  · <a href="docs/client-server.en.md">Client and server setup</a>
  · <a href="docs/faq.en.md">FAQ</a>
  · <a href="https://github.com/Todayos/DComEasy-Releases/issues">Issue tracker</a>
</p>

DComEasy is a Windows OPC DA / DCOM configuration and diagnostic tool for industrial deployment, commissioning, and maintenance. It brings environment diagnostics, DCOM permission configuration, OPC DA connection testing, point monitoring, network checks, and diagnostic reports into one interface.

**Using two PCs?** Enter the server’s IP on the client to test the connection and read tags. Check the OPC service, DCOM permissions and inbound rules on the server. [See which address to use on each PC](docs/client-server.en.md).

> [!IMPORTANT]
> DComEasy is proprietary software. This repository hosts official releases, user documentation, and issue tracking. It does not contain the product source code. By downloading or using the software, you agree to the license terms included with the release package.

## Security, privacy, and offline use

> **Developer statement for DComEasy 2.1.2**
>
> We have not added any backdoors or hidden administrator accounts to DComEasy. The application gives us no way to control your PC remotely. The application contains no advertising, user tracking, or telemetry. It does not automatically send us OPC credentials, device information, system settings, logs, or collected data.

| Question | Answer |
| --- | --- |
| Can I use DComEasy without internet access? | Yes. The full installer includes the required runtime. Installation, license checks, and all local features work offline. The Free edition needs no activation. Pro and Enterprise validate activation codes on the PC. |
| When does the client use the network? | Checking a remote host, discovering remote OPC servers, testing a remote connection, and monitoring remote tags require access to the target device. You can run all of these checks on a LAN isolated from the internet. |
| Why does DComEasy need administrator privileges? | Installation and the main application require elevation. DComEasy reads protected system settings and asks for confirmation before applying repairs, changing DCOM permissions, or saving local firewall rules. **Start diagnosis** leaves those settings unchanged. |
| Where is the OPC password stored? | DComEasy saves validated credentials in Windows Credential Manager on this PC. To remove them, select **Configuration → Manage user → Clear credentials**. Connection history excludes passwords. |
| What data should I protect? | DComEasy stores license status, connection history, and logs locally and exports reports to the location you select. Encrypted `.dc` templates contain usernames and passwords. Keep these files private and redact sensitive details from logs, reports, and screenshots before sharing. |

To check offline operation, keep the client and OPC server on an isolated test LAN without internet access and read a tag you know the client can access. [See the verification steps and how to report a security concern](SECURITY.md#english).

## See it in action

Follow a local diagnosis and repair, check RPC connectivity, test an OPC DA connection, then explore trends and the sample table. The demo uses example data.

<p align="center">
  <img src="assets/quick-start-en-US.gif" alt="DComEasy diagnostics, network checks, connection testing and sample table" width="960">
</p>

## Features

- <img src="assets/icon-diagnosis.svg" width="20" height="20" alt=""> **Diagnostics** Review the current account, basic settings, DCOM permissions and OPC components. Select a blue recommendation for step-by-step instructions.
- <img src="assets/icon-users.svg" width="20" height="20" alt=""> **User management** Validate OPC credentials, create or remove managed local accounts and clear saved credentials. Existing passwords stay unchanged.
- <img src="assets/icon-components.svg" width="20" height="20" alt=""> **Environment repairs** Select the fixes offered by the local diagnosis, such as repairing OPC components, starting OPCEnum, restoring the default protocol or registering automation DLLs.
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **Configuration** Adjust authentication, protocol priority and permissions. Preview the changes before applying them and follow the current step and elapsed time.
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **Configuration templates** Pro and Enterprise can save settings and credentials in an encrypted `.dc` file. Import fills a draft and leaves IP addresses and firewall rules unchanged.
- <img src="assets/icon-connection.svg" width="20" height="20" alt=""> **Connection testing** Discover OPC DA servers or enter a ProgID or CLSID. Cancel a running test at any time. Browse nodes on success or see the cause, available error codes and next steps on failure.
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **Connection history** Review successful, failed, timed-out and cancelled tests. Reuse connection parameters or delete an entry. History excludes passwords.
- <img src="assets/icon-connection.svg" width="20" height="20" alt=""> **Nodes and live values** Search by full ItemID, read once or refresh several tags together. Inspect values, quality and server timestamps. Refreshing nodes preserves the watch list.
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **Monitoring** Compare client sampling times, server timestamps and quality codes on live trends. Copy or export the sample table with one row per round and one column per tag. Triggered events include a PDF and a full CSV.
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **Network checks** Test Ping, TCP 135 and RPC separately. After validating the OPC user and specifying the server, check the current dynamic ports for OPCEnum and the OPC server. Cancel a check independently.
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **Local firewall** Scope inbound rules to a local IP and client IPv4 addresses, ranges or CIDR blocks. OPC rules follow dynamic RPC ports. Custom rules support single TCP or UDP ports and ranges.
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **Diagnostic reports** Export the local conclusion, status counts, recommended repairs and detailed findings. Free includes a watermarked PDF. Pro and Enterprise offer a watermark-free PDF or a standalone HTML file.
- <img src="assets/icon-language.svg" width="20" height="20" alt=""> **Interface languages** Switch between English and Simplified Chinese in the sidebar. Reports and CSV headers follow the interface language.

## Offline licensing

The client always uses offline licensing and does not require a website or an internet connection at the deployment site. Licensing is mandatory in every official release. An unactivated installation runs as the Free edition; a valid activation code enables the features assigned to Pro or Enterprise.

| Edition | Activation | Current feature scope |
|---|---|---|
| Free | No activation required | Diagnostics, user validation, change previews, OPC DA discovery, basic connection tests and browsing, single reads, network checks, history and logs. PDF reports include a Free watermark. |
| Pro | 32-character Pro activation code | All features, with watermark-free PDF and HTML reports |
| Enterprise | 32-character Enterprise activation code | Currently the same as Pro, but backed by a separate entitlement set for future differentiation |

Each 32-character code records the edition, a unique license ID, a digest of the application details, and the license dates. The first-activation deadline applies to new devices. Once activated, a device follows the license expiry date. Permanent licenses have no usage expiry date.

### Complimentary Pro activation codes

Choose any one of the three free Pro codes below. You can activate and use it through **2027-02-28**, inclusive, in the device’s local time. All three codes expire at midnight as March 1 begins. Free features remain available.

Copy the **32-character activation code** from the right column. On the **License** page, paste it into any box. Check that all eight boxes contain four characters each, then select **Activate**. Hyphens separate the groups on screen. You can paste a code with or without them.

| License ID | Activation code |
|---|---|
| PRO-0000001572 | `4453E2HQ0000C92KNHW375HGE65N6877` |
| PRO-0000001573 | `4453E2HQ0000C9AKNHW375MEBMQW8TK7` |
| PRO-0000001574 | `4453E2HQ0000C9JKNHW375H823SY3KHR` |

## Requirements

- Supports 64-bit Windows. DComEasy runs as a 32-bit process for compatibility with OPC DA and related COM components.
- Administrator privileges to install and run DComEasy.
- The complete offline installer, which includes the required .NET runtime.
- A reachable OPC DA server and valid OPC user credentials for connection testing.

## Download and installation

1. Download [DComEasy-Setup-v2.1.2.exe](https://github.com/Todayos/DComEasy-Releases/releases/download/v2.1.2/DComEasy-Setup-v2.1.2.exe) and compare its SHA-256 with the [release page](https://github.com/Todayos/DComEasy-Releases/releases/tag/v2.1.2).
2. Run the installer as an administrator.
3. Start DComEasy from the Start menu and run it with administrator privileges when prompted.

To install a newer release, close DComEasy and run the newer installer as an administrator without uninstalling first. The directory page defaults to the current installation; keep it for an in-place upgrade or choose another empty directory. License state, logs, connection history, and user-owned files are preserved.

Use installers published through this repository's GitHub Releases. Do not download installers from unknown sources or copy only the application executable from an installation directory.

The 2.1.2 installer is unsigned. Use the SHA-256 in the [release notes](RELEASE_NOTES-v2.1.2.en.md) to check file integrity. The hash alone cannot verify the publisher’s identity.

Open PowerShell in the download folder and run `Get-FileHash .\DComEasy-Setup-v2.1.2.exe -Algorithm SHA256`. If the result differs from the release page, do not run the installer.

See the [user guide](docs/usage.en.md) for detailed instructions.

## Feedback

If you suspect a vulnerability, unexpected outbound traffic, or an unapproved configuration change, [report it privately](SECURITY.md#english). Keep the details out of public issues.

[Known issue · `0x800703FA` when browsing or reconnecting to Matrikon on the same PC](docs/known-issues/opc-da-local-0x800703fa.en.md)

Search the [existing issues](https://github.com/Todayos/DComEasy-Releases/issues) before opening a new one. If no matching issue exists, use one of the templates:

- [Report a bug](https://github.com/Todayos/DComEasy-Releases/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/Todayos/DComEasy-Releases/issues/new?template=feature_request.yml)

Include the DComEasy version, Windows version, reproduction steps, expected result, and actual result. Remove account names, host names, IP addresses, and other sensitive information from screenshots and logs. Never submit passwords.

## Copyright and license

Copyright © 2026 Todayos. All rights reserved.

DComEasy is proprietary software. Every official release uses offline licensing. An unactivated installation provides only the Free edition's basic features; Pro and Enterprise features require a valid activation code. Public access to this repository does not grant source modification, resale, or redistribution rights. The license terms included with each release package govern use of the software. Third-party components remain subject to their respective licenses.
