<p align="center">
  <img src="assets/banner.png" width="100%" alt="Souti 搜题助手 v2.0.0 — 100% 本机离线 OCR 题库搜题工具">
</p>

<p align="center">
  <a href="https://github.com/qingtianes/Souti/releases/latest">
    <img src="https://img.shields.io/badge/Release-v2.0.0-1D9E75?style=for-the-badge&logo=android&logoColor=white" alt="Latest Release v2.0.0">
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/HarmonyOS-%E5%8D%93%E6%98%93%E9%80%9A%E5%AE%9E%E6%B5%8B-0F766E?style=for-the-badge" alt="HarmonyOS 卓易通实测">
  <img src="https://img.shields.io/badge/Offline-100%25%20%E6%9C%AC%E6%9C%BA%E7%A6%BB%E7%BA%BF-0B151B?style=for-the-badge" alt="100% Offline">
  <img src="https://img.shields.io/badge/Privacy-%E9%9B%B6%E8%B4%A6%E5%8F%B7%20%C2%B7%20%E9%9B%B6%E4%B8%8A%E4%BC%A0-1E293B?style=for-the-badge" alt="Zero Upload">
</p>

<p align="center">
  <a href="https://github.com/qingtianes/Souti/releases/latest"><strong>⬇️ 前往下载 v2.0.0 正式版 APK</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#一发入魂核心流程">核心流程</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#实机界面预览">界面预览</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#场景速查该选哪种模式">场景速查</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#快速上手">快速上手</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#下载与校验">校验与升级</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#开发预告与路线图">开发预告</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="docs/FAQ.md">常见问题</a>
</p>

---

## 一发入魂：核心流程

<p align="center">
  <img src="assets/workflow-hero.png" width="100%" alt="题库导入 → OCR 识别 → 答案输出">
</p>

> **Souti（搜题助手）** 是一款专为私有题库打造的 **100% 本机离线 Android 搜题与刷题转换工具**。导入你自己的题库后，无需联网、无需登录，随时通过 **浮窗绿框 / 全屏读屏 / 紧凑摄像头扫码** 毫秒级匹配完整答案与公式图片。

---

## 为什么选择 Souti v2.0？

| 核心维度 | 亮点说明 |
| :--- | :--- |
| 🔒 **100% 本机离线隐私** | 题库解析、离线中文 OCR、题目匹配、佛脚导出全部在本机完成；无账号系统、无云端上传，已关闭系统云备份与换机数据迁移 |
| ⚡ **浮窗 · 读屏 · 扫码三合一** | **浮窗**拖动丝滑跟手、切题连续追识；**读屏**整屏多题按序排布、自窗遮罩防自读；**扫码**紧凑零变形宽幅取景带（75%–82% 超大答案区），暂停/关闭即刻释放相机 |
| 📄 **多格式与图文公式通吃** | 支持 `.txt`（UTF-8 / UTF-16 / GB18030 自动识别）、`.docx`、`.xls` 与**文字版 `.pdf`**，原序保留题干图、答案图与选项 A–G 公式图 |
| 🎯 **高容错智能匹配引擎** | 统一 `0～100` 相关度评分；支持题干片段、乱序选项、计算题关键数字加权与正确答案正文反查，应对 OCR 错字更稳健 |
| 🎓 **内置佛脚刷题转换器** | 直接将原始题库文档临时转换为标准佛脚刷题 `.xls`（支持嵌入题干/答案/选项图），附带题型统计与覆盖率预检，不污染本地题库 |
| 📱 **双生态实测流畅兼容** | 支持 Android 8.0+（`arm64-v8a` / `armeabi-v7a` / `x86_64`），并在 **HarmonyOS 卓易通** 真机实测完整跑通浮窗、读屏与扫码 |

---

## 实机界面预览

<p align="center">
  <img src="assets/showcase-ui.png" width="100%" alt="Souti v2.0.0 实机界面预览：浅色玻璃首页、深色夜览模式、浮窗绿框秒识、全屏多题读屏">
</p>

---

## 场景速查：该选哪种模式？

| 你的使用场景 | 推荐模式 | 体验特点 |
| :--- | :---: | :--- |
| 手机刷题 App，一次聚焦 1 道题 | **浮窗搜题** | 绿框可自由拖动/缩放，松手即识；独立输出窗支持拖动、40% 限高滚动与富图显示，支持手动搜题与悬浮圆点最小化 |
| 手机刷题 / 模拟卷，一屏出现多道题 | **读屏搜题** | 全屏自动识别并按页面顺序切分多题，自带遮罩防自读，独立小窗可拖动、缩放、暂停与最小化 |
| 题目在**电脑屏幕**或**纸质试卷**上 | **扫描搜题** | 顶部固定紧凑零变形取景带（支持单/双行快切）、点按对焦、双指/倍镜缩放，答案区占满 75%–82% 视野；暂停或关闭秒释摄像头 |
| 想把杂乱原题库转进「佛脚刷题」记背 | **佛脚刷题导出** | 临时解析 TXT / Word / PDF / Excel，预检题型分布后直接生成带图 `.xls`，不写入本地题库 |

