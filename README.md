# hsr-daily-skill

给 AI Agent 用的《崩坏：星穹铁道》与《崩坏3》每日日常自动化技能包（agent skill）。

把「清日常」写成可执行的流程 + 配套脚本，交给 DSH / Claude Code / Codex 这类能看屏幕、能点鼠标的 agent 去跑。**每一步截图核对，能看能停**，不是无脑挂机脚本。

> 星铁：2026-12-07 在国服 **4.7.0** 实测跑通：活跃度 0 → 500 全领、120 体力刷完、无名勋礼任务奖励到手。
> 崩坏3：14 步（含打工子步）实跑通过。

## 目录结构

```
game-daily-sr/          星铁模块
  SKILL.md              触发词、14 步表、星铁专有坑、停手条件
  manifest.yaml         声明式接线（脚本路径、always_load 文档、坐标模型）
  references/
    sr-daily.json       14 步定义（可机器读）
    sr-coords.json      坐标先验（2560×1600 基准，仅作搜索窗）
    sr-screens.md       认屏速查（各界面必见文案）
    screens/            参考图
    templates/          定位模板 PNG（实验性，见「已知限制」）
  static/core/          环境自检 + 跑法细节

game-daily-hi/          崩坏3 模块
  SKILL.md              触发词、14 步表（含打工子步）、崩坏3 专有坑、停手条件
  CONFIG.md             环境配置与安装要求（装机必读）
  manifest.yaml         声明式接线
  references/
    hi-daily.json       14 步定义
    hi-coords.json      坐标先验（2560×1600 基准）
    hi-layout.json      锚点布局模型
    hi-screens.md       认屏速查
    screens/            9 张参考图
    templates/          定位模板 + index/anchors/regions 索引（比星铁完整）
  static/core/          环境自检 + 跑法细节

game-daily/             家族公共层
  engine/               定位/校准/安全协议 R1–R10 / 适配器文档
  scripts/
    probe.mjs           环境探针（屏幕、进程、前台、helper 状态）
    locate.mjs          视觉定位（模板匹配，输出客户区坐标）
    run-step.mjs        按步骤执行 / 演练
    helper.ps1          提权输入助手（管理员权限合成点击）
    shot.ps1 / peek.mjs / coords.mjs / layout.mjs ...
  SKILL.md              家族入口与公共约定（路由表、R1–R10、安全红线）
```

## 它能做什么

**星穹铁道**
- **每日实训**：登录 → 派遣委托 → 消耗 120 开拓力 → 消灭敌人 → 支援角色 → 活跃度礼盒 0/100/200/300/400/500 全领
- **无名勋礼**：本周任务一键领取
- **体力可配**：默认打法为「角色推荐遗器 ×2 + 以太之蕾 ×4」（120 体力），可按需改

**崩坏3**
- **每日 14 步**：作战任务一键领取 → 金币采集 → 家园远征 → 打工 → 舰团委托 8 次回收 + 舰团奖池 → 材料活动一键减负 → 任务一键领取 → 每日历练值 600
- 装机与环境要求见 `game-daily-hi/CONFIG.md`

**公共**
- **安全协议**：每步截图、认屏文案校验、低置信不点、付费按钮黑名单

## 安装

**1. Node ≥ 18**（脚本是纯 Node ESM）

**2. 把三个目录放进 agent 的 skills 目录**

