> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · **耗材** · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 耗材

## 库存来源
| 来源 | 说明 |
|---|---|
| **Spoolman** | 在网络中自动检测。Stellio **不再向其写入**消耗量（避免重复扣减）。 |
| **手动** | 手动录入的耗材盘，支持 Excel/CSV 导入。 |
| **TigerTag** | NFC/RFID 识别。使用邮箱和密码登录（只保存加密令牌），或沿用 TigerTag Studio 的会话。**只读。** |
| **OpenPrintTag** | 开放的 NFC 标签标准：导入/导出 `.bin` 文件，通过 Android 应用读写，已消耗重量保持更新。 |
| **Bambu AMS / Creality CFS** | 读取各槽位。 |

**Open Filament Database**：按品牌、材料和颜色搜索耗材盘，一键创建（重量、直径和密度已预填）。

## 日常使用
- 发送到切片软件时**自动扣减用量**，并进行兼容性检查（材料够吗？）。
- 启动时的**低库存提醒**，阈值可调，“待订购”复选框和购买链接。
- **再次购买耗材盘**：优先显示制造商自己的商店（Arianeplast、Bambu Lab、Polymaker、eSUN、Sunlu 等），其次是综合商店；网站允许时会自动检查库存。
- **烘干**：记录、按材料显示状态（干燥 / 需要烘干）、建议温度和时长、提醒。
- **耗材盘详情**：打印次数、克数、成本以及未跟踪的差额。

## 称重与预测
**耗材称重与预测**模块根据每日消耗量估算每个耗材盘的**用尽日期**。
- 剩余重量来自手动称重或 TigerTag。
- TigerTag 的重量**仅用于预测**：只有**即将用完**（14 天或更短）的耗材盘才会显示在这里。其余的在库存中查看。
- 手动称重表单始终可用。

[![耗材库存和“耗材称重与预测”模块](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/filament.png)

## 消耗预测
当库存不足以打印您的收藏文件时，资料库可以显示**补货提醒**。

---
<sub>🌍 [🇫🇷 Français](fr-Filament) · [🇬🇧 English](en-Filament) · [🇩🇪 Deutsch](de-Filament) · [🇪🇸 Español](es-Filament) · [🇵🇹 Português](pt-Filament) · [🇮🇹 Italiano](it-Filament) · [🇯🇵 日本語](ja-Filament) · [所有语言](Home)</sub>
