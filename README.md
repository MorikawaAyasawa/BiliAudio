# BiliAudio - Android B站视频转音频工具

BiliAudio 是一款轻量级 Android Bilibili
音频提取工具，支持将 B 站视频转换为
MP3、M4A、OGG、FLAC、WAV 等音频格式。

![BiliAudio 功能简介](docs/banner.png)

> **使用前请阅读：[用途声明与免责声明](DISCLAIMER.md)。**  
> 本应用与哔哩哔哩无隶属、合作、授权或认可关系，仅用于个人学习、研究、备份与音频格式转换；请勿用于侵权、登录/会员/付费内容绕过、大规模抓取或商业传播。


把 B 站视频里的音频提取出来的 Android 小工具：粘贴 BV 号 / b23.tv 短链 / 完整视频链接 → 选择音质与输出格式 → 一键导出 MP3 / M4A / OGG / FLAC / WAV。

- 包名：`com.biliaudio.morikawaayasawa`
- 版本：`1.0`（versionCode 1）
- 架构：arm64-v8a / armeabi-v7a / x86_64 / x86，按 CPU 架构分别打包（见「安装」）
- 系统要求：Android 7.0（API 24）及以上
- targetSdk：34（Android 14）
- 大小：约 2 MB（随 CPU 架构不同；内置 LGPL-only 音频版 FFmpeg）
- 应用图标来源：由 ChatGPT 生成（AI 生成）
- 闭源软件：仅公开发布编译后的安装包与文档，应用源代码不公开

## 功能

- 支持 BV 号、AV 号、`b23.tv` 短链、`bilibili.com` 完整链接；能从 B 站分享文本中自动提取链接
- 解析后弹窗确认：显示标题、UP 主、时长、实际音源码率与预计大小，可直接改分P、音质、格式、码率；音质/格式变化时预计大小同步更新
- 多 P 视频可在确认弹窗里勾选多个分P，依次导出并分别保存、记入历史
- 单条转换关闭「转换前确认」时，多P视频会先弹出多选分P对话框
- 只下载音频流，并可选择音质档位（最高可用 / 192K / 132K / 64K）
- 输出格式：MP3、M4A (AAC)、OGG (Opus)、FLAC、WAV；MP3/M4A/OGG 可选输出码率（自动或 96–320 kbps）
- FLAC / WAV 等无损格式自动禁用输出码率
- 转码时写入标题与 UP 主元数据（MP3 使用 ID3v2.3）；MP3/M4A/FLAC 可嵌入封面（开关，默认开）
- FLAC 可选压缩级别 0/5/8/12；其他格式不受影响
- 「保存字幕歌词（LRC）」功能暂时无法使用：设置行旁有「!」说明，点击会提示等待后续修复并可直接跳转赞赏码
- 默认保存到公共下载目录 `Download/BiliAudio`（Android 10+ 经 MediaStore 写入，无需存储权限）
- 可自选保存文件夹（SAF），可一键「恢复默认路径」
- 支持从 B 站 App「分享到 BiliAudio」，或直接点击 `b23.tv` 链接打开
- 转换过程中可取消；取消时会关闭所有相关弹窗（含确认弹窗内的二级选择框）
- 转换过程中由前台服务保活，通知栏显示进度；完成后发送通知
- 转换完成后显示「打开保存位置」「播放试听」「分享文件」
- 批量转换：一条输入里放多个链接或 BV/AV 号；可设置并发数（1–3），逐条显示等待/进行中/完成/失败/已跳过/已暂停状态
- 批量失败项可只重试失败项；批量多P可设置默认第一P或逐个询问（逐个询问时支持多选、全选/反选/按范围、跳过此视频）
- 批量队列可暂停/恢复并持久化：取消或系统超时会保留未完成项，重启 App 后可点「继续未完成队列」接着转换
- 「仅 Wi‑Fi 下载」开关：仅在 Wi‑Fi 下开始/继续转换
- 最近转换历史：保存最近 200 条，默认显示 20 条并可展开全部；支持搜索；每条可打开 / 分享 / 移除 / 删文件，可点按播放
- 设置页：深色模式（跟随系统 / 浅色 / 深色）、转换前确认、完成通知、写入元数据、批量多P处理、批量并发数（1–3）、仅 Wi‑Fi 下载、文件名格式、FLAC 压缩级别、写入歌曲封面、保存字幕歌词、通知权限入口、导出诊断信息；记住上次的音质/格式/码率
- 公告功能：右上角铃铛查看仓库公告；重要公告在启动时弹窗，普通公告只在公告列表显示；不发送系统通知
- 「声明」页可查看内置的第三方组件说明、FFmpeg 组件清单与 LGPL/BSD/MIT 许可证全文，无需联网
- 关于页可「打开 GitHub 项目主页」「检查更新」（请求 GitHub Releases，比较版本号并打开发布页）
- 崩溃自动记录到应用私有目录；「导出诊断信息」会生成包含设备、版本、组件状态、设置、最近错误、FFmpeg 版本与崩溃日志的文本文件到 `Download/BiliAudio`，导出后可直接分享
- 深色模式：设置页可选「跟随系统 / 浅色 / 深色」，立即生效并记住选择；旧的桌面组件跟随系统
- 右上角「⋯」面板：关于 / 赞赏 / 声明 / 设置（液态玻璃分段滑块，可跟手拖动；Android 13+ 使用 AndroidLiquidGlassView 的 AGSL 折射效果）
- 下载断点续传（同一链接重试时用 HTTP Range 续传）

