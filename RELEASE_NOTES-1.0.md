# 📱 安卓专属｜BiliAudio 1.0 正式发布

把 B 站视频里的音轨，一键导出成 MP3 / M4A / OGG / FLAC / WAV。
**这是 Android 应用（不是电脑软件）**，安装包分架构提供，请按手机 CPU 选择下载。

## ✨ 亮点

- 🎵 5 种格式，FLAC 可选压缩级别，MP3 / M4A / FLAC 可嵌入封面
- 🪶 内置自定义 LGPL-only 音频版 FFmpeg（不包含 GPL 模块），APK 体积大幅缩小
- 🔔 公告功能：右上角铃铛查看公告；重要公告启动时弹窗，普通公告只在公告列表显示
- 📑 多P视频可多选（全选 / 反选 / 按范围）
- ⚡ 批量转换并发 1–3，队列可暂停 / 恢复
- 🌙 深色模式、横屏可用
- 📱 默认保存 Download/BiliAudio，可自选文件夹
- 🔒 无需登录、无广告、无统计；仅匿名获取 B 站公开音频流
- 🛠 内置开源许可与诊断导出

## 📥 下载哪个？

| 你的设备 / 用途 | 下载文件 | 备注 |
| --- | --- | --- |
| 普通安卓手机 / 平板（绝大多数） | [BiliAudio-1.0-arm64.apk](https://github.com/MorikawaAyasawa/BiliAudio/releases/download/v1.0/BiliAudio-1.0-arm64.apk) | ⭐ **推荐，只下载这个就行** |
| 老款 32 位安卓手机 | [BiliAudio-1.0-arm.apk](https://github.com/MorikawaAyasawa/BiliAudio/releases/download/v1.0/BiliAudio-1.0-arm.apk) | 32 位老设备 |
| 电脑 64 位模拟器 | [BiliAudio-1.0-x86_64.apk](https://github.com/MorikawaAyasawa/BiliAudio/releases/download/v1.0/BiliAudio-1.0-x86_64.apk) | 模拟器 / x86 设备 |
| 老电脑 32 位模拟器 | [BiliAudio-1.0-x86.apk](https://github.com/MorikawaAyasawa/BiliAudio/releases/download/v1.0/BiliAudio-1.0-x86.apk) | 32 位模拟器 / x86 设备 |
| 许可证说明 | [BiliAudio-1.0-licenses.zip](https://github.com/MorikawaAyasawa/BiliAudio/releases/download/v1.0/BiliAudio-1.0-licenses.zip) | 不用管：不是安装包 |
| FFmpeg 等第三方源码 | [BiliAudio-1.0-ffmpeg-sources.tar.xz](https://github.com/MorikawaAyasawa/BiliAudio/releases/download/v1.0/BiliAudio-1.0-ffmpeg-sources.tar.xz) | 不用管：不是 App 源码 |

## ⚖️ 用途声明与免责声明

本应用仅用于个人学习、研究、备份与音频格式转换，与哔哩哔哩无隶属、合作、授权或认可关系；不提供登录、会员或付费内容绕过功能。请勿用于侵权、大规模抓取、商业传播等用途。

完整声明见 [用途声明与免责声明](https://github.com/MorikawaAyasawa/BiliAudio/blob/main/DISCLAIMER.md)。

## ⚠️ 说明

- 系统要求 Android 7.0+，targetSdk 34
- 仅获取匿名可用的音频流
- LRC 字幕歌词暂时停用（设置页有说明）
- 签名证书 SHA-256：`9c3c4c80383c49f581049d7adb977d4e35c1c1b577813e584ce112ba5a2b21be`
- 闭源软件：仓库只发布安装包与文档，不提供应用源代码
- 转码组件：FFmpeg 9.1（LGPLv2.1+，--disable-gpl）、libmp3lame（LGPL-2.0）、libopus（BSD-3-Clause）；对应源码与构建脚本见 `BiliAudio-1.0-ffmpeg-sources.tar.xz`与 `BiliAudio-1.0-licenses.zip`
