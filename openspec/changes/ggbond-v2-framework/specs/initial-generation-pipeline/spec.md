## ADDED Requirements

### Requirement: Intention Agent parses user prompt
系统 SHALL 提供 `IntentionAnalyzer` 节点，接收用户文本 prompt，通过 LLM 分析提取 `identified_elements`（主对象、背景、构图、光照等）和 `ambiguous_elements`，输出 `refined_prompt` 写入 `state.refined_prompt`。

#### Scenario: Prompt analysis with structured output
- **WHEN** 用户输入 "a cat sitting on a table with a vase"
- **THEN** LLM SHALL 返回 JSON 包含 `identified_elements.main_subjects` 至少含 "cat"、"table"、"vase"

#### Scenario: Creativity level controls auto-fill
- **WHEN** `creativity_level` 设为 HIGH
- **THEN** 系统 SHALL 自动填充所有缺失细节，不向用户提问

#### Scenario: Human-in-loop clarification
- **WHEN** `creativity_level` 设为 LOW 且 `is_human_in_loop=True`
- **THEN** 系统 SHALL 向用户提问澄清所有模糊元素

### Requirement: LayoutGPT generates object layout
系统 SHALL 调用 LayoutGPT API (`POST http://localhost:8000/api/v1/generate`) 将 `refined_prompt` 转换为结构化 layout。

#### Scenario: Successful layout generation
- **WHEN** 发送 `{prompt: "a cat on a table", canvas_size: 512}` 到 LayoutGPT
- **THEN** 响应 SHALL 包含 `objects` 数组，每个元素含 `category`(string) 和 `bbox`(`{left, top, right, bottom}` 归一化 float)

#### Scenario: Layout stored in state
- **WHEN** LayoutGPT 返回成功响应
- **THEN** `state.layout_objects` SHALL 存储原始对象列表

### Requirement: Layout Editor enables human layout editing
系统 SHALL 提供前端 Layout Editor（Canvas + WebSocket），允许用户可视化编辑 LayoutGPT 生成的布局。
- Layout Editor 的前端页面 复用 /data/users/yanyouming/GGBond.worktrees/GGBond-V2/layout_editor.html （缺失的逻辑需要自行补充）

#### Scenario: Layout visualization
- **WHEN** LayoutGPT 生成布局后
- **THEN** Layout Editor SHALL 在 Canvas 上渲染所有 bbox（矩形 + category 标签）

#### Scenario: Drag-and-drop bbox editing
- **WHEN** 用户拖拽某个 bbox
- **THEN** 系统 SHALL 实时更新该 bbox 的位置/尺寸

#### Scenario: Confirm and submit layout
- **WHEN** 用户点击 "确认生成" 按钮
- **THEN** 系统 SHALL 将编辑后的 layout POST 到后端，触发 GLIGEN 图像生成

### Requirement: GLIGEN generates image from layout
系统 SHALL 调用 GLIGEN API (`POST http://localhost:8001/api/v1/generate`) 根据 layout 和 prompt 生成图像。

#### Scenario: Successful image generation
- **WHEN** 发送 `{prompt, objects: [{phrase, bbox: {x1,y1,x2,y2}}]}` 到 GLIGEN
- **THEN** 响应 SHALL 包含 `images_base64` 数组（至少 1 张 512x512 图像）

#### Scenario: Image saved to state
- **WHEN** GLIGEN 返回 base64 图像
- **THEN** 系统 SHALL 解码并保存为文件，路径写入 `state.current_image`

### Requirement: BBox format conversion between services
系统 SHALL 提供 `ltrb_to_x1y1x2y2()` 将 LayoutGPT 的 `{left,top,right,bottom}` 转换为 GLIGEN 的 `{x1,y1,x2,y2}` 格式，并提供 `ltrb_to_xywh()` 转换为前端 editor 的 `{x,y,width,height}` 格式。

#### Scenario: LayoutGPT to GLIGEN conversion
- **WHEN** LayoutGPT 返回 `{left: 0.3, top: 0.4, right: 0.7, bottom: 0.8}`
- **THEN** `ltrb_to_x1y1x2y2()` SHALL 返回 `{x1: 0.3, y1: 0.4, x2: 0.7, y2: 0.8}`

#### Scenario: LayoutGPT to editor conversion
- **WHEN** LayoutGPT 返回 `{left: 0.3, top: 0.4, right: 0.7, bottom: 0.8}` 且 canvas_size=512
- **THEN** `ltrb_to_xywh()` SHALL 返回像素坐标 `{x: 153, y: 204, width: 204, height: 204}`
