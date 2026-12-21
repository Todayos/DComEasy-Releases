# DComEasy

![DComEasy — Windows OPC DA / DCOM 配置与诊断](assets/banner-zh-CN.svg)

<p align="center">
  <strong>简体中文</strong> · <a href="README.md">English</a> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://lifangti.chat/dcomeasy/zh.html"><strong>DComEasy 官网</strong></a>
  · <a href="https://lifangti.chat/dcomeasy/download/windows">官网下载</a>
  · <a href="https://github.com/Todayos/DComEasy-Releases/releases/download/v2.1.2/DComEasy-Setup-v2.1.2.exe"><strong>GitHub 下载 · v2.1.2</strong></a>
  · <a href="RELEASE_NOTES-v2.1.2.en.md">版本说明（英文）</a>
  <br>
  <a href="docs/usage.md">使用指南</a>
  · <a href="docs/client-server.md">客户端与服务端双机指南</a>
  · <a href="docs/faq.md">常见问题与示例</a>
  · <a href="https://github.com/Todayos/DComEasy-Releases/issues">问题反馈</a>
</p>

DComEasy 是面向工业现场部署、调试和维护的 Windows OPC DA / DCOM 配置与诊断工具。它将环境诊断、DCOM 权限配置、OPC DA 连接测试、点位监控、网络检测和诊断报告集中在一个界面中。

**两台电脑怎么配置？** 在客户端填写服务端 IP，测试连接并读取点位。在服务端维护 OPC 服务、DCOM 权限和入站规则。[查看两端的操作步骤和地址填写方法](docs/client-server.md)。

> [!IMPORTANT]
> DComEasy 是专有软件。本仓库仅用于官方版本发布、用户文档和问题反馈，不包含产品源代码。下载或使用软件即表示你同意发布包中附带的许可条款。

## 安全、隐私与离线使用

> **开发者声明 · DComEasy 2.1.2**
>
> 我们没有在 DComEasy 中设置后门、隐藏管理账户或供开发者远程控制现场电脑的通道。软件不含广告、用户行为追踪或遥测功能，也不会自动向开发者上传 OPC 凭据、设备信息、系统配置、日志或采集数据。

| 常见问题 | 说明 |
| --- | --- |
| 现场电脑不能上互联网，能用吗？ | 可以。完整安装包包含所需运行时，安装、授权验证和所有本地功能均可离线完成。免费版无需激活，Pro 和企业版使用激活码在本机验证。 |
| 什么时候需要网络？ | 检测远程主机、发现远程 OPC 服务器、测试连接和监测远程点位时，客户端需与目标设备通信。这些操作可以在与互联网隔离的局域网内完成。 |
| 为什么需要管理员权限？ | 安装和启动主界面需要管理员权限。程序会读取受限的系统设置，并在你确认后执行环境修复、修改 DCOM 权限或保存本机防火墙规则。单独点击「开始诊断」不会更改这些设置。 |
| OPC 密码保存在哪里？ | 验证成功的凭据保存在本机 Windows 凭据管理器中。可在「执行配置 → 用户管理 → 清除凭据」中移除。连接历史不保存密码。 |
| 哪些数据需要保密？ | 授权状态、连接历史和日志保存在本机，报告导出到你指定的位置。导出的 `.dc` 模板经过加密，但包含用户名和密码，请勿公开分享。分享日志、报告或截图前请先脱敏。 |

