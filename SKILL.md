---
name: generate-twin-business-pages
description: "根据 PRD 生成严格的图像生成提示词，用于创建单张 3840x2160 的 3x3 数字孪生业务页面拼合图。适用于用户提供产品需求文档，并要求生成数字孪生、运营中心、监控分析、工业能源、电网、通信、政务、教育、WebGL、Three.js 或企业仪表盘页面概念图的场景。"
---

# 生成数字孪生九宫格业务页面

## 用途

将用户提供的 PRD 转换为可直接提交给图像生成模型的高约束提示词，用于生成单张 4K 设计图。设计图必须包含 9 个独立完整的全屏业务页面，按 3x3 网格排列，中间格固定为三维数字孪生核心场景。

## 输入

必需输入：

- `prd_content`：用户提供的产品需求文档、业务需求说明或等价的需求文本。

可选输入：

- `design_style`：视觉风格。默认使用 `深色科技风 (Dark Tech)`。
- `brand_color`：品牌主色 HEX 值。默认使用 `#00D4FF`。
- `industry`：行业领域。优先从 PRD 推断；无法推断时使用 `电网、能源、通信运营商、政务、教育`。

如果用户没有提供 PRD 内容，先要求用户补充 PRD，再生成提示词。

## 输出要求

返回一段完整提示词，提示词可以使用英文来提高图像模型遵从度，但必须明确要求：**生成设计图中的所有可见文字必须为简体中文**。

提示词后附加 `generation_metadata`，包含：

- 选定行业
- 视觉风格
- 品牌主色
- 9 个格子的页面标题
- 中间格三维场景类型
- 基于 PRD 作出的关键假设

不得输出登录页、注册页、个人中心页或通用系统设置页。

## 工作流程

1. 阅读 PRD，识别目标行业、使用角色、核心对象、数据指标、业务流程和三维场景上下文。
2. 按重要性和差异化选出 8 个非三维核心业务模块。优先选择 PRD 中篇幅多、指标明确、流程清晰、运营价值高的模块。
3. 固定 Cell 5 为三维数字孪生核心场景，并使其在视觉上最突出。
4. 将其余 8 个模块映射到 Cell 1-4 和 Cell 6-9。每个格子都必须是完整的 16:9 业务页面，而不是组件拼贴。
5. 使用下方模板生成高约束提示词，保留所有硬性要求。
6. 在提示词后追加 Markdown 格式的生成元数据。

## 页面选择规则

仅在 PRD 匹配时选择以下页面类型：

- 数据监控类：实时指标卡、趋势图、区域分布、容量、健康度、SLA、质量、利用率。
- 告警与事件类：告警中心、事件处置、工单流转、事件时间线、风险分级、应急指挥。
- 资源管理类：设备、资产、站点、建筑、节点、线路、传感器、库存、筛选、批量操作。
- 策略配置类：业务规则、阈值配置、调度策略、自动化开关、仿真参数。
- 分析报表类：BI 图表、透视表、导出、预测、异常分析、根因分析。
- 任务巡检类：任务列表、路线计划、巡检、维护计划、进度跟踪。
- 拓扑日志类：网络拓扑、能源拓扑、GIS 图层、审计日志、操作日志；权限视图仅在 PRD 明确要求时使用。

避免重复布局。每个页面必须体现不同的业务流程和视觉结构。

## 可工程化视觉要求

在生成提示词中落实以下约束：

- 画布：精确 `3840x2160` 像素。
- 布局：3x3 网格，白色间隔 `10px`，每个格子视为完整 `1280x720` 浏览器全屏页面。
- 每个格子：包含标题栏、导航或面包屑、内容区、数据状态和业务操作控件。
- 中间格：三维数字孪生核心场景，可包含 GIS、建筑拓扑、电网拓扑、工厂模型、园区模型或 PRD 相关的行业三维场景。
- 禁止页面：登录、注册、个人中心、通用系统设置。
- 8px 网格基线：在页面背景或边缘展示浅色虚线 8x8 网格。
- 设计令牌悬浮卡：建议放在 Cell 1，可见标题使用 `设计令牌`，展示主色、成功色、警告色、危险色和 H1/H2/Body 字号。
- 组件状态：列表页或控制页按钮展示三种小状态，可见标签必须使用 `默认`、`悬停`、`禁用`。
- 图表：必须带图例和数据标签。
- 中文文字：生成图中所有可见 UI 文案必须为简体中文，包括标题、菜单、按钮、表格字段、图例、状态标签、筛选项、提示语和数据说明。
- 视觉风格：专业企业级运营界面，信息密度高、层级清晰、可落地开发；避免营销落地页式构图。

## 提示词模板

使用以下结构，并用 PRD 提取结果替换方括号内容。模板主体可保持英文，但必须保留“所有可见文字为简体中文”的约束。

