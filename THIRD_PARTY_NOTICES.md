# 第三方组件与许可证说明（BiliAudio 1.0）

BiliAudio 应用自身代码为**闭源专有软件**，版权归作者所有（见 `LICENSE`）。本文件仅说明 APK 中实际打包的第三方组件及其许可证；这些组件遵循各自的许可证，不改变应用自身代码的许可状态。

（1）FFmpeg 9.1（LGPLv2.1+），本应用使用自定义的 **LGPL-only** 音频构建，不启用 GPL/nonfree 模块；（2）静态链接进 FFmpeg 可执行文件的 libmp3lame 3.100（LGPL-2.0）与 libopus 1.5.2（BSD-3-Clause）；（3）AndroidLiquidGlassView（MIT）的液态玻璃代码与 AGSL 着色器。

## 1. FFmpeg 9.1（LGPLv2.1+）

- 版本：9.1（源码标签 `n9.1`），每个 ABI 打包为单个 `libffmpeg.so`。
- 许可证：GNU Lesser General Public License，version 2.1 or later。
- 构建方式：自定义最小音频构建，配置关闭 GPL / nonfree / version3，关闭网络与视频滤镜/缩放等模块，仅保留 App 使用的音频转码、封装与封面流复制所需组件；动态链接系统库（libc/libm 等），FFmpeg、libmp3lame、libopus 在可执行文件内静态链接。
- 调用方式：App 通过子进程以命令行方式调用 `libffmpeg.so`，Java 代码不通过 JNI 链接 FFmpeg 库。
- 对应源码与构建脚本：见发布附件 `BiliAudio-1.0-ffmpeg-sources.tar.xz` 以及本文件同目录的 `SOURCE_OFFER.md`；构建脚本 `tools/build_ff_lgpl.sh` 亦随许可证压缩包提供。
- 版权：FFmpeg 贡献者，详见 FFmpeg 源码中的 `COPYING.LGPLv2.1` 及各文件版权声明。
- 本项目未修改 FFmpeg 源码；仅以自定义配置编译并打包为 `libffmpeg.so`。

## 2. libmp3lame 3.100（LGPL-2.0）

- 用途：MP3 编码。
- 许可证：GNU Library General Public License，version 2（见 `licenses/LGPL-2.0.txt`）。
- 构建方式：以 `--disable-shared --enable-static --disable-frontend` 静态编译，链接进 FFmpeg 可执行文件。
- 源码：LAME 3.100 官方源码，见 `SOURCE_OFFER.md`。

## 3. libopus 1.5.2（BSD-3-Clause）

- 用途：Opus / OGG 编码。
- 许可证：BSD 3-Clause（见 `licenses/BSD-3-Clause.txt`）。
- 构建方式：以 `--disable-shared --enable-static --disable-doc --disable-extra-programs` 静态编译，链接进 FFmpeg 可执行文件。
- 源码：Opus 1.5.2 官方源码，见 `SOURCE_OFFER.md`。

## 4. AndroidLiquidGlassView（MIT）

- 用途：「关于 / 赞赏 / 声明 / 设置」液态玻璃滑块的折射、色散与模糊效果。
- 来源：https://github.com/QmDeve/AndroidLiquidGlassView
- 版权：Copyright © 2025-2026 Donny Yang
- 许可证：MIT License（全文见下与 `licenses/MIT.txt`）。
- 修改说明：将 AGSL 着色器改为从 assets 读取，移除可选的弹性/拖拽动画依赖，并对 API 做兼容适配；保留版权与许可声明。

```
MIT License

Copyright (c) 2025-2026 Donny Yang

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
```

## 5. Apple Design Skill（MIT，仅设计参考）

- 用途：仅参考界面设计规范，未使用 Apple 官方素材/字体，不包含其代码。
- MIT License，Copyright (c) 2026 Peilin Wu
- 来源：https://github.com/dickwu/apple-design-skill

## 6. 应用自身代码

BiliAudio 的应用自身代码与文档为**闭源专有软件**，版权归作者所有（见 `LICENSE`），源代码不随公开发布提供；本文件仅涵盖第三方组件的许可信息。

## 7. 构建工具（不随 APK 分发）

构建期使用 Termux 的 clang/LLVM 21、Android NDK 的系统头文件与 stub 库、GNU Make 等工具，仅用于交叉编译，未作为运行组件打包；这些工具遵循各自许可证。

## 8. 素材（非开源许可）

应用图标由 ChatGPT 生成（AI 生成）并由作者选用；赞赏码插画由作者提供。素材不适用第三方开源许可证；发布时请确保相关素材的使用符合适用法律与平台规则。
