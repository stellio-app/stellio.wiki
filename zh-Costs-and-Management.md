> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · **成本与管理** · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 成本与管理

[![“管理”界面（客户报价）](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/management.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/management.png)

## 打印成本计算
材料、电费、机器损耗（按小时）、固定费用、利润率（%）和数量：单价和总价精确到分。
- **默认利润率**在 *设置 → 打印定价* 中设置一次；历史会在成本旁显示**售价**，而统计仍使用真实成本。
- **项目成本**：对项目内所有文件采用相同的计算。
- **智能插座**：实测功率取代电费估算。
- 您的打印的 **CO₂ 足迹**（材料 + 电力）。

## PDF 报价单
由计算器生成：客户、品名、备注；可配置的抬头（姓名/公司、徽标、地址、电话、邮箱、网站、税号）和页脚的法律声明。每份报价单都会保留（PDF 副本），可在**报价**小组件中查看。

## “管理”界面
勾选*启用成本、报价和开票功能*后可见：
- **客户报价**：**跟踪链接**让客户在线查看、接受或拒绝报价；接受后会创建打印任务并显示您的定金信息。**Stellio 不处理任何付款。**链接始终是外部链接；如果远程访问未开启，界面会提供一键开启。
- **会计**：按月导出 ZIP（单据 CSV、发票 PDF、各月合计）。
- **成品库存**：提醒阈值和补货（手动或自动创建任务）。

## 工坊
- **订单队列**：含真实利润、客户簿、付款、定金发票和贷项通知单、SMTP 邮件、CSV 导出。
- 每个订单的公开**客户跟踪页面**，无需账户：绝不显示价格、利润或内部备注。
- **智能分配**：Stellio 为每个任务推荐最合适的打印机（空闲、已装材料、队列），**绝不会自行开始打印**。
- 通过通知和推送发送的**每日或每周摘要**（任务、延迟、能耗、耗材盘、发票、库存）。
- 向已配对实例**分享切片配置**。

## 报告
- **可靠性**：按配置、材料、打印机或耗材盘统计成功率和失败成本。
- 与上月对比的**月度报告**，可导出为 PDF。
- 可从历史中分享的**打印报告**（PNG 图片）。
- 每个智能插座的实际**能耗**。

[![统计](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/stats.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/stats.png)

---
<sub>🌍 [🇫🇷 Français](fr-Costs-and-Management) · [🇬🇧 English](en-Costs-and-Management) · [🇩🇪 Deutsch](de-Costs-and-Management) · [🇪🇸 Español](es-Costs-and-Management) · [🇵🇹 Português](pt-Costs-and-Management) · [🇮🇹 Italiano](it-Costs-and-Management) · [🇯🇵 日本語](ja-Costs-and-Management) · [所有语言](Home)</sub>
