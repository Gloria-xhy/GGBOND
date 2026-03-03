# GGBond-V2 开发计划

> 基于 GGBOND_ARCHITECTURE.md 架构设计 + T2I-Copilot 实现模式

---

## 一、项目结构规划

```
GGBond-V2/
├── main.py                    # 入口：LangGraph 图构建与运行
├── state.py                   # 全局 StateGraph 状态定义
├── config.py                  # 运行时配置管理（仿 T2I-Copilot config pattern）
├── graph.py                   # 图节点注册与边定义
│
├── nodes/                     # 各 LangGraph 节点实现
│   ├── intention.py           # [复用] Intention Agent（解析 prompt）
│   ├── layoutgpt.py           # LayoutGPT API 调用节点
│   ├── layout_editor.py       # 等待用户前端确认 layout（human-in-loop）
│   ├── gligen.py              # GLIGEN API 调用节点（初始生成）
│   ├── edit_router.py         # 编辑类型路由 Agent（A/B/C 分类）
│   ├── mask_generator.py      # Mask 生成节点（bbox→mask / SAM）
│   ├── powerpaint.py          # 局部编辑节点（PowerPaint）
│   ├── sketch_extractor.py    # 结构草图提取（Informative Drawings）
│   ├── flux_geometry.py       # 几何编辑节点（FLUX 双阶段）
│   ├── flux_global.py         # 全局编辑节点（FLUX 直接调用）
│   └── evaluation.py          # [复用] Evaluation Agent（评分+闭环）
│
├── prompts/
│   ├── intention_prompts.py   # [复用] T2I-Copilot make_intention_analysis_prompt
│   ├── edit_router_prompts.py # 编辑分类 system prompt（A/B/C 三路由）
│   └── evaluation_prompts.py  # [复用] make_gen_image_judge_prompt
│
├── services/                  # 外部服务客户端封装（薄 HTTP 客户端，服务均已部署）
│   ├── layoutgpt_client.py    # HTTP client → localhost:8000 [✅ 服务已部署]
│   ├── gligen_client.py       # HTTP client → localhost:8001 [✅ 服务已部署]
│   ├── i2s_client.py          # HTTP client → localhost:8002 (Informative Drawings)
│   ├── powerpaint_client.py   # HTTP client → PowerPaint service
│   └── flux_client.py         # HTTP client → FLUX-2-dev service
│
├── utils/
│   ├── image_utils.py         # base64/PIL 转换、mask dilate等
│   ├── bbox_utils.py          # bbox 格式转换（left/top/right/bottom ↔ x/y/w/h）
│   └── llm_utils.py           # track_llm_call、initialize_llms（复用 T2I-Copilot）
│
├── frontend/
│   └── layout_editor.html     # 布局可视化编辑器（含 WebSocket）
│
└── requirements.txt
```

---

## 二、开发阶段拆解

### Phase 0：项目脚手架（1天）

| 任务 | 文件 | 说明 |
|------|------|------|
| 0-1 | `state.py` | 定义 `GGBondState`（继承 MessagesState，新增 layout、image、edit_type 等字段） |
| 0-2 | `config.py` | 仿 T2I-Copilot `Config` 类，管理多轮状态、save_dir、重生计数器等 |
| 0-3 | `utils/llm_utils.py` | 移植 `initialize_llms`、`track_llm_call`（直接复用 T2I-Copilot） |
| 0-4 | `utils/bbox_utils.py` | LayoutGPT 输出 `{left,top,right,bottom}` → GLIGEN 输入 `{x1,y1,x2,y2}` 转换 |
| 0-5 | `requirements.txt` | langgraph, langchain, openai, httpx, Pillow 等 |

**参考**: T2I-Copilot `main.py` 顶部的 Config 类和 `initialize_llms`。

> **已部署服务验证**（开始前确认）:
> ```bash
> curl http://localhost:8000/health  # LayoutGPT
> curl http://localhost:8001/health  # GLIGEN
> ```

---

### Phase 1：阶段一 —— 结构约束初始生成（3天）

#### 1-1. Intention Agent（0.5天）
- **文件**: `nodes/intention.py`, `prompts/intention_prompts.py`
- **做法**: 直接移植 T2I-Copilot `IntentionAnalyzer` 类
  - `analyze_prompt()` → `llm_json.invoke(intention_analysis)`
  - `refine_prompt_with_analysis()` → 输出 `refined_prompt`
  - 支持 `creativity_level` (LOW/MEDIUM/HIGH)
- **输出**: 写入 `state.refined_prompt`

