# 源代码与许可证获取说明（BiliAudio 1.0）

BiliAudio 1.0 分发时包含以下第三方二进制：

- FFmpeg 9.1 及运行库：来自 Termux `ffmpeg` 9.1-6 的各架构构建（aarch64、arm、i686、x86_64），以 JNI 原生库形式放在 `lib/<abi>/`。
- Termux 构建启用了 GPLv3（`--enable-gpl --enable-version3`）；随附的其它库各自遵循 GPLv2 / LGPL / BSD / Apache 等许可证。
- AndroidLiquidGlassView（MIT）：已集成到应用中，MIT 许可与版权声明保留在 `THIRD_PARTY_NOTICES.md`。

## 对应源码获取方式

- FFmpeg 9.1 官方源码：https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz （或 https://ffmpeg.org/download.html）
- Termux 的 FFmpeg 构建配方、补丁与各依赖库构建脚本：
  https://github.com/termux/termux-packages/tree/master/packages/ffmpeg
  以及 `termux-packages` 仓库中各依赖包目录（x264、x265、lame、opus、vorbis、aom、dav1d、SVT-AV1 等）。
- 本应用对 FFmpeg 二进制**唯一的改动**是：将 Termux 的 `ffmpeg` 可执行文件改名为 `libffmpeg.so`，将各运行库改为 `lib*.so` 文件名，并把 ELF 中 `DT_NEEDED` / `SONAME` 字符串等长替换为对应新名字（例如 `libavcodec.so.63` → `libavcodec_63.so`）。库代码与编译选项未作修改。完成该改动的脚本 `native_repack.py`、抓取 Termux 其它架构依赖的 `abi_prepare.py` 随本发布包的许可证附件（`BiliAudio-1.0-licenses.zip`）中的 `tools/` 提供。
- 应用自身代码为闭源专有软件，源代码不公开；本说明仅用于提供第三方（尤其是 FFmpeg）对应源码的获取方式。
- 若无法通过上述地址获取对应源码，或需要以其它方式取得源码包，请联系 morikawaayasawa@gmail.com；我们将按 GPLv3 的要求，在合理时间内提供对应源码或书面的源代码获取要约。

## 第三方许可文本

- `licenses/GPL-3.0.txt`、`licenses/LGPL-3.0.txt`、`licenses/GPL-2.0.txt`、`licenses/LGPL-2.1.txt`、`licenses/Apache-2.0.txt`
- 应用内「声明 → 查看内置开源许可与许可证全文」可离线阅读同样内容。
- 随包库清单见 `BUNDLED_FFMPEG_LIBS.txt`；完整组件说明见 `THIRD_PARTY_NOTICES.md`。

> 本说明为工程层面的合规材料，不构成法律意见。