## 安装

1. 在 Releases 下载与设备 CPU 架构匹配的 APK：
   - `BiliAudio-1.0-arm64.apk`（推荐：普通安卓手机 64 位）
   - `BiliAudio-1.0-arm.apk`（老款安卓手机 32 位）
   - `BiliAudio-1.0-x86_64.apk`（电脑模拟器 64 位 x86）
   - `BiliAudio-1.0-x86.apk`（老电脑模拟器 32 位 x86）
2. 允许「安装未知来源应用」后安装。

> 许可证附件 `BiliAudio-1.0-licenses.zip`（许可证说明，不用管）与 `BiliAudio-1.0-ffmpeg-sources.tar.xz`（第三方源码，不是 App 源码，不用管）不是安装包，普通用户不需要下载。

转码组件为单个 `libffmpeg.so`（LGPL-only 音频版），放在 APK 的 `lib/<abi>/` 中，安装时由系统释放到应用的 nativeLibraryDir；App 通过独立进程调用它。**首次转换不需要再向应用数据目录释放约 100 MB 组件**，也不再额外占用这部分空间。

APK 签名证书（SHA-256）：`9c3c4c80383c49f581049d7adb977d4e35c1c1b577813e584ce112ba5a2b21be`

## 使用

1. 在 B 站复制视频链接（或分享到本应用）；
2. 粘贴到输入框（右上角有「粘贴」按钮）；
3. 选择音质与输出格式；
4. 直接点「一键转换」默认存到 `Download/BiliAudio`；
5. 想换目录点「选择文件夹」，想还原点「恢复默认路径」。

说明：导出的是视频的完整音轨（含人声），不做人声/伴奏分离。

## 权限说明

