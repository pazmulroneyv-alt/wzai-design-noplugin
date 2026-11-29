# 无限画布·无内置渠道版（wzai-design-noplugin）

玩赚 AI 设计工作台（无限画布·无内置渠道自由配置版）桌面客户端，当前正式最新版本 **v1.0.5（1.0.5）**。

- 安装包：见 [Releases](https://github.com/pazmulroneyv-alt/wzai-design-noplugin/releases)
- 设置页内置升级入口：独立检测本仓库 Release、下载、SHA-256 校验并拉起安装（与内置渠道版仓库完全隔离）
- 校验值：每个安装包附 `.sha256` 文件
- 局域网历史副本：
  - v1.0.3 目录：`\\192.168.88.8\wz\无限画布二开\wzai-design-v1.0.3-noplugin\`
  - v1.0.2 目录：`\\192.168.88.8\wz\无限画布二开\wzai-design-v1.0.2-noplugin\`
  - v1.0.1 目录：`\\192.168.88.8\wz\无限画布二开\wzai-design-v1.0.1-noplugin\`
  - v1.0.0 目录：`\\192.168.88.8\wz\无限画布二开\wzai-design-v1.0-noplugin\`

## 支持的安装包 (v1.0.5)

| 系统 | 安装包 |
| --- | --- |
| Windows x64 | `Wanzhuan-AI-Design-Setup-1.0.5-noplugin-x64.exe` |
| Linux x64 | `Wanzhuan-AI-Design-1.0.5-noplugin-linux-x86_64.AppImage`（静态 FUSE3，零 `libfuse2` 依赖） |
| Linux arm64 | `Wanzhuan-AI-Design-1.0.5-noplugin-linux-arm64.AppImage`（静态 FUSE3，零 `libfuse2` 依赖） |
| macOS Intel | `Wanzhuan-AI-Design-1.0.5-noplugin-macos-x64.dmg` |
| macOS Apple Silicon | `Wanzhuan-AI-Design-1.0.5-noplugin-macos-arm64.dmg` |

Linux 版自 v1.0.5 起统一以 `.AppImage` 分发并内嵌静态 FUSE3 运行时，Debian 13 / Ubuntu 24.04+ 等无 `libfuse2` 环境无需额外装库、无需 root 即可直接运行（用户数据默认保存在 `~/.local/share/wanzhuan-ai-design-noplugin`）。
