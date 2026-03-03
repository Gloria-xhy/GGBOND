## ADDED Requirements

### Requirement: Multimodal evaluation of edit result
系统 SHALL 提供 `evaluation` 节点，使用 GPT-4o-mini 对编辑结果进行多模态评估（图像 base64 + 文本 prompt），输出结构化 JSON。

#### Scenario: Evaluation output structure
- **WHEN** 评估节点接收编辑后图像
- **THEN** LLM SHALL 返回 JSON 包含：`edit_satisfaction`(1-10)、`structure_consistency`(1-10)、`region_preservation`(1-10)、`overall_score`(1-10)、`improvement_suggestions`(string[])

#### Scenario: Evaluation considers original context
- **WHEN** 执行评估时
- **THEN** 系统 SHALL 将原始 prompt、编辑指令、编辑前图像（如可用）一并传入 LLM

### Requirement: Quality threshold controls pass/retry
系统 SHALL 根据 `overall_score` 与 `QUALITY_THRESHOLD` 比较决定是否通过或重试。

#### Scenario: Score above threshold passes
- **WHEN** `overall_score >= 8.0`
- **THEN** 系统 SHALL 将当前图像作为最终输出，路由到 `END`

#### Scenario: Score below threshold triggers retry
- **WHEN** `overall_score < 8.0` 且 `iteration_count < MAX_REGEN_ATTEMPTS(3)`
- **THEN** 系统 SHALL 递增 `iteration_count`，将 `improvement_suggestions` 附加到上下文，路由回 `edit_router`

#### Scenario: Max retry limit reached
- **WHEN** `overall_score < 8.0` 且 `iteration_count >= 3`
- **THEN** 系统 SHALL 输出当前最优图像并终止，路由到 `END`

### Requirement: Evaluation feedback drives re-editing
当评估触发重试时，`improvement_suggestions` SHALL 作为补充上下文传入 Edit Router，引导下一轮编辑优化方向。

#### Scenario: Improvement suggestions in re-edit
- **WHEN** 评估返回 `improvement_suggestions: ["cat's pose is still sitting"]`
- **THEN** Edit Router SHALL 在分类决策时考虑该反馈信息