```text
Generate a single composite image at exactly 3840x2160 resolution (4K UHD). Divide it into a 3x3 grid with 10px white gutters. Treat each cell as a complete 1280x720 full-screen enterprise business page, like a browser screenshot.

CRITICAL RULES:
1. Each grid cell must be a COMPLETE, FULL-SCREEN BUSINESS PAGE, not a collection of fragmented components.
2. NO login, NO registration, NO personal center, NO generic system settings. All nine pages must be core business pages for a digital twin operations center.
3. ALL VISIBLE TEXT IN THE IMAGE MUST BE SIMPLIFIED CHINESE, including page titles, navigation, breadcrumbs, buttons, table columns, filters, legends, chart labels, status tags, metric names, empty states, alerts, tooltips, and design token labels.
4. Cell 5, the center cell, MUST be the 3D DIGITAL TWIN CORE SCENE for [center_scene_type], with a GIS map, building topology, power grid, factory model, campus model, or other PRD-specific 3D scene. Add translucent KPI overlays, scanning lines, glow accents, layer controls, and spatial markers. Make it the visual focal point.
5. The other eight pages must be dynamically determined from the PRD. Render these standalone full-page modules:
   - Cell 1: [module_1_chinese_title] - [module_1_chinese_purpose]
   - Cell 2: [module_2_chinese_title] - [module_2_chinese_purpose]
   - Cell 3: [module_3_chinese_title] - [module_3_chinese_purpose]
   - Cell 4: [module_4_chinese_title] - [module_4_chinese_purpose]
   - Cell 6: [module_6_chinese_title] - [module_6_chinese_purpose]
   - Cell 7: [module_7_chinese_title] - [module_7_chinese_purpose]
   - Cell 8: [module_8_chinese_title] - [module_8_chinese_purpose]
   - Cell 9: [module_9_chinese_title] - [module_9_chinese_purpose]
6. Ensure page diversity: dashboards, lists, maps, timelines, BI reports, topology, task boards, policy controls, and resource details should not repeat unless the PRD requires it.

CHINESE UI TEXT REQUIREMENTS:
- Use concise Simplified Chinese enterprise UI labels.
- Use realistic Chinese business terms derived from the PRD.
- Do not use English UI labels except unavoidable technical abbreviations such as KPI, SLA, GIS, AI, IoT, CPU, API, WebGL, or Three.js.
- Keep Chinese text legible, aligned, and inside its container.

INDUSTRY AND STYLE:
- Industry: [industry_chinese_name]
- Visual style: [design_style]
- Primary brand color: [brand_color]
- Base background: #0B1A30 unless the user requested another production-appropriate palette.
- Enterprise UI tone: operational, readable, data-dense, engineering-ready.

ENGINEERING-READY REQUIREMENTS VISIBLE IN THE IMAGE:
1. Every cell uses a faint 8px grid baseline in the background or along edges.
2. Include a floating design-token card in Cell 1 or another visible corner. Its visible title must be 设计令牌, and all labels and token names must be in Simplified Chinese.
3. Buttons on list/control pages show three mini-states; all visible state labels must be Simplified Chinese: 默认、悬停、禁用.
4. Charts include legends, axis labels, and data labels, all in Simplified Chinese.
5. Tables include realistic Chinese rows, status tags, filters, batch action buttons, pagination, and empty/error/loading state hints when useful.
6. All nine pages are 16:9 full-screen captures filling their cells entirely.
7. Use realistic business UI labels derived from the PRD. Keep all visible text in Simplified Chinese.

PRD CONTENT TO REALIZE:
[prd_content]
```

## 元数据模板

在提示词后返回：

```markdown
generation_metadata:
  industry: "[行业]"
  design_style: "[视觉风格]"
  brand_color: "[品牌主色]"
  center_cell: "Cell 5 - [三维场景类型]"
  cells:
    - "Cell 1 - [模块1中文标题]"
    - "Cell 2 - [模块2中文标题]"
    - "Cell 3 - [模块3中文标题]"
    - "Cell 4 - [模块4中文标题]"
    - "Cell 5 - [三维场景类型]"
    - "Cell 6 - [模块6中文标题]"
    - "Cell 7 - [模块7中文标题]"
    - "Cell 8 - [模块8中文标题]"
    - "Cell 9 - [模块9中文标题]"
  assumptions:
    - "[关键假设1]"
    - "[关键假设2]"
```

## 质量门禁

最终输出前逐项检查：

- 提示词明确要求生成图中所有可见文字为简体中文。
- 恰好包含 9 个格子。
- Cell 5 明确为三维数字孪生核心场景。
- 不包含登录、注册、个人中心、通用系统设置等禁用页面。
- 每个非中间格都来自 PRD 中不同的核心业务模块。
- 提示词包含画布尺寸、网格尺寸、间隔、8px 基线、设计令牌卡、中文组件状态、图表标签和 16:9 全屏页面要求。