| 权限 | 用途 |
| --- | --- |
| `INTERNET` / `ACCESS_NETWORK_STATE` | 访问 B 站公开接口并下载音频流 |
| `WRITE_EXTERNAL_STORAGE`（仅 Android 9 及以下） | 写入公共 Download 目录 |
| `POST_NOTIFICATIONS`（Android 13+，可选） | 在通知栏显示转换进度 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` | 后台转换保活 |

## 已知限制与兼容性说明

- **分架构 APK**：每个 APK 只包含一个 ABI 的单个 `libffmpeg.so`，需下载与设备匹配的版本；装错架构时转换会给出中文提示。x86/x86_64 版本面向模拟器与 x86 设备，未在真机完整回归。
- **不登录 B 站**：只能获取匿名可用的音频流（一般最高约 192K AAC）；任何需要登录/大会员的更高音质不可用。
- **依赖 B 站公开接口**：接口、风控策略可能变化，若某天失效需等更新。遇到 412/403 通常是风控，请稍后再试。
- **targetSdk 34**：自 1.0 起从 28 升级到 34；FFmpeg 以单个 `libffmpeg.so` 打包（作为独立可执行程序调用）以符合 Android 10+ 的 W^X 限制。本版在 Android 17（API 37）真机验证了单条转换、设置页、诊断导出；Android 7–16 的完整回归、深色模式、大字体、TalkBack、批量端到端尚未逐项跑完。
- **APK 体积已大幅缩小**：已改为自定义 LGPL-only 音频构建，每架构单个 `libffmpeg.so`（约 3 MB），不再内置完整视频/滤镜库。
- **语言**：界面目前仍为简体中文，英文界面尚未提供。
- **字幕歌词**：该功能已暂时停用（匿名接口通常拿不到 B 站字幕），设置行旁的「!」有说明；等待后续修复。
- **封面**：仅 MP3/M4A/FLAC 支持嵌入；OGG/WAV 跳过。个别视频封面地址失效时自动退回无封面转码。
- **文件夹选择器**：部分系统（如小米 DocumentsUI）会隐藏个别目录（实测 `DSH工作分区` 不在选择列表里）；需要指定目录可用系统文件管理器新建文件夹后再选。选择器已尽量从 Download 目录开始。
- 直播、互动视频、无音轨视频会给出错误提示，不支持转换。

## 版权与使用声明

本软件仅供个人学习、备份与格式转换使用。视频/音频的版权归原作者及哔哩哔哩所有，请勿传播、二次分发或用于商业用途。请遵守 B 站用户协议与相关法律法规。

本软件与哔哩哔哩（Bilibili）官方无关，未获得其授权或背书；请勿将本软件用于批量抓取或绕过付费/登录限制。

## 隐私

不收集任何个人数据、无统计 SDK、无账号体系。崩溃日志只写入应用私有目录；诊断信息只在用户主动点击导出时写入 `Download/BiliAudio`，不会自动上传。详见 [PRIVACY.md](PRIVACY.md)。

## 构建信息

- 编译：javac 21 / D8 使用 API 37 的 `android.jar`；资源链接 aapt2 使用 API 30 的 `android.jar`，targetSdk 34；apksigner 使用 v2 + v3 签名
- 内置转码组件：FFmpeg 9.1 自定义 LGPL-only 音频构建（`--disable-gpl --disable-nonfree --disable-version3`），静态链接 libmp3lame 3.100（LGPL-2.0）与 libopus 1.5.2（BSD-3-Clause）；每个 ABI 生成一个 `libffmpeg.so`，由 `build_ff_lgpl.sh` 构建；App 以独立进程调用，无 JNI 链接
- 原生库来自 `lib/<abi>/`，安装时由系统解压；APK 内 `resources.arsc` 未压缩且 4 字节对齐
- 四架构由本机 Termux clang 21 / Android NDK 27c sysroot 交叉编译；随包文件清单见 `BUNDLED_FFMPEG_LIBS.txt`
- 液态玻璃滑块：集成 AndroidLiquidGlassView（MIT）
- UI：原生 Android View，按 Apple HIG 原则自行绘制（未使用任何 Apple 资源）

FFmpeg（LGPLv2.1+）及其静态链接的 LAME、Opus 对应源码获取方式见 [SOURCE_OFFER.md](SOURCE_OFFER.md)。第三方许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)、许可证全文见 [licenses/](licenses/)、随包文件清单见 [BUNDLED_FFMPEG_LIBS.txt](BUNDLED_FFMPEG_LIBS.txt)（应用内「声明 → 查看内置开源许可」同样可读）。版权与许可核查记录见 [COPYRIGHT_REVIEW.md](COPYRIGHT_REVIEW.md)。

## 反馈

- GitHub Issues：https://github.com/MorikawaAyasawa/BiliAudio/issues
- 开发者邮箱：morikawaayasawa@gmail.com

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

本软件为闭源专有软件，版权归作者所有，见 [LICENSE](LICENSE)。未经书面许可不得复制、修改或再分发应用代码。第三方组件（FFmpeg、LAME、Opus、AndroidLiquidGlassView 等）遵循其各自许可证。
