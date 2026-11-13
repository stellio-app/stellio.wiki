> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · **参与贡献** · [更新日志](zh-Changelog)

# 参与贡献

欢迎贡献。🎉

1. **Fork** 仓库。
2. 创建分支：`git checkout -b feature/MyFeature`。
3. 提交：`git commit -m "Add MyFeature"`。
4. 推送：`git push origin feature/MyFeature`。
5. 发起 **Pull Request**。

规则：遵循现有风格，用法语或英语注释，尽可能在 Windows 上测试，同步更新文档。每个新增的界面文字都必须添加到**全部 8 个语言文件**。

## 技术栈
| 组件 | 技术 |
|---|---|
| 后端 | Python 3.8+、Flask、Waitress |
| 前端 | HTML5、CSS3、原生 JavaScript（无需构建） |
| 数据库 | SQLite（WAL 模式） |
| 桌面 | pywebview（Windows、macOS）/ 浏览器（服务器） |
| 3D | PyRender、numpy CPU 光栅化、Three.js |
| 网格 | trimesh、pymeshfix、shapely、rectpack |
| AI | Ollama（本地） |
| 网络 | paho-mqtt、smbclient、requests |
| 加密 | cryptography（AES） |

## 仓库结构
```
stellio/
├── main.py            Flask 核心：数据库、认证、资料库、打印机、AI、启动
├── modules/           从 main.py 拆分出的功能（print_session、timelapse、quote_portal 等）
├── interface/         index.html、script.js、style.css、management.js（原生 JavaScript）
├── packaging/         launcher.py、Windows 安装程序（.iss）、macOS 权限
├── languages/         翻译（8 种语言）和 changelog.json
├── tests/  tools/     pytest 测试、维护工具
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      树莓派 / Linux 安装
└── stellio-lxc.sh     Proxmox LXC 安装
```
一个模块会声明它使用的 `main.py` 服务（`_REQUIRED`）、自己的路由（`_ROUTES`）以及一个 `init` 函数。发布前检查：`python -m pytest tests -q`。

## 安全与隐私
- Stellio 是**本地优先**的：默认不收集也不发送任何内容。唯一例外（需您主动启用）：服务器版的在线 AI。
- 代码和配置文件无法通过浏览器访问；API 受会话和 CSRF 保护；访客为只读；机密信息已加密。
- 每个版本都附带 `.sha256` 校验值，由内置更新程序验证。

## 许可证
**GNU AGPL v3**：您可以复制、修改和分发 Stellio；如果您修改它或将其作为网络服务提供，必须以相同许可证公开源代码。

## 合作与致谢
Stellio 是 **TigerTag**（[tigersystem.io](https://tigersystem.io)）的官方集成合作伙伴。感谢 Ollama、Flask、Three.js、trimesh、Spoolman 以及创客社区。☕ 支持项目：[Ko-fi](https://ko-fi.com/E6J828RYVD)。

---
<sub>🌍 [🇫🇷 Français](fr-Contributing) · [🇬🇧 English](en-Contributing) · [🇩🇪 Deutsch](de-Contributing) · [🇪🇸 Español](es-Contributing) · [🇵🇹 Português](pt-Contributing) · [🇮🇹 Italiano](it-Contributing) · [🇯🇵 日本語](ja-Contributing) · [所有语言](Home)</sub>
