# 价格行为分析 Codex / Claude Code Skill

这个仓库是一个同时支持 Codex 和 Claude Code 的 skill，用于把用户提供的 K 线截图或 OHLC 图表数据，制作成带通道、区间、箭头、关键价位、形态标签和交易计划的价格行为标注分析图。

## 能做什么

- 基于 Al Brooks / 阿布价格行为学读取 K 线背景、市场周期、通道、交易区间、突破、失败突破和反转尝试。
- 在原始图表上叠加确定性标注，不重画 K 线，不编造价格。
- 同一张图里同时交付历史复盘层和当前交易计划层。
- 输出多头触发、空头触发、失效位置、目标区域、不交易条件和风险提醒。

## 目录结构

```text
.
├── SKILL.md                         # Codex / Claude Code 共用入口
├── agents/openai.yaml               # Codex 展示与默认提示配置
├── references/
│   ├── annotation-spec.md           # 标注 JSON 规格
│   ├── price-action-framework.md    # 价格行为分析框架
│   └── quality-gate.md              # 交付前质量检查
├── scripts/render_annotations.py    # 确定性标注渲染脚本
└── outputs/                         # 本地生成产物，不提交到仓库
```

## 连接到 Codex

在仓库根目录运行，把仓库链接到 Codex 用户 skill 目录：

```powershell
$repoPath = (Get-Location).Path
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
New-Item -ItemType SymbolicLink `
  -Path "$env:USERPROFILE\.codex\skills\price-action-analysis" `
  -Target $repoPath
```

如果当前 Windows 环境不允许创建符号链接，可以改用目录联接：

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.codex\skills\price-action-analysis" `
  -Target $repoPath
```

连接完成后，新开的 Codex 会在可用 skills 中看到 `price-action-analysis`。

## 连接到 Claude Code

在仓库根目录运行。Linux / macOS / WSL 使用符号链接：

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)" ~/.claude/skills/price-action-analysis
```

Windows PowerShell 使用目录联接：

```powershell
$repoPath = (Get-Location).Path
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.claude\skills\price-action-analysis" `
  -Target $repoPath
```

也可以安装到指定项目的 `.claude/skills/` 下，例如：

```bash
mkdir -p /your-project/.claude/skills
ln -s "$(pwd)" /your-project/.claude/skills/price-action-analysis
```

连接完成后，在新的 Claude Code 会话中通过 `/price-action-analysis` 或自然语言调用。`agents/openai.yaml` 仅供 Codex 使用，无需为 Claude Code 修改。

## 依赖安装

SVG 输出只使用 Python 标准库；PNG 输出还需要 Pillow。可以在仓库根目录创建虚拟环境安装：

```bash
# Linux / macOS / WSL
python3 -m venv .venv
.venv/bin/python -m pip install Pillow
```

```powershell
# Windows PowerShell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install Pillow
```

### 中文字体环境

PNG 中文标注需要可用的中文字体，渲染脚本会查找以下系统字体：

| 平台 | 字体准备 |
| --- | --- |
| Linux (Debian/Ubuntu) | `sudo apt install fonts-wqy-zenhei`，也支持常见的 Noto CJK 字体路径 |
| macOS | 使用系统自带的 PingFang / STHeiti |
| Windows | 使用系统自带的微软雅黑 / SimHei / 宋体 |

## 使用方式

### Codex

在 Codex 中提供 K 线截图后调用：

```text
Use $price-action-analysis 根据这张 K 线图生成一张带通道、区间、箭头、关键价位和文字标签的价格行为分析图，并给出下一步交易计划、失效条件和不交易条件。
```

### Claude Code

```text
/price-action-analysis 根据这张 K 线图生成价格行为分析标注图
```

也可以使用自然语言，让 Claude Code 根据请求匹配这个 skill。安装位置和调用方式见 [Claude Code 官方文档](https://code.claude.com/docs/en/skills)。

### 单独运行渲染脚本

使用上面安装了 Pillow 的虚拟环境：

```bash
# Linux / macOS / WSL
.venv/bin/python scripts/render_annotations.py <chart-image> <annotations.json> <output.png|output.svg>
```

```powershell
# Windows PowerShell
.\.venv\Scripts\python.exe scripts/render_annotations.py <chart-image> <annotations.json> <output.png|output.svg>
```

## 交付标准

- 图上必须有历史复盘层和当前计划层。
- 历史复盘不能只写形态名称，必须说明当时证据、当时计划、失效点和后续验证。
- 当前计划必须包含触发条件、止损或失效、目标区域和不交易条件。
- 图上文字不能遮挡关键 K 线、最后一段走势或价格轴。
- 使用实时价格或最新行情时，必须说明数据来源和时间。
