# 磁盘管家金儿

Windows 磁盘空间分析与清理工具（Rust 扫描引擎 + Electron 界面）。本仓库只用于发布安装包与校验信息，源码仓库不公开。

## 下载

- 最新版本：v0.5.0（2026-12-14 发布，未签名测试版）
- 下载页：https://github.com/hardygu-he/disk-space-manager-releases/releases/tag/v0.5.0
- 安装包文件名：`disk-space-manager-0.5.0-setup.exe`，81,267,945 B
- SHA256：`B5AD1EB80DFE1E86D7F5FD81D85CA4161F2D1B30B6B6626998D95F0FEACC5DBE`
- 下载后请用 `Get-FileHash <安装包> -Algorithm SHA256` 核对；SHA256 不符请勿安装
- 详细说明见 [docs/install.md](docs/install.md)

## 本版更新

- 闲时监控：可在闲时窗口内静默扫描并记录变化，默认关闭。
- 每日变化报告：每天 10:00 后生成前一天的磁盘变化报告，应用内消息中心查看，可接收系统通知。
- 报告导出：一键导出单文件 HTML 到桌面。
- AI 摘要（可选）：默认关闭，需自行填写 API Key；开启前会列出外发字段，异常时自动降级为本地规则并标注原因。
- 产品更名：显示名由“磁盘空间管家”改为“磁盘管家金儿”，安装目录不变；用户数据目录变为 `%APPDATA%\磁盘管家金儿\`，旧数据不自动迁移，详见安装说明第 8 节。

## 版本与签名口径

- v0.5.0 为未签名测试版，Windows SmartScreen 会提示“未知发布者”，确认来源后可选择“仍要运行”；务必核对上面的 SHA256。
- 计划在 OV 代码签名证书到位后发布签名版。
- 除对应版本的 Authenticode 状态为 Valid 外，本仓库不会使用“正式签名版”等表述。

## 安装说明

- 安装包为用户级 NSIS 安装，安装目录 `%LOCALAPPDATA%\Programs\disk-space-manager`，安装过程不需要管理员权限。
- 快速扫描需要管理员权限与 NTFS 文件系统；未以管理员身份运行时，程序会提示并降级为通用扫描模式。
- 删除操作进入回收站，可还原。

## 反馈

请在本仓库提交 Issue，附上版本号、Windows 版本与复现步骤。
