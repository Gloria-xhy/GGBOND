## ADDED Requirements

### Requirement: FLUX global editing without mask or sketch
系统 SHALL 提供 `flux_global` 节点，调用 FLUX-2-dev 进行全局编辑，不使用 mask 或 sketch。

#### Scenario: Style transfer
- **WHEN** 用户指令为 "apply watercolor painting style"
- **THEN** FLUX SHALL 对整图应用水彩风格，保持物体结构和空间布局不变

#### Scenario: Lighting adjustment
- **WHEN** 用户指令为 "change to sunset lighting"
- **THEN** FLUX SHALL 调整整体光照为日落色调，保持构图不变

#### Scenario: Global edit input
- **WHEN** 调用 `flux_global` 节点
- **THEN** 输入 SHALL 包含 `state.current_image` 和 `state.edit_instruction`，不含 mask 或 sketch

#### Scenario: Edited image saved to state
- **WHEN** FLUX 返回全局编辑后图像
- **THEN** `state.current_image` SHALL 更新为新图像路径
