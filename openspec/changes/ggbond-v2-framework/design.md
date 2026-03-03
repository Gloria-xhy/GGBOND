## Context

GGBond-V2 是一个基于 LangGraph 的多阶段 T2I 编辑系统。当前状态：

- **已部署服务**：LayoutGPT (port 8000)、GLIGEN (port 8001) 已在服务器运行，I2S (port 8002) 已文档化
- **可复用代码**：T2I-Copilot 提供 IntentionAnalyzer、Evaluation Agent、mask 生成逻辑、LLM 工具函数
- **待实现**：LangGraph 工作流编排、三条编辑路径、前端 Layout Editor、服务客户端层
- **待部署服务**：PowerPaint（局部 inpainting）、FLUX-2-dev（几何/全局编辑）

用户为研究人员/开发者，系统需支持 human-in-the-loop 交互和全自动模式。

## Goals / Non-Goals

**Goals:**
- 实现完整的三阶段 LangGraph 工作流（初始生成 → 编辑路由 → 评估闭环）
- 复用 T2I-Copilot 已验证的 Agent 代码，减少重复开发
- 封装所有外部服务为统一的 HTTP 客户端接口，支持 mock 替换
- 提供前端 Layout Editor 实现 human-in-the-loop 布局编辑
- 支持三条编辑路径的条件路由（A: 局部 / B: 几何 / C: 全局）
- 评估闭环支持自动重试和质量阈值控制

**Non-Goals:**
- 不重新实现 LayoutGPT/GLIGEN/I2S 服务端逻辑（已部署）
- 不构建通用 UI 框架（前端仅 Layout Editor 单页面）
- 不实现模型训练或 fine-tuning 流程
- 不处理多用户并发（单用户顺序执行）
- 不实现 PowerPaint/FLUX 的服务端部署（本 change 仅实现客户端 + mock）

## Decisions

### D1: 使用 LangGraph StateGraph 作为工作流引擎

**选择**：LangGraph `StateGraph` + `Command` 模式

**理由**：
- T2I-Copilot 已验证该模式可行（`intention → model_selection → evaluation` 三节点图）
- `Command(goto=...)` 支持条件路由，天然适配三路编辑分支
- `MessagesState` 提供消息历史管理，便于多轮对话
- 比 LangChain Agent 更可控，每个节点是确定性函数

**替代方案**：
- 纯 LangChain AgentExecutor：灵活但路由不可控，不适合固定三阶段流程
- 自定义状态机：需自行实现持久化和消息管理

### D2: 状态定义扩展 MessagesState

**选择**：`GGBondState(TypedDict)` 继承 `MessagesState`，新增字段：
- `refined_prompt: str` — 意图分析后的优化 prompt
- `layout_objects: list[dict]` — LayoutGPT 输出的 bbox 列表
- `current_image: str` — 当前图像路径
- `edit_type: str` — 路由结果 ("A" / "B" / "C")
- `edit_instruction: str` — 用户编辑指令
- `sketch_path: str` — Sketch 图像路径（路径 B）
- `mask_path: str` — Mask 图像路径（路径 A）
- `evaluation_result: dict` — 评估结果 JSON
- `iteration_count: int` — 当前重试次数

**理由**：显式类型化状态避免隐式 config 传递，LangGraph 节点签名清晰。

### D3: 服务客户端统一接口 + Mock 支持

**选择**：每个外部服务一个 `*_client.py`，暴露同步函数，内部用 `httpx`。未部署服务提供 mock 实现。

```
services/
├── layoutgpt_client.py   # generate_layout(prompt, canvas_size) → objects
├── gligen_client.py       # generate_image(prompt, objects) → image_path
├── i2s_client.py          # extract_sketch(image_base64, style) → sketch_base64
├── powerpaint_client.py   # inpaint(image, mask, prompt) → image_path  [mock]
└── flux_client.py         # edit_image(image, prompt, sketch?) → image_path [mock]
```

**理由**：解耦节点逻辑与服务调用；mock 允许 pipeline 逻辑独立验证。

**替代方案**：
- 统一 API Gateway：增加复杂度，此阶段不需要
- 直接在节点里写 HTTP 调用：不可测试，不可 mock

### D4: Edit Router 使用 LLM few-shot 分类

**选择**：GPT-4o-mini + few-shot system prompt，输出结构化 JSON `{edit_type, target_region, reasoning}`

**理由**：
- T2I-Copilot `ModelSelector` 已验证 few-shot prompt 驱动的模型选择可行
- 三类编辑的区分规则可编码于 prompt 中，无需训练分类器
- JSON mode (`llm_json.invoke`) 保证输出格式稳定

**替代方案**：
- 规则引擎（关键词匹配）：无法处理语义歧义（"make the cat bigger" 是几何还是局部？）
- 微调分类器：数据不足，维护成本高

### D5: LayoutGPT → GLIGEN bbox 格式转换

**选择**：在 `utils/bbox_utils.py` 中实现 `ltrb_to_x1y1x2y2()`，字段重命名 `left→x1, top→y1, right→x2, bottom→y2`。

**理由**：两个服务的坐标都是归一化 0~1 float，语义相同，仅字段名不同。

### D6: 评估闭环阈值与重试策略

**选择**：`QUALITY_THRESHOLD = 8.0`，`MAX_REGEN_ATTEMPTS = 3`。评估失败时返回 edit_router 节点重新编辑。

**理由**：与 T2I-Copilot 保持一致的阈值策略。限制重试次数防止无限循环。

## Risks / Trade-offs

- **[LLM 输出不稳定]** → Edit Router / Evaluation Agent 依赖 LLM JSON 输出。**缓解**：使用 `llm_json` 强制 JSON mode + fallback 默认值（参考 T2I-Copilot 的 fallback 到 Flux.1-dev）。

- **[PowerPaint/FLUX 未部署]** → 路径 A/B/C 的编辑功能暂不可用。**缓解**：mock 客户端返回原图，保证 pipeline 逻辑可验证。端到端功能待服务部署后激活。

- **[Sketch 双阶段 FLUX 效果不确定]** → 路径 B 的两阶段设计是架构新颖点，效果需实验验证。**缓解**：第一阶段可降级为单阶段直接编辑。

- **[单线程阻塞]** → 所有服务调用同步阻塞，GLIGEN 推理较慢（~10s）。**缓解**：当前单用户场景可接受，后续如需并发可改 async。

- **[前端 Layout Editor 浏览器兼容]** → 纯 Canvas API 实现，需要现代浏览器。**缓解**：仅支持 Chrome/Firefox 最新版。
