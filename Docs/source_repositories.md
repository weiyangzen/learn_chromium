# Chromium Source Repository List

Generated from a 3-agent, 3-round review on 2026-05-22.

## Boundary

The complete Chromium source study set is not a static hand-written list. It is:

1. `chromium/src.git` at a fixed revision.
2. `src/DEPS` from that revision.
3. Recursive `DEPS` files resolved by `depot_tools` / `gclient`.
4. CIPD and GCS pins recorded as build, SDK, toolchain, binary, or test-data artifacts unless a source-equivalent repository is separately published.

Chromium is primarily C++, with Java, Objective-C++, TypeScript/JavaScript, Python, Rust, HTML/CSS, GN, WebIDL, and generated/source-like assets. Public line-count estimates vary by scope; treat it as 30M+ source lines, with OpenHub-style broad counting around 38M code lines.

## Authoritative Roots

| Area | URL | Notes |
|---|---|---|
| Chromium source | https://chromium.googlesource.com/chromium/src.git | Browser, Blink integration, content, UI, network, media, GPU, services, extension platform, build files, tests. |
| Chromium DEPS | https://chromium.googlesource.com/chromium/src.git/+/main/DEPS | Authoritative dependency graph for a checkout revision. |
| depot_tools | https://chromium.googlesource.com/chromium/tools/depot_tools.git | `fetch`, `gclient`, `git cl`, GN/Ninja helper flow, CIPD bootstrap. |

Example checkout:

```bash
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
fetch chromium
gclient sync
```

## First-Class Component Repositories

| Component | URL | Role |
|---|---|---|
| V8 | https://chromium.googlesource.com/v8/v8.git | JavaScript and WebAssembly engine. |
| DevTools frontend | https://chromium.googlesource.com/devtools/devtools-frontend.git | Chromium DevTools UI and tooling frontend. |
| Skia | https://skia.googlesource.com/skia.git | 2D graphics engine. |
| ANGLE | https://chromium.googlesource.com/angle/angle.git | OpenGL ES / WebGL translation layer. |
| Dawn / WebGPU | https://dawn.googlesource.com/dawn.git | WebGPU implementation and related shader/compiler tooling. |
| PDFium | https://pdfium.googlesource.com/pdfium.git | PDF rendering engine. |
| SwiftShader | https://swiftshader.googlesource.com/SwiftShader.git | CPU software graphics/Vulkan fallback. |
| WebRTC | https://webrtc.googlesource.com/src.git | Real-time audio/video/networking stack. |
| Native Client / PNaCl | https://chromium.googlesource.com/native_client/src/native_client.git | Historical/deprecated; useful for legacy architecture study only. |

Blink is in-tree under `chromium/src/third_party/blink`; it is not a separate current upstream repository for normal Chromium study.

## Must-Name Core-Adjacent Dependencies

These are still resolved by `DEPS`, but they are architecturally important enough to track explicitly.

| Dependency | URL | Role |
|---|---|---|
| BoringSSL | https://boringssl.googlesource.com/boringssl | TLS/crypto library used by Chromium. |
| QUICHE | https://quiche.googlesource.com/quiche | QUIC/HTTP3 networking stack. |
| Perfetto | https://chromium.googlesource.com/external/github.com/google/perfetto | Tracing/profiling infrastructure. |
| Catapult | https://chromium.googlesource.com/catapult.git | Telemetry/performance tooling. |
| Crashpad | https://chromium.googlesource.com/crashpad/crashpad | Modern crash reporting client. |
| Breakpad | https://chromium.googlesource.com/breakpad/breakpad | Legacy crash reporting. |
| ICU | https://chromium.googlesource.com/chromium/deps/icu.git | Unicode/i18n support. |
| FFmpeg | https://chromium.googlesource.com/chromium/third_party/ffmpeg.git | Media container/codec integration. |
| libaom | https://aomedia.googlesource.com/aom | AV1 codec. |
| libvpx | https://chromium.googlesource.com/webm/libvpx | VP8/VP9 codec. |
| dav1d | https://chromium.googlesource.com/external/github.com/videolan/dav1d.git | AV1 decoder. |
| libgav1 | https://chromium.googlesource.com/codecs/libgav1.git | AV1 decoder. |
| Opus | https://chromium.googlesource.com/chromium/deps/opus.git | Audio codec. |
| FLAC | https://chromium.googlesource.com/chromium/deps/flac.git | Audio codec. |
| SQLite | https://chromium.googlesource.com/chromium/deps/sqlite.git | Embedded database. |
| HarfBuzz | https://chromium.googlesource.com/external/github.com/harfbuzz/harfbuzz.git | Text shaping. |
| FreeType | https://chromium.googlesource.com/chromium/src/third_party/freetype2.git | Font rendering. |
| SPIRV-Headers | https://chromium.googlesource.com/external/github.com/KhronosGroup/SPIRV-Headers.git | Graphics/shader interface headers. |
| SPIRV-Tools | https://chromium.googlesource.com/external/github.com/KhronosGroup/SPIRV-Tools.git | SPIR-V tooling. |
| SPIRV-Cross | https://chromium.googlesource.com/external/github.com/KhronosGroup/SPIRV-Cross.git | Shader cross-compilation. |
| glslang | https://chromium.googlesource.com/external/github.com/KhronosGroup/glslang.git | GLSL/HLSL front end and shader tooling. |
| Vulkan-Headers | https://chromium.googlesource.com/external/github.com/KhronosGroup/Vulkan-Headers.git | Vulkan API headers. |
| Vulkan-Loader | https://chromium.googlesource.com/external/github.com/KhronosGroup/Vulkan-Loader.git | Vulkan loader. |
| Vulkan-Tools | https://chromium.googlesource.com/external/github.com/KhronosGroup/Vulkan-Tools.git | Vulkan tools. |
| Vulkan-ValidationLayers | https://chromium.googlesource.com/external/github.com/KhronosGroup/Vulkan-ValidationLayers.git | Vulkan validation. |
| WebGPU CTS | https://chromium.googlesource.com/external/github.com/gpuweb/cts.git | WebGPU conformance tests. |

Many additional `third_party` libraries, platform SDK helpers, test datasets, and nested dependencies must be expanded from `src/DEPS` rather than guessed manually.

## Extension Ecosystem

| Area | Location | Notes |
|---|---|---|
| Extension platform implementation | `chromium/src/extensions`, `chrome/browser/extensions`, `chrome/common/extensions/api`, `components/crx_file` | Browser-side runtime, APIs, schemas, CRX handling, tests. |
| Official extension samples | https://github.com/GoogleChrome/chrome-extensions-samples | Public sample source. |
| Chrome extension type/schema support | https://github.com/GoogleChrome/chrome-types | Useful ecosystem source, not browser runtime. |

Chrome Web Store backend, review systems, and most published extension sources are not a public Chromium source repository set. Individual extensions may publish source separately.

## Binary / CIPD Rule

- Treat `DEPS` git entries as source repositories.
- Treat CIPD and GCS entries as build, SDK, toolchain, binary, or test-data artifacts.
- If a CIPD/GCS artifact maps to a public source repository, record that source repository separately.

## Explicit Exclusions

- `chrome-internal.googlesource.com`
- `src/internal`
- Chrome branding and private assets not in Chromium.
- Google service backends and private sync/server infrastructure.
- Widevine/CDM proprietary internals.
- Chrome Web Store backend and review infrastructure.
- Official release signing, deployment, and private build infrastructure.
- Proprietary extension sources unless the extension author publishes them.
