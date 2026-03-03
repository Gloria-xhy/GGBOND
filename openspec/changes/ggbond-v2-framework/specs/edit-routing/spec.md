## ADDED Requirements

### Requirement: Edit Router classifies user edit instruction
系统 SHALL 提供 Edit Router Agent 节点，使用 GPT-4o-mini（JSON mode）将用户修改指令分类为三种类型：
- **A（局部非几何编辑）**：颜色变化、材质调整、局部风格修改
- **B（局部几何编辑）**：改变姿态、改变物体形状、调整结构构型
- **C（全局编辑）**：风格迁移、光照变化、整体氛围调整

#### Scenario: Local non-geometry edit classification
- **WHEN** 用户指令为 "change the cat's color to white"
- **THEN** Edit Router SHALL 输出 `{edit_type: "A", target_region: "cat", reasoning: "..."}`

#### Scenario: Geometry edit classification
- **WHEN** 用户指令为 "make the cat stand up instead of sitting"
- **THEN** Edit Router SHALL 输出 `{edit_type: "B", target_region: "cat", reasoning: "..."}`

#### Scenario: Global edit classification
- **WHEN** 用户指令为 "apply a watercolor painting style"
- **THEN** Edit Router SHALL 输出 `{edit_type: "C", target_region: null, reasoning: "..."}`

### Requirement: Edit Router receives multimodal context
Edit Router SHALL 接收当前图像（base64）、用户修改指令、原始 layout 作为输入，传入 LLM 进行分类决策。

#### Scenario: Multimodal input
- **WHEN** 调用 Edit Router
- **THEN** LLM prompt SHALL 包含当前图像 base64、`state.edit_instruction` 文本、`state.layout_objects` 列表

### Requirement: Edit Router prompt uses few-shot examples
Edit Router 的 system prompt SHALL 包含至少 3 个 few-shot 示例（各类型至少 1 个），编码分类规则和输出格式。

#### Scenario: Few-shot prompt structure
- **WHEN** 构造 Edit Router system prompt
- **THEN** prompt SHALL 包含 A/B/C 三种类型的示例 JSON 和分类判断规则

### Requirement: Edit Router output triggers conditional routing
Edit Router SHALL 将 `edit_type` 写入 `state.edit_type`，LangGraph 条件边 SHALL 据此路由到对应节点。

#### Scenario: Route to path A
- **WHEN** `state.edit_type == "A"`
- **THEN** 图 SHALL 路由到 `mask_generator` 节点

#### Scenario: Route to path B
- **WHEN** `state.edit_type == "B"`
- **THEN** 图 SHALL 路由到 `sketch_extractor` 节点

#### Scenario: Route to path C
- **WHEN** `state.edit_type == "C"`
- **THEN** 图 SHALL 路由到 `flux_global` 节点

### Requirement: User input node collects edit instruction
系统 SHALL 在初始图像生成后询问用户是否需要修改。若否则结束；若是则收集修改指令写入 `state.edit_instruction` 并路由到 `edit_router`。

#### Scenario: User declines editing
- **WHEN** 用户回复不需要修改
- **THEN** 图 SHALL 路由到 `END` 节点

#### Scenario: User provides edit instruction
- **WHEN** 用户输入 "change the cat's color to black"
- **THEN** `state.edit_instruction` SHALL 设为该文本，图 SHALL 路由到 `edit_router`
