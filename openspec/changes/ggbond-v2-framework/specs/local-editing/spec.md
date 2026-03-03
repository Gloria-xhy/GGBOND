## ADDED Requirements

### Requirement: Mask generation from bbox
系统 SHALL 提供 `mask_generator` 节点，根据 Edit Router 推断的 `target_region` 和 `state.layout_objects` 中对应 bbox 生成二值 mask 图像。

#### Scenario: Generate mask from known bbox
- **WHEN** `target_region="cat"` 且 `layout_objects` 含 `{category: "cat", bbox: {left:0.3, top:0.3, right:0.6, bottom:0.7}}`
- **THEN** 系统 SHALL 生成 512x512 二值 mask，cat 区域为白色，其余为黑色

#### Scenario: Mask dilation post-processing
- **WHEN** 生成 mask 后
- **THEN** 系统 SHALL 对 mask 执行 `dilate_mask()` 扩展边缘（默认 kernel_size=15）

### Requirement: Mask generation via SAM
当 bbox 不足以描述目标区域时，系统 SHALL 调用 `referring_expression_segmentation()` 使用 SAM 模型生成精确 mask。

#### Scenario: SAM-based mask generation
- **WHEN** `target_region` 为自由文本描述（非 layout 中已有 category）
- **THEN** 系统 SHALL 使用 SAM 根据文本输入生成分割 mask

### Requirement: Human-in-loop mask drawing
当 `is_human_in_loop=True` 时，系统 SHALL 允许用户通过前端交互式绘制 mask，替代自动 mask 生成。

#### Scenario: User draws mask
- **WHEN** `is_human_in_loop=True` 且编辑类型为 A
- **THEN** 系统 SHALL 展示当前图像并等待用户提交手绘 mask

### Requirement: PowerPaint performs local inpainting
系统 SHALL 提供 `powerpaint` 节点，调用 PowerPaint 服务进行局部 inpainting 编辑。

#### Scenario: Text-guided inpainting
- **WHEN** 输入 `{image: current_image, mask: mask_path, prompt: edit_instruction}`
- **THEN** PowerPaint SHALL 仅修改 mask 白色区域，保持其余区域不变

#### Scenario: Object removal inpainting
- **WHEN** 编辑指令为删除某物体且 mask 覆盖该物体
- **THEN** PowerPaint SHALL 移除该物体并填充合理背景

#### Scenario: Edited image saved to state
- **WHEN** PowerPaint 返回编辑后图像
- **THEN** `state.current_image` SHALL 更新为新图像路径
