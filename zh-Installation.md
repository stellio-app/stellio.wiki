> 🇨🇳 [首页](zh-Home) · **安装** · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 安装

| 平台 | 文件 / 方式 | 模式 |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | 桌面应用 |
| 🪟 Windows 便携版 | `Stellio-v<version>-portable-win64.zip` | 桌面应用，免安装 |
| 🍎 macOS | `.dmg`（Apple Silicon `arm64` 或 Intel `x86_64`） | 桌面应用 |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | 桌面应用 |
| 🍓 树莓派 / Linux | `install-pi.sh` | 服务器（浏览器） |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | 一条命令创建 LXC 容器 |
| 📲 Android | 配套 APK | 参见 [远程与移动访问](zh-Remote-Access) |

所有文件都在 [Releases](https://github.com/stellio-app/stellio/releases) 页面，每个文件都附有 `.sha256` 校验值。

## Windows

1. 从 Releases 下载安装程序。
2. 运行 `Stellio-Setup-<version>.exe`。
3. 完成。

**便携版**：解压到任意位置（硬盘、U 盘），运行 `Stellio.exe`。您的数据保存在可执行文件旁的 `data` 文件夹中（请保留 `portable.flag` 文件）。

> ⚠️ 安装程序**未经代码签名**：Windows SmartScreen 可能会显示警告。如有需要可核对 `.sha256`；内置更新在安装前会进行校验。

## macOS

打开 `.dmg`，将 Stellio 拖入“应用程序”。请选择与您的 Mac 匹配的文件：`arm64`（M1、M2、M3……）或 `x86_64`（Intel）。构建未经公证：首次启动时，右键点击 → **打开**。

> 如果屏幕一直空白：5000 端口可能被 macOS 的“AirPlay 接收器”占用。此时 Stellio 会自动选择另一个空闲端口。参见 [故障排除](zh-Troubleshooting)。

## Linux (AppImage)

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
AppImage 内置更新信息（`.zsync`）。

## 树莓派 / Linux 服务器

**无界面服务器**模式：Stellio 在后台运行，通过浏览器使用。详情参见 [服务器版](zh-Server-Edition)。

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

在 **Proxmox 主机的 Shell** 中：
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
详情参见 [服务器版](zh-Server-Edition)。

## 更新

- **桌面版**：Stellio 从 GitHub 检测新版本并应用 `.zip` 补丁（Windows、macOS 和 Linux 机制相同）。仪表盘上的“更新”小组件会打开更新窗口。
- **服务器版**：同样的自动更新，或使用 `update-stellio`（LXC 容器）/ `./install-pi.sh`（树莓派）。
- 每个版本首次启动时，缺失的模块（PDF 报价、表格导入、通知等）会自动下载。

---
<sub>🌍 [🇫🇷 Français](fr-Installation) · [🇬🇧 English](en-Installation) · [🇩🇪 Deutsch](de-Installation) · [🇪🇸 Español](es-Installation) · [🇵🇹 Português](pt-Installation) · [🇮🇹 Italiano](it-Installation) · [🇯🇵 日本語](ja-Installation) · [所有语言](Home)</sub>
