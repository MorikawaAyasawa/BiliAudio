# 源代码获取说明（BiliAudio 1.0，FFmpeg LGPL-only 构建）

BiliAudio 应用自身代码为**闭源专有软件**，不在本说明的源码提供范围内。

本说明用于满足应用程序内第三方组件（FFmpeg、LAME、Opus）的许可证义务。

## 内置的 FFmpeg 构建

- 版本：FFmpeg 9.1（源码标签 `n9.1`）
- 许可证：LGPL v2.1 或更高版本（`--disable-gpl --disable-nonfree --disable-version3`，未启用 GPL 模块）
- 依赖：
  - libmp3lame 3.100（LGPL-2.0）
  - libopus 1.5.2（BSD-3-Clause）
- 每个 ABI 生成一个独立的 `libffmpeg.so`（ELF 可执行文件）；libmp3lame/libopus 静态链接进该文件，FFmpeg 动态链接 Android 系统库
- App 通过 `ProcessBuilder` 以独立进程调用该文件，不通过 JNI 链接 FFmpeg

## 对应源码

- FFmpeg 9.1：https://github.com/FFmpeg/FFmpeg/archive/refs/tags/n9.1.tar.gz （或 https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz）
- LAME 3.100：https://mirrors.tuna.tsinghua.edu.cn/debian/pool/main/l/lame/lame_3.100.orig.tar.gz
- Opus 1.5.2：https://downloads.xiph.org/releases/opus/opus-1.5.2.tar.gz

发布附件 `BiliAudio-1.0-ffmpeg-sources.tar.xz` 包含上述三个组件的源码归档、构建脚本 `build_ff_lgpl.sh` 与许可证文本。`BiliAudio-1.0-licenses.zip` 的 `tools/` 目录亦提供构建脚本。

## 构建配置（每个 ABI）

关键配置：

```
--enable-cross-compile --target-os=android --arch=<arch> --cpu=<cpu> --disable-gpl --disable-nonfree --disable-version3 --disable-autodetect --disable-everything --disable-doc --disable-debug --disable-shared --enable-static --disable-ffplay --disable-ffprobe --disable-avdevice --disable-swscale --disable-network --disable-asm --enable-small --enable-protocol=file --enable-demuxer=mov,mp3,flac,ogg,wav,aac,image2,jpeg_pipe --enable-decoder=aac,mp3,mp3float,flac,opus,vorbis,mjpeg,pcm_s16le,pcm_s16be --enable-encoder=libmp3lame,aac,libopus,flac,pcm_s16le --enable-muxer=mp3,ipod,mov,mp4,ogg,flac,wav --enable-parser=aac,flac,mpegaudio,mjpeg --enable-bsf=aac_adtstoasc --enable-filter=aresample --enable-libmp3lame --enable-libopus
```

- libmp3lame：`./configure --host=<triple> --disable-shared --enable-static --disable-frontend --disable-gtktest`
- libopus：`./configure --host=<triple> --disable-shared --enable-static --disable-doc --disable-extra-programs --disable-intrinsics`
- 各架构工具链：Termux clang 21 + NDK r27c sysroot/stub 库；源码未经修改

## 联系方式

如需要相应源码或有许可证问题，请联系：morikawaayasawa@gmail.com

应用内「声明 → 查看内置开源许可与许可证全文」可离线阅读相同许可信息。