#### 1-2. LayoutGPT 节点（0.5天）[✅ 服务已部署，只需客户端]
- **文件**: `nodes/layoutgpt.py`, `services/layoutgpt_client.py`
- **服务**: `POST http://localhost:8000/api/v1/generate`
- **请求格式**（已确认）:
  ```json
  {
    "prompt": "<refined_prompt>",
    "canvas_size": 512,
    "setting": "counting",
    "icl_type": "k-similar",
    "num_examples": 8
  }
  ```
- **响应**: `{objects: [{category, bbox: {left, top, right, bottom}}, ...]}`
- **关键转换**: `bbox_utils.ltrb_to_x1y1x2y2()` 将输出转为 GLIGEN 所需格式
- **输出**: 写入 `state.layout_objects`（保留原始格式 + 转换后格式）

#### 1-3. 前端 Layout Editor（1天）
- **文件**: `frontend/layout_editor.html`
- **功能**:
  - Canvas 可视化渲染 layout（bbox + label）
  - 拖拽调整 bbox 位置/大小
  - WebSocket 接收 LayoutGPT 生成的初始 layout
  - "确认生成" 按钮 → POST 修改后 layout 到后端
- **关键**: bbox 格式转换 `utils/bbox_utils.py`

#### 1-4. GLIGEN 节点（0.5天）[✅ 服务已部署，只需客户端]
- **文件**: `nodes/gligen.py`, `services/gligen_client.py`
- **服务**: `POST http://localhost:8001/api/v1/generate`
- **请求格式**（已确认）:
  ```json
  {
    "prompt": "<refined_prompt>",
    "objects": [
      {"phrase": "cat", "bbox": {"x1": 0.3, "y1": 0.3, "x2": 0.6, "y2": 0.7}}
    ],
    "guidance_scale": 7.5,
    "steps": 50
  }
  ```
- **响应**: `{images_base64: ["<base64>"], success: true}`
- **也可用**: `POST /api/v1/generate/from_layout` 直接接收 LayoutGPT 格式输出
- **注意**: bbox 坐标范围 0~1，来自 `bbox_utils.ltrb_to_x1y1x2y2()` 转换结果
- **输出**: base64 解码保存图像，路径写入 `state.current_image`

---

### Phase 2：阶段二 —— 编辑路由与多路径编辑（4天）

#### 2-1. Edit Router Agent（1天）
- **文件**: `nodes/edit_router.py`, `prompts/edit_router_prompts.py`
- **做法**: 参考 T2I-Copilot `ModelSelector` 的 few-shot prompt 设计
  ```
  System prompt 需编码三类规则：
  A. 局部非几何编辑 → PowerPaint（颜色/材质/局部风格）
  B. 局部几何编辑   → Sketch+FLUX 双阶段（姿态/形状/构型）
  C. 全局编辑       → FLUX 直接（风格迁移/光照/整体氛围）
  ```
- **输出 JSON**: `{edit_type: "A"|"B"|"C", target_region: ..., reasoning: ...}`
- **路由逻辑**: LangGraph conditional edge 根据 `edit_type` 分支

#### 2-2. 路径 A：局部编辑（PowerPaint）（1天）
- **文件**: `nodes/mask_generator.py`, `nodes/powerpaint.py`
- **Mask 生成**（复用 T2I-Copilot 逻辑）:
  - Human-in-loop：前端交互式 mask 绘制
  - Auto：bbox → mask（`generate_mask_from_bbox`），或 SAM（`referring_expression_segmentation`）
  - 后处理：`dilate_mask` 扩展边缘
- **PowerPaint 调用**: `services/powerpaint_client.py`
  - 输入：original_image + mask + edit_prompt
  - 输出：edited_image

#### 2-3. 路径 B：几何编辑（Sketch + FLUX 双阶段）（1.5天）
- **文件**: `nodes/sketch_extractor.py`, `nodes/flux_geometry.py`, `services/i2s_client.py`
- **Sketch 提取**（I2S 服务已文档化，端口 8002）:
  ```json
  POST http://localhost:8002/api/v1/convert
  {"image_base64": "...", "style": "contour_style", "output_size": 512}
  ```
  - 可选风格：`contour_style`（默认）/ `anime_style` / `opensketch_style`
  - 输出：结构草图（去除姿态残留）
- **FLUX 第一阶段**:
  - 输入：sketch + 原图 + edit_prompt
  - 输出：修改后 sketch（结构重构）
- **FLUX 第二阶段**:
  - 输入：modified_sketch + 原图 + refined_prompt
  - 输出：最终 edited_image

#### 2-4. 路径 C：全局编辑（FLUX 直接）（0.5天）
- **文件**: `nodes/flux_global.py`
- **做法**: 直接调用 `services/flux_client.py`，不使用 mask/sketch
- **输入**: original_image + global_edit_prompt

