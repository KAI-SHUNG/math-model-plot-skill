---
name: math-modeling-plot-skill
description: 数学建模竞赛专用画图 skill。面向 Python + matplotlib/scipy/numpy/openpyxl 的数模出图流程，覆盖数模画图、作图、出图、绘图、可视化、plot、figure、图例、图注、字体、WSL、虚拟环境、Excel 画图等场景；要求先检查 .venv、确认数据来源、检查字体并在 WSL 下优先使用 Windows 字体目录，统一使用 SimSun/Times New Roman、LaTeX 原始字符串公式、连字符命名和按源文件同目录输出。触发词：数模画图、竞赛出图、matplotlib、可视化、图表、绘图规范、q1-xxx-xx、openpyxl、Excel 画图。
---

# math-modeling-plot-skill

这是一个面向数学建模竞赛的独立画图 skill。

## 何时调用

- 任何调用 matplotlib 产出图表时。

## 使用前检查

开始画图前，按这个顺序处理：

1. 先在当前项目目录和上级目录里查找 `.venv/` 或 `pyvenv.cfg`。
2. 如果找到 `.venv`，优先激活它，再确认 `numpy`、`scipy`、`matplotlib`、`openpyxl` 可用。
3. 如果没找到，继续向上查找，或者询问用户是否使用别的虚拟环境。
4. 先判断数据来源：
   - 来自模型代码输出：必须追溯到生成脚本、函数和参数。
   - 来自已有数据文件：必须明确文件路径、sheet、列名、筛选条件和清洗方式。
5. 再确认输出目录和命名方式，默认输出到图源文件所在目录，不要写到临时目录。

## 一、字体规则

默认字体要求：

- 中文优先 `SimSun`
- 英文优先 `Times New Roman`
- WSL 环境下优先切换到 Windows 字体目录，例如：
  - `/mnt/c/Windows/Fonts/simsun.ttc`
  - `/mnt/c/Windows/Fonts/times.ttf`
  - `/mnt/c/Windows/Fonts/timesbd.ttf`

建议先做字体探测，再注册字体。示例：

```python
import os
from pathlib import Path

import matplotlib as mpl
import matplotlib.font_manager as fm

WIN_FONT_DIR = Path("/mnt/c/Windows/Fonts")
font_candidates = [
    WIN_FONT_DIR / "simsun.ttc",
    WIN_FONT_DIR / "times.ttf",
    WIN_FONT_DIR / "timesbd.ttf",
]

for font_path in font_candidates:
    if font_path.exists():
        fm.fontManager.addfont(str(font_path))

mpl.rcParams["font.family"] = "serif"
mpl.rcParams["font.serif"] = ["Times New Roman", "SimSun"]
mpl.rcParams["font.sans-serif"] = ["SimSun", "Times New Roman"]
mpl.rcParams["axes.unicode_minus"] = False
```

要求：

- 不要在没检查字体的情况下直接出图。
- 若环境里没有目标字体，先找本机字体目录，再决定回退。
- 中文和英文混排时不要依赖默认字体链。

## 二、公式和符号

所有公式、数学符号、希腊字母、上下标都要用原始字符串和 LaTeX 写法。

示例：

```python
plt.xlabel(r"时间 $t$ (s)")
plt.ylabel(r"$\alpha(t)$")
plt.title(r"$\sum_{i=1}^n x_i$")
```

要求：

- 用 `r"..."` 包裹公式文本。
- 用 `r"$\alpha$"`、`r"$x_i^2$"`、`r"$\beta_{ij}$"` 这类写法。
- 不要把 `α`、`β`、`∑` 直接当作默认数学表达。

## 三、数据来源标注

每一张图都要能追溯数据来源：

- 模型输出数据：注明来自哪个模块、哪一步、哪些变量。
- Excel / CSV / XLSX 等已有数据：注明文件路径、sheet、列名、过滤规则。
- 混合数据：分别标清来源，不要笼统写成“数据集”。

如果用了 `openpyxl` 读写 Excel，优先显式控制：

- 工作表名
- 单元格范围
- 数值格式
- 是否保留公式

## 四、图形风格

建议配色保持稳定，尽量使用少量高对比颜色，避免同一项目里图风格跳来跳去。

```python
mpl.rcParams.update({
    "font.size": 10,
    "axes.titlesize": 14,
    "axes.labelsize": 12,
    "xtick.labelsize": 10,
    "ytick.labelsize": 10,
    "legend.fontsize": 10,
    "figure.dpi": 150,
    "savefig.dpi": 300,
    "savefig.bbox": "tight",
    "axes.grid": True,
    "grid.alpha": 0.3,
})
```

## 五、坐标轴和几何

- 坐标轴必须带单位，或者明确无量纲。
- 几何图、轨迹图、平面关系图优先保持比例不失真。
- 关键点、拐点、交点要标记清楚。
- 复杂图不要把信息全部塞进标题，信息应分散到轴标签、图例和注释中。
- 图例优先放在图外，避免遮挡坐标轴内的曲线、散点、热力区域或关键标注。
- 如果图内空间足够且图例不会遮挡主体信息，可以放在图内，但必须以不影响读取为前提。

## 六、输出规则

输出时遵守以下约束：

- 优先导出 `.pdf` ，同时导出 `.png`
- `.png` 分辨率建议 `dpi >= 300`
- 输出目录统一为当前图源文件所在目录，或当前脚本所在目录
- 文件名统一用连字符 `-`
- 不要使用下划线 `_`
- 命名例子：
  - `q1-xxx-xx.png`
  - `q2-xxx-xx.pdf`

如果同一题有多张图，编号要稳定，不要出现重复文件名。

## 七、图注规则

图注建议包含三部分：

- 这是什么图
- 关键参数或条件
- 结论性提示

例如：

- `q1-xxx-xx：0-300s 轨迹图，显示路径逐渐收敛`

## 八、常见图型

| 图型 | 推荐方法 |
|---|---|
| 曲线/轨迹 | `plt.plot` / `plt.scatter` |
| 热力图 | `plt.imshow` / `plt.pcolormesh` |
| 分布 | `plt.hist` / `plt.boxplot` |
| 散点 | `plt.scatter` |
| 几何图 | `patches` / `plt.Rectangle` |
| 三维图 | `mpl_toolkits.mplot3d` |

## 九、与旧 skill 的关系

- 旧的 `viz-standard` 仍然保留，适合通用图表风格。
- 这个 skill 更偏“数模项目落地”，重点是环境检查、字体检查、数据来源、文件命名和输出目录。
- 如果两者都适用，优先按当前项目里更严格的约束执行。
