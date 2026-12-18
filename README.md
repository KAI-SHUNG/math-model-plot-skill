# Math Modeling Plot Skill

用于数学建模竞赛和科研论文的 Python 绘图技能。仓库根目录的 [SKILL.md](SKILL.md) 是唯一技能源文件，遵循 [Agent Skills 开放标准](https://agentskills.io/specification)。

技能可根据模型输出、CSV 或 Excel 的数据结构和分析目标自动选择图型，并检查图例遮挡、轴标签、色条和三维视角。支持中英文字体回退、MathText 数学标注，以及 PDF 和高分辨率 PNG 导出。

## 安装

### 让 AI 安装

把下面这句话发给有终端或文件写入能力的 AI 助手。

> 请从 https://github.com/KAI-SHUNG/math-model-plot-skill 读取 README，按当前宿主支持的方式把仓库根目录的 `SKILL.md` 安装到当前项目，并检查宿主能否发现 `math-model-plot-skill`。

### 命令行安装

使用 [Vercel Skills CLI](https://github.com/vercel-labs/skills)，需要 Node.js 22.20 或更高版本。CLI 根据目标宿主选择安装目录，支持 Claude Code、Codex、Gemini CLI、OpenCode、Cursor 和 GitHub Copilot 等。

```bash
# 查看仓库可用技能
npx skills add KAI-SHUNG/math-model-plot-skill --list

# 安装到当前项目
npx skills add KAI-SHUNG/math-model-plot-skill

# 全局安装到指定宿主
npx skills add KAI-SHUNG/math-model-plot-skill -g -a claude-code -a codex -a gemini-cli

# 全局安装到 CLI 支持的所有宿主
npx skills add KAI-SHUNG/math-model-plot-skill -g --all
```

也可在本地克隆目录中运行 `npx skills add . --list` 检查当前版本，或从目标项目运行 `npx skills add <本地克隆路径>` 安装。已通过 CLI 安装的技能可用 `npx skills check` 检查更新，用 `npx skills update math-model-plot-skill` 更新。

### 手动加载

- 支持 Agent Skills 的宿主可手动安装。查阅宿主文档，把根目录的 `SKILL.md` 复制到其技能搜索目录下的 `math-model-plot-skill/` 文件夹，然后开启新会话。
- 自研 Agent 或需要显式加载的宿主，可以读取完整的 `SKILL.md`，并在绘图任务开始前把它作为技能指令传给模型。

宿主决定技能的发现和触发方式。生成图像需要可用的 Python 和文件访问能力。仅能生成文本的宿主也可以按技能提供绘图脚本。

## 使用

开启新会话后，可在请求中明确指定技能名。支持按描述匹配的宿主也可能自动加载该技能。

> 请使用 math-model-plot-skill，读取 data.xlsx 的 Results 工作表，绘制参数敏感性热力图，标明坐标单位，并输出 PDF 和 300 dpi PNG。

## 绘图示例

**LaTeX 风格的数学排版贯穿整组示例**，涵盖标题、轴标签、图例和阈值标注中的公式、变量、希腊字母与上下标。截面平均含水率与归一化径向剖面两图由本技能重绘，公式使用 Matplotlib MathText 的 STIX 字体。测线偏角扫描图中的 $\alpha=1.5^\circ$、$\beta$、$L_{\mathrm{total}}$ 与 $\eta_{\max}>20\%$ 使用 MathText 的 Computer Modern 字体。点击图片可查看原图。

| | |
| --- | --- |
| [![带积分公式的中心、表面与平均含水率时序图](demo/q3-moisture-average-mathtext.png)](demo/q3-moisture-average-mathtext.png) | [![含归一化半径公式的三个时刻的含水率径向剖面](demo/q3-moisture-profiles-mathtext.png)](demo/q3-moisture-profiles-mathtext.png) |
| 2026 A 题第 3 问 · 截面平均含水率。[PDF](demo/q3-moisture-average-mathtext.pdf) | 2026 A 题第 3 问 · 6、24、48 小时的归一化径向剖面。[PDF](demo/q3-moisture-profiles-mathtext.pdf) |
| [![中心、表面和平均水分浓度随时间变化的曲线](demo/moisture-time-curves.png)](demo/moisture-time-curves.png) | [![收缩过程中多个时刻的截面水分浓度分布](demo/q4-moisture-cross-sections.png)](demo/q4-moisture-cross-sections.png) |
| 2026 A 题第 4 问 · 中心、表面与平均水分浓度的时序曲线 | 2026 A 题第 4 问 · 收缩过程中的截面水分浓度分布 |
| [![温度随半径和时间变化的三维曲面](demo/temperature-surface.png)](demo/temperature-surface.png) | [![三个时刻的板凳龙调头轨迹与构型](demo/bench-dragon-turning.png)](demo/bench-dragon-turning.png) |
| 2026 A 题第 1 问 · 温度随半径和时间变化的三维曲面 | 2024 A 题第 4 问 · 板凳龙调头过程中的三个时刻 |
| [![分块拟合热力图与叠加坡向箭头的局部坡度图](demo/seabed-slope-field.png)](demo/seabed-slope-field.png) | [![带角度、下标和阈值公式的测线偏角扫描图](demo/survey-angle-scan.png)](demo/survey-angle-scan.png) |
| 2023 B 题第 4 问 · 海床分块拟合、局部坡度与坡向 | 2023 B 题第 3 问 · 测线偏角与总测线长度扫描 |
| [![半径和时间对应的含水率热力图](demo/moisture-heatmap.png)](demo/moisture-heatmap.png) | [![带模型采样点和分段线性插值的平均含水率折线图](demo/moisture-linear-interpolation.png)](demo/moisture-linear-interpolation.png) |
| 2026 A 题第 3 问 · 含水率时空热力图 | 2026 A 题第 3 问 · 平均含水率分段线性插值 |
| [![中心与表面含水率的配对散点图](demo/moisture-paired-scatter.png)](demo/moisture-paired-scatter.png) | [![使用等比例坐标的圆截面几何示意图](demo/circular-cross-section-geometry.png)](demo/circular-cross-section-geometry.png) |
| 2026 A 题第 3 问 · 中心与表面含水率散点图 | 2026 A 题第 3 问 · 圆截面几何示意图 |
| [![海床水深等值线图](demo/seabed-depth-contours.png)](demo/seabed-depth-contours.png) | [![标明垂向夸张比例的海床三维深度图](demo/seabed-depth-surface.png)](demo/seabed-depth-surface.png) |
| 2023 B 题第 4 问 · 海床深度等值线图 | 2023 B 题第 4 问 · 海床三维深度图 |
