> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · **服务器版** · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 服务器版

**服务器版**在 Linux（树莓派、虚拟机、LXC、Docker）上，或设置 `STELLIO_HEADLESS=1` 时启用。Windows 和 macOS 保持桌面应用。Stellio 在后台运行，通过浏览器使用：`http://<ip>:5000`。

## 树莓派 / Linux
要求：推荐树莓派 4 或 5，**64 位**树莓派操作系统。

`install-pi.sh` 会安装系统依赖（`ffmpeg`、`unrar`、3D 渲染库）、专用 Python 环境，以及开机自启、崩溃后自动重启的 `stellio` **systemd 服务**。

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
内存不足？如果 Python 依赖安装失败，请增大交换空间，然后重新运行脚本。

## Proxmox VE（LXC 容器）
`stellio-lxc.sh` 脚本提供**默认**或**高级**设置（CTID、核心数、内存、磁盘、网桥、VLAN、DHCP 或静态 IP、存储、要挂载的主机文件夹），然后：
- 创建一个**非特权 Debian 12** 容器（2 核、2 GB 内存、32 GB 磁盘、开机自启）；
- 使用 `install-pi.sh` 在其中安装 Stellio；
- 显示地址 `http://<容器IP>:5000` 和 root 密码。

```bash
pct exec <CTID> -- update-stellio              # 更新
pct exec <CTID> -- journalctl -u stellio -f    # 日志
```
- **非交互模式**：变量 `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1`（完整列表见脚本开头）。
- **存储**：`var_choose_storage=1`、`var_storage`、`var_template_storage`。
- 脚本**语言**：`var_lang=zh`（fr、en、de、es、pt、it、zh、ja）。
- **来源**：在此容器中只提供 **SMB/NFS** 共享。使用 `var_mount=/host:/mnt/models` 时也允许“本地文件夹”。设置位于 `/etc/systemd/system/stellio.service.d/sources.conf`（`STELLIO_ALLOWED_SOURCE_TYPES`）。

## 保护机制（1.0.7）
`install-pi.sh` 会设置：
- **每分钟一次的检查**（`stellio-watchdog`）：Stellio 无响应时重启它（连续 3 次检查失败，启动后有 3 分钟宽限期），已停止时启动它，IP 地址丢失时重启网络，磁盘剩余不足 300 MB 时清理日志和 apt 缓存；
- **永不放弃**重启的服务；
- **CPU 75%**、**内存 75%（减速）/ 85%（硬上限）**的限制、低优先级，内存耗尽时优先牺牲 Stellio；
- 日志限制为 **100 MB**。

检查的干预记录：`journalctl -t stellio-watchdog`。已有容器通过 `update-stellio` 即可获得以上全部内容。

## 服务器版特性
- ☁️ 可选的**在线 AI**（参见 [人工智能](zh-AI)）。
- 📥 **切片配置**：Stellio 看不到您电脑上的切片软件，也不会连接切片软件云（Orca Cloud、Bambu Cloud 等）。请导出您的配置（OrcaSlicer：文件 → 导出 → 导出预设包），然后在 *设置 → 我的切片配置* 中导入，或使用**受监视的配置文件夹**（Syncthing、网络共享、scp 等）。
- 🐯 **TigerTag**：使用邮箱和密码官方登录；使用 Google 账户？请先在 TigerTag 应用中通过“忘记密码”设置密码。备用方案：把 TigerTag Studio 数据文件夹复制到服务器。
- 更新后，浏览器会自动刷新。

## 环境变量
| 变量 | 用途 |
|---|---|
| `STELLIO_HEADLESS` | 强制服务器模式 |
| `STELLIO_PORT` | 端口（默认 5000） |
| `STELLIO_SERVER_URL` | 服务器公开地址 |
| `STELLIO_DATA_DIR` | 数据文件夹 |
| `STELLIO_ALLOWED_SOURCE_TYPES` | 允许的来源类型（`folder,smb,nfs`） |
| `STELLIO_START_MINIMIZED` | 启动时最小化 |
| `STELLIO_NO_AUTO_INSTALL` | 禁用模块自动安装 |

---
<sub>🌍 [🇫🇷 Français](fr-Server-Edition) · [🇬🇧 English](en-Server-Edition) · [🇩🇪 Deutsch](de-Server-Edition) · [🇪🇸 Español](es-Server-Edition) · [🇵🇹 Português](pt-Server-Edition) · [🇮🇹 Italiano](it-Server-Edition) · [🇯🇵 日本語](ja-Server-Edition) · [所有语言](Home)</sub>
