## 玩赚AI设计工作台 v1.0.6（无内置渠道版）正式发布

玩赚 AI 设计工作台（无限画布·无内置渠道自由配置版）1.0.6 正式版，覆盖 Windows / Linux / macOS（x64 与 arm64）。

### 主要更新

- **修复 Gemini / Nano Banana 2.1 通过 LiteLLM 及自定义网关出图 4K 失效问题**：
  - LiteLLM 网关（`custom openai` + `gemini` 提供商，含 `drop_params`）在 `/images/generations` 与 `/images/edits` 下会丢弃 `quality` 并校验 `imageConfig`，现与官方字段同步传入 `imageConfig: { imageSize, aspectRatio }`，并在比例选择 `auto` 时同样确保下发 `imageConfig`，解决选择 4K 仍退回 1K 的问题；
  - 大小写归一化 Gemini 图像档位解析（`"4k"` / `"4K"` / `"2k"` / `"512px"`），区分 `gemini-2.5-flash-image` / `nano-banana` 的 1K 档位能力；
  - 兼容 Gemini Interactions API `Api-Revision: 2026-05-20` 的 `steps[]` / `outputs[]` 出图解析，保留 `chat` 图像协议的 `imageConfig` 及 `generateContent` `googleSearch` 联网搜索支持。
- **优化上游配额与错误分类提示**：
  - 精确识别 HTTP 402 / `credits depleted` / `prepayment credits` / `payment required` 等额度耗尽错误并给出明确充值提示；
  - 修复 LiteLLM 返回模型名含 `gemini-3.1-flash-image` 时被误判为「缺少参考图」的问题。

### 安装包

| 系统 | 安装包 |
| --- | --- |
| Windows x64 | `Wanzhuan-AI-Design-Setup-1.0.6-noplugin-x64.exe` |
| Linux x64 | `Wanzhuan-AI-Design-1.0.6-noplugin-linux-x86_64.AppImage`（零 `libfuse2` 依赖） |
| Linux arm64 | `Wanzhuan-AI-Design-1.0.6-noplugin-linux-arm64.AppImage`（零 `libfuse2` 依赖） |
| macOS Intel | `Wanzhuan-AI-Design-1.0.6-noplugin-macos-x64.dmg` |
| macOS Apple Silicon | `Wanzhuan-AI-Design-1.0.6-noplugin-macos-arm64.dmg` |

### 校验值（SHA-256）

```
6412a43a72d0d584248fbfac22f98a09cc4cefeadbe07a96452046f1d734c3f0  Wanzhuan-AI-Design-Setup-1.0.6-noplugin-x64.exe
69a473bb89fd35a78cfdb52f12ef2b36f4e66b947135ce53298e324d803a549c  Wanzhuan-AI-Design-1.0.6-noplugin-linux-x86_64.AppImage
029e0795b0fc96380ebb9bcaa9c7640fdcfdeb26f82e5f8f54bee6653d1877ab  Wanzhuan-AI-Design-1.0.6-noplugin-linux-arm64.AppImage
c29b412f1fc2d87bcbbf0ea17352f2a9824cd00994e1e2fe2f92da316f1e12a2  Wanzhuan-AI-Design-1.0.6-noplugin-macos-x64.dmg
62ed8568e3501fcc82ac6fd1de860014d00de67576353b876648c851fd381fe3  Wanzhuan-AI-Design-1.0.6-noplugin-macos-arm64.dmg
```

每个安装包同时附有 `.sha256` 文件，供升级入口自动校验使用。