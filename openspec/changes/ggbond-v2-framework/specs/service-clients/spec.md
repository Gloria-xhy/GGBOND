## ADDED Requirements

### Requirement: LayoutGPT client encapsulation
系统 SHALL 提供 `layoutgpt_client.py`，封装 `generate_layout(prompt, canvas_size=512, setting="counting", icl_type="k-similar", num_examples=8)` 函数，内部调用 `POST http://localhost:8000/api/v1/generate`。

#### Scenario: Successful layout request
- **WHEN** 调用 `generate_layout("a cat on a table")`
- **THEN** SHALL 返回 `{success: True, objects: [...], canvas_size: 512}`

#### Scenario: Service unavailable handling
- **WHEN** LayoutGPT 服务不可达
- **THEN** SHALL 抛出 `ServiceUnavailableError` 并包含服务名和端口信息

### Requirement: GLIGEN client encapsulation
系统 SHALL 提供 `gligen_client.py`，封装 `generate_image(prompt, objects, guidance_scale=7.5, steps=50)` 函数，内部调用 `POST http://localhost:8001/api/v1/generate`。

#### Scenario: Successful image generation
- **WHEN** 调用 `generate_image("a cat", [{"phrase": "cat", "bbox": {"x1":0.3, "y1":0.3, "x2":0.6, "y2":0.7}}])`
- **THEN** SHALL 返回 `{success: True, images_base64: ["..."]}`

#### Scenario: From-layout shortcut
- **WHEN** 调用 `generate_image_from_layout(layoutgpt_response)`
- **THEN** SHALL 调用 `POST /api/v1/generate/from_layout`，传入 LayoutGPT 原始格式

### Requirement: I2S client encapsulation
系统 SHALL 提供 `i2s_client.py`，封装 `extract_sketch(image_base64, style="contour_style", output_size=512)` 函数，内部调用 `POST http://localhost:8002/api/v1/convert`。

#### Scenario: Successful sketch extraction
- **WHEN** 调用 `extract_sketch("<base64>", style="contour_style")`
- **THEN** SHALL 返回 `{success: True, image_base64: "<sketch_b64>"}`

### Requirement: PowerPaint client with mock support
系统 SHALL 提供 `powerpaint_client.py`，封装 `inpaint(image_path, mask_path, prompt)` 函数。当服务未部署时，SHALL 提供 mock 模式（返回原图）。

#### Scenario: Mock mode returns original image
- **WHEN** PowerPaint 服务不可达且 mock 模式启用
- **THEN** `inpaint()` SHALL 返回输入的 `image_path` 不变

#### Scenario: Real service call
- **WHEN** PowerPaint 服务可达
- **THEN** SHALL 调用实际 API 并返回编辑后图像路径

### Requirement: FLUX client with mock support
系统 SHALL 提供 `flux_client.py`，封装 `edit_image(image_path, prompt, sketch_path=None)` 函数。当服务未部署时，SHALL 提供 mock 模式（返回原图）。

#### Scenario: Mock mode returns original image
- **WHEN** FLUX 服务不可达且 mock 模式启用
- **THEN** `edit_image()` SHALL 返回输入的 `image_path` 不变

#### Scenario: Geometry edit with sketch
- **WHEN** 调用 `edit_image(image, prompt, sketch_path="sketch.png")`
- **THEN** SHALL 传入 sketch 图像作为条件输入

### Requirement: Unified error handling for service clients
所有服务客户端 SHALL 使用统一的异常类 `ServiceUnavailableError`、`ServiceTimeoutError`、`ServiceResponseError`，并在超时（默认 60s）后抛出 `ServiceTimeoutError`。

#### Scenario: Timeout handling
- **WHEN** 服务响应超过 60 秒
- **THEN** SHALL 抛出 `ServiceTimeoutError` 并包含服务名和超时时长

#### Scenario: Invalid response handling
- **WHEN** 服务返回 `success: false` 或 HTTP 错误码
- **THEN** SHALL 抛出 `ServiceResponseError` 并包含错误详情