---

### Phase 3：阶段三 —— 多模态评估闭环（1.5天）

#### 3-1. Evaluation Agent（复用 T2I-Copilot）
- **文件**: `nodes/evaluation.py`, `prompts/evaluation_prompts.py`
- **做法**: 移植 T2I-Copilot `evaluation_node`
  - base64 encode 生成图像
  - 评估维度：修改目标满足度、结构一致性、未编辑区域污染度
  - 输出 JSON：`{edit_satisfaction, structure_consistency, region_preservation, overall_score, improvement_suggestions}`
- **阈值策略**:
  - `overall_score >= QUALITY_THRESHOLD(8.0)` → 输出最终图像
  - `overall_score < threshold` → 返回编辑节点（最多 `MAX_REGEN_ATTEMPTS=3` 次）

#### 3-2. 闭环图结构连接
- **文件**: `graph.py`
- **LangGraph 边定义**:
  ```
  intention → layoutgpt → [layout_editor] → gligen → edit_router
  edit_router --A--> mask_generator → powerpaint → evaluation
  edit_router --B--> sketch_extractor → flux_geometry → evaluation
  edit_router --C--> flux_global → evaluation
  evaluation --pass--> END
  evaluation --retry--> edit_router
  ```

---

### Phase 4：集成测试与调试（2天）

| 任务 | 内容 |
|------|------|
| 4-1 | 单节点单元测试（mock 外部 API） |
| 4-2 | 端到端 pipeline smoke test（路径 A/B/C 各一条） |
| 4-3 | 评估闭环压测（触发 retry，验证最大次数限制） |
| 4-4 | 前端 layout editor 联调（WebSocket + 确认流程） |

---

## 三、关键决策与参考对照

| GGBond-V2 组件 | T2I-Copilot 对应 | 主要差异 |
|---|---|---|
| Intention Agent | `IntentionAnalyzer` | 直接复用，增加 layout 相关抽取 |
| Edit Router | `ModelSelector` | 三路由（A/B/C）vs 二选一（Flux/PowerPaint） |
| Evaluation Agent | `evaluation_node` | 调整评估维度（增加 structure_consistency、region_preservation） |
| Mask 生成 | `model_selection_node` 内 mask 逻辑 | 独立成 `mask_generator.py` 节点 |
| 全局状态管理 | `Config` 类 | 新增 `layout_objects`、`edit_type`、`sketch_path` 字段 |
| LLM 工具 | `track_llm_call`、`initialize_llms` | 直接复用 |

---

## 四、外部依赖服务

| 服务 | 端口 | 启动命令 | 状态 | 文档 |
|------|------|----------|------|------|
| LayoutGPT | 8000 | `bash run_layout_api.sh --dev` | ✅ 已部署 | SERVICES_DOCUMENTATION.md |
| GLIGEN | 8001 | `bash run_gligen_api.sh --dev` | ✅ 已部署 | SERVICES_DOCUMENTATION.md |
| I2S (Informative Drawings) | 8002 | `bash run_i2s_api.sh --dev` | 📄 已文档化 | SERVICES_DOCUMENTATION.md |
| PowerPaint | TBD | TBD | ⏳ 待部署 | T2I-Copilot/models/PowerPaint/ |
| FLUX-2-dev | TBD | TBD | ⏳ 待部署 | 需新建服务或调用云 API |

### 服务 API 格式速查

**LayoutGPT → GLIGEN bbox 格式转换**（`utils/bbox_utils.py` 实现）:
```
LayoutGPT 输出: {left, top, right, bottom}  (归一化 0~1)
GLIGEN  输入:  {x1,   y1,  x2,    y2    }  (归一化 0~1)
转换:  x1=left, y1=top, x2=right, y2=bottom  (字段重命名即可)
```

**推荐 Mock 策略**（PowerPaint/FLUX 未部署时）:
- `services/powerpaint_client.py` → 返回原图（pass-through mock）
- `services/flux_client.py` → 返回原图（pass-through mock）
- 确保 pipeline 逻辑与评估闭环可独立验证

---

## 五、开发优先级建议

```
Week 1:  Phase 0 + Phase 1（脚手架 + 初始生成链路）
Week 2:  Phase 2-1 + Phase 2-2（Edit Router + 路径A）
Week 3:  Phase 2-3 + Phase 2-4 + Phase 3（路径B/C + 评估闭环）
Week 4:  Phase 4（集成测试 + 调试）
```

**最小可验证路径（MVP）**: Phase 0 → Phase 1 → Phase 2-1 (路径A) → Phase 3
先跑通"文本 → layout → 图像 → 局部编辑 → 评估"完整闭环，再接入几何编辑路径。
