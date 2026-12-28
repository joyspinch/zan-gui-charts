# Zan.Gui.Charts

高性能原生图表控件包，基于 `Zan.Gui` `CustomWidget` 构建，覆盖 34 种图表类型、多图联动、断轴映射、平滑入场/切换过渡动画、键盘导航与多系列十字线对比 Tooltip。

## 支持图表类型（34 种）

- **笛卡尔系（12 种）**：`Line`、`Area`、`Bar`、`StackedBar`、`GroupedBar`、`HorizontalBar`、`Scatter`、`Bubble`、`Candlestick`、`BoxPlot`、`ErrorBar`、`PictorialBar`
- **极坐标与仪表（8 种）**：`Pie`、`Donut`、`Rose`、`Radar`、`PolarBar`、`Gauge`、`Funnel`、`Chord`
- **层级与流向（6 种）**：`Treemap`、`Sunburst`、`Tree`、`Sankey`、`Venn`、`WordCloud`
- **矩阵、时序与地理（8 种）**：`Heatmap`、`Matrix`、`Parallel`、`ForceGraph`、`ThemeRiver`、`EventRiver`、`Calendar`、`GeoMap`

## 核心特性

- **交互与导航 (`ChartWidget`)**：
  - 滚轮缩放、拖拽平移、`Shift+拖拽` 框选放大、双击复位、底部 `DataZoom` 滑块。
  - **键盘导航 (`OnKeyDown`)**：`Left`/`Right` 步进聚焦数据点并联动 Tooltip，`+`/`-` 缩放，`0`/`Esc` 复位缩放，`Space` 切换内联数据视图（`ShowDataView`）。
  - **多系列对比 Tooltip**：多可见系列悬停或键盘聚焦同一 X 索引时，自动展示各系列色块、名称与数值。
  - **平滑过渡动画 (`OnTick`)**：Cubic Ease-Out 缓动（默认 `AnimDurationMs = 360`），在切换线/柱类型、切换图例显隐或调用 `TriggerAnimation()` 时自动触发。
  - **多图联动 (`ChartLinkGroup`)**：多张图表共享缩放区间与悬停十字线。
- **高级坐标与标注**：
  - **断轴 (`AxisBreak` / `AxisBreakMapper`)**：通过 `model.AddAxisBreak(start, end, gapRatio)` 压缩极端离群值区段并在坐标轴与绘图区绘制锯齿断轴标识。
  - 双 Y 轴（`series.YAxisIndex = 1`）、`MarkLine` / `MarkPoint` / `MarkArea`、LTTB 大数据降采样（`DownsampleThreshold`）。
- **流式数据与生态导入导出**：
  - `ChartStreamBuffer` 环形流式缓冲、`ChartThemes` 主题预设、`ChartExport`（SVG / CSV）、`ChartOptionJson`（ECharts JSON Option 与 GeoJSON 解析）。

## 快速示例

```csharp
using Zan.Gui.Charts.Core;
using Zan.Gui.Charts.Render;

ChartModel model = new ChartModel();
model.Title = "季度营收对比";
model.Categories.Add("Q1"); model.Categories.Add("Q2"); model.Categories.Add("Q3"); model.Categories.Add("Q4");
model.AddSeries("2025", ChartKind.Bar).Add(120).Add(180).Add(150).Add(980);
model.AddSeries("2026", ChartKind.Bar).Add(145).Add(210).Add(175).Add(1120);
model.AddAxisBreak(250.0, 900.0, 0.08);
model.ShowToolbox = true;
model.ShowDataZoomSlider = true;

ChartWidget chart = new ChartWidget(model);
chart.TriggerAnimation();
```
