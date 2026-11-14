> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · **打印机** · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 打印机

[![打印机](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/printers.png)

## 支持的品牌

| 品牌 | 型号 | 连接方式 |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E、X2D、P1P/P1S、P2S、A1/A1 mini、H2D/H2S/H2C | MQTT（局域网 + 云）：监控、AMS、摄像头、SSDP 发现 |
| **Prusa** | MK4、MK3.9、MK3.5、MINI+、XL、CORE One | PrusaLink（HTTP） |
| **Creality** | K1/K2 系列、Ender-3 V3、Hi | WebSocket：监控、CFS、UDP 发现 |
| **Elegoo** | Centauri Carbon 1 和 2、Saturn/Mars 光固化系列 | SDCP（WebSocket） |
| **FlashForge** | Adventurer 5M/5M Pro、AD5X | 专有 API |
| **Klipper / Moonraker** | 任何运行 Klipper 的机器（Voron 等） | HTTP：监控、上传、摄像头、精确小时数 |
| **OctoPrint** | 任何由 OctoPrint 控制的打印机 | HTTP |

使用相同协议的其他型号通常也能工作。欢迎在 GitHub 上告诉我们您的机型是否可用。

## 添加打印机
- 局域网**自动发现**（SSDP、UDP 广播、定向探测）：检测到的打印机一键添加。
- 否则手动输入（类型、型号、地址、访问密钥）。
- 设置**打印体积**（X、Y、Z）：如果零件太大，Stellio 会在发送前提醒。

## 监控
- 温度、进度、实时摄像头；卡片上显示当前文件的缩略图和名称。
- 自动打印时长计数。
- **悬浮进度小组件**；当“回到顶部”箭头出现时，它会位于箭头左侧。

## 发送到切片软件 / 打印机
- 发送窗口提供**快速预览**（重量、预计时间）、**耗材盘选择**和已记住的校准。
- **打印前检查**：耗材盘需要烘干、磨蚀性耗材（建议使用硬化钢喷嘴）、缺少校准、打印体积、材料是否足够。
- 从历史中**按上次的方式重新打印**。
- **轻量协作模式**：当另一台设备正在查看该文件，或在重复发送前给出提醒。
- 在“我的 G-code”中**在切片软件中打开**。
- **每台打印机独立的切片软件**：每台打印机都可以设置自己的默认切片软件（OrcaSlicer、QIDIStudio、Bambu Studio…）。发送时使用它以及绑定到该打印机的配置（设置、耗材），配置列表也会随之调整。

[![每台打印机一个切片软件](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/printer-slicer.png)

## 打印过程中
- **智能插座**（Shelly、Tasmota、Home Assistant）：Stellio 读取瓦数，记录实际用电量（kWh）和成本。
- **实际耗材用量**，打印后记录。
- **打印结束照片**在打印达到 **100%** 时拍摄（零件仍在热床上），仅一张，用于评定*成功/失败*。
- **AI 故障监视**（带视觉的 Ollama，100% 本地）：出现意大利面或零件脱落时提醒，**绝不自动停止**。
- 自动**延时摄影**（摄像头 → MP4 视频，需要 ffmpeg）。
- 只读的**状态分享链接**。

## 维护
- **预测性维护**，任务因品牌而异。
- **易损件**（喷嘴、平台、皮带等），带库存提醒，并与维护任务关联。
- 按耗材和打印机保存的**校准**（流量、压力提前、温度）。

---
<sub>🌍 [🇫🇷 Français](fr-Printers) · [🇬🇧 English](en-Printers) · [🇩🇪 Deutsch](de-Printers) · [🇪🇸 Español](es-Printers) · [🇵🇹 Português](pt-Printers) · [🇮🇹 Italiano](it-Printers) · [🇯🇵 日本語](ja-Printers) · [所有语言](Home)</sub>
