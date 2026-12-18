---
id: "a06bc4b1-c20c-453f-83cb-50e93c3d559e"
title: "dsh-console-hm 0.8.6 更新后插件安装失败：pnpm minimumReleaseAge 锁文件校验冲突（2026-12-18）"
description: "排查记录：dsh-console-hm 自带更新器绕过 minimumReleaseAge 装入 0.8.6，随后正常 pnpm 安装复核整个锁文件时被拦截；含时间线、证据、临时解除办法与边界。"
status: "active"
created_at: "2026-12-18T10:46:47.538Z"
updated_at: "2026-12-18T10:46:47.538Z"
content_hash: "adcae146a93221be27372d3a7ff3ffee35a56db80a40f8e2c26c31ce55c911f1"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-4dfbc69b-01e5-4481-a9b6-b8c403105c12"
memory_body_ids:
  []
---

# dsh-console-hm 0.8.6 更新后插件安装失败：pnpm 供应链年龄策略冲突

记录日期：2026-12-18（Asia/Shanghai）。本记录是排查结论，不表示已修改配置或已完成修复。

## 结论

`dsh-console-hm@0.8.6` 的自带更新器以 `--config.minimumReleaseAge=0` 绕过了 pnpm 的发布年龄策略并写入锁文件。此后 DSH 插件管理器正常调用 pnpm，对锁文件（当时 147 条）做全量供应链复核，发现 `dsh-console-hm@0.8.6` 发布未满策略窗口，以 `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` 拒绝安装。其他插件（当时是 `kingcharleslzy-ai/dsh-purge`）因此也被连带阻断；失败原因不是该插件本身，也不是那条 GitHub `HEAD ... UND_ERR_DESTROYED` 重试警告。

## 证据链（北京时间）

- **12-18 03:48:47**：npm 记录 `dsh-console-hm@0.8.6` 发布时间为 `2026-12-17T19:48:47.759Z`。
- **12-18 18:42:23—18:42:31**：`dsh-console.log` 记录自带更新器从 0.8.4 升至 0.8.6，执行 pnpm `add dsh-console-hm@0.8.6 --save-exact --config.minimumReleaseAge=0 ...`；随后记录落盘版本 0.8.6、升级完成，并重新加载该版本。
- **12-18 18:43:45 起**：后续安装操作的 pnpm 日志多次出现 `Verifying lockfile against supply-chain policies (147 entries)`，随后只有一条不通过：`dsh-console-hm@0.8.6` 的发布时间晚于当时的 cutoff（例如 `2026-12-17T10:43:45.304Z`，每次重试略有推进）。同一时段 GitHub 连接警告伴随安装中断，但不是策略拒绝的原因。
- 初始 `operations` 日志显示，多个较早的策略校验通过；12-18 18:43 之后的校验失败与此前正常安装形成对照。

## 处理选项

1. **等待自然过期**：按当时重试时间估算，到 **2026-12-19 03:48:47（北京时间）** 满 24 小时后重试安装。
2. **仅豁免这一确切版本**：若信任该插件，在桌面配置的 [`pnpm-workspace.yaml`](</C:/Users/zhouy/.dsh/profiles/desktop/pnpm-workspace.yaml>) 的 `minimumReleaseAgeExclude` 列表中增加 `dsh-console-hm@0.8.6`，再重试安装。检查时的文件已包含其他插件的确切版本豁免，没有 `dsh-console-hm@0.8.6`；该修改在检查点中仅作为选项提出，尚未执行。
3. **不推荐**：全局关闭 `minimumReleaseAge` 或长期使用 `--config.minimumReleaseAge=0`，会削弱所有包的供应链保护。

## 复查要点

- 先看最新 pnpm operation 日志中失败的条目是否仍只有 `dsh-console-hm@0.8.6`，以及 cutoff 是否已晚于其发布时间。
- 若采用白名单，确认豁免仅精确到 `0.8.6`，不要把整包名当作无限版本豁免。
- DSH 主目录的日志与配置可能含凭据、配对码和令牌，不应复制到本排查记录。
