# 同机测试 Matrikon 时，浏览节点或重连报错 `0x800703FA`

[使用指南](../usage.md) · 简体中文 | [English](opc-da-local-0x800703fa.en.md)

**已在 DComEasy 2.1.1 测试版复现，根因仍在排查。** DComEasy 和 MatrikonOPC Simulation Server 1.5.0.0 运行在同一台 Windows 电脑上。连接测试先显示成功，节点树随后加载失败。使用相同参数再次测试，连接也可能失败。

## 为什么显示连接成功却看不到点位？

DComEasy 先读取服务器状态，成功后再启动另一个进程浏览节点。两个进程分别请求创建 OPC 对象，服务端可以一直运行。下面是一次实测中三个操作的先后顺序。

| 操作 | 日志中的 `nodeOperation` | 实测结果 |
| --- | --- | --- |
| 首次连接 | `None` | `IOPCServer::GetStatus` 成功 |
| 自动浏览根节点 | `Browse` | 已解析 CLSID，在 `DcomActivation` 阶段返回 `0x800703FA` |
| 使用原参数重试 | `None` | 在 `DcomActivation` 阶段再次返回 `0x800703FA` |

连接历史只记录连接测试。要确认自动浏览是否失败，请查看同一时间段的操作日志。

## 如何复现和核对？

1. 在独立测试环境中，使用管理员账户启动 DComEasy。在 OPC 用户凭据中填写另一个本地账户，确认 Matrikon 实例也在这个账户下运行。
2. 在 **连接测试** 中填写主机 `127.0.0.1`、检测端口 `135` 和 ProgID `Matrikon.OPC.Simulation.1`，将 CLSID 留空。
3. 点击 **测试连接**，等待节点树加载。保持服务端运行，沿用原参数再次测试。正常情况下应能连续连接、浏览并读取可读点位。
4. 在 `%ProgramData%\DComEasy\Logs` 中打开对应日期的 `dcomeasy-YYYYMMDD.jsonl`（按 UTC 日期命名），查找相邻的 `probe.completed` 记录，核对 `nodeOperation`、`success`、`stage` 和 `code`。

## 目前能确认什么？

- **错误含义**　`0x800703FA` 对应 [Windows 错误 1018（ERROR_KEY_DELETED）](https://learn.microsoft.com/zh-cn/windows/win32/debug/system-error-codes--1000-1299-)。某个操作访问了已标记为删除的注册表项。错误码本身无法指明具体的项或进程，也不能据此判断账户已删除。
- **同机对照**　仅重启出错的模拟实例后，首次连接成功，自动浏览仍失败。同机另一账户下的独立实例可以浏览并读取 4 个点位。由于账户和实例都不同，无法单独判断账户的影响。
- **待验证的原因**　探测进程退出时，Windows 加载或卸载用户注册表的行为可能影响同一账户下仍在运行的 Matrikon。现有日志未能证实这一推测。
- **适用范围**　此前双机测试曾成功。尚未在相同条件下对比 2.0.4 和 2.1.1，也未证实其他 OPC DA 服务器会出现相同问题。

## 遇到后怎么处理？

先分别记录首次连接、自动浏览和重试的结果。具备条件时，可在另一台 Windows 电脑或独立 Windows 虚拟机上运行同版本的 Matrikon，用相同点位对照测试。改填本机的局域网 IP 仍属于同机测试。双机测试只用于缩小排查范围，目前没有已验证的通用修复方法。

请勿仅凭此错误码删除账户、清理用户配置或修改 DCOM 权限。重启服务端可能中断其他客户端的采集。

[反馈问题](https://github.com/Todayos/DComEasy-Releases/issues/new?template=bug_report.yml)时，请注明 DComEasy、Windows 和服务器版本，说明是否同机、是否使用同一账户、服务端启动方式及各步结果。只附脱敏后的相关日志片段，移除账户名、主机名、实际 IP、点位名和凭据。
