> 🇨🇳 [首页](zh-Home) · [安装](zh-Installation) · [快速上手](zh-Getting-Started) · [分步指南](zh-How-To) · **资料库** · [打印机](zh-Printers) · [耗材](zh-Filament) · [下载](zh-Downloads) · [人工智能](zh-AI) · [成本与管理](zh-Costs-and-Management) · [远程与移动访问](zh-Remote-Access) · [服务器版](zh-Server-Edition) · [设置与数据](zh-Settings-and-Data) · [故障排除](zh-Troubleshooting) · [参与贡献](zh-Contributing) · [更新日志](zh-Changelog)

# 资料库

[![资料库](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/library.png)

## 来源与缩略图
- 多个来源：本地文件夹、文件、SMB/NFS 共享。
- **自动 3D 缩略图**（PyRender，或 CPU 备用渲染器），悬停时显示放大预览。
- 一旦您使用应用，生成就会**暂停**，之后再继续。
- **缩略图性能**设置：自动 / 节能 / 普通 / 快速。
- 格式：STL、3MF（含多盘和 PrusaSlicer）、OBJ、STEP/STP、PLY、AMF（对无法读取它们的切片软件会转换为 STL），以及可直接浏览的压缩包（ZIP、RAR、7z、TAR）。

## 整理
- 彩色**标签**，支持 AI 自动打标签；一键为多个文件打标签。
- **收藏**、高级筛选（类型、大小、重量、打印状态）、**已保存的筛选**。
- 状态筛选：“已发送到切片软件”、“已打印”、“已成功”、“已失败”。
- **“耗材库存”筛选**：只保留用您现有耗材盘即可打印的文件。
- 排序、搜索和筛选在重新打开应用时会被**记住**。
- **“即将打印”**队列，可重新排序，可发送到切片软件。
- **批量重命名**（查找/替换、前缀、后缀、编号），带预览。
- **撤销删除**（`Ctrl+Z`）：借助 5 分钟的临时回收站；也适用于标签、项目和来源。
- 缩略图周围的**绿色 / 红色光晕**：绿色表示已成功打印的文件，红色表示打印失败（画廊视图和详情视图）。
- **已打印**（文件的 ⋯ 菜单）：手动记录在别处完成的打印——选择打印机、设置（切片软件配置）和线材盘，然后点**成功**或**失败**。该文件会进入“已成功 / 已失败”筛选，右键详情页会显示打印机、设置和线材盘。
- 快速选择：`Shift+点击` 选择范围，方向键 + `Enter`。
- **重复文件检测**（完全相同和几何相似）。
- **模型来源**：来源链接、作者、许可证、备注、下载日期。
- 从文件资源管理器**拖放** 3D 文件，通过浏览器也可使用。

[![缩略图上的绿色（成功）和红色（失败）光晕](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/library-halo.png)

[![“已打印”：打印机、设置、线材盘](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/zh/already-printed.png)

## 搜索
- 常规搜索和 **AI 语义搜索**（“我想找一个……的支架”），并记住最近的搜索。
- **智能合集**。

## 项目 / 组装件
把多个文件归入同一个物体。
- **多盘** 3MF：添加到项目时会拆分为每个盘一个 3MF（6 个盘 = 6 个文件），存放在隐藏文件夹中。
- 文件 ⋯ 菜单中的**“拆分盘”**操作。
- 项目卡片：点击缩略图 = 3D 查看器；“全部 / 进行中 / 已完成”筛选会被记住；一键查看**项目成本**。

[![项目](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/projects.png)

## 3D 查看器与工具
- **3D 查看器**（Three.js，可离线使用），支持在各盘之间切换。
- **自动排版**（rectpack，或使用 shapely 的真实轮廓）。
- **网格修复**（trimesh + pymeshfix），带修复前后对比。
- **转换器** STL ↔ 3MF ↔ OBJ。
- **可打印性分析**（悬垂）和**推荐摆放方向**。
- **完整性检查**（损坏或缺失的文件）。
- 详细**统计**（格式、平台、配置可靠性）。

[![3D 查看器](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/zh/viewer.png)

## 历史与照片
- 按周分页的**历史**，支持成功/失败评价（用于训练 AI）、**查看文件**和**重新打印**按钮，可按平台、结果和日期筛选。
- **打印照片图库**。打印结束照片之后可一键标记为*成功*或*失败*。
- **我的 G-code**：与文件关联的 G-code、下载，以及**在切片软件中打开**按钮。
- 资料库的**备份**：参见 [设置与数据](zh-Settings-and-Data)。

---
<sub>🌍 [🇫🇷 Français](fr-Library) · [🇬🇧 English](en-Library) · [🇩🇪 Deutsch](de-Library) · [🇪🇸 Español](es-Library) · [🇵🇹 Português](pt-Library) · [🇮🇹 Italiano](it-Library) · [🇯🇵 日本語](ja-Library) · [所有语言](Home)</sub>
