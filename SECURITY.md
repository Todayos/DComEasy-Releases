# DComEasy Security Policy

[English](#english) · [简体中文](#简体中文) · [日本語](#日本語)

## English

### Report a security issue privately

Email [wangzd1618@gmail.com](mailto:wangzd1618@gmail.com) with the subject `[DComEasy Security]` and a short description. Please keep suspected vulnerabilities, unexpected outbound connections, and unapproved changes to system settings out of public issues. You can report a concern before installing DComEasy.

We welcome reports about the official installer, application, and bundled components. The checks below apply to **2.1.2**. If you use an older build, include its exact version.

- Include the DComEasy and Windows versions, the affected feature, and whether the PC was the OPC client or server.
- Describe what you did, what you expected, what happened, and the potential impact. If the installer is involved, include its download source and SHA-256.
- Use test data. Remove account names, hostnames, IP addresses, and production values from any excerpts. Never send passwords, activation codes, `.dc` templates, or unredacted logs, reports, or screenshots.

For ordinary support questions and feature requests, use [GitHub Issues](https://github.com/Todayos/DComEasy-Releases/issues).

### Check the installer and offline operation

1. Obtain the [official 2.1.2 installer](https://github.com/Todayos/DComEasy-Releases/releases/tag/v2.1.2) and the [published SHA-256](RELEASE_NOTES-v2.1.2.en.md). On the test PC, open PowerShell in the installer folder and run `Get-FileHash .\DComEasy-Setup-v2.1.2.exe -Algorithm SHA256`. If the values differ, do not run the file. The installer is unsigned. The checksum verifies file integrity against the published value and cannot establish publisher identity by itself.
2. Use an isolated test network with no internet access. Keep the OPC server reachable from the client. Install the full package, then run **Diagnostics → Start diagnosis**. The Free edition needs no activation. If you have a valid Pro or Enterprise code, you can activate it offline.
3. Use a test account to connect to the OPC server and read a tag you have permission to access. Check its value and quality. If you monitor traffic, record which operation you started, the time, the process, and the destination. Remote OPC operations require traffic between the two machines.

The README contains the developer’s own statement. These checks cover file integrity and observed offline behavior. They do not constitute an independent security audit.

## 简体中文

### 私下报告安全问题

如发现疑似漏洞、异常外联或未经确认的系统配置变更，请发邮件至 [wangzd1618@gmail.com](mailto:wangzd1618@gmail.com)，主题以 `[DComEasy Security]` 开头，简述问题。请勿在公开 Issue 中披露细节。即使尚未安装 DComEasy，也可以通过邮件报告。

欢迎反馈官方安装包、客户端及随附组件的安全问题。下方核验步骤适用于 **2.1.2**。如使用旧版，请注明具体版本。

- 写明 DComEasy 版本、Windows 版本、涉及的功能，以及出现问题的电脑是 OPC 客户端还是服务端。
- 简述操作步骤、预期结果、实际现象及潜在影响。涉及安装包时，请附下载来源和 SHA-256。
- 请使用测试数据，隐去账号、主机名、IP 地址和生产数据。请勿发送密码、激活码、`.dc` 配置模板或未经脱敏的日志、报告和截图。

一般使用问题与功能建议可提交到 [GitHub Issues](https://github.com/Todayos/DComEasy-Releases/issues)。

### 核验安装包和离线运行

1. 获取 [2.1.2 官方安装包](https://github.com/Todayos/DComEasy-Releases/releases/tag/v2.1.2)和[发布的 SHA-256](RELEASE_NOTES-v2.1.2.en.md)。在测试电脑的安装包目录打开 PowerShell，运行 `Get-FileHash .\DComEasy-Setup-v2.1.2.exe -Algorithm SHA256`。如结果不一致，请勿运行该文件。此版本安装包未使用 Windows 代码签名。哈希值用于核对文件完整性，无法单独验证发布者身份。
2. 在不接入互联网的隔离测试网中，保留客户端到 OPC 服务器的通信。安装完整软件包，打开「配置诊断」，点击「开始诊断」。免费版无需激活。持有有效 Pro 或企业版激活码时，可在本机离线激活。
3. 使用测试账户连接 OPC 服务器，读取一个有权访问的点位，核对数值和质量码。如需观察网络通信，建议一并记录发起的操作、时间、进程和目标地址。远程 OPC 操作会在两台电脑之间产生通信。

README 中的安全声明由开发者提供。上述步骤仅核验文件完整性和测试期间的离线运行情况，不能替代独立安全审计。

## 日本語

### セキュリティ上の問題を非公開で報告する

脆弱性の疑い、意図しない外部通信、承認していないシステム設定の変更を見つけた場合は、[wangzd1618@gmail.com](mailto:wangzd1618@gmail.com) までメールでご連絡ください。件名の先頭に `[DComEasy Security]` を付け、問題の概要を記載してください。公開 Issue に詳細を投稿しないでください。インストール前でも報告できます。

公式インストーラー、アプリケーション、同梱コンポーネントに関する報告を受け付けています。以下の確認手順は **2.1.2** を対象としています。旧バージョンをお使いの場合は、該当するバージョン番号を明記してください。

- DComEasy と Windows のバージョン、対象機能、問題が発生した PC の役割（OPC クライアントまたはサーバー）を記載してください。
- 操作手順、期待した結果、実際の現象、想定される影響をお知らせください。インストーラーに関する問題は、入手先と SHA-256 も添えてください。
- テストデータを使用し、アカウント名、ホスト名、IP アドレス、実際の生産データは伏せてください。パスワード、アクティベーションコード、`.dc` テンプレート、機密情報を含むログ、レポート、スクリーンショットは送信しないでください。

一般的な質問や機能の提案には [GitHub Issues](https://github.com/Todayos/DComEasy-Releases/issues) をご利用ください。

### インストーラーとオフライン動作を確認する

1. [2.1.2 の公式インストーラー](https://github.com/Todayos/DComEasy-Releases/releases/tag/v2.1.2)と[公開されている SHA-256](RELEASE_NOTES-v2.1.2.en.md) を入手します。テスト用 PC でインストーラーのあるフォルダーを開き、PowerShell で `Get-FileHash .\DComEasy-Setup-v2.1.2.exe -Algorithm SHA256` を実行します。値が一致しない場合はインストーラーを実行しないでください。このバージョンのインストーラーには Windows のコード署名が付いていません。ハッシュ値はファイルの整合性の確認に使えますが、発行元の身元までは確認できません。
2. インターネットから隔離したテスト用 LAN で、クライアントから OPC サーバーに接続できる状態にします。必要なランタイムを同梱したインストーラーでセットアップし、英語画面で **Diagnostics → Start diagnosis** を選択します。Free 版は認証不要です。Pro 版と Enterprise 版は有効なコードがあればオフラインで認証できます。
3. テスト用アカウントで OPC サーバーに接続し、読み取り権限のあるタグの値と品質コードを確認します。通信を監視する場合は、実行した操作、時刻、プロセス、接続先を記録してください。リモート OPC 操作では 2 台の PC 間で通信が発生します。

README のセキュリティに関する声明は開発者によるものです。上記の手順で確認できるのは、ファイルの整合性とテスト中のオフライン動作です。独立した第三者によるセキュリティ監査に代わるものではありません。
