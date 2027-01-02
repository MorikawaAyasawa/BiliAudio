# BiliAudio 隐私政策

最后更新：2027-01-01

## 概述

BiliAudio（包名 `com.biliaudio.morikawaayasawa`）是一款在本地运行的 B 站视频音轨提取工具。我们**不收集、不上传、不出售**任何个人信息，也没有账号系统、统计 SDK 或广告 SDK。

## 本应用会访问哪些数据

1. **你输入的内容**：视频链接、BV 号、所选音质与格式、保存位置。这些只保存在本机内存/SharedPreferences 中，用于完成转换。
2. **网络请求**：为解析视频并下载音频，应用会访问：
   - `api.bilibili.com`（获取视频信息与音频流地址）
   - `www.bilibili.com` / `b23.tv`（解析短链跳转）
   - B 站返回的音频 CDN 地址（下载音频流）
   - GitHub 公开公告文件（`raw.githubusercontent.com`、`api.github.com` 或 `cdn.jsdelivr.net`），用于读取应用公告；不发送任何个人数据
   这些请求由你的设备直接发往上述服务，遵循各服务自身的隐私政策；本应用不经过任何自建服务器。

   应用会向 B 站请求匿名设备标识（buvid3 / buvid4），仅在内存中用于接口请求，不会保存在本地，也不会发送给 B 站以外的任何一方。
3. **本地存储**：
   - 导出的音频文件保存在你指定的位置，默认是公共目录 `Download/BiliAudio`；
   - 应用内部存储会保存选中的保存文件夹 URI、转换历史（标题、路径、URI、时间）、公告缓存与已读记录，以及最近崩溃日志（仅用于本地诊断）。转码组件随安装包提供，不在首次转换时释放。
   - 「导出诊断信息」由你主动触发，生成的文本只保存在 `Download/BiliAudio`，不会自动上传。
4. **通知**：转换进行时会在通知栏显示进度；Android 13 及以上需要你授予通知权限，未授权时转换仍可正常进行，只是通知栏不显示进度。

## 权限用途

- `INTERNET` / `ACCESS_NETWORK_STATE`：访问 B 站接口并下载音频
- `WRITE_EXTERNAL_STORAGE`（仅 Android 9 及以下）：写入公共 Download 目录
- `POST_NOTIFICATIONS`（可选）：显示后台转换进度
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC`：在切后台/锁屏时继续完成转换

## 数据共享

本应用不向任何第三方出售或共享用户数据。音频与链接仅发往 B 站及其 CDN。

## 儿童隐私

本应用不面向 13 岁以下儿童，也不会有意收集儿童信息。

## 变更

隐私政策如有变更，会随版本更新在本文件中说明。

## 联系方式

- 开发者邮箱：morikawaayasawa@gmail.com
- GitHub Issues：https://github.com/MorikawaAyasawa/BiliAudio/issues
