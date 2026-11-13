> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · [资料库](zh-Library) · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · **人工智能** · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 人工智能

## 本地 AI（Ollama）
默认情况下，AI **100% 在本地**通过 [Ollama](https://ollama.com/) 运行。可以关闭。

功能：
- 模型的**自动打标签**和**描述**；
- 自然语言**语义搜索**；
- **可打印性分析**和**推荐摆放方向**；
- **切片配置推荐**（几何形状 + 成功历史）；
- 切片前的**打印时间估算**；
- **故障监视**（视觉模型）。

Ollama 服务器地址在设置中配置（`ollama_url`）：您可以指向性能更强的远程机器（在树莓派上很有用）。

## 在线 AI（服务器版，可选）
可以用 **Claude**（Anthropic）、**ChatGPT**（OpenAI）或 **Gemini**（Google）代替 Ollama，使用**您自己的 API 密钥**（设置 → 人工智能）。
- 密钥在服务器上加密保存，绝不会回传给浏览器。
- 请求（文件名、标签、描述、S.O.S Print 照片）会发送到您选择的服务商，并按您的密钥计费。
- Ollama 仍是默认选项。

## S.O.S Print
对打印故障进行**自适应**诊断：
1. 您描述问题（每一步都可附照片），也可以提供所用设置（温度、速度、回抽等）。
2. Stellio **每次只问一个问题**（最多 4 个），并实时缩小假设列表。
3. 给出**最终诊断**。

对话会被保存：可重新打开，或标记为已解决。

> ℹ️ 您在历史中评定的“成功 / 失败”结果会改进推荐。

---
<sub>🌍 [🇫🇷 Français](fr-AI) · [🇬🇧 English](en-AI) · [🇩🇪 Deutsch](de-AI) · [🇪🇸 Español](es-AI) · [🇵🇹 Português](pt-AI) · [🇮🇹 Italiano](it-AI) · [🇯🇵 日本語](ja-AI) · [所有语言](Home)</sub>
