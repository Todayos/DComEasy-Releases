# DComEasy v2.1.1

## Highlights

- **Diagnostics and repairs**　Open a recommendation to see the steps. Select environment repairs in Configuration and preview the changes before applying them. Progress shows the current stage and elapsed time. The 60-second limit excludes time spent awaiting confirmation.
- **Connection tests**　Cancel a test at any time or wait up to 30 seconds. Browse nodes and read tags after success. On failure, review the stage, available errors and suggested steps in place. Full records remain in connection history.
- **Network checks**　Check TCP 135 and RPC separately. After validating the OPC user and identifying the target server, check the dynamic ports used by OPCEnum and the OPC server. Network checks and connection tests can be cancelled independently.
- **Local firewall**　Manage inbound rules for a selected local address and trusted OPC client sources. Rules match dynamic RPC ports automatically. Multiple sources, IPv4 ranges, CIDR subnets and custom TCP or UDP port ranges are supported.
- **Monitoring and exports**　Trend details include client sampling time, each tag’s server timestamp and quality code. Sample tables and PDF summaries show one row per round and one column per tag. Event CSVs retain one record per tag per round. Reports and headers support Chinese and English.
- **Reports and templates**　Diagnostic PDF and HTML reports include conclusions and repair guidance. Importing an encrypted `.dc` template fills a draft and leaves connection targets and firewall rules unchanged.

[Client and server setup](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/client-server.en.md) · [FAQ with examples](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/faq.en.md) · [User guide](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/usage.en.md)

## Upgrade

Close DComEasy and run `DComEasy-Setup-v2.1.1.exe` as administrator. Keep the existing folder to upgrade in place. Activation, logs and connection history are preserved. The offline installer includes the required .NET runtime.

**Known issue**　In some same-PC tests, browsing or reconnecting after a successful first test may return `0x800703FA`. The cause is still under investigation. [Reproduction conditions and troubleshooting](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/known-issues/opc-da-local-0x800703fa.en.md)

## Installer checksum (SHA-256)

`DComEasy-Setup-v2.1.1.exe`

```text
f81f90c209a447433e555eabf6580c0917929ae3eb626bf8f9a5fd010b32cc06
```
