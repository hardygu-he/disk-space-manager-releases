# 磁盘空间管家

Windows 磁盘空间分析与清理工具（Rust 扫描引擎 + Electron 界面）。本仓库只用于发布安装包与校验信息，源码仓库不公开。

## 下载

- 最新版本：v0.4.0（2026-12-01 发布，未签名测试版）
- 下载页：https://github.com/hardygu-he/disk-space-manager-releases/releases/tag/v0.4.0
- 安装包文件名：`disk-space-manager-0.4.0-setup.exe`，81,019,927 B
- SHA256：`5ECBDD575D1EE103492686486C6418559B8E9A18140829921E52D39E9E407A9F`
- 下载后请用 `Get-FileHash <安装包> -Algorithm SHA256` 核对；SHA256 不符请勿安装
- 详细说明见 [docs/install.md](docs/install.md)

## 版本与签名口径

- v0.4.0 为未签名测试版，Windows SmartScreen 会提示"未知发布者"，确认来源后可选择"仍要运行"；务必核对上面的 SHA256。
- 计划在 OV 代码签名证书到位后发布 v0.4.1 签名版。
- 除对应版本的 Authenticode 状态为 Valid 外，本仓库不会使用"正式签名版"等表述。

## 安装说明

- 安装包为用户级 NSIS 安装，安装目录 `%LOCALAPPDATA%\Programs\disk-space-manager`，安装过程不需要管理员权限。
- 快速扫描需要管理员权限与 NTFS 文件系统；未以管理员身份运行时，程序会提示并降级为通用扫描模式。
- 删除操作进入回收站，可还原。

## 反馈

请在本仓库提交 Issue，附上版本号、Windows 版本与复现步骤。