在隔离测试网中，可断开互联网连接，保留客户端与 OPC 服务器之间的通信，再用「连接测试」读取一个已知可读的点位。[查看验证步骤与安全反馈方式](SECURITY.md#简体中文)。

## 使用效果

演示从配置诊断和环境修复开始，展示如何检查 RPC 通信、测试连接、浏览节点，再查看实时趋势和采样明细。画面使用示例数据。

<p align="center">
  <img src="assets/quick-start-zh-CN.gif" alt="DComEasy 配置诊断、网络检测、连接测试和采样明细演示" width="960">
</p>

## 核心功能

- <img src="assets/icon-diagnosis.svg" width="20" height="20" alt=""> **配置诊断** 查看基础配置、运行用户、DCOM 权限和 OPC 组件状态。点击异常项旁的蓝色建议可查看操作步骤。
- <img src="assets/icon-users.svg" width="20" height="20" alt=""> **用户管理** 验证 OPC 凭据，创建或删除受管本地账户，清除保存的凭据。已有账户的密码不会被重置。
- <img src="assets/icon-components.svg" width="20" height="20" alt=""> **环境修复** 根据本机诊断结果，逐项选择修复 OPC 组件、启动 OPCEnum、恢复默认协议或注册自动化 DLL。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **执行配置** 调整身份验证级别、协议顺序和权限，预览本次变更后再确认执行。执行时可查看当前阶段和耗时。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **配置模板** Pro 和企业版可将配置草稿和用户凭据加密保存为 `.dc` 文件。导入只回填草稿，IP 地址和防火墙规则保持不变。
- <img src="assets/icon-connection.svg" width="20" height="20" alt=""> **连接测试** 发现 OPC DA 服务器，或输入 ProgID、CLSID。测试可随时取消。成功后直接浏览节点，失败时在当前页查看原因、错误码和建议。
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **连接历史** 可追溯成功、失败、超时和取消的记录，回填连接参数或删除记录。历史中不保存密码。
- <img src="assets/icon-connection.svg" width="20" height="20" alt=""> **节点与监控** 按完整 ItemID 查询，单次读取或批量刷新，查看值、质量和服务器时间戳。刷新节点时保留监控列表。
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **监测任务** 在实时趋势中对照采集时间、服务器时间戳和质量码。采样明细每行一轮、每个点位一列，支持复制和导出 CSV。触发事件自动归档 PDF 和完整 CSV。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **网络检测** 分别检查 Ping、TCP 135 和 RPC。验证 OPC 用户并填写目标服务器后，还可检测 OPCEnum 与 OPC 服务器当前使用的动态端口。检测可单独取消。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **本机防火墙** 按本机 IP 和客户端 IPv4 地址、范围或 CIDR 网段管理入站规则。OPC 规则自动匹配动态 RPC 端口，自定义规则支持 TCP、UDP 端口和端口段。
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **诊断报告** 导出本机诊断结论、状态统计、修复建议和检查明细。免费版提供带水印的 PDF，Pro 和企业版可导出无水印 PDF 或独立 HTML 文件。
- <img src="assets/icon-language.svg" width="20" height="20" alt=""> **双语界面** 可在侧栏切换简体中文与英文。诊断报告、监测报告和 CSV 表头跟随界面语言。

## 离线授权

客户端始终启用离线授权体系，不依赖官网或现场联网。所有正式发布版本都使用该授权体系；未激活时为 Free 基础版，输入有效激活码后按授权类型启用 Pro 或企业版功能。

| 类型 | 激活要求 | 当前功能范围 |
|---|---|---|
| Free | 无需激活 | 本机诊断、用户验证、变更预览、OPC DA 服务器发现、基本连接与浏览、单次读取、网络检测、历史和日志。PDF 带 Free 水印。 |
| Pro | 32 位 Pro 激活码 | 全部功能，PDF／HTML 报告无水印 |
| Enterprise | 32 位企业版激活码 | 当前与 Pro 相同，但使用独立权限集合，便于后续分别调整 |

32 位激活码包含授权类型、唯一授权编号、申请信息摘要和授权期限。首次激活截止日只限制新设备首次激活。已激活设备按使用期限校验，永久授权没有使用到期日。

### 免费 Pro 激活码

从下表任选一个激活码即可免费使用 Pro。首次激活和使用均截至 **2027-02-28**（含当天，按设备本地时间计算）。次日零点起，这三个码失效，Free 基础功能仍可用。

复制右栏的 **32 位激活码**，在 **授权** 页粘贴到任意一格，确认八格已填满后点击 **激活**。每格显示 4 位，`-` 仅用于分组，无需输入。带 `-` 的完整激活码也可直接粘贴。

| 授权编号 | 激活码 |
|---|---|
| PRO-0000001572 | `4453E2HQ0000C92KNHW375HGE65N6877` |
| PRO-0000001573 | `4453E2HQ0000C9AKNHW375MEBMQW8TK7` |
| PRO-0000001574 | `4453E2HQ0000C9JKNHW375H823SY3KHR` |

## 系统要求

- 支持 64 位 Windows；DComEasy 以 32 位进程运行，以兼容 OPC DA 及相关 COM 组件。
- 使用管理员权限安装和运行 DComEasy。
- 使用完整的离线安装包；安装包已包含所需的 .NET 运行时。
- 连接测试需要可访问的 OPC DA 服务器及该环境下有效的 OPC 用户信息。

## 下载与安装

1. 下载 [DComEasy-Setup-v2.1.2.exe](https://github.com/Todayos/DComEasy-Releases/releases/download/v2.1.2/DComEasy-Setup-v2.1.2.exe) 并在[对应版本页](https://github.com/Todayos/DComEasy-Releases/releases/tag/v2.1.2)核对 SHA-256。
2. 以管理员身份运行安装程序。
3. 从开始菜单启动 DComEasy，并按提示以管理员身份运行。

安装新版时无需先卸载旧版。关闭 DComEasy 后，以管理员身份运行新版安装包；目录页默认显示原安装位置，保留该目录即可原地升级，也可选择其他空目录。授权状态、日志、连接历史和用户自有文件会保留。

安装包来自本仓库的 GitHub Releases。请勿从不明来源下载安装包，也不要只复制安装目录中的单个 EXE 文件。

2.1.2 安装包未使用 Windows 代码签名。核对[版本说明](RELEASE_NOTES-v2.1.2.en.md)中的 SHA-256 可检查文件是否与发布记录一致，无法单独验证发布者身份。

在下载目录打开 PowerShell，运行 `Get-FileHash .\DComEasy-Setup-v2.1.2.exe -Algorithm SHA256`。若结果与版本页不一致，请勿运行该文件。

更详细的操作步骤见[使用指南](docs/usage.md)。

## 加入产品技术交流群

扫描下方二维码添加微信，备注「DComEasy」，即可受邀加入 DComEasy 产品技术交流群。

<p align="center">
  <img src="assets/wechat-contact.jpg" alt="添加微信，加入 DComEasy 产品技术交流群" width="320">
</p>

微信号：`North797`（添加时请备注「DComEasy」）

## 问题反馈

如发现疑似安全漏洞、异常外联或未经确认的配置变更，请按[安全政策](SECURITY.md#简体中文)私下报告，避免在公开 Issue 中披露细节。

[已知问题 · 同机测试 Matrikon 时，浏览节点或重连报错 `0x800703FA`](docs/known-issues/opc-da-local-0x800703fa.md)

提交问题前请先搜索[现有 Issues](https://github.com/Todayos/DComEasy-Releases/issues)。如果没有相同问题，请使用对应模板提交：

- [报告问题](https://github.com/Todayos/DComEasy-Releases/issues/new?template=bug_report.yml)
- [提出功能建议](https://github.com/Todayos/DComEasy-Releases/issues/new?template=feature_request.yml)

> [!TIP]
> 提交问题时，请提供 DComEasy 版本、Windows 版本、复现步骤、预期结果和实际结果。

> [!WARNING]
> 上传截图或日志前，请移除账号、主机名、IP 地址和其他敏感信息。请勿提交密码。

## 版权与许可

Copyright © 2026 Todayos. All rights reserved.

DComEasy 为专有软件。所有正式发布版本均启用离线授权机制；未激活时仅提供 Free 基础功能，Pro 和企业版功能必须使用有效激活码。本仓库公开可见不代表授予源码修改、转售或再分发权利。软件的具体使用条件以发布包中附带的许可条款为准；第三方组件适用其各自的许可条款。
