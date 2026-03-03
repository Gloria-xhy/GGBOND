## ADDED Requirements

### Requirement: State definition with typed fields
系统 SHALL 定义 `GGBondState(TypedDict)` 继承 `MessagesState`，包含以下字段：`refined_prompt`、`layout_objects`、`current_image`、`edit_type`、`edit_instruction`、`sketch_path`、`mask_path`、`evaluation_result`、`iteration_count`。

#### Scenario: State initialization
- **WHEN** 系统启动新的生成会话
- **THEN** `GGBondState` 所有字段 SHALL 初始化为空值或默认值（`iteration_count=0`）

#### Scenario: State field typing
- **WHEN** 节点读写状态字段
- **THEN** 字段类型 SHALL 通过 TypedDict 静态检查

### Requirement: Config runtime management
系统 SHALL 提供 `Config` 类管理运行时配置，包含 `save_dir`、`is_human_in_loop`、`regeneration_count`、`quality_threshold`、`max_regen_attempts` 字段。

#### Scenario: Config initialization with defaults
- **WHEN** 创建 Config 实例时未指定参数
- **THEN** `quality_threshold` SHALL 为 8.0，`max_regen_attempts` SHALL 为 3，`is_human_in_loop` SHALL 为 True

#### Scenario: Config tracks regeneration count
- **WHEN** 评估失败触发重试
- **THEN** `regeneration_count` SHALL 自增 1

### Requirement: LangGraph graph definition
系统 SHALL 使用 LangGraph `StateGraph` 注册以下节点并以 `Command(goto=...)` 定义边：
- `intention` → `layoutgpt` → `layout_editor` → `gligen` → `user_input` → `edit_router`
- `edit_router` 条件路由到 `mask_generator`/`sketch_extractor`/`flux_global`
- 所有编辑路径汇聚到 `evaluation`
- `evaluation` 条件路由到 `END` 或回退 `edit_router`

#### Scenario: Full graph topology
- **WHEN** 构建 StateGraph 并编译
- **THEN** 图 SHALL 包含 11 个节点（intention, layoutgpt, layout_editor, gligen, user_input, edit_router, mask_generator, powerpaint, sketch_extractor, flux_geometry, flux_global, evaluation）和条件边

#### Scenario: Edit router conditional branching
- **WHEN** `edit_router` 节点输出 `edit_type="A"`
- **THEN** 图 SHALL 路由到 `mask_generator` 节点
- **WHEN** `edit_router` 节点输出 `edit_type="B"`
- **THEN** 图 SHALL 路由到 `sketch_extractor` 节点
- **WHEN** `edit_router` 节点输出 `edit_type="C"`
- **THEN** 图 SHALL 路由到 `flux_global` 节点

### Requirement: LLM initialization utilities
系统 SHALL 提供 `initialize_llms()` 函数返回 `llm`（常规）和 `llm_json`（JSON mode）两个 LLM 实例，以及 `track_llm_call()` 装饰器记录调用延迟和 token 用量。

#### Scenario: LLM initialization
- **WHEN** 调用 `initialize_llms(model_name="gpt-4o-mini")`
- **THEN** SHALL 返回两个 LLM 实例，`llm_json` SHALL 启用 JSON response format
