## 1. 项目脚手架与基础设施

- [ ] 1.1 创建 `state.py`：定义 `GGBondState(TypedDict)` 继承 `MessagesState`，包含 `refined_prompt`、`layout_objects`、`current_image`、`edit_type`、`edit_instruction`、`sketch_path`、`mask_path`、`evaluation_result`、`iteration_count` 字段
- [ ] 1.2 创建 `config.py`：实现 `Config` 类，含 `save_dir`、`is_human_in_loop`、`regeneration_count`、`quality_threshold=8.0`、`max_regen_attempts=3`
- [ ] 1.3 创建 `utils/llm_utils.py`：移植 T2I-Copilot 的 `initialize_llms()` 和 `track_llm_call()`
- [ ] 1.4 创建 `utils/bbox_utils.py`：实现 `ltrb_to_x1y1x2y2()` 和 `ltrb_to_xywh(canvas_size)` 转换函数
- [ ] 1.5 创建 `utils/image_utils.py`：实现 `image_to_base64()`、`base64_to_image()`、`save_base64_image()`、`dilate_mask()`
- [ ] 1.6 创建 `requirements.txt`：langgraph、langchain-openai、openai、httpx、Pillow、numpy

## 2. 服务客户端封装

- [ ] 2.1 创建 `services/layoutgpt_client.py`：封装 `generate_layout(prompt, canvas_size, ...)` → `POST localhost:8000/api/v1/generate`，含超时和错误处理
- [ ] 2.2 创建 `services/gligen_client.py`：封装 `generate_image(prompt, objects, ...)` → `POST localhost:8001/api/v1/generate`，含 `generate_image_from_layout()` 快捷方法
- [ ] 2.3 创建 `services/i2s_client.py`：封装 `extract_sketch(image_base64, style, output_size)` → `POST localhost:8002/api/v1/convert`
- [ ] 2.4 创建 `services/powerpaint_client.py`：封装 `inpaint(image_path, mask_path, prompt)` + mock 模式（返回原图）
- [ ] 2.5 创建 `services/flux_client.py`：封装 `edit_image(image_path, prompt, sketch_path=None)` + mock 模式（返回原图）
- [ ] 2.6 在所有客户端中实现统一异常类：`ServiceUnavailableError`、`ServiceTimeoutError`、`ServiceResponseError`

## 3. 阶段一：结构约束初始生成

- [ ] 3.1 创建 `prompts/intention_prompts.py`：移植 T2I-Copilot 的 `make_intention_analysis_prompt()`、`make_refine_prompt()`
- [ ] 3.2 创建 `nodes/intention.py`：移植 `IntentionAnalyzer` 类（`analyze_prompt`、`refine_prompt_with_analysis`），输出写入 `state.refined_prompt`
- [ ] 3.3 创建 `nodes/layoutgpt.py`：调用 `layoutgpt_client.generate_layout()`，结果写入 `state.layout_objects`
- [ ] 3.4 创建 `nodes/layout_editor.py`：human-in-loop 节点，等待用户确认/编辑 layout 后继续
- [ ] 3.5 创建 `nodes/gligen.py`：调用 `bbox_utils.ltrb_to_x1y1x2y2()` 转换后，调用 `gligen_client.generate_image()`，保存图像到 `state.current_image`

## 4. 前端 Layout Editor

- [ ] 4.1 创建 `frontend/layout_editor.html`：Canvas 渲染 bbox + category 标签
- [ ] 4.2 实现 bbox 拖拽移动和调整大小交互
- [ ] 4.3 实现 WebSocket 连接接收 LayoutGPT 生成的初始 layout
- [ ] 4.4 实现 "确认生成" 按钮将编辑后 layout POST 到后端

## 5. 阶段二：编辑路由

- [ ] 5.1 创建 `nodes/user_input.py`：生成初始图像后询问用户是否需要修改，收集 `edit_instruction` 或路由到 END
- [ ] 5.2 创建 `prompts/edit_router_prompts.py`：编写三路由 few-shot system prompt（A/B/C 各至少 1 个示例）
- [ ] 5.3 创建 `nodes/edit_router.py`：使用 `llm_json` 分类用户指令，输出 `{edit_type, target_region, reasoning}` 写入 `state.edit_type`

## 6. 路径 A：局部编辑

- [ ] 6.1 创建 `nodes/mask_generator.py`：从 `layout_objects` 匹配 `target_region` 生成 bbox mask，调用 `dilate_mask()` 后处理
- [ ] 6.2 实现 SAM-based mask 生成备选路径（`referring_expression_segmentation`）
- [ ] 6.3 实现 human-in-loop mask 绘制模式
- [ ] 6.4 创建 `nodes/powerpaint.py`：调用 `powerpaint_client.inpaint()`，更新 `state.current_image`

## 7. 路径 B：几何编辑

- [ ] 7.1 创建 `nodes/sketch_extractor.py`：调用 `i2s_client.extract_sketch()`，保存 sketch 到 `state.sketch_path`
- [ ] 7.2 创建 `nodes/flux_geometry.py`：实现双阶段 FLUX 调用（stage-1: sketch 重构，stage-2: 细节恢复），更新 `state.current_image`

## 8. 路径 C：全局编辑

- [ ] 8.1 创建 `nodes/flux_global.py`：调用 `flux_client.edit_image(image, prompt, sketch=None)`，更新 `state.current_image`

## 9. 阶段三：评估闭环

- [ ] 9.1 创建 `prompts/evaluation_prompts.py`：移植 T2I-Copilot 的 `make_gen_image_judge_prompt()`，增加 `structure_consistency` 和 `region_preservation` 评估维度
- [ ] 9.2 创建 `nodes/evaluation.py`：调用 `llm_json` 评估编辑结果，输出 `{edit_satisfaction, structure_consistency, region_preservation, overall_score, improvement_suggestions}`
- [ ] 9.3 实现评估闭环逻辑：`overall_score >= 8.0` 路由到 END，否则递增 `iteration_count` 并路由回 `edit_router`（最多 3 次）

## 10. 图构建与入口

- [ ] 10.1 创建 `graph.py`：注册所有节点，定义边（intention→layoutgpt→layout_editor→gligen→user_input→edit_router→三路分支→evaluation→条件回退）
- [ ] 10.2 创建 `main.py`：初始化 LLM、Config，编译图，运行主循环
- [ ] 10.3 实现 CLI 参数解析：`--prompt`、`--save-dir`、`--human-in-loop`、`--creativity-level`

## 11. 集成测试

- [ ] 11.1 编写单节点单元测试（mock 外部 API）：intention、layoutgpt、gligen、edit_router、evaluation
- [ ] 11.2 端到端 smoke test：路径 A（文本→layout→图像→局部编辑→评估）
- [ ] 11.3 端到端 smoke test：路径 B（几何编辑链路，使用 mock FLUX）
- [ ] 11.4 端到端 smoke test：路径 C（全局编辑链路，使用 mock FLUX）
- [ ] 11.5 评估闭环压测：验证 retry 逻辑和 max_regen_attempts 限制
