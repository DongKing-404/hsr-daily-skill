# game-daily-hi · 环境配置与安装要求

> 崩坏3 模块的环境配置说明。通用部分（脚本、适配器、安全协议 R1–R10）见仓库根 `README.md`
> 与 `game-daily/README.md`；本文件只写崩坏3 特有的要求。

## 1. 系统要求

| 项 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / 11（64 位） |
| Node.js | **≥ 18**（脚本为纯 Node ESM，零 npm 依赖） |
| 屏幕 | 任意分辨率；坐标基准 **2560×1600**，其他分辨率需要校准（见 §5） |
| 游戏 | 崩坏3 国服 PC 客户端（`BH3.exe`，窗口类 `UnityWndClass`） |
| 启动器 | 米哈游启动器（进程 `HYP`），或直接启动游戏本体 |
| 权限 | 游戏/启动器通常以**管理员**运行；输入注入需要同等权限（见 §4） |
| 网络 | 无特殊要求（纯本地桌面自动化） |

## 2. 目录放置

把 `game-daily/` 与 `game-daily-hi/` 放到 agent 的 skills 目录，**必须保持同级**（脚本用相对路径互相引用）：

```
<skills-root>/
├── game-daily/          # 公共层：engine + scripts
└── game-daily-hi/       # 崩坏3 模块
```

常见 skills 根目录：
- DSH：`%USERPROFILE%\.agents\skills\`
- Claude Code：`~/.claude/skills\`
- 其他 harness：按其约定

## 3. 电脑操作能力（三选一）

| 环境 | 用什么 | 说明 |
| --- | --- | --- |
| DSH | `dsh-computer-use-win` 插件 | 提供 `mcp__wincu__windows_computer_use_*` 工具；装完需重启 DSH |
| Claude Code / Codex 等 | 自带 computer-use | 有截图 / 点击 / 键盘工具即可，免装 |
| 纯 shell | `game-daily/scripts/helper.ps1` | 提权助手，启动时弹一次 UAC |

没有以上任何一种时不要硬上，先把安装方式讲清楚再继续。

## 4. 权限与前台

1. **UIPI**：游戏/启动器以管理员运行时，普通权限进程的合成点击会被系统丢弃
   （报 `Windows rejected cursor positioning` 或点了没反应）→ 用管理员权限的 `ps-helper`。
   判断方法：`probe.mjs` 的 `processes.game.elevated`。
2. **前台**：发送合成点击前先 `activate <hwnd>`，并用 `GetForegroundWindow` 确认标题是
   「崩坏3」；DSH 等工具窗口抢到前台时，点击会落到那个窗口上。
3. **提权助手启动**（会弹一次 UAC）：

```powershell
Start-Process powershell -Verb RunAs -ArgumentList '-NoProfile','-ExecutionPolicy','Bypass','-File','<REPO>\game-daily\scripts\helper.ps1','-StateDir','<REPO>\game-daily-hi\state'
```

## 5. 分辨率校准

坐标表（`references/hi-coords.json`）与模板基准是 **2560×1600**。

- 你的屏幕不是这个分辨率时，**坐标先验会偏**，必须校准：
  ```powershell
  node game-daily\scripts\coords.mjs calibrate --game hi
  node game-daily\scripts\coords.mjs check --game hi      # 目标：missing=0
  ```
- 校准只影响「搜索窗」，**点击仍必须来自视觉定位**（模板 score ≥ 0.72）。
- 模板匹配失败时不要退回坐标盲点，改走 computer-use 手推（`game-daily/SKILL.md` §2.4）。

## 6. 首次验证（按顺序）

```powershell
# 1) 环境自检：屏幕 / BH3 / HYP / helper / adapterHints
node game-daily\scripts\probe.mjs --game hi --pretty

# 2) 坐标先验体检
node game-daily\scripts\coords.mjs check --game hi

# 3) 打印 14 步计划（不动鼠标）
node game-daily\scripts\run-step.mjs --game hi --all

# 4) 演练：每步截图 + 定位，不点击；必须 exit 0
node game-daily\scripts\run-step.mjs --game hi --probe --all
```

全部通过后再开始真实操作。

## 7. 已知限制

- **键盘注入未验证**：本模块全程只用鼠标点击 + 左上「返回」/「主菜单」导航，不依赖 F 键或 ESC。
- `tasks.clan_go`（舰团委托「前往」）坐标**未实测**，跑的时候以认屏文案为准。
- 模板与坐标基于 2560×1600；换分辨率必须重新校准。
- 游戏大版本更新后 UI 会变，认屏文案和模板都可能失效，需要重新确认。

## 8. 风险提示

**使用本模块不保证账号安全，也不能保证不会被封号。** 自动化操作可能违反游戏服务条款，
存在账号处罚的真实风险，后果自负。详见仓库根 README 的免责声明。
