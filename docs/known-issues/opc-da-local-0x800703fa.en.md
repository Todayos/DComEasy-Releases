# Matrikon on the same PC returns `0x800703FA` when browsing or reconnecting

[User guide](../usage.en.md) · [简体中文](opc-da-local-0x800703fa.md) | English

**Reproduced in a DComEasy 2.1.1 test build. The cause is under investigation.** DComEasy and MatrikonOPC Simulation Server 1.5.0.0 were running on the same Windows PC. The connection test succeeded, but the node tree failed to load. Repeating the test with the same settings can also fail.

## Why can the connection succeed while the tree stays empty?

DComEasy checks the server status first. On success, it starts a separate process to browse nodes. Each process requests an OPC object. The server process can keep running throughout. One test produced the following sequence.

| Operation | Logged `nodeOperation` | Observed result |
| --- | --- | --- |
| Initial connection | `None` | `IOPCServer::GetStatus` succeeded |
| Automatic root browse | `Browse` | CLSID resolved. `DcomActivation` returned `0x800703FA` |
| Retry with the same settings | `None` | `DcomActivation` returned `0x800703FA` again |

Connection history records only connection tests. Check the operation log for the same time period to see whether the automatic browse failed.

## How to reproduce and check the logs

1. In an isolated test environment, use the same local Windows account for the Matrikon instance and the OPC test credentials. Launch the DComEasy window under a separate administrator account.
2. On the **Connection** page, enter host `127.0.0.1`, check port `135` and ProgID `Matrikon.OPC.Simulation.1`. Leave CLSID empty.
3. Select **Test** and wait for the node tree to load. Leave the server running and repeat the test without changing the inputs. You should be able to connect repeatedly, browse the tree and read accessible items.
4. In `%ProgramData%\DComEasy\Logs`, open `dcomeasy-YYYYMMDD.jsonl` for the relevant UTC date. Locate consecutive `probe.completed` events and compare `nodeOperation`, `success`, `stage` and `code`.

## What we know

- **Error meaning** `0x800703FA` maps to [Windows error 1018 (ERROR_KEY_DELETED)](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--1000-1299-). An operation accessed a registry key marked for deletion. The code alone cannot identify the key or the process involved. It does not establish that a user account was deleted.
- **Same-PC comparison** After a restart of the affected simulator instance, the first connection succeeded but the automatic browse still failed. A separate instance under another account on the same PC allowed browsing and reading four items. Both the account and the instance differed, so the effect of the account alone remains unknown.
- **Under investigation** When a probe exits, Windows may load or unload the user’s registry hive in a way that affects Matrikon running under that same account. The logs do not establish this link.
- **Scope** Earlier tests on separate PCs succeeded. We have yet to compare 2.0.4 and 2.1.1 under identical conditions or confirm the same behavior with other OPC DA servers.

## What to do next

Keep the results of all three operations. If possible, run the same Matrikon version on a second Windows PC or a separate Windows VM and test the same items. Using the original PC’s LAN address still tests the same machine. This comparison helps narrow down the cause. There is no verified general fix yet.

Avoid deleting accounts, removing user profiles or changing DCOM permissions based on this code alone. Restarting the server can interrupt data collection for other clients.

When [reporting the issue](https://github.com/Todayos/DComEasy-Releases/issues/new?template=bug_report.yml), include the DComEasy, Windows and server versions, whether both sides shared a PC and an account, how the server started and the result of each operation. Share only relevant log excerpts with account names, host names, actual IP addresses, item names and credentials removed.
