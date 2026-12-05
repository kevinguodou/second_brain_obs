# 开始使用：Personal Knowledge Vault

这是一套可以直接作为 Obsidian Vault 打开的本地知识库起始模板。所有正文均为 Markdown；数据库视图使用 Obsidian Bases 的 `.base` 文件；关系草图使用 `.canvas` 文件。

## 1. 导入

1. 下载并解压整个 `Personal-Knowledge-Obsidian` 文件夹。
2. 打开 Obsidian，在 Vault 管理器中选择 **Open folder as vault / 打开文件夹作为仓库**。
3. 选择解压后的 `Personal-Knowledge-Obsidian` 文件夹，不要只导入其中的 Markdown 文件。
4. 打开 `Home.md`，将它固定为常用入口。

## 2. 推荐启用的官方核心插件

在 Settings → Core plugins 中启用：

- Bases
- Templates
- Daily notes
- Canvas
- Backlinks
- Properties view
- Bookmarks
- Workspaces
- Quick switcher
- Outline

不同版本的插件名称或菜单位置可能略有变化。没有启用 Bases 时，`.base` 文件不会显示数据库视图；启用后可直接打开这些文件。

## 3. 配置 Templates

进入 Settings → Core plugins → Templates：

- Template folder location：`90_System/Templates`
- Date format：`YYYY-MM-DD`
- Time format：`HH:mm`

模板里的 `{{date:YYYY-MM-DD}}`、`{{time:HH:mm}}` 和 `{{title}}` 由 Obsidian 官方 Templates 核心插件替换。建议在 Source mode 中维护模板，避免编辑器属性面板提前改写模板变量。

## 4. 配置 Daily Notes

进入 Settings → Core plugins → Daily notes：

- New file location：`50_Daily`
- Date format：`YYYY-MM-DD`
- Template file location：`90_System/Templates/01_每日笔记.md`

之后用命令面板执行 `Daily notes: Open today's daily note`，即可创建或打开当天笔记。

## 5. 如何使用 Bases

打开以下文件即可使用相应视图：

- `00_信息收集箱.base`：收集箱中的笔记
- `10_研究项目库.base`：研究项目表格与状态看板
- `30_核心知识库.base`：概念、原理、理论和方法
- `40_来源资料库.base`：书籍、论文、网页、报告和视频来源
- `60_媒体索引.base`：外部硬盘 / NAS 中的媒体索引

Bases 根据笔记的 Properties 过滤内容。新建笔记时请尽量使用本仓库提供的模板，并保持 `type`、`status` 等字段取值一致。

## 6. 插件建议

建议先熟悉核心功能，再按需安装社区插件：

- QuickAdd：设置快速捕捉想法、来源、概念和研究笔记的命令。
- Zotero Annotations：将 Zotero PDF 批注导入或链接到文献笔记。
- Obsidian Web Clipper：将筛选后的网页保存到 Vault。
- Tasks：需要跨笔记汇总任务时再安装。
- Templater：只有复杂动态模板需求出现时再安装。
- Dataview：Bases 无法满足复杂查询时再安装。
- Excalidraw：用于自由绘制草图；正式架构图继续使用 draw.io。

社区插件需要自行从 Community plugins 中安装。本 Vault 不预装插件，也不会修改你已有的 Obsidian 设置。

## 7. 第一次试运行

建议先用 `10_Projects/全球能源市场研究.md` 作为试点：

1. 把一篇真正有价值的能源文章保存为网页来源笔记。
2. 将文章中的事实、作者观点和自己的推理分开记录。
3. 提炼一个概念笔记，例如“石油供给弹性”。
4. 将概念链接回来源笔记，并链接到能源研究项目。
5. 每周更新项目中的假设、证据、反证和结论。

## 8. 重要约定

- Zotero 继续保存 PDF、书籍元数据和原始批注；Obsidian 保存文献理解和概念连接。
- Inoreader 继续负责 RSS 发现和初筛；不要把全部订阅自动导入 Obsidian。
- Raindrop 继续负责网页暂存；真正值得长期研究的网页再剪藏到 Obsidian。
- 大型视频、照片、音频和数据集放在外置硬盘 / NAS；Obsidian 保存索引和研究笔记。
- 同步不等于备份。请选择一种主同步方式，并另做独立备份。
