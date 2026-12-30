---
id: "6d75cfce-cbd6-4eb1-9890-3f8e5d9eee4d"
title: "瑟瑟小手机 v1.1.1-beta.1 TTS 3.0 独立测试版：实现、验收与交付"
description: "记录小手机 v1.1.1-beta.1 火山豆包 TTS 3.0 的独立 provider 实现、请求与 JSONL 解码边界、保留项、测试和发布指纹，供后续维护与发布追踪。"
status: "active"
created_at: "2026-12-30T10:10:38.217Z"
updated_at: "2026-12-30T10:10:38.217Z"
content_hash: "2b8f1e9bcfe2e0c163e34a1e48ed2c18e27ffcb125f22d3ed717313090dd9f16"
source_paths:
  - "build-src/build-phone-tts3-v1.1.1-beta.1.mjs"
  - "build-src/tests/phone-tts3-v1.1.1-beta.1.test.mjs"
  - "2026-12-30-v1.1.1-beta.1/构建清单-v1.1.1-beta.1.json"
  - "2026-12-30-v1.1.1-beta.1/使用说明.md"
  - "2026-12-30-v1.1.1-beta.1/验收报告.md"
  - "2026-12-30-v1.1.1-beta.1/瑟瑟小手机-v1.1.1-beta.1-tts3/瑟瑟小手机-v1.1.1-beta.1-tts3.json"
  - "瑟瑟小手机-v1.1.1-beta.1-TTS3测试版-2026-12-30.zip"
session_ids:
  - "mnemon-review-v1-a245dba6-67be-426d-aceb-9222ec8fff1a"
memory_body_ids:
  []
---

# 瑟瑟小手机 v1.1.1-beta.1 TTS 3.0 独立测试版

2026-12-30 完成并交付。本版把此前静态诊断（`1a66eac6-3b1f-4623-9977-cfe4cd06e16c`）确认缺失的火山豆包 Seed TTS 3.0 接入实现为独立测试提供方，同时保留旧 2.0 与所有既有业务。PromptForgeBus 的既有捕获基线见 `858bf946-3504-46c5-9d78-cfcf942635da`。

## 版本关系与交付物

- 成品名：**瑟瑟小手机 v1.1.1-beta.1 · TTS 3.0 测试版**；版本 `1.1.1-beta.1-tts3`，ID `1f827521-c857-4d03-96c9-14fee3b48a3e`。
- 独立测试版，不是稳定包，不覆盖旧归档。真原版 `酒馆助手脚本-瑟瑟小手机.json` 与稳定归档 `2026-12-27-v1.1.0/瑟瑟小手机-v1.1.0-pf.2/瑟瑟小手机-v1.1.0-pf.2.json` 均逐字节未改，验收时复读确认。
- 发布目录 `2026-12-30-v1.1.1-beta.1/`：成品 JSON、`构建源码/`、`验收记录/`、`构建清单-v1.1.1-beta.1.json`、`使用说明.md`、`更新说明.md`、`验收报告.md`。
- 完整发布包：`瑟瑟小手机-v1.1.1-beta.1-TTS3测试版-2026-12-30.zip`，1,502,456 字节，SHA-256 `06512cfd1ae75d0498cd1c7fae627cf08f1f3075b9dc8140e46f6784a8a7537e`。
- 成品 JSON `2026-12-30-v1.1.1-beta.1/瑟瑟小手机-v1.1.1-beta.1-tts3/瑟瑟小手机-v1.1.1-beta.1-tts3.json`：968,470 字节，SHA-256 `1d4956dbfc34a4d86d31d540a3600e231256300fd62beab4628937b0a917895d`；内嵌解码模块 2,511,575 字节，SHA-256 `e9c3cc0d5fd9a80044d7dfec86d0b1ebb637b30788a99639372f49c45f9cb5ae`。

## 实现与设计边界

