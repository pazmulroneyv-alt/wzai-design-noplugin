## 玩赚AI设计工作台 v1.0.5（无内置渠道版）正式发布

玩赚 AI 设计工作台（无限画布·无内置渠道自由配置版）1.0.5 正式版，覆盖 Windows / Linux / macOS（x64 与 arm64）。

### 主要更新

- **无限画布大规模节点性能与交互重构（Phase 1 + Phase 2）**：
  - 引入视口空间索引裁剪（`CanvasSpatialIndex`），仅挂载视口及缓冲区内的画布节点，百级以上大规模项目保持高帧率缩放与平移；
  - 新增 2D Canvas 连线渲染层（`CanvasConnectionsCanvas`）替换大 DOM SVG 连线节点，并优化高缩放倍/远距浏览下的 LOD 降级渲染；
  - 缩略图与视频封面缓存（`video-poster.ts`）、视频播放实例池管控（最多 4 个并发 `<video>`），降低内存与解码压力；
  - 按项目分桶存储与旧版数据自动迁移，保障历史画布无缝升级；
  - 修复指针捕获导致框选结束后 `selectionBox` 残留及选中工具栏未弹出的交互问题。
- **Linux `.AppImage` 零 `libfuse2` 改造**：
  - 全架构（`x86_64` / `arm64`）切换为静态 `static-pie` FUSE3 `type2-runtime`，Debian 13 / Ubuntu 24.04+ 等无 `libfuse2` 发行版无需额外装库即可直接双击运行；
  - Linux 安装包统一精简为 `.AppImage`（不再提供 `.deb`）。

### 安装包

| 系统 | 安装包 |
| --- | --- |
| Windows x64 | `Wanzhuan-AI-Design-Setup-1.0.5-noplugin-x64.exe` |
| Linux x64 | `Wanzhuan-AI-Design-1.0.5-noplugin-linux-x86_64.AppImage`（零 `libfuse2` 依赖） |
| Linux arm64 | `Wanzhuan-AI-Design-1.0.5-noplugin-linux-arm64.AppImage`（零 `libfuse2` 依赖） |
| macOS Intel | `Wanzhuan-AI-Design-1.0.5-noplugin-macos-x64.dmg` |
| macOS Apple Silicon | `Wanzhuan-AI-Design-1.0.5-noplugin-macos-arm64.dmg` |

### 校验值（SHA-256）

```
d34914309c2d7f965015182bdcf45c137051f0aacba54b448cca65733c979bee  Wanzhuan-AI-Design-Setup-1.0.5-noplugin-x64.exe
6cf6e9c0d2b38f26cad905b2e78e829991c914523d39e514a148499570e85566  Wanzhuan-AI-Design-1.0.5-noplugin-linux-x86_64.AppImage
d82665b3c95dc656e90d473103d11fecbc32d68ddd4a98cbe73abe47d6a4ed78  Wanzhuan-AI-Design-1.0.5-noplugin-linux-arm64.AppImage
7925d02ad31bccf8a82c7ace2fce862a91050a58ee7ec31ecc4a0c5e428c27f0  Wanzhuan-AI-Design-1.0.5-noplugin-macos-x64.dmg
de80e4cc25e01a481fb3e915245e42411109ff8dc22329b506007bd3f9c1d645  Wanzhuan-AI-Design-1.0.5-noplugin-macos-arm64.dmg
```

每个安装包同时附有 `.sha256` 文件，供升级入口自动校验使用。
