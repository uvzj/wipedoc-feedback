# WipeDoc

**Offline PDF & Screenshot Redaction App — True Data Removal, Zero Uploads.**

[Website (EN)](https://wipedoc.goodhead.tech/) · [简体中文](https://wipedoc.goodhead.tech/zh/) · [繁體中文](https://wipedoc.goodhead.tech/zh-hant/) · [日本語](https://wipedoc.goodhead.tech/ja/) · [Support](https://wipedoc.goodhead.tech/support/) · [Privacy Policy](https://wipedoc.goodhead.tech/privacy/)

> Status: Submitted for App Store Review. Follow this repository for release notes, privacy architecture notes, and issue tracking.

---

## Why Standard Black Boxes Are Not Safe

Drawing a black rectangle over sensitive text in a PDF viewer or markup tool only **hides** it visually. The underlying text layer, search index, and embedded metadata (EXIF, author, edit history) often remain intact—anyone can copy, extract, or recover the original content.

WipeDoc is built to perform **true, irreversible redaction** locally on your device before you share a contract, screenshot, or document with colleagues, clients, or AI tools.

## Key Principles

* **100% On-Device Processing**: Detection and redaction run locally. Documents and screenshots are never uploaded to any remote server.
* **Works Offline**: Turn on Airplane Mode—WipeDoc works identically with zero network access.
* **True Content Removal**: Removes underlying sensitive text and metadata rather than merely placing an overlay on top.
* **Built for Everyday Workflows**: Ideal for contracts, invoices, chat screenshots, ID photos, and documents shared with AI assistants.

## How to Verify Offline Processing Yourself

1. Enable **Airplane Mode** (disable Wi-Fi and cellular data).
2. Import a test PDF or screenshot containing dummy sensitive info.
3. Run detection and redaction, then export the result.
4. Open the exported file in a PDF/text viewer and try selecting, copying, or searching the redacted area.

## Feedback & Bug Reports

Please open an **Issue** in this repository to report bugs, request features, or ask about redaction edge cases (do **not** attach real sensitive documents—use dummy/anonymized samples).

For direct inquiries, visit [WipeDoc Support](https://wipedoc.goodhead.tech/support/).

## Links

* Official Website: https://wipedoc.goodhead.tech/
* Privacy Policy: https://wipedoc.goodhead.tech/privacy/
* Terms of Service: https://wipedoc.goodhead.tech/terms/

---

<a id="zh-hans"></a>

# WipeDoc（简体中文）

**纯本地离线 PDF 与截图脱敏工具 —— 真销毁敏感数据，零上传。**

[官方网站](https://wipedoc.goodhead.tech/zh/) · [English](https://wipedoc.goodhead.tech/) · [繁體中文](https://wipedoc.goodhead.tech/zh-hant/) · [日本語](https://wipedoc.goodhead.tech/ja/) · [技术支持](https://wipedoc.goodhead.tech/support/) · [隐私政策](https://wipedoc.goodhead.tech/privacy/)

> 当前状态：已提交 App Store 审核。本仓库用于发布更新日志、隐私处理说明及问题反馈。

## 为什么普通“画黑条”并不安全？

在普通 PDF 阅读器或系统标注工具里用黑色画笔/矩形盖住敏感信息，很多时候只是**视觉遮挡**。PDF 的底层文字层、搜索索引以及文件元数据（EXIF、作者信息、修订记录等）依然存在——接收方只需全选复制或用工具解析，就能直接还原原文。

WipeDoc 专注于在分享合同、发票、聊天截图或**把文件发给 AI 助手之前**，在设备本地完成**不可逆的真脱敏处理**。

## 核心设计原则

* **100% 本地离线处理**：识别与抹除全部在设备端完成，文件绝不上传至任何服务器。
* **断网可用**：开启飞行模式后，核心脱敏流程照常工作。
* **真销毁原数据**：彻底移除敏感区域的底层文本与冗余元数据，而非简单覆盖一层色块。
* **覆盖高频场景**：合同与协议、财务账单、聊天记录截图、证件照片及 AI 对话前的隐私预处理。

## 如何自行验证“纯离线处理”？

1. 打开手机的**飞行模式**（关闭 Wi-Fi 和蜂窝网络）。
2. 导入一份包含**测试假数据**的 PDF 或截图。
3. 执行识别与脱敏并导出文件。
4. 在其他 PDF 阅读器或文本编辑器中尝试框选、复制或搜索被抹除的区域。

## 反馈与建议

欢迎在本仓库提交 **Issue** 反馈识别问题、建议新功能或报告 Bug。**请勿在 Issue 中上传真实敏感文件**，如需复现问题请使用脱敏后的测试样本。

如需联系开发者，请访问 [WipeDoc 技术支持](https://wipedoc.goodhead.tech/support/)。

## 相关链接

* 官方网站：https://wipedoc.goodhead.tech/zh/
* 隐私政策：https://wipedoc.goodhead.tech/privacy/
* 服务条款：https://wipedoc.goodhead.tech/terms/
