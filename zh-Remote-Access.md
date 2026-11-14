> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · **远程与移动访问** · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 远程与移动访问

## 手机和平板
- 用于手机访问资料库的**二维码**（**可安装的 PWA**）。
- **Android 配套应用**：专用二维码（设置 → 移动访问）可下载 APK。它支持内外网地址自动切换、二维码配对、直接从打印任务拍照，以及读写 OpenPrintTag NFC 标签。
- **Android 应用更新**：启动时会弹窗提示 GitHub 上发布的新版本，并可一键下载安装（已校验校验和）。
- 适用于平板/手机的全屏**工坊模式**。

[![Android 应用更新](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/android-update.png)

## 远程访问
- **Cloudflare Tunnel**（免费，随机或固定地址），或**自定义地址**（域名、DynDNS、VPN、Tailscale 等）以避开 Cloudflare，并可一键切回 Cloudflare。
- 临时**分享链接**（24 小时，一次性使用）。

## 账户
- 带恢复码和密保问题的**本地账户**。
- **会话确认**：使用已保存的会话打开应用时，Stellio 会请您确认账户。
- **只读访客账户**：放心地共享资料库、打印机和库存。
- 在电脑上，通过浏览器访问 Windows 应用被阻止（内部令牌）：请使用应用窗口。

## 多个 Stellio 实例
- 本地网络中的其他安装会被**检测到**，一键添加（输入其本地密钥）。
- 向另一个实例**发送文件**，放入您选择的文件夹。
- 仪表盘上的实例状态小组件。

## 通知
- 原生 **Windows** 通知、**浏览器**通知（树莓派、手机）。
- **推送**：ntfy、Telegram、Discord 或 webhook，即使窗口关闭也能收到（打印完成、失败、维护、库存）。

## 智能家居
- **MQTT / Home Assistant**：状态发布和自动发现；“Stellio” MQTT 设备和传感器。

---
<sub>🌍 [🇫🇷 Français](fr-Remote-Access) · [🇬🇧 English](en-Remote-Access) · [🇩🇪 Deutsch](de-Remote-Access) · [🇪🇸 Español](es-Remote-Access) · [🇵🇹 Português](pt-Remote-Access) · [🇮🇹 Italiano](it-Remote-Access) · [🇯🇵 日本語](ja-Remote-Access) · [所有语言](Home)</sub>
