---
name: math-model-plot-skill
description: >-
  Create, refine, or verify publication-quality Python figures for mathematical
  modeling, scientific research, and competitions. Use for Matplotlib plots
  from model outputs, CSV or Excel data, and for figure typography, math labels,
  captions, or publication exports. 适用于数模绘图、竞赛出图、科研绘图、
  Excel 数据绘图及图表规范化。
---

# 数学建模与科研绘图

在宿主权限和运行环境允许的范围内，优先遵循用户明确指定的绘图要求，其次遵循项目规范，最后使用本技能的默认值。

## 运行环境

- 使用当前宿主提供的文件读取、代码执行和文件写入能力。优先复用项目配置的 Python 解释器或已有 notebook kernel。按需检查 `.venv`、Conda、uv 或当前 Python 环境，可直接调用解释器。
- 在实际运行绘图代码的环境里检查任务所需依赖。通常使用 Matplotlib，涉及数组运算、科学计算或 Excel 时再按需使用 NumPy、SciPy 或 openpyxl。缺包时按项目的依赖管理方式和宿主权限处理。
- 无法执行代码时，交付可运行的完整绘图脚本，写明输入、必要依赖和预期输出，并说明哪些图尚未生成或验证。真实输入缺失时，在脚本中明确预期的数据结构。

## 数据来源

- 模型输出应可追溯至生成脚本或模块、函数、变量和关键参数。文件输入应记录路径、列和筛选、清洗或聚合规则。Excel 还应记录工作表及适用的单元格范围。混合数据逐项标明来源。
- 读取 Excel 公式时区分公式文本与缓存值。openpyxl 的 `data_only=True` 读取已有缓存，不能重新计算公式。检查缺失或明显过期的结果。若编辑工作簿，明确哪些公式和单元格格式需保留。
- 将来源和处理规则写入图注、绘图脚本或随图说明。检查缺失值和单位换算。示例数据须明确标为示例。

## 字体与公式

| 用途 | 首选 | 按可用性回退 |
| --- | --- | --- |
| 中文 | SimSun（宋体） | Noto Serif CJK SC、Source Han Serif SC |
| 英文与数字 | Times New Roman | Liberation Serif、DejaVu Serif |
| 数学公式 | MathText 的 STIX 字体集 | MathText 的默认字体集 |

- 先用 Matplotlib 的字体管理器检查已发现的字体。需要手动探测时，按实际环境查找 Windows、macOS 或 Linux 的系统及用户字体目录。WSL 也可检查可访问的 Windows 字体挂载，例如 `/mnt/c/Windows/Fonts`。用 `font_manager.fontManager.addfont` 注册能被 Matplotlib 加载的候选文件。
- 普通混排文本默认英文在前、中文字体补齐字形。同一标签含中文与 MathText 时，普通文本可能只用首选字体。若缺字，为该标签把可用的中文字体排在首位，例如 `fontfamily=["SimSun", "Times New Roman"]`，公式继续使用 MathText 字体集。用导出结果核对实际中文、负号与数学符号，并检查缺字日志。若找不到能覆盖所需字符的字体，说明缺失并保留正确文本。
- 公式、希腊字母、上下标用 Python 原始字符串与 MathText，例如 `r"时间 $t$ (s)"`、`r"$\alpha(t)$"` 和 `r"$\sum_{i=1}^n x_i$"`。默认使用 Matplotlib 自带的 MathText，项目明确要求外部 TeX 时再检查其安装。

## 图形与图注

- 保持同一项目的颜色、字号和线型一致。默认使用少量高对比颜色，按实际排版尺寸检查可读性。
- 坐标轴注明单位或标明无量纲，色条和图例也应在适用时注明单位。几何关系和轨迹应保持真实空间比例。按需要标明关键点、拐点和交点。
- 将信息分配到轴标签、图例和注释中。图内图例应避开数据和关键标注，空间不足时移到图外。导出时检查图外元素是否被裁切。
- 图注交代图的内容、关键参数或条件，以及图中数据支持的结论。

## 导出与验证

- 默认从同一张 Figure 导出同名 PDF 和至少 300 dpi 的 PNG。如 `q1-trajectory-result.pdf` 和 `q1-trajectory-result.png`。文件名用连字符，编号稳定并避免重名。
- 默认保存到图源文件或绘图脚本所在目录。仅有 notebook 或代码沙箱时，用项目指定的输出目录或宿主提供的可交付目录。
- 确认请求的文件实际存在且非空。工具允许时重新打开导出文件，检查缺字、乱码、负号、布局、图例和标注重叠、裁切。核对数据来源、样本筛选及单位。双格式导出时核对图中数据、标签和图例一致。
- 交付文件路径和必要的来源或参数说明。执行、导出或预览受限时，具体说明尚未验证的项目。
