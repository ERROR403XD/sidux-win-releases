# Sidux Windows x64 便携版

首次安装请把完整 ZIP 解压到本机可写的短路径，如 `D:\Sidux`，双击 `Sidux.exe`。需要 Windows 11 x64、.NET Framework 4.8 和 Windows PowerShell 5.1。启动后在设置中单独添加并选择 API 连接。可从系统托盘恢复窗口、打开数据目录、调整桌面设置或退出。

## Windows 通知

Windows 桌面版 0.2.4 起，设置中的“浏览器通知”控制 Windows 托盘通知。点击弹窗可打开对应会话，隐藏到托盘后仍会接收通知。请允许 Windows 系统通知并检查勿扰模式。旧版用户需要新版 Sidux.exe 才有此功能，可在退出并备份后从完整包单独替换 0.2.3 的 Sidux.exe。

## 原地升级

从托盘退出 Sidux，将 [update.exe](https://github.com/ERROR403XD/sidux-win-releases/releases/latest/download/update.exe) 放在原 `Sidux.exe` 旁并双击。适用于 Windows 0.2.x 内的 Sidux 0.3 系列，建议从 Windows 0.2.2 或更新版本使用。0.2.4 版更新器可分别更新核心、工具和 Codex CLI，即使核心不变也能升级 CLI。运行前关闭正在使用便携 CLI 的终端。请勿用整包覆盖原目录。升级不会更换桌面启动器、Node 和 WebView2。0.1.x 需单独迁移。

- 原位置保留 `data\codex` 的配置、连接和会话、`data\profile` 的便携用户目录和默认工作区、`data\webview2` 的网页数据、桌面设置和自定义端口。请保持目录和端口不变，升级后先用原窗口打开，0.3.8 会将已有界面偏好补入本机服务。对重要项目和整个 data 目录另行备份。
- 更新器校验大小和 SHA-256，保留旧核心 `sidux.previous-…`。如果替换意外中断，再运行一次更新器恢复。手动回退时退出程序，移开当前 `sidux`，将对应旧核心改名为 `sidux`。CLI 备份在 `runtime\codex.previous-…`，退出后可移开 `runtime\codex` 并将备份改回 `codex`。请勿删除 data。
- 完整包的托盘默认检查 GitHub 更新，确认后更新核心。可关闭自动检查。已有 `sidux-update.txt` 仍优先指定自己的 HTTPS 清单。离线时可将核心 ZIP 与同名 .sha256 放在一起，将 ZIP 拖到 Update-Sidux.cmd。
- 请使用 `Codex.cmd` 调用本包的 CLI。无需复制官方 Codex 的账号、配置或工作区。手动选择外部项目时，两个应用可访问同一份文件。

## 本地工具

运行 `runtime\sidux-tools\1\Check-Tools.cmd` 检查环境。新会话可通过 sidux_windows MCP 使用文档预览、图片 OCR、浏览器和桌面控制。首次启动会添加三个缺少的 sidux 技能，保留同名技能。工具能在当前 Windows 用户权限下操作文件、窗口及输入设备，请仅在可信会话中使用。截图、网页和文档内容可能随工具结果发往你选择的模型提供方。

- 随包 Python 可处理 PDF、DOCX、XLSX、PPTX 和图片。模块为 pymupdf、docx、openpyxl、pptx 和 PIL。嵌入版不含 pip。在 Sidux 内置终端运行 python，或用环境变量 SIDUX_TOOLS 定位工具目录。
- OCR 使用已安装的 Windows OCR 语言包。Playwright 使用本机 Edge 或 Chrome 的临时浏览器配置。桌面控制需要已解锁的交互桌面和可访问的目标窗口。效果取决于模型工具调用能力、应用和系统权限。
- 第三方许可见各组件目录及工具包 NOTICE.txt。此发行版独立运行，不包含官方桌面应用的专属插件或账号授权。
