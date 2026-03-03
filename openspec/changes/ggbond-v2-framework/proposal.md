## Why

当前项目需要构建一个 **Layout-aware, Agent-routed, Sketch-mediated Iterative T2I Editing Framework**（GGBond-V2），解决现有 Text-to-Image 系统中的三个核心问题：(1) 缺乏结构可控性——用户无法在生成前显式指定物体布局；(2) 几何编辑中的姿态泄露与结构漂移——直接编辑 latent 会丢失空间约束；(3) 缺少自动质量闭环——没有多模态评估驱动的迭代优化。该系统基于 LangGraph 架构，复用 T2I-Copilot 的 Intention/Evaluation Agent，并集成已部署的 LayoutGPT (port 8000)、GLIGEN (port 8001)、I2S (port 8002) 等 FastAPI 服务。

## What Changes

- **新建 LangGraph 工作流核心**：`main.py`、`state.py`、`config.py`、`graph.py`，定义三阶段 StateGraph（初始生成 → 编辑路由 → 评估闭环）
- **新建结构约束初始生成链路**：Intention Agent → LayoutGPT 调用 → 前端 Layout Editor → GLIGEN 图像生成
- **新建编辑路由 Agent**：基于 GPT-4o-mini 的三路由分类器（局部非几何 A / 局部几何 B / 全局 C）
- **新建三条编辑路径**：
  - 路径 A：Mask 生成 + PowerPaint 局部编辑
  - 路径 B：I2S Sketch 提取 + FLUX 双阶段几何编辑
  - 路径 C：FLUX 全局编辑
- **新建评估闭环**：复用 T2I-Copilot Evaluation Agent，增加 structure_consistency 和 region_preservation 维度
- **新建服务客户端层**：封装 LayoutGPT/GLIGEN/I2S/PowerPaint/FLUX 的 HTTP 调用
- **新建前端 Layout Editor**：Canvas 可视化、拖拽编辑、WebSocket 实时接收、确认提交

## Capabilities

### New Capabilities

- `langgraph-workflow`: LangGraph StateGraph 核心框架，包括状态定义、配置管理、图节点注册与边定义
- `initial-generation-pipeline`: 阶段一完整链路（Intention → LayoutGPT → Layout Editor → GLIGEN）
- `edit-routing`: 编辑类型路由 Agent，将用户修改指令分类为 A/B/C 三条路径
- `local-editing`: 路径 A 局部非几何编辑（Mask 生成 + PowerPaint inpainting）
- `geometry-editing`: 路径 B Sketch 介导几何编辑（I2S 线稿提取 + FLUX 双阶段重构）
- `global-editing`: 路径 C 全局编辑（FLUX 直接调用，风格/光照/氛围）
- `evaluation-loop`: 多模态评估闭环（质量评分 + 阈值判断 + 自动重试）
- `service-clients`: 外部 FastAPI 服务 HTTP 客户端封装层

### Modified Capabilities

## Impact

- **新增代码目录**：`nodes/`、`prompts/`、`services/`、`utils/`、`frontend/`
- **外部服务依赖**：LayoutGPT (8000)、GLIGEN (8001) 已部署；I2S (8002) 已文档化；PowerPaint、FLUX-2-dev 待部署
- **LLM 依赖**：GPT-4o-mini（Intention Agent、Edit Router、Evaluation Agent）
- **Python 依赖**：langgraph、langchain、openai、httpx、Pillow
- **复用 T2I-Copilot 代码**：IntentionAnalyzer、evaluation_node、mask 生成逻辑、initialize_llms/track_llm_call
