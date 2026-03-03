## ADDED Requirements

### Requirement: Sketch extraction via I2S service
系统 SHALL 提供 `sketch_extractor` 节点，调用 I2S 服务 (`POST http://localhost:8002/api/v1/convert`) 从当前图像提取结构草图（线稿）。

#### Scenario: Extract contour sketch
- **WHEN** 发送 `{image_base64: "<current_image_b64>", style: "contour_style", output_size: 512}`
- **THEN** I2S SHALL 返回灰度 sketch 图像 base64，保存路径写入 `state.sketch_path`

#### Scenario: Sketch style selection
- **WHEN** 系统调用 I2S 时
- **THEN** 默认 SHALL 使用 `style="contour_style"`，可配置为 `anime_style` 或 `opensketch_style`

#### Scenario: Output size configuration
- **WHEN** 调用 I2S 服务时
- **THEN** 默认 SHALL 使用 `output_size=512`（范围 64–1024，与 canvas_size 保持一致）

### Requirement: FLUX stage-1 reconstructs sketch geometry
系统 SHALL 使用 FLUX-2-dev 进行第一阶段几何重构：基于原始 sketch + 原图 + 编辑 prompt，生成修改后的 sketch（结构变化但保持合理性）。

#### Scenario: Geometry re-grounding
- **WHEN** 用户指令为 "make the cat stand up" 且输入包含 sitting cat sketch
- **THEN** FLUX stage-1 SHALL 输出 standing cat sketch，保持其他物体结构不变

#### Scenario: Stage-1 input composition
- **WHEN** 调用 FLUX stage-1
- **THEN** 输入 SHALL 包含 `state.sketch_path`、`state.current_image`、`state.edit_instruction`

### Requirement: FLUX stage-2 refines detail and texture
系统 SHALL 使用 FLUX-2-dev 进行第二阶段细节恢复：基于修改后 sketch + 原图 + refined_prompt，生成最终编辑图像。

#### Scenario: Detail refinement
- **WHEN** stage-1 输出 modified_sketch
- **THEN** FLUX stage-2 SHALL 生成纹理一致、细节完整的最终图像

#### Scenario: Stage-2 preserves unedited regions
- **WHEN** 几何编辑仅涉及特定物体
- **THEN** 最终图像中未编辑区域 SHALL 与原图保持视觉一致性

#### Scenario: Edited image saved to state
- **WHEN** FLUX stage-2 返回最终图像
- **THEN** `state.current_image` SHALL 更新为新图像路径
