# DComEasy v2.1.1

## 主要更新

- **配置诊断与环境修复**　在诊断结果中查看具体处理步骤，在执行配置页选择修复项目，预览变更后再执行。执行时显示阶段与耗时，超时上限为 60 秒，等待用户确认的时间另计。
- **连接测试**　测试最多等待 30 秒，可主动取消。成功后直接浏览节点和读取点位。失败时在当前页查看失败阶段、已收到的错误和处理建议，完整记录可在连接历史中回看。
- **网络检测**　分别检查 TCP 135 和 RPC。验证 OPC 用户并填写目标服务器后，可进一步检查 OPCEnum 和实际 OPC 服务器的动态端口。网络检测与连接测试可分别取消。
- **本机防火墙**　可按本机网卡和可信客户端来源管理 OPC 入站规则，自动匹配动态 RPC 端口。支持多个来源、IPv4 地址范围、CIDR 网段及自定义 TCP、UDP 端口段。
- **监测与导出**　趋势图显示采集时间、各点的服务器时间戳和质量码。采样明细与监测 PDF 摘要每轮一行、每点一列。事件 CSV 保留每轮每点的完整记录，报告和表头支持中英文。
- **诊断报告与配置模板**　诊断 PDF 和 HTML 补充结论与修复建议。导入加密的 `.dc` 模板只回填配置草稿，保留本机的连接目标和防火墙规则。

[客户端和服务端分别怎么用](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/client-server.md) · [常见问题与示例](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/faq.md) · [使用指南](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/usage.md)

## 升级提示

关闭 DComEasy，以管理员身份运行 `DComEasy-Setup-v2.1.1.exe`。保留原目录即可原地升级，授权状态、日志和连接历史会保留。离线安装包包含所需的 .NET 运行时。

**已知问题**　部分同机测试在首次连接成功后，浏览或重连可能报 `0x800703FA`，根因仍在排查。[查看复现条件和排查方法](https://github.com/Todayos/DComEasy-Releases/blob/v2.1.1/docs/known-issues/opc-da-local-0x800703fa.md)

## 安装包校验（SHA-256）

`DComEasy-Setup-v2.1.1.exe`

```text
f81f90c209a447433e555eabf6580c0917929ae3eb626bf8f9a5fd010b32cc06
```