- DSH：`%USERPROFILE%\.agents\skills\`
- Claude Code：`~/.claude/skills/`（或你配置的 skill 目录）
- 其它 harness：按其 skill 目录约定

```powershell
git clone https://github.com/<your-name>/hsr-daily-skill.git
Copy-Item .\hsr-daily-skill\game-daily* "$HOME\.agents\skills\" -Recurse
```

**3. 准备「电脑操作」能力（三选一）**

| 环境 | 用什么 | 说明 |
|---|---|---|
| DSH | `dsh-computer-use-win` 插件 | 提供 `mcp__wincu__windows_computer_use_*` 工具 |
| Claude Code / Codex 等 | 自带 computer-use | 有截图 / 点击 / 键盘工具即可 |
| 纯 shell | `game-daily\scripts\helper.ps1` | 提权助手，启动时弹一次 UAC |

> 星铁 `StarRail.exe` 是 `requireAdministrator`。普通权限进程的合成鼠标会被 UIPI 拦截（`Windows rejected cursor positioning`），所以点击必须由管理员权限的助手发出，或走键盘路径。

## 首次配置清单

装好后按顺序过一遍，任何一步不对先解决再继续。**崩坏3 模块的专属要求（进程、分辨率、提权、校准）见 `game-daily-hi/CONFIG.md`。**

**1. 确认 Node**
```powershell
node -v   # 需要 ≥ 18
```

**2. 确认进程名与本机一致**

仓库默认：游戏 `StarRail.exe`、窗口类 `UnityWndClass`、启动器 `HYP`。
- 如果你用独立客户端或别的启动器，改两处：`game-daily/scripts/probe.mjs` 的 `GAMES.sr`、`game-daily-sr/manifest.yaml` 的 `game.process`
- 游戏安装路径**不在仓库里**（每台机器不同，也不该提交），脚本不依赖绝对路径

**3. 环境自检**
```powershell
node game-daily\scripts\probe.mjs --game sr --pretty
```
看 `screen`（物理分辨率）、`launcher`/`game`（进程是否在跑）、`helper`（提权助手心跳）、`adapterHints`（推荐用哪条通道）。

**4. 分辨率校准（必须）**

模板与坐标基准是 **2560×1600**。不是这个分辨率的机器，先按 `game-daily/engine/calibration.md` 校准；不想校准就直接走 computer-use 手推（不需要模板）。

**5. 启动提权助手**（没有原生 computer-use 时）
```powershell
Start-Process powershell -Verb RunAs -ArgumentList '-NoProfile','-ExecutionPolicy','Bypass','-File','<REPO>\game-daily\scripts\helper.ps1','-StateDir','<REPO>\game-daily-sr\state'
```
会弹一次 UAC。助手常驻，读 `state/cmd.txt`、写 `state/out.jsonl`、心跳 `state/heartbeat.txt`。

**6. 演练验证（不点击）**
```powershell
node game-daily\scripts\run-step.mjs --game sr --probe --all
```
每步截图 + 定位，全部通过（exit 0）再开始真实操作。

## 用法

在 agent 里说：

- 「帮我清星铁日常」
- 「星穹铁道每日」
- 「做一下崩铁每日任务」
- 「帮我清崩三日常」
- 「崩坏3 每日」

agent 会加载本 skill 并逐步执行。手动调试：

```powershell
# 环境自检
node game-daily\scripts\probe.mjs --game sr --pretty

# 打印 14 步计划（不动鼠标，只导航）
node game-daily\scripts\run-step.mjs --game sr --all

# 演练：每步截图 + 定位，不点击
node game-daily\scripts\run-step.mjs --game sr --probe --all
```

## 已知限制（务必先读）

1. **4K / 高 DPI 屏需要自己校准。** `references/templates/` 的模板来自 2560×1600 基准；在 3840×2160 屏上脚本定位实测只有 0.43 分（阈值 0.72），**不可用**。目前的主路径是 **computer-use 手推**：截图 → 读画面 → 点击 → 复检，脚本定位仅作辅助。给 4K 用的模板需要自己重截。
2. **模板索引不全。** `templates/` 只有 PNG，缺 `index.json`（多外观变体）、`anchors.json`（同形按钮锚点）、`regions.json`（紧搜索窗），所以同形按钮会判 `ambiguous` 拒点——这是故意的 fail-closed，不是 bug。
3. **游戏窗口必须在前台且不被遮挡。** 锁屏、窗口被抢都会失败。自动化前先激活游戏窗口，并确认前台标题是「崩坏：星穹铁道」。
4. **版本敏感。** UI 随版本变化；2026-12-07 在 4.7.0 实测。大版本更新后需要重新认屏、重新校准。
5. **画面识别靠「必见文案」，不靠坐标。** 认屏文案对不上就停手，不要硬点。

## 实跑记录（4.7.0）

| 项 | 数据 |
|---|---|
| 每日实训 | 活跃度 0 → 500，全部礼盒领取 |
| 体力打法 | 遗器 2 把（80）+ 以太之蕾 4 把（40）= 120 体力 |
| 战斗耗时 | 遗器 2 把 1 分 15 秒；以太之蕾 4 把 1 分 12 秒 |
| 自动战斗 | 开关在右上角快进图标右边一格；4K 全屏下约 (3495, 90) |
| 行迹本参考 | 同谐之蕾 12 把约 15 分钟（贪餮侵蚀压血慢） |

## ⚠️ 免责声明（务必阅读）

本项目是**非官方**的第三方自动化工具，与米哈游 / HoYoverse 无关。

- **使用本工具不保证账号安全，也不能保证不会被封号。** 自动化、模拟点击、脚本操作可能被游戏判定为违规，存在账号被警告、封禁、收回奖励或处罚的真实风险，且可能无法申诉。
- **是否使用、风险是否可接受，完全由你自行判断并承担全部后果。**
- 本项目仅用于学习与研究自动化、视觉定位和 agent 工具链，不鼓励、也不背书任何违规使用。
- 作者与贡献者不对因使用本项目导致的任何账号、数据或财产损失承担责任。
- 仓库内的游戏截图、模板仅为界面识别用途，游戏美术版权归米哈游所有。

## License

[GPL-3.0](LICENSE)
