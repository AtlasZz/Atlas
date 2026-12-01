---
id: "12b03619-30d1-48db-90cb-b5646c3d44da"
title: "B站视频转攻略文档流水线（无字幕→本地 ASR→Univer A4→DOCX/PDF，2026-11）"
description: "《重生2》通关攻略产出的可复用工艺：B 站无字幕视频取音频、faster-whisper medium 中文转写与错字修正、Univer A4 排版与 print-pdf/docx 导出、.univer 源文件被会话占用的清理坑。"
status: "active"
created_at: "2026-11-29T15:02:00.348Z"
updated_at: "2026-11-29T15:02:00.348Z"
content_hash: "a73732151957e58e1aca17e4cdf33b36e4538cca407bf81b408c00748954c4d6"
source_paths:
  - "re2guide/重生2通关攻略.docx"
  - "re2guide/重生2通关攻略.pdf"
  - "build_doc.js"
  - "transcribe.py"
session_ids:
  - "mnemon-run-v1-37ea0228-616c-4914-b1f9-a0bfb613b5e1"
memory_body_ids:
  []
---

# B站视频转攻略文档流水线（无字幕→本地 ASR→Univer A4→DOCX/PDF）

2026-11-29 用这条流水线交付了《重生2：我独自逆袭》通关攻略（A4 5 页，DOCX+PDF），素材是 B 站 UP 主「老桃」6 分 29 秒口述视频（https://b23.tv/BV1KRsJ6eEev）。成品已在工作区，本文只记可复用的工艺与本轮踩到的坑。

## 成品与中间件（工作区根目录）

- 成品：`re2guide/重生2通关攻略.docx`（12,221 B；132 段、2 张表、5 页）、`re2guide/重生2通关攻略.pdf`（297,695 B；5 页）。
- 排版稿：`攻略A4.univer`（最终稿，708,608 B）、`重生2通关攻略.univer`（改版前旧稿）、`重生2通关攻略_源文件.univer`（源文件副本）。
- 脚本：`build_doc.js`（正文构建）、`polish.js` / `spacing*.js` / `tighten.js`（分段微调）、`a4_page.py`（A4 页面设置）、`bili.py` / `dl_audio.py` / `dl_model.py` / `transcribe.py`（取材与 ASR）、`check_docx.py`（结构核对）。
- 中间产物：`audio.m4s`（8.4 MB）、`asr_ms_small.txt`、`asr_ms_medium.txt`（约 7.6 KB，最终采用）、`models/`、`pylibs/`。

## 取材：没有字幕就自己转

1. B 站匿名接口取字幕返回 `need_login_subtitle: true`，未登录取不到；不必反复重试，直接下载音频转写。
2. 本地 faster-whisper 跑中文，small 与 medium 都试过，最终用 medium；模型缓存在 `models/`（small 464 MB、medium 1.5 GB），依赖装在 `pylibs/`（约 300 MB）。
3. 口述转写必有同音错字，按上下文人工修正（例：「张郎哥」→「蟑螂哥」）。数值、日期、地点在文中统一声明「以游戏内实际为准」。
4. 只存在于视频画面、口述没说的信息（如 12 张符咒位置）不要补写，标注「以画面标注为准」；需要时再按时间轴抽帧补齐。

## 版面与导出（Univer）

- 结构模板（可复用）：一句话攻略 → 关键时间轴表 → 分主题干货 → 数值速查表 → 避坑清单 → 说明与出处。本轮为 6 行时间轴表 + 12 行速查表 + 9 条避坑。
- 先建 `.univer` 文档、设 A4，再填段落；`print-pdf` 输出 5 页 PDF，docx 导出同内容。导出后用结构读取核对段数与表数（本轮 132 段、2 表），确认没丢表、没多出空段。
- 版式微调写成独立小脚本、一次只改一类（段距/缩进/字号），便于回退；不要在 `build_doc.js` 里反复整体重建。
- Univer 字号单位是 pt（`style.textStyle.fs`），不是 px；分页规则用 `setStyle` 的 `pageBreakBefore` / `keepLines` / `keepNext` / `widowControl`，按需开启，不要全开。

## 环境坑

- **被编辑器会话占用的 `.univer` 删不掉也改不了名**：`rm` 报 `Device or resource busy`，`mv` 报 `The process cannot access the file because it is being used by another process`。重试无效，只能等关闭对应 Univer 会话再清理；收尾时不要为它反复重试，直接在交付说明里留一句即可。
- `models/`、`tmp/`、`pylibs/` 内 pip 产生的目录常 `Permission denied`，删不掉也统计不全；清理前先分清哪些还要复用。本轮清掉约 2 GB 临时数据，剩下的 `.univer` 与模型目录属预期保留。

## 相关文档

- `05ff9c79-b7b2-470a-aed4-f615c77654f8`：dsh-univer-office 使用指南（Univer 工具链细节）
- `af0e26ed-d7ad-4679-a96e-9bb0f1c5aa98`：85 页 PDF→Markdown 逐页转写工艺（对照「转写」路线）
- `5a6e92dc-4397-4d8c-b8b7-5905243cd541`：44 页 PPT 视觉识读转写（画面信息 vs 讲解信息的分工）
