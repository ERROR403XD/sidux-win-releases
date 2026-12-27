# Sidux Windows x64 便携版

首次安装请把完整 ZIP 解压到本机可写的短路径，如 `D:\Sidux`，双击 `Sidux.exe`。需要 Windows 11 x64、.NET Framework 4.8 和 Windows PowerShell 5.1。启动后在设置中单独添加并选择 API 连接。可从系统托盘恢复窗口、打开数据目录、调整桌面设置或退出。

## 0.3.12-dev.4 开发版

[下载 Windows x64 完整 ZIP](https://github.com/ERROR403XD/sidux-win-releases/releases/download/v0.3.12-dev.4-win.0.2.5/Sidux-Win-0.2.5-0.3.12-dev.4-e76fa863860e-5be8ce352dce2aa9-x64.zip)

**已有开发版**

从托盘退出 Sidux，关闭使用便携 CLI 或 Node.js 的终端，双击安装目录里的 `update.exe`。从 0.3.12-dev.2 标准便携版升级只需下载约 10.7 MiB 的核心包。也可在托盘菜单中检查核心更新。使用 0.2.5 以前的更新器时，先用[统一更新器](https://github.com/ERROR403XD/sidux-win-releases/releases/download/v0.3.12-dev.4-win.0.2.5/update.exe)替换原文件。

**从 0.3 正式版切换到开发版**

正式版会跳过开发版。若要切换，请先备份 `data`，从托盘退出 Sidux，关闭便携 CLI 和 Node.js 终端。

1. 将[核心 ZIP](https://github.com/ERROR403XD/sidux-win-releases/releases/download/v0.3.12-dev.4-win.0.2.5/Sidux-core-0.3.12-dev.4-e76fa863860e-5604d604d0ef4d87-win-x64.zip) 和[同名校验文件](https://github.com/ERROR403XD/sidux-win-releases/releases/download/v0.3.12-dev.4-win.0.2.5/Sidux-core-0.3.12-dev.4-e76fa863860e-5604d604d0ef4d87-win-x64.zip.sha256) 下载到同一目录。
2. 将核心 ZIP 拖到原安装目录里的 `Update-Sidux.cmd`，等待安装完成。
3. 运行[统一更新器](https://github.com/ERROR403XD/sidux-win-releases/releases/download/v0.3.12-dev.4-win.0.2.5/update.exe) 补齐所需组件，完成后打开 `Sidux.exe`。

## Windows 通知

Windows 桌面版 0.2.4 起，设置中的“浏览器通知”控制 Windows 托盘通知。点击弹窗可打开对应会话，隐藏到托盘后仍会接收通知。请允许 Windows 系统通知并检查勿扰模式。旧版用户可用下方的独立更新器升级桌面启动器。

## 原地升级

适用于 Windows 0.2.x 的 Sidux 0.3 系列。0.1.x 需单独迁移。

1. 从托盘退出 Sidux，关闭使用便携 CLI、Node.js 的终端。
2. 旧版首次升级时，下载 [update.exe](https://github.com/ERROR403XD/sidux-win-releases/releases/latest/download/update.exe) 覆盖原目录中与 `Sidux.exe` 同级的更新器。使用 0.2.5 或更高版本的更新器后，直接双击现有 `update.exe` 即可。
3. 等待检查及安装完成，再打开 `Sidux.exe`。更新器按需下载核心、工具包、Codex CLI、桌面启动器、Node.js、WebView2 和更新器自身。只想查看版本和下载大小时，运行 `update.exe --check`。

- 原位置保留 `data\codex` 的配置、连接和会话、`data\profile` 的便携用户目录和默认工作区、`data\webview2` 的网页数据、桌面设置和自定义端口。请保持目录和端口不变，升级后先用原窗口打开，0.3.8 会将已有界面偏好补入本机服务。对重要项目和整个 data 目录另行备份。
- 安装前会校验全部下载，替换失败时自动回滚。若中途断电，重新运行 `update.exe` 恢复，按提示再运行一次完成更新。
- 同一次更新的备份使用相同编号。核心在 `sidux.previous-编号`，运行时在 `runtime` 下对应的 `.previous-编号` 目录，桌面文件和更新器在 `.sidux-backup-编号`。手动回退时退出程序，移开对应的新组件，将同一编号的备份恢复到原路径，保留 `data`。
- 完整包的托盘默认检查 GitHub 更新，确认后更新核心。可关闭自动检查。已有 `sidux-update.txt` 仍优先指定自己的 HTTPS 清单。离线时可将核心 ZIP 与同名 .sha256 放在一起，将 ZIP 拖到 Update-Sidux.cmd。
- 请使用 `Codex.cmd` 调用本包的 CLI。无需复制官方 Codex 的账号、配置或工作区。手动选择外部项目时，两个应用可访问同一份文件。

## 会话间交办

桌面版通过 `sidux_local` 在后台向本机其他会话发送任务，无需启用外部接入。目标忙碌时任务自动排队。工具包 2 对 Sidux 窗口仅允许查看控件，避免模拟键鼠干扰正在编辑的内容。旧安装可通过独立更新器同时升级核心与工具。

## 本地工具

运行 `runtime\sidux-tools\2\Check-Tools.cmd` 检查环境。新会话可通过 sidux_windows MCP 使用文档预览、图片 OCR、浏览器和桌面控制。首次启动会添加三个缺少的 sidux 技能，保留同名技能。工具能在当前 Windows 用户权限下操作文件、窗口及输入设备，请仅在可信会话中使用。截图、网页和文档内容可能随工具结果发往你选择的模型提供方。

- 随包 Python 可处理 PDF、DOCX、XLSX、PPTX 和图片。模块为 pymupdf、docx、openpyxl、pptx 和 PIL。嵌入版不含 pip。在 Sidux 内置终端运行 python，或用环境变量 SIDUX_TOOLS 定位工具目录。
- OCR 使用已安装的 Windows OCR 语言包。Playwright 使用本机 Edge 或 Chrome 的临时浏览器配置。桌面控制需要已解锁的交互桌面和可访问的目标窗口。效果取决于模型工具调用能力、应用和系统权限。
- 第三方许可见各组件目录及工具包 NOTICE.txt。此发行版独立运行，不包含官方桌面应用的专属插件或账号授权。
