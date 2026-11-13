> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · **故障排除** · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 故障排除

首先：导出**诊断**（设置 → 诊断），并保留以便反馈问题。

## 启动时屏幕一直空白（macOS）
**5000** 端口常被 *AirPlay 接收器* 占用（Safari 中显示 403）。Stellio 现在会**自动**选择空闲端口（5001–5030）。否则：系统设置 → 通用 → 隔空投送与接力 → 关闭 *AirPlay 接收器*。日志：`~/.stellio/stellio.log`（普通级别下为空：请开启调试模式）。

## LXC 容器无法访问
在 Proxmox 的 shell 中：
1. `pct status <CTID>`，如果已停止则执行 `pct start <CTID>`。
2. `pvesm status`：**存储已满**？当存储为共享时，这是最常见的原因。
3. `pct exec <CTID> -- free -m` 和 `dmesg -T | grep -i "oom\|killed process"`：内存不足。
4. `pct exec <CTID> -- ip -4 a`：DHCP 分配的 IP 是否变了？请在路由器上为其预留。
5. `pct exec <CTID> -- systemctl status stellio` 和 `journalctl -u stellio -n 100`。

自 1.0.7 起，自动监控会处理常见情况；参见 `journalctl -t stellio-watchdog`。

## 缩略图很慢或不显示
- 选择 *设置 → 缩略图性能*：在小型机器上选**节能**。
- 特别大的文件在超时后会保留替代缩略图。
- 您使用应用时生成会暂停：这是正常的。

## 我的打印机未被检测到
- 检查它是否在同一网络中（VLAN、访客 Wi-Fi）。
- 使用 IP 地址和密钥手动添加。
- Bambu Lab：启用局域网模式；Klipper：Moonraker API 必须可访问。

## 缺少打印结束照片
在打印机上勾选*打印结束照片*（与 AI 监视和智能插座一样），并检查摄像头是否有响应。

## “缺少模块”
每个版本首次启动时，Stellio 会下载缺失的模块。请检查网络连接；除非必要，不要设置 `STELLIO_NO_AUTO_INSTALL`。

## Windows SmartScreen / macOS 阻止了应用
安装程序未经签名。请核对 `.sha256`，然后点击 *更多信息 → 仍要运行*（Windows），或右键点击 → *打开*（macOS）。

## 获取帮助
[GitHub Issues](https://github.com/stellio-app/stellio/issues)、[Discord](https://discord.gg/ySxpHvS6bd)，或应用内的**建议与错误**。请注明：Stellio 版本、系统、复现步骤、导出的日志。

---
<sub>🌍 [🇫🇷 Français](fr-Troubleshooting) · [🇬🇧 English](en-Troubleshooting) · [🇩🇪 Deutsch](de-Troubleshooting) · [🇪🇸 Español](es-Troubleshooting) · [🇵🇹 Português](pt-Troubleshooting) · [🇮🇹 Italiano](it-Troubleshooting) · [🇯🇵 日本語](ja-Troubleshooting) · [所有语言](Home)</sub>
