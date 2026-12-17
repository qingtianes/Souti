# 第三方开源组件声明

Souti 是专有软件，但包含第三方开源组件。以下清单用于履行版权和许可证告知义务；各组件仍适用其原始许可证。

## 主要组件

| 组件 | 用途 | 许可证 |
|---|---|---|
| AndroidX Core / Lifecycle / Activity / Jetpack Compose | Android 界面与生命周期组件 | Apache License 2.0 |
| AndroidX Room 2.8.5 | 本地 SQLite 题库持久化 | Apache License 2.0 |
| AndroidX CameraX 1.7.0 | 摄像头实时取景与帧分析 | Apache License 2.0 |
| Kotlin 标准库及 kotlinx.coroutines 1.11.0 | Kotlin 运行时与异步协程 | Apache License 2.0 |
| Google ML Kit Text Recognition（Chinese 16.0.1） | 本地离线中文 OCR | Google 相关条款及随组件提供的第三方声明 |
| PdfBox-Android 2.0.27.0 | PDF 文字与图片解析 | Apache License 2.0 |
| Bouncy Castle 1.72 | PdfBox-Android 传递依赖 | Bouncy Castle License |
| Apache POI（Android 适配版 poi-android 3.17，基于 Apache POI 3.17） | `.xls` 文件读写与图片嵌入 | Apache License 2.0 |
| Apache Commons Codec 1.23.0 | 配合 POI 写入图片摘要计算 | Apache License 2.0 |

## 许可证文本

Apache License 2.0：
https://www.apache.org/licenses/LICENSE-2.0

Bouncy Castle License：
https://www.bouncycastle.org/licence.html

Google ML Kit 条款：
https://developers.google.com/terms

## Apache POI 说明

Souti 使用 Apache POI 的 Android 适配版 poi-android（3.17，基于 Apache POI 3.17）读写旧式 `.xls` 文件，未修改其上游源代码。Apache POI 及其适用传递依赖按 Apache License 2.0 或各自原始许可证分发。
