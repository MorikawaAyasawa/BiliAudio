# 版权与第三方许可核查记录（BiliAudio 1.0）

核查日期：2027-01-01
范围：APK 及其发布资料中使用的代码、库、素材与名称。

## 一、已打包的第三方代码

| 组件 | 许可证 | 版权方 | APK 中是否包含 | 处理 |
| --- | --- | --- | --- | --- |
| FFmpeg 9.1（自定义 LGPL-only 音频构建） | LGPLv2.1+（关闭 GPL/nonfree/version3） | FFmpeg 贡献者 | 是（`lib/<abi>/libffmpeg.so`，单个独立可执行文件） | 保留版权与 LGPL 声明，随包附 LGPL 全文、构建配置与对应源码获取方式；源码归档与构建脚本随 Release 提供 |
| libmp3lame 3.100 | LGPL-2.0 | LAME 贡献者 | 是（静态链接进 libffmpeg.so） | 保留 LGPL-2.0 全文与源码获取方式 |
| libopus 1.5.2 | BSD-3-Clause | Xiph.Org 等贡献者 | 是（静态链接进 libffmpeg.so） | 保留 BSD 许可与版权声明 |
| AndroidLiquidGlassView（含 AGSL 着色器） | MIT | Copyright © 2025-2026 Donny Yang | 是（代码与 shader） | 保留 MIT 版权与许可文本；修改已注明 |
| AndroidLiquidGlassView 的注解桩 | 本项目自写的最小注解 | 本项目 | 是 | 无第三方版权问题 |
| Apple Design Skill | MIT（Copyright © 2026 Peilin Wu） | Peilin Wu | 否（仅设计参考，未打包代码/素材） | 文档致谢即可 |

结论：**代码/库层面未发现许可冲突**，前提是：
1. AndroidLiquidGlassView 的 MIT 版权与许可声明保留在仓库与发布页；
2. 补齐 FFmpeg（LGPLv2.1+）、LAME（LGPL-2.0）与 Opus（BSD-3-Clause）的许可材料：随发布附 `licenses/LGPL-2.1.txt`、`licenses/LGPL-2.0.txt`、`licenses/BSD-3-Clause.txt`、`licenses/MIT.txt`、组件清单、源码归档 `BiliAudio-1.0-ffmpeg-sources.tar.xz` 与构建脚本；App 以独立进程调用 `libffmpeg.so`，不通过 JNI 链接 FFmpeg，应用自身代码保持闭源。

## 二、需要你确认或处理的潜在纠纷点

### 1. 应用图标与赞赏码插画（图标来源：ChatGPT 生成）
- 应用图标（粉色机器人+耳机）已注明由 ChatGPT 生成（AI 生成）并用作本软件图标。请保留生成记录/对话截图，并按 OpenAI 的使用条款核对生成内容的使用与归属条款；同时留意生成图是否与已有作品/角色形象高度相似。
- 赞赏码插画（粉发动漫角色、文字排版）由作者提供；如来自网络、他人绘制或同人作品，公开前需要取得授权或替换。
- 建议：仓库中保留图标来源说明；赞赏码素材若无法确认授权，换成原创或可商用素材。

### 2. 应用名与文案中的 “Bili”/“B站”（商标风险）
- 应用名 `BiliAudio`、包名含 `biliaudio`，界面与 README 多处使用“B站 / bilibili”字样，且软件与哔哩哔哩官方无关。
- 这属于商标/仿冒风险而非开源许可问题：名称可能被认为与哔哩哔哩存在关联。项目内已加“与官方无关”的声明，但声明不能消除商标混淆风险。
- 建议：若要长期公开运营，考虑改为不含 “Bili/B站” 的独立名称，并避免在图标/文案中使用与官方近似的视觉元素。

### 3. 抓取 B 站音频的功能（平台条款与内容版权风险）
- 应用通过 B 站公开接口解析并下载视频音轨。即使只用于个人学习/备份，这类工具也可能违反 B 站用户协议，并涉及视频/音频著作权。
- 免责声明可以降低主观恶意、但不能完全免除责任。建议：
  - 不绕过登录/付费/会员限制，不做批量下载，不提供付费内容获取；
  - 发布页醒目标注“仅供个人学习、备份使用，请勿传播或商用”；
  - 提供权利人下架/联系渠道，收到通知及时处理；
  - 不内置任何音乐/音频内容，也不预置绕过限制的功能。

### 4. 赞赏码（平台与支付规则）
- 赞赏码是个人收款码图片，不属于版权问题；但在应用商店分发时可能触发应用内支付/打赏规则。GitHub Releases 发布一般不受商店这类规则约束。

### 5. 第三方项目的商标/名称引用
- AndroidLiquidGlassView、FFmpeg、Termux、Apple Design Skill 等名称仅用于说明与致谢，未暗示其对本应用的背书。

## 三、建议在发布前完成的动作

- [ ] 把 `THIRD_PARTY_NOTICES.md`、`licenses/`、`BUNDLED_FFMPEG_LIBS.txt` 一起放进 GitHub 仓库；
- [ ] Release 正文或 README 中写明 FFmpeg 对应源码地址；
- [ ] 确认图标与赞赏码插画的版权/授权，无法确认则替换；
- [ ] 决定是否把应用名改成不含 “Bili” 的名称；
- [ ] 加一个版权投诉/下架联系方式（邮箱）；
- [ ] 保留应用内“声明”中的版权与来源片段。

> 本记录为工程层面核查，不构成正式法律意见。
