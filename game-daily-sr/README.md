**[中文](README.md) | [English](README.en.md)**

# game-daily-sr · 崩坏：星穹铁道 每日日常

`game-daily` 家族的星铁模块。声明式 14 步流程 + 认屏特征 + 定位模板，跑在会看屏幕的 agent 上。

> 2026-12-07 在国服 **4.7.0** 实测跑通：活跃度 0 → 500 全领、120 体力刷完、无名勋礼任务奖励到手。

## 覆盖什么

| # | 步骤 | 关键动作 |
| --- | --- | --- |
| 1 | 启动链 | 启动器 → 按图标找星铁 → 开始游戏 → 点击进入（也可直接启动 StarRail.exe） |
| 2 | 列车补给（可选） | 有弹窗才领 |
| 3 | F4 打开指南 | 面板开着时 F4 无效，先 ESC |
| 4 | 领「登录游戏」+100 | — |
| 5 | 委托领奖 / 派遣 +100 | 领完自动续派，没有「一键派遣」就跳过 |
| 6 | 前往「消耗 120 开拓力」 | 生存索引 → 培养目标 |
| 7 | 进入副本 | 按培养目标状态选：缺材料 → 拟造花萼（赤）；遗器未满 → 隧洞遗器；也可自定义配比 |
| 8 | 次数拉满 → 挑战 | 单次体力 × 次数决定消耗 |
| 9 | 开始挑战 | 进战斗后打开自动战斗（见下方坑 #11） |
| 10 | 退出关卡 | 只点「退出关卡」，别点「再来一次」 |
| 11 | 领 +200 / 消灭敌人 +100 / 支援角色 +200 | 活跃度到 500 |
| 12 | 领 100/200/300/400/500 礼盒 | 逐级点，弹窗点空白关闭 |
| 13 | F2 无名勋礼 → 任务 | 顶部第 2 个图标 → 一键领取 |
| 14 | 无名勋礼 → 奖励 | 顶部第 1 个图标；4.7 里点物品只弹详情，领取交互待确认 |

全程约 **3–15 分钟**，取决于打什么本（遗器/以太之蕾约 2.5 分钟战斗；拟造花萼赤 12 把因「贪餮侵蚀」压血，约 15 分钟）。

## 目录

```
SKILL.md              触发词、14 步表、星铁专有坑、停手条件
manifest.yaml         always_load：家族引擎 4 篇 + 本模块 static 2 篇
references/
  sr-daily.json       14 步定义
  sr-coords.json      坐标先验（2560×1600 基准，仅作搜索窗，不是点击依据）
  sr-screens.md       认屏速查
  screens/            9 张参考图（含启动器星铁图标）
  templates/          17 张定位模板 PNG（缺 index/anchors/regions 索引）
static/core/
  environment.md      进程 / UIPI / 前台
  runbook-sr.md       跑法细节（键位、计时、坑）
state/                本机运行态（git 忽略）
```

## 用法

```powershell
cd "$HOME\.agents\skills"

# 环境自检（屏幕、进程、前台、helper）
node game-daily\scripts\probe.mjs --game sr --pretty

# 坐标先验检查
node game-daily\scripts\coords.mjs check --game sr

# 打印 14 步计划（不动鼠标）
node game-daily\scripts\run-step.mjs --game sr --all

# 演练：截图 + 定位，不点击
node game-daily\scripts\run-step.mjs --game sr --probe --all
```

在 agent 里说「**帮我清星铁日常**」「星穹铁道每日」即可路由到本模块。

## 星铁特有的坑

1. **F4 / F2 只在游戏世界里生效**：面板开着先按 `ESC`。
2. **F4 会被过渡动画吞掉**：刚从面板退出时按 F4 可能无响应，补一次 `activate 窗口` + F4 即可。
3. **委托领取后自动续派**（4/4、0/30 小时），没有「一键派遣」按钮是正常的。
4. **无名勋礼「一键领取」在 y≈1300（1080p 基准）**，不是视觉中心 ~1380——这是最容易点空的一处。
5. **点「点击进入」可能弹「登录异常 1001_1」**：无代理环境瞬态，点「确定」再点一次即可。
6. **只点「退出关卡」**：「再来一次」会再消耗体力。
7. **启动器图标不固定在第几个**：按图标 + 悬停 tooltip 确认。
8. **输入通道**：`StarRail.exe` 是 `requireAdministrator`，普通权限的合成鼠标会被 UIPI 拦（`Windows rejected cursor positioning`）；`ps-helper` 必须是管理员权限，且先 `activate <hwnd>`。
9. **窗口必须在前台**：发送合成点击前先 `activate`，并用 `GetForegroundWindow` 确认标题是「崩坏：星穹铁道」；DSH 等工具窗口抢到前台时，点击会落到别的窗口上，表现就是「某些按钮点了没反应」。
10. **wincu 在全屏游戏下会拒绝借用鼠标键盘**（`WCU_USER_FULLSCREEN`），这时只能用管理员 helper 的 `SetCursorPos` + `mouse_event`。
11. **自动战斗开关在右上角快进图标右边一格**（∞ 图标）。战斗中 `Z`=敌方详情、`C`=我方详情、`G`=专属效果，都不是自动战斗；`ESC` 暂停菜单的「按键说明」里也没有自动战斗键位，只能点 UI。4K 全屏（3840×2160）下物理坐标约 `(3495, 90)`；点开后左上角出现 ∞ 标记。
12. **「沿用自动战斗设置」设为「是」后新战斗自动开打**（ESC 暂停 → 设置/其他 → 战斗功能），不用每场手动点 ∞。

## 依赖

- Node ≥ 18（脚本为纯 Node ESM）
- 游戏：`StarRail.exe`（`requireAdministrator`），启动器或独立客户端均可
- 电脑操作能力：DSH 的 `dsh-computer-use-win`、Claude Code 自带 computer-use，或 `game-daily/scripts/helper.ps1` 提权助手
- 分辨率：模板基于 2560×1600；**4K / 高 DPI 屏必须自行校准**，否则脚本定位不可用（见根 README「已知限制」）

## ⚠️ 风险声明

**使用本模块不保证账号安全，也不能保证不会被封号。** 自动化操作可能违反游戏服务条款，存在账号处罚的真实风险，后果自负。详见仓库根目录 README 的免责声明。

## License

[GPL-3.0](../LICENSE)
