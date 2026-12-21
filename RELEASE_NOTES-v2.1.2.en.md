# DComEasy v2.1.2

## What's changed

- **OPC DA diagnostics** now show five separate checks for the core component version, 32-bit discovery interface registration, server discovery service, Graybox and OPC Foundation. If a file cannot be read, the other interface still shows its own result.
- **Backup recovery** now restores a verified copy of the original file after local activation. If an exclusive lock prevents replacement, close the application holding the file and retry.
- **English and Chinese** diagnostics clarify what could not be verified and how to proceed. Monitoring exports use localized labels. Contact Developer now includes a clickable GitHub link.
- Existing configuration templates retain their repair selections. Importing a template loads a draft for review.

## Installation

Close DComEasy and run `DComEasy-Setup-v2.1.2.exe` as administrator. Use the existing installation folder for an in-place upgrade. The offline installer includes the .NET runtime.

[Official website](https://lifangti.chat/dcomeasy/) · [中文官网](https://lifangti.chat/dcomeasy/zh.html) · [Previous release v2.1.1](https://github.com/Todayos/DComEasy-Releases/releases/tag/v2.1.1)

**Known issue** Some same-PC tests may still report `0x800703FA` during browsing or reconnection. See the [troubleshooting guide](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.2/docs/known-issues/opc-da-local-0x800703fa.en.md).

## Installer checksum (SHA-256)

The installer is unsigned. Compare its SHA-256 digest with the value below before running it.

```text
ac514225c5694c7f33cd93afd1fa6807bc73bc3cf241ba181da35d46d276bb31  DComEasy-Setup-v2.1.2.exe
```