---

## 支持的题库格式

| 格式 | 支持情况 | 关键特性与建议 |
| :--- | :---: | :--- |
| **`.txt`** | ✅ 原生支持 | 自动识别 UTF-8 / UTF-16 / GB18030（GBK）中文编码；兼容有序号、空行分隔与无序号选项对齐 |
| **`.pdf`** | ✅ 富图支持 | 需为**文字版 PDF**；按页面坐标原序提取文字与题干/答案/选项公式图片（纯扫描图片版需先 OCR） |
| **`.docx`** | ✅ 原生支持 | 保留段落边界；若 Word 文档内含大量浮动公式/选项图，建议先用 WPS/Word 另存为 PDF 再导入或转换 |
| **`.xls`** | ✅ 原生支持 | 支持多 Sheet、表头别名、公式求值、乱序选项与同格换行选项（`.xlsx` 请先另存为 `.xls`） |

---

## 快速上手

1. **导入并勾选题库**：打开首页「题库」→「智能导入」选择文件，导入后进入「题库总览」勾选启用并点右上角「确认」。
2. **按场景选择搜题方式**：首页点击「浮窗搜题」「读屏搜题」或「扫描搜题」，按提示授予对应权限。
3. **即刻出答案**：框住题目或对准取景带，本地离线 OCR 自动识别并输出完整题干、选项与富图答案。

> 更多细节操作、机型说明与排错指南，详见下方专题文档：
> [📖 完整使用说明](docs/USAGE.md) · [📱 设备兼容与已知情况](docs/COMPATIBILITY.md) · [❓ 常见问题 FAQ](docs/FAQ.md) · [📝 更新日志](CHANGELOG.md)

---

## 下载与校验

请始终仅从本仓库的 [**Releases 页面**](https://github.com/qingtianes/Souti/releases/latest) 获取正式安装包，切勿安装来历不明的二次打包文件。

- **当前正式版**：[`v2.0.0`](https://github.com/qingtianes/Souti/releases/tag/v2.0.0)（`Souti-v2.0.0-release.apk`，`42.32 MB`）
- **覆盖升级**：支持直接覆盖安装在 `v1.2.0` 上，首次启动自动无损迁移旧题库、勾选状态、PDF 图片与全部设置/深浅主题。
- **系统要求**：Android 8.0 及以上（API 26+），内置 `arm64-v8a` / `armeabi-v7a` / `x86_64`。

<details>
<summary><strong>🔐 展开查看 v2.0.0 安装包 SHA-256 与校验命令</strong></summary>

<br>

- 文件名：`Souti-v2.0.0-release.apk`（`44,378,001` 字节）
- SHA-256：

```text
1FC79DBB557A013BB725624971E227113799E37963CBD40BE0F75198D2231426
```

Windows PowerShell 校验：

```powershell
Get-FileHash .\Souti-v2.0.0-release.apk -Algorithm SHA256
```

macOS / Linux 校验：

```bash
sha256sum Souti-v2.0.0-release.apk
```

</details>

---

## 开发预告与路线图

> 以下为正在内部开发与真机打磨中的后续版本预告，尚未公开发布安装包；当前正式下载请以上方 **`v2.0.0`** 为准。

| 路线 | 预计亮点 | 当前状态 |
| :--- | :--- | :---: |
| **Android `v2.1`** | 统一视觉骨架与 **4 套浅色 / 夜间双色皮肤（共 8 主题）**；正确答案整行高亮与透明沉浸式状态栏；全新 **浅色 2.5D 立体玻璃方块图标**；进一步增强 DOCX 自动编号与媒体图、行内/换行选项、PDF 断句及 `.xls` 三列判断/填空解析 | 开发与验证中 |
| **HarmonyOS 原生版** | 基于 **HarmonyOS 7.0（API 26）** 独立原生开发（独立包名，可与卓易通共存），支持 `TXT` / `DOCX` / `PDFKit` 导入、**整屏读屏搜题（整页按序输出 + 防自读 + 折叠手搜防误切）** 与满版浅色自适应图标 | 内部真机实测中 |

- **HarmonyOS 已知边界说明**：受系统平台限制，手机端不提供透明框扫与折叠外屏适配；`.xls` 与佛脚导出仍在开发中；摄像头扫描模块暂保持冻结。

---

## 隐私、反馈与声明

- **隐私承诺**：OCR、截屏、摄像头画面、题库匹配与佛脚导出全部在本机离线运行，应用无账号系统、不收集用户题库，详见 [PRIVACY_POLICY.md](PRIVACY_POLICY.md)。
- **问题反馈**：欢迎在 [Issues](https://github.com/qingtianes/Souti/issues) 提交建议或缺陷报告。提交截图或样例前，请务必先删除姓名、账号、单位、真实考题原件等敏感信息。
- **发行与版权**：本仓库仅用于公开发布、使用文档与用户支持，不包含应用源代码。Souti 为专有软件，公开下载不代表开放源代码或授权再分发；第三方开源组件仍适用其原始许可证，详见 [LICENSE.md](LICENSE.md) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
