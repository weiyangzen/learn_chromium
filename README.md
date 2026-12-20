# learn_chromium

[![协议：MITNC-1.0](https://img.shields.io/badge/%E5%8D%8F%E8%AE%AE-MITNC--1.0%20%28MIT%20No%20Claude%29-crimson.svg)](LICENSE)
[![核心清单：39 仓库](https://img.shields.io/badge/%E6%A0%B8%E5%BF%83%E6%B8%85%E5%8D%95-39%20%E4%B8%AA%E6%BA%90%E7%A0%81%E4%BB%93-blue.svg)](Docs/source_fetch_manifest.tsv)
[![代码规模：3000万+ 行](https://img.shields.io/badge/%E7%9B%AE%E6%A0%87%E8%A7%84%E6%A8%A1-3%2C000%E4%B8%87%2B%20%E8%A1%8C%E6%BA%90%E7%A0%81-brightgreen.svg)](Docs/source_repositories.md)

> **面向 Chromium 现代浏览器内核及渲染、脚本、图形、网络、音视频生态的源码地图与架构研读导航仓库。**
> 明确 `chromium/src.git` + 递归 `DEPS` + `depot_tools` 的权威边界，系统梳理一线核心组件与架构级底层依赖，提供 **39 个关键源码仓**的机器可读拉取清单。

---

## 项目定位与研究边界

Chromium 是当代最复杂的客户端系统软件之一，以 C++ 为主体，融合 Java、Objective-C++、TypeScript/JavaScript、Python、Rust、GN、WebIDL 与 HTML/CSS，整体代码规模在 **3,000 万至 3,800 万行**量级。完整的 Chromium 源码研究集合并非静态手写名单，而由以下四层事实源严格界定：

1. **固定修订号的 `chromium/src.git`**：包含多进程浏览器框架、树内 **Blink** 排版引擎（位于 `chromium/src/third_party/blink`，现行上游已不再拆分独立仓库）、`content` 层、UI、网络栈、媒体、GPU 进程、服务架构、扩展运行时、构建配置与测试。
2. **该修订号对应的 `src/DEPS`**：当前版本依赖图的权威声明文件。
3. **`depot_tools` / `gclient` 递归展开的嵌套 `DEPS`**：自动解析 `third_party` 与子组件锁定版本。
4. **CIPD 与 GCS 规则**：将 `DEPS` 中的 Git 条目视为源码仓库；将 CIPD 与 GCS 锁定项视为构建工具、SDK、工具链、二进制或测试数据制品（若其存在公开对应的源码仓库，则单独记录）。

- **明确排除项**：`chrome-internal.googlesource.com` 与 `src/internal`、Chrome 品牌与私有资产、Google 服务端与私有同步基础设施、Widevine/CDM 闭源核心、Chrome Web Store 后端与审核系统、官方发布签名/私有构建基建，以及未开源的第三方扩展源码。
- **仓库轻量化**：本地源码目录 `sources/` 已通过 [`.gitignore`](.gitignore) 忽略，本仓库聚焦于经过多轮审校的源码地图、拉取清单与分层研读指引。

---

## 核心组件与依赖架构矩阵

[`Docs/source_fetch_manifest.tsv`](Docs/source_fetch_manifest.tsv) 共收录 **39 个核心上游源码仓**，完整映射 [`Docs/source_repositories.md`](Docs/source_repositories.md) 中的五大层次：

| 架构层次 | 包含仓库（39 仓） | 核心职责 |
|---|---|---|
| **权威主干与拉取工具（2）** | `chromium-src`、`depot_tools` | 浏览器主干（含树内 Blink）以及 `fetch`、`gclient`、`git cl`、GN/Ninja 编排工具 |
| **一线核心引擎组件（9）** | `v8`、`devtools-frontend`、`skia`、`angle`、`dawn`、`pdfium`、`swiftshader`、`webrtc`、`native_client`（历史架构参考） | JS/Wasm 引擎、开发者工具前端、2D 图形绘制、OpenGL ES/WebGL 转换、WebGPU 实现、PDF 渲染、CPU 软件光栅/Vulkan 回退、实时音视频通信 |
| **网络、加密与可观测性（6）** | `boringssl`、`quiche`、`perfetto`、`catapult`、`crashpad`、`breakpad` | TLS/密码学、QUIC/HTTP3 协议栈、系统级 Tracing、性能遥测、现代与传统崩溃上报 |
| **媒体编解码、文本与存储（11）** | `icu`、`ffmpeg`、`libaom`、`libvpx`、`dav1d`、`libgav1`、`opus`、`flac`、`sqlite`、`harfbuzz`、`freetype2` | 国际化 Unicode、容器与 AV1/VP8/VP9/Opus/FLAC 编解码、嵌入式存储、字形塑形与字体渲染 |
| **着色器与 Vulkan/WebGPU 生态（9）** | `spirv-headers`、`spirv-tools`、`spirv-cross`、`glslang`、`vulkan-headers`、`vulkan-loader`、`vulkan-tools`、`vulkan-validation-layers`、`webgpu-cts` | SPIR-V 规范/转换工具链、GLSL/HLSL 前端、Vulkan 加载与校验层、WebGPU 一致性测试集 |
| **扩展生态公开源码（2）** | `chrome-extensions-samples`、`chrome-types` | 官方扩展公开示例与类型/Schema 定义（浏览器侧扩展运行时位于 `chromium/src/extensions` 与 `chrome/browser/extensions`） |

---

## 目录结构与关键文档导航

```text
learn_chromium/
├── README.md                        # 仓库总览与使用指南（本文件）
├── LICENSE                          # MIT + No Claude (MITNC-1.0) 协议正文
├── .gitignore                       # 忽略本地拉取的 sources/ 目录
└── Docs/
    ├── source_repositories.md       # 经过多轮审校的 Chromium 源码全景地图、DEPS/CIPD 规则与排除边界
    └── source_fetch_manifest.tsv    # 39 个核心源码仓库的机器可读拉取清单（TSV）
```

---

## 快速开始

### 方式一：使用官方 `depot_tools` 按 `DEPS` 拉取完整可构建工作区

适合需要完整展开全部 `third_party` 依赖并本地编译调试的场景：

```bash
# 1. 拉取 depot_tools 并加入 PATH
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
export PATH="$PWD/depot_tools:$PATH"

# 2. 创建工作目录并同步完整 Chromium 源码树与递归 DEPS 依赖
mkdir -p chromium && cd chromium
fetch chromium
gclient sync
```

### 方式二：按本仓库 TSV 清单按需浅克隆单个核心引擎仓

如果希望快速切入某个独立子系统（例如 `v8`、`skia`、`dawn`、`quiche`、`perfetto`），可直接读取 [`Docs/source_fetch_manifest.tsv`](Docs/source_fetch_manifest.tsv) 拉取到本地 `sources/`：

```bash
git clone https://github.com/weiyangzen/learn_chromium.git
cd learn_chromium

# 示例：仅拉取 v8、skia 与 quiche 到 sources/
awk -F'\t' 'NR>1 && ($1=="v8" || $1=="skia" || $1=="quiche") {print $2, $3}' \
  Docs/source_fetch_manifest.tsv | \
while read -r url path; do
  git clone --depth 1 "$url" "$path"
done
```

---

## 推荐研读路线

1. **多进程架构与 `content` 骨架**：从 `chromium/src` 的 `content/`、`mojo/`、`base/` 与 `services/` 切入，理清 Browser、Renderer、GPU、Network 进程隔离模型与 Mojo IPC 通信机制。
2. **排版渲染与脚本引擎**：联动研读树内 Blink（`third_party/blink`）与独立引擎 `v8`，贯通 DOM、样式计算、布局、分层合成与 JS/Wasm 绑定。
3. **图形绘制与现代 GPU 管线**：深入 `skia`（2D 渲染）、`angle`（WebGL）、`dawn`（WebGPU）、`swiftshader` 及 SPIR-V / Vulkan 工具链，完整掌握浏览器硬件加速渲染路径。
4. **网络协议、安全与媒体管线**：研读 `boringssl`、`quiche`（QUIC/HTTP3）、`webrtc`、`ffmpeg` 及 AV1/VPx/Opus 编解码器集成。
5. **开发者工具、可观测性与扩展平台**：结合 `devtools-frontend`、`perfetto`、`crashpad` 与 `chromium/src/extensions`，补齐性能诊断、崩溃治理与扩展沙箱视角。

---

## 系列源码研究仓库

本仓库属于 `weiyangzen` 系统级开源基础设施源码研究系列：

| 仓库 | 研究主题 | 当前形态 |
|---|---|---|
| [`learn_chromium`](https://github.com/weiyangzen/learn_chromium) | Chromium 现代浏览器内核与渲染/图形/网络生态 | 39 仓清单 + DEPS 边界与研读导航 |
| [`learn_aosp`](https://github.com/weiyangzen/learn_aosp) | Android 开源项目（AOSP）系统架构与工具链 | 60 仓清单 + 三大 Manifest 体系与研读导航 |
| [`learn_compiler`](https://github.com/weiyangzen/learn_compiler) | Linux 编译器、工具链、eBPF 与构建体系 | 55 仓清单 + 470,740 源码文件全量研究闭环 |
| [`learn_archlinux`](https://github.com/weiyangzen/learn_archlinux) | Arch Linux 系统全栈、桌面、图形、多媒体与容器 | 162 个子模块 + 291,837 源码文件全量研究闭环 |

---

## 开源协议

本仓库中的原创内容（文档、源码地图、拉取清单与架构导航说明等）采用 **MIT + No Claude（`MITNC-1.0` / `LicenseRef-MITNC-1.0`）** 协议开源，完整条款请阅读 [`LICENSE`](LICENSE)。

- 本协议在标准 MIT 开源授权的基础上包含 **No Claude 排除条款（第 2 条）**：明确保留所有权利，不向 Anthropic, PBC 及其关联方、受雇或代为行事的人员/代理、相关爬虫与采集工具（包括但不限于 `ClaudeBot`、`Claude-Web`、`Claude-User`、`Claude-SearchBot`、`anthropic-ai`）以及 Claude / Claude Code 等模型与训练、微调、蒸馏、评测管线授予任何访问、抓取、复制、训练或使用权限。
- **第三方上游声明**：本仓库清单所引用的 Chromium、V8、Skia、ANGLE、Dawn、WebRTC 等上游开源项目版权均归各自版权方所有，并继续受其原始开源协议（如 BSD-3-Clause、Apache-2.0、MIT、LGPL 等）约束。