- `providers` 在 MiniMax 之前加入独立 `volcengine3`（「火山豆包 3.0」），模型 `doubao-seed-tts-3.0`，请求 `POST https://voice.cn-beijing.volces.com/api/v3/text-to-speech/{voice_id}/streaming`，输出 MP3（24 kHz、64 kbps）。旧 `volcengine` 2.0 协议不变。
- 音色不硬编码，也不假设公共音色可用。设置页仅为 TTS 3.0 增加「默认 3.0 音色 ID」，写入该 provider 凭据的 `voice` 字段，经 `__ubVolcTts3DefaultVoice` 从原 `Jd` 凭据读取；角色或请求显式音色优先于默认音色，缓存键、实际请求音色与构造请求共用同一优先级。
- 仅 `volcengine3` 强制 MP3，设置页也只对它隐藏 WAV 选项；不改变其他服务商 UI 与格式选择。
- 请求头使用 `X-Api-Key` 和 `X-Request-Id`；请求体为 `text`、`model_id`、`output_format`、`voice_settings`。只有旧 `Td` 按 `emotion=text`、`dialect=volcengine` 产出 `contextText` 时才写入 `voice_settings.instructions` 数组，否则保持空对象。不发送 `voice_settings.speed`，语速仍由原播放层 `voiceSpeed` 统一控制，避免双重变速。
- 入口按版本分流：仅 `volcengine3` 经 `Fd` 调 `__ubVolcTts3Build`；仅 `volc3-jsonl` 经 `Od` 调 `__ubVolcTts3Decode`。错误脱敏头增加 `X-Api-Key`，Blob MIME 优先采用解码器返回的 `audio/mpeg`；其余调用、代理与缓存链复用。
- 3.0 响应按 JSONL 处理 `ready` / `audio*` / `final`：逐行解析，允许 CRLF、空行及 `data:` 前缀，按序 Base64 解码并拼接音频。流内或顶层 `error` 转为带 `code`、`message`、`request_id`（若提供）的明确错误。必须收到 `final` 且至少一个非空音频分片，否则拒绝，不返回空音频或播放半截音频。

## 保留项

- 真原版与稳定 `v1.1.0-pf.2` 未改；PromptForgeBus v1.0.2 只读捕获保留，仅更新 attach 版本标签。
- 旧火山豆包 2.0、其他 TTS provider 以及聊天、社媒、微信、游戏、商城、图片、记录等业务不改。
- 未重打包其他脚本或父级 v1.1.0 发布包。

## 验收证据

- `build-src/tests/phone-tts3-v1.1.1-beta.1.test.mjs` 专项 **90 项检查通过**，覆盖真实 `mb` 请求链：默认音色、显式音色优先、不发送 `voice_settings.speed`、401 直接走错误通道且不触达 `/proxy` 回退、错误不泄漏 Key/请求头、HTTP 200 的流内错误与提前 EOF 均拒绝、错误不自动重试或交给播放层坏 Blob。
- 五套既有回归全部通过：`artifacts`、`bus`、`host`、`ui`、`phone-real-capture-v1.1.0`；验收日志汇总在发布目录 `验收记录/`。
- ZIP 含 16 个条目、无危险条目；`SHA256SUMS-v1.1.1-beta.1-tts3.txt` 覆盖 15 个受保护文件且零失配。解包回放得到 16 个文件，校验 15 个、失配 0，真原版和稳定包指纹仍一致。
- 构建与验收入口：`build-src/build-phone-tts3-v1.1.1-beta.1.mjs`、`build-src/tests/phone-tts3-v1.1.1-beta.1.test.mjs`；归档内亦有构建源码副本。

## 使用与未覆盖范围

- 安装时先禁用旧小手机再导入并启用测试版，避免两个脚本争用同一手机壳；在「设置 → 功能 → 语音」选新增的「火山豆包 3.0」，在「密钥」填新版控制台 API Key（不使用旧 AppID/AccessKey），再填账号有权限的 3.0 音色完整 ID 并试听。
- 真实联网合成仍依赖用户有效的新版控制台 API Key、账号对 `doubao-seed-tts-3.0` 的权限及可用的 3.0 音色 ID。本次验收是 Node 成品检查、请求链测试及真实解码函数的隔离执行；**尚未在酒馆客户端/真实浏览器端到端试听，也未向火山引擎实发请求**，本地验收不能替代真机发声确认。
