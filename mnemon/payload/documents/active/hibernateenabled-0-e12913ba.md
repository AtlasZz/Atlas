---
id: "e12913ba-d58d-4909-b054-c055e49281bd"
title: "「定时休眠」计划任务看似未运行：根因是系统休眠被关闭（HibernateEnabled=0）"
description: "Windows 每日 23:30 的 shutdown /h 计划任务排查结论与修复步骤：任务本身运行正常且返回 0，但休眠功能未启用导致空操作；含证据链、powercfg 修复命令、4 条后续注意点与事件日志取证的限制。"
status: "active"
created_at: "2026-12-01T01:08:27.815Z"
updated_at: "2026-12-01T01:08:27.815Z"
content_hash: "02ffa4fb07679cdbd991085817cef02006d5dc93e8d9aafb2475285e62a0e076"
source_paths:
  - "ding_shi_xiu_mian.xml"
  - "admin_probe.txt"
  - "power_probe.txt"
  - "schtasks_probe.txt"
  - "tasks_dump.txt"
  - "probe_tasks.ps1"
  - "probe_name.ps1"
  - "probe_power.ps1"
  - "probe_admin.ps1"
session_ids:
  - "mnemon-run-v1-25a4ac5d-e4ca-4451-a8a9-7a2170ba89a7"
memory_body_ids:
  []
---

# 「定时休眠」计划任务看似未运行：根因是系统休眠被关闭

> 场景：用户反馈机器到点「好像没休眠」。任务定义在 `ding_shi_xiu_mian.xml`（`\定时休眠`，每日 23:30 执行 `shutdown /h`）。结论：**任务每晚都执行且返回 0，是「休眠」功能本身被关掉，`shutdown /h` 变成空操作**。

## 1. 结论

`shutdown.exe /h` 在未启用休眠的系统上**不报错、直接返回 0**。任务计划程序因此记录「上次结果 0 = 成功」，但机器毫无反应——这正是「好像没运行」的观感来源。修复只需一条 `powercfg /hibernate on`，任务本身无需改动。

## 2. 证据链（按排查顺序）

| 检查项 | 实测结果 |
|---|---|
| 任务是否存在 | 存在，`\定时休眠`，模式「就绪」，已启用 |
| 上次运行 / 结果 | 2026-11-30 23:30:01，结果 0；下次 2026-12-01 23:30:00，错过次数 0 |
| 操作 / 触发器 | `shutdown /h`；CalendarTrigger，每日，起始 2026-11-12T23:30:00 |
| `powercfg /a` | 待机(S3) 可用；**休眠 = 「尚未启用休眠」**；混合睡眠不可用 |
| `C:\hiberfil.sys` | 不存在 |
| 注册表 | `HKLM\SYSTEM\CurrentControlSet\Control\Power` → `HibernateEnabled=0`（`HibernateEnabledDefault=1`，说明被显式关闭过）；`HiberbootEnabled=1`（快速启动仍开） |
| 11-30 23:25–23:40 内核电源事件 | 无任何事件——没有发生休眠/关机转换 |
| 电源方案（平衡） | 交流电「在此时间后睡眠」=0（从不）、「在此时间后休眠」=0；直流电睡眠 600s |

日志还显示 11-23 至 12-01 机器连续开机（无 BootId 变化跨越该时段），排除了「23:30 时机器已在睡眠」这一竞争解释。

## 3. 修复步骤

1. 管理员权限执行 `powercfg /hibernate on`（生成 `C:\hiberfil.sys`，默认约占物理内存 40%）；空间紧张可 `powercfg /hibernate /size 60`（百分比，最小 40）。
2. 图形界面等价路径：控制面板 → 电源选项 → 选择电源按钮的功能 → 更改当前不可用的设置 → 勾选「休眠」。
3. 验证 `powercfg /a`，「休眠」出现在**可用**列表即成功。想立刻验证可临时把触发时间改到几分钟后，或在任务上右键「运行」。

## 4. 启用休眠后仍需注意的 4 个坑（来自任务定义）

1. `LogonType=InteractiveToken`（只使用交互方式）——注销或换账户登录时不运行。
2. `DisallowStartIfOnBatteries=true` / `StopIfGoingOnBatteries=true`——电池模式下跳过执行。
3. `StartWhenAvailable=false`——23:30 时机器已关机/睡眠则当晚彻底跳过，不补跑。
4. `WakeToRun=false`——睡眠状态不会唤醒机器执行。

## 5. 取证环境的限制（下次排查复用）

- `Get-ScheduledTask` 与 `ls C:\Windows\System32\Tasks` 在非管理员/沙箱下报「拒绝访问」；`schtasks /query /tn 定时休眠` 直接查目标名可用，但**根目录枚举**报 PATH_NOT_FOUND（`ITaskService.GetFolder('\')` 及 `GetTasks` 同样失败，`\Microsoft\Windows` 等子文件夹却可访问）。
- 通过 COM `Schedule.Service` 以管理员身份连接后可正常枚举根任务（`admin_probe.ps1` 输出 `ROOT_FOLDER_OK \\` 及全部 ROOTTASK 行），这是拿到「上次运行时间/上次结果」最可靠的路径。
- `C:\Windows\Prefetch` 整体不可读（`icacls` 都被拒，属沙箱拦截而非仅 ACL），因此无法用 Prefetch 佐证 `shutdown.exe` 是否被执行；本机 `Microsoft-Windows-TaskScheduler/Operational` 事件通道 `enabled: false`，也没有逐次执行日志 → 建议在 `taskschd.msc` 开启「启用所有任务历史记录」，以后再出问题可直接看返回码。
- 替代取证手段：`powercfg /a`、`hiberfil.sys` 是否存在、`HibernateEnabled` 注册表值、`Microsoft-Windows-Kernel-Power` 事件（id 109 关机/重启转换、566 会话转换）。

## 6. 相关产物

排查脚本与输出保留在工作区：`probe_admin.ps1` / `admin_probe.txt`（根任务枚举）、`probe_power.ps1` / `power_probe.txt`（电源方案与内核事件）、`probe_name.ps1` / `schtasks_probe.txt`（按名查询）、`probe_tasks.ps1` / `tasks_dump.txt`（COM 文件夹遍历）。
