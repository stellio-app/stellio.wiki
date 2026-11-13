> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · **设置与数据** · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 设置与数据

## 外观
- **主题**：深色 / 浅色 / 跟随系统。默认**浅色**；仅当系统（或您）要求时才使用深色。
- **品牌主题**：Stellio、Bambu、Prusa、Voron、Creality；33 种配色、自定义强调色、可调背景图片。
- **无障碍**：高对比度、减少动画、可见的键盘焦点、文字大小、色盲模式。
- **8 种语言**：fr、en、de、es、it、pt、ja、zh。
- 导航栏可通过拖放重新排序；可**撤销最近一次修改的设置**。

[![设置](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/settings.png)

## 键盘快捷键
| 快捷键 | 操作 |
|---|---|
| `Ctrl+K` | 命令面板 |
| `Ctrl+F` | 搜索 |
| `Ctrl+N` | 新建下载 |
| `Ctrl+,` | 设置 |
| `Ctrl+Z` | 撤销上一次删除 |
| `Alt+1-8` | 快速导航 |
| `Shift+点击` | 选择范围 |
| `↑ ↓ ← →` + `Enter` | 浏览并打开 |
| `F` | 收藏 |
| `T` | 标签管理器 |
| `?` | 快捷键帮助 |
| `Esc` | 关闭 / 清除搜索 |

## 我的数据在哪里？
| 系统 | 文件夹 |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows 便携版 | `Stellio.exe` 旁的 `data` |
| 自定义 | 变量 `STELLIO_DATA_DIR` |

内容：数据库 `stellio.db`（SQLite）、设置 `app_settings.json`、日志 `stellio.log`、已下载的模块 `extra_libs`。代码与数据分开存放，更新绝不会触碰数据。

## 备份
- 数据的**完整导出 / 导入**（.zip）。
- 可计划的**自动备份**。
- 5 分钟**回收站**，带撤销的操作日志。
- 更新绝不会丢失数据。

## 日志与诊断
- 默认日志级别为**警告**；`stellio.log` 文件在每次启动时重新创建。
- **调试模式**：在设置中开启；下次启动时生效。
- **导出诊断**（设置 → 诊断）：隐藏机密信息，列出已添加的打印机（类型、型号、状态——不含名称、地址或密钥）。
- **Stellio 健康**模块：应用的整体状态。

## 建议与错误
在应用中：侧边栏的**建议与错误**。消息会变成 GitHub issue（匿名，通过 GitHub App），并带有“新回复”徽章。

---
<sub>🌍 [🇫🇷 Français](fr-Settings-and-Data) · [🇬🇧 English](en-Settings-and-Data) · [🇩🇪 Deutsch](de-Settings-and-Data) · [🇪🇸 Español](es-Settings-and-Data) · [🇵🇹 Português](pt-Settings-and-Data) · [🇮🇹 Italiano](it-Settings-and-Data) · [🇯🇵 日本語](ja-Settings-and-Data) · [所有语言](Home)</sub>
