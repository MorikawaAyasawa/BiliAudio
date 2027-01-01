# 第三方组件与许可证说明

本文件对应 BiliAudio 1.0（versionCode 1）的发布包。APK 内实际打包的第三方代码只有两部分：
（1）从 Termux 软件包获取的 FFmpeg 9.1 及其运行库（作为 JNI 原生库打包，仅改动库文件名与 DT_NEEDED/SONAME 引用）；（2）AndroidLiquidGlassView（MIT）的液态玻璃代码与 AGSL 着色器。
其余条目为构建工具或仅作为设计参考、未进入 APK 的项目。

## 1. FFmpeg 9.1（GPLv3）

- 项目：FFmpeg — https://ffmpeg.org
- 许可证：GNU General Public License v3（Termux 的构建启用了 `--enable-gpl --enable-version3`）
- 版权：FFmpeg 及其贡献者（详见源码中各文件头部）
- 对应源码：https://ffmpeg.org/download.html
- 本 APK 中二进制的构建来源：Termux `ffmpeg` 9.1-6（aarch64 / arm / i686 / x86_64），构建脚本见 https://github.com/termux/termux-packages/tree/master/packages/ffmpeg
- 许可证全文：见本仓库 `licenses/GPL-3.0.txt`；另外分发时应保留的 LGPL/GPLv2 文本见 `licenses/` 目录

APK 的 `lib/<abi>/` 内包含 `libffmpeg.so`（即 Termux 的 `ffmpeg` 可执行文件改名）与每套约 98 个运行库（清单见 `BUNDLED_FFMPEG_LIBS.txt`），按 CPU 架构分 APK 打包。为满足 Android 安装器「lib*.so」的命名要求，库文件名与 ELF 内的 DT_NEEDED/SONAME 字符串被等长替换（例如 `libavcodec.so.63` → `libavcodec_63.so`）；`ffmpeg` 改为 `libffmpeg.so`。库代码与编译选项未作修改。
其中包含的主要外部库（各自遵循其许可证）：

- x264、x265、xvidcore、libvidstab、librubberband：GPL（x264/x265/xvid 为 GPLv2，libvidstab 为 GPLv3，rubberband 为 GPLv2）
- LAME (`libmp3lame`)、libplacebo：LGPL
- libopus、libvorbis、libvpx、dav1d、libaom、SVT-AV1、libjxl、libwebp、libvmaf：BSD 系
- OpenSSL：Apache-2.0；libcurl：curl 许可证；zlib：zlib 许可证
- libass、freetype、harfbuzz、fontconfig、fribidi、libxml2、libssh、libsrt、libmysofa、libopenmpt、libgme 等：各自许可证（详见 Termux 对应软件包）

Termux 软件包的许可证元数据与补丁见 https://github.com/termux/termux-packages 。重新分发 APK 时，请保留本说明、随附许可证文本，并提供上述源码获取方式（GPLv3 第 6 条）。

## 2. AndroidLiquidGlassView（MIT）

- 项目：https://github.com/QmDeve/AndroidLiquidGlassView
- 许可证：MIT License
- Copyright (c) 2025-2026 Donny Yang
- 用途：`关于 / 赞赏 / 声明 / 设置` 四标签分段滑块与内容切换的液态玻璃效果（AGSL 折射、色散、模糊、着色器）
- 本 APK 中已打包：`com.qmdeve.liquidglass.*` 类与 `assets/liquidglass_effect.agsl`
- 修改说明（MIT 允许修改，保留版权与许可声明即可）：
  - 着色器从 `res/raw` 改为从 `assets/liquidglass_effect.agsl` 读取；
  - 去掉了可选的弹性/拖拽动画依赖（`androidx.dynamicanimation`），`LiquidTracker` 改为空实现；
  - 使用最小化的 `androidx.annotation` 注解桩，避免引入额外依赖；
  - `LiquidGlassView` 用于标签分段滑块，并配合自定义的触摸拖动逻辑。

MIT 许可证全文：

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

## 3. Termux packages

- https://github.com/termux/termux-packages
- 仅作为 FFmpeg 二进制与运行库的构建来源；各软件包遵循各自许可证（GPL/LGPL/BSD/Apache 等），详见该仓库各包目录。

## 4. Apple Design Skill（MIT，仅参考）

- https://github.com/dickwu/apple-design-skill
- MIT License，Copyright (c) 2026 Peilin Wu
- 仅作为界面设计规范参考，未将该项目代码或 Apple 官方素材/字体/图标打包进 APK；因此不构成对 APK 的额外许可义务，仅作致谢与引用。
- 许可证全文：https://github.com/dickwu/apple-design-skill/blob/main/LICENSE

## 5. 应用自身代码

BiliAudio 的应用自身代码与文档为闭源专有软件，版权归作者所有（见 `LICENSE`），源代码不随公开发布提供；本文件仅涵盖第三方组件的许可信息。

## 6. 应用内许可查看

「声明」页内置了本说明、FFmpeg 组件清单与 GPL/LGPL/Apache 许可证全文，可离线查看；仓库同样随附 `licenses/` 与 `BUNDLED_FFMPEG_LIBS.txt`。

## 7. 素材（非开源许可）

应用图标由 ChatGPT 生成（AI 生成）后由应用作者用作图标；赞赏码插画由应用作者提供。其余素材的版权归属与授权情况需由发布者确认；详见 `COPYRIGHT_REVIEW.md`。

---

> 本文件是工程层面的许可清单，不构成法律意见。如对分发义务有疑问，请咨询专业人士。
