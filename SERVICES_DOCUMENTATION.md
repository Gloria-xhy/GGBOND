# Artist-in-the-Loop 服务集成文档

> 文本到 Sketch 的完整流水线服务文档

## 目录

- [概述](#概述)
- [服务架构](#服务架构)
- [快速开始](#快速开始)
- [LayoutGPT 服务](#layoutgpt-服务)
- [GLIGEN 服务](#gligen-服务)
- [Informative Drawings (I2S) 服务](#informative-drawings-i2s-服务)
- [完整流水线示例](#完整流水线示例)
- [注意事项](#注意事项)
- [常见问题](#常见问题)

---

## 概述

本项目提供三个 FastAPI 服务，构成完整的 **Text → Layout → Image → Sketch** 流水线：

| 服务 | 功能 | 端口 | 输入 | 输出 |
|------|------|------|------|------|
| **LayoutGPT** | 文本 → 布局 | 8000 | 文本描述 | 物体边界框 |
| **GLIGEN** | 布局 → 真实图像 | 8001 | 布局 + 文本 | RGB 图像 |
| **I2S** | 真实图像 → Sketch | 8002 | RGB 图像 | Sketch 图像 |

---

## 服务架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                          用户请求                                   │
│                    "a cat sitting on a table"                       │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    LayoutGPT (端口 8000)                            │
│  功能: 文本 → 布局                                                  │
│  输出: [{category: "cat", bbox: {left, top, right, bottom}}, ...]   │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     GLIGEN (端口 8001)                              │
│  功能: 布局 + 文本 → 真实图像                                       │
│  输出: 512x512 RGB 图像 (Base64)                                    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│              Informative Drawings / I2S (端口 8002)                 │
│  功能: 真实图像 → Sketch                                            │
│  输出: 256x256 灰度 Sketch 图像 (Base64)                            │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 快速开始

### 环境要求

- Python 3.8+
- PyTorch 2.0+ (CUDA 支持)
- FastAPI, Uvicorn
- 至少 8GB GPU 显存 (GLIGEN 需要)

### 安装依赖

```bash
pip install fastapi uvicorn pydantic python-multipart requests
pip install torch torchvision transformers clip
```

### 启动所有服务

```bash
# 终端 1: 启动 LayoutGPT (端口 8000)
cd "Artist-in-the-Loop Generator/layoutGPT（T2L)"
bash run_layout_api.sh --dev

# 终端 2: 启动 GLIGEN (端口 8001)
cd GLIGEN
bash run_gligen_api.sh --dev

# 终端 3: 启动 I2S (端口 8002)
cd "Artist-in-the-Loop Generator/informative-drawings(I2S)"
bash run_i2s_api.sh --dev
```

### 验证服务状态

```bash
# 检查所有服务健康状态
curl http://localhost:8000/health  # LayoutGPT
curl http://localhost:8001/health  # GLIGEN
curl http://localhost:8002/health  # I2S
```

---

## LayoutGPT 服务

### 简介

将自然语言描述转换为物体布局（边界框坐标）。

- **端口**: 8000
- **文档**: http://localhost:8000/docs

### API 端点

#### 1. 生成布局

```http
POST /api/v1/generate
Content-Type: application/json
```

**请求参数**:

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `prompt` | string | ✅ | - | 文本描述 |
| `canvas_size` | int | ❌ | 256 | 画布大小 (64-1024) |
| `setting` | string | ❌ | "counting" | 生成设置: counting/spatial |
| `icl_type` | string | ❌ | "k-similar" | ICL 类型: k-similar/fixed-random |
| `num_examples` | int | ❌ | 8 | ICL 示例数量 (1-20) |
| `temperature` | float | ❌ | 0.7 | LLM 温度 (0-2) |
| `n_iter` | int | ❌ | 1 | 生成迭代次数 (1-5) |

**请求示例**:

```json
{
  "prompt": "a cat sitting on a table with a vase",
  "canvas_size": 256,
  "setting": "counting",
  "icl_type": "k-similar",
  "num_examples": 8
}
```

**响应示例**:

```json
{
  "success": true,
  "prompt": "a cat sitting on a table with a vase",
  "objects": [
    {
      "category": "cat",
      "bbox": {
        "left": 0.305,
        "top": 0.375,
        "right": 0.598,
        "bottom": 0.668
      }
    },
    {
      "category": "dining-table",
      "bbox": {
        "left": 0.0,
        "top": 0.371,
        "right": 0.996,
        "bottom": 0.863
      }
    }
  ],
  "canvas_size": 256,
  "raw_output": "cat {height: 75px; width: 75px; top: 96px; left: 78px; }...",
  "error": null
}
```

#### 2. 简单生成 (GET)

```http
GET /api/v1/generate/simple?prompt=a%20cat&canvas_size=256
```

#### 3. 批量生成

```http
POST /api/v1/generate/batch
Content-Type: application/json

{
  "prompts": ["a cat on a table", "two dogs playing"],
  "canvas_size": 256
}
```

### Python 示例

```python
import requests

def generate_layout(prompt, canvas_size=256):
    response = requests.post(
        "http://localhost:8000/api/v1/generate",
        json={
            "prompt": prompt,
            "canvas_size": canvas_size
        }
    )
    return response.json()

# 使用示例
result = generate_layout("a dog playing with a ball")
if result["success"]:
    for obj in result["objects"]:
        print(f"{obj['category']}: {obj['bbox']}")
```

---

## GLIGEN 服务

### 简介

基于布局（边界框 + 文本描述）生成真实图像。

- **端口**: 8001
- **文档**: http://localhost:8001/docs
- **输出尺寸**: 512 × 512 像素

### API 端点

#### 1. 生成图像

```http
POST /api/v1/generate
Content-Type: application/json
```

**请求参数**:

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `prompt` | string | ✅ | - | 整体文本描述 |
| `objects` | array | ✅ | - | 物体列表 |
| `objects[].phrase` | string | ✅ | - | 物体描述短语 |
| `objects[].bbox` | object | ✅ | - | 边界框 |
| `objects[].bbox.x1` | float | ✅ | - | 左上角 x (0-1) |
| `objects[].bbox.y1` | float | ✅ | - | 左上角 y (0-1) |
| `objects[].bbox.x2` | float | ✅ | - | 右下角 x (0-1) |
| `objects[].bbox.y2` | float | ✅ | - | 右下角 y (0-1) |
| `batch_size` | int | ❌ | 1 | 生成数量 (1-4) |
| `guidance_scale` | float | ❌ | 7.5 | 引导强度 (1-20) |
| `steps` | int | ❌ | 50 | 推理步数 (20-100) |
| `alpha_type` | array | ❌ | [0.3, 0.0, 0.7] | Alpha 类型 |
| `negative_prompt` | string | ❌ | 内置 | 负面提示 |
| `seed` | int | ❌ | - | 随机种子 |

**请求示例**:

```json
{
  "prompt": "a cat sitting on a table",
  "objects": [
    {
      "phrase": "cat",
      "bbox": {"x1": 0.3, "y1": 0.3, "x2": 0.6, "y2": 0.7}
    },
    {
      "phrase": "table",
      "bbox": {"x1": 0.1, "y1": 0.5, "x2": 0.9, "y2": 0.9}
    }
  ],
  "batch_size": 1,
  "guidance_scale": 7.5,
  "steps": 50
}
```

**响应示例**:

```json
{
  "success": true,
  "prompt": "a cat sitting on a table",
  "num_images": 1,
  "images_base64": [
    "iVBORw0KGgoAAAANSUhEUgAAAgAAAAIA..."
  ],
  "error": null
}
```

#### 2. 从 LayoutGPT 输出生成

直接使用 LayoutGPT 的输出格式：

```http
POST /api/v1/generate/from_layout
```

### Python 示例

```python
import requests
import base64
from PIL import Image
import io

def generate_image(prompt, objects, batch_size=1):
    response = requests.post(
        "http://localhost:8001/api/v1/generate",
        json={
            "prompt": prompt,
            "objects": objects,
            "batch_size": batch_size,
            "guidance_scale": 7.5,
            "steps": 50
        }
    )
    return response.json()

# 使用示例
result = generate_image(
    prompt="a dog playing in the park",
    objects=[
        {"phrase": "dog", "bbox": {"x1": 0.2, "y1": 0.3, "x2": 0.6, "y2": 0.8}},
        {"phrase": "park", "bbox": {"x1": 0.0, "y1": 0.0, "x2": 1.0, "y2": 1.0}}
    ]
)

if result["success"]:
    # 解码并保存图像
    img_data = base64.b64decode(result["images_base64"][0])
    img = Image.open(io.BytesIO(img_data))
    img.save("output.png")
    print(f"生成了 {result['num_images']} 张图像")
```

---

## Informative Drawings (I2S) 服务

### 简介

将真实图像转换为 Sketch 风格。

- **端口**: 8002
- **文档**: http://localhost:8002/docs
- **输出**: 灰度 Sketch 图像

### 可用风格

| 风格名称 | 说明 | 效果 |
|----------|------|------|
| `contour_style` | 轮廓风格 (默认) | 清晰的边缘线条 |
| `anime_style` | 动漫风格 | 动漫画风线条 |
| `opensketch_style` | OpenSketch 风格 | 艺术手绘风格 |

### API 端点

#### 1. 转换图像 (Base64)

```http
POST /api/v1/convert
Content-Type: application/json
```

**请求参数**:

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `image_base64` | string | ✅ | - | Base64 编码的图像 |
| `style` | string | ❌ | "contour_style" | 风格名称 |
| `output_size` | int | ❌ | 256 | 输出尺寸 (64-1024) |

**请求示例**:

```json
{
  "image_base64": "iVBORw0KGgoAAAANSUhEUgAAA...",
  "style": "contour_style",
  "output_size": 256
}
```

**响应示例**:

```json
{
  "success": true,
  "style": "contour_style",
  "output_size": [256, 256],
  "image_base64": "iVBORw0KGgoAAAANSUhEUgAAA...",
  "error": null
}
```

#### 2. 上传文件转换

```http
POST /api/v1/convert/upload
Content-Type: multipart/form-data

file: (binary)
style: contour_style
output_size: 256
```

#### 3. 上传并直接返回图像

```http
POST /api/v1/convert/upload/raw
```

直接返回 PNG 图像文件（非 JSON）。

#### 4. 批量转换

```http
POST /api/v1/convert/batch
Content-Type: application/json

{
  "images_base64": ["base64_image1...", "base64_image2..."],
  "style": "contour_style",
  "output_size": 256
}
```

#### 5. 获取可用风格

```http
GET /api/v1/styles
```

### Python 示例

```python
import requests
import base64
from PIL import Image
import io

def convert_to_sketch(image_path, style="contour_style", output_size=256):
    # 读取并编码图像
    with open(image_path, "rb") as f:
        image_base64 = base64.b64encode(f.read()).decode()
    
    # 发送请求
    response = requests.post(
        "http://localhost:8002/api/v1/convert",
        json={
            "image_base64": image_base64,
            "style": style,
            "output_size": output_size
        }
    )
    return response.json()

# 使用示例
result = convert_to_sketch("photo.jpg", style="contour_style")

if result["success"]:
    # 解码并保存 sketch
    sketch_data = base64.b64decode(result["image_base64"])
    sketch = Image.open(io.BytesIO(sketch_data))
    sketch.save("sketch.png")
    print(f"转换成功，风格: {result['style']}")
```

### 文件上传示例

```python
import requests

def convert_with_upload(image_path, style="contour_style"):
    with open(image_path, "rb") as f:
        response = requests.post(
            "http://localhost:8002/api/v1/convert/upload",
            files={"file": f},
            data={"style": style, "output_size": 512}
        )
    return response.json()

# 直接获取图像文件
def convert_and_save(image_path, output_path, style="contour_style"):
    with open(image_path, "rb") as f:
        response = requests.post(
            "http://localhost:8002/api/v1/convert/upload/raw",
            files={"file": f},
            data={"style": style}
        )
    
    with open(output_path, "wb") as f:
        f.write(response.content)
```

---

## 完整流水线示例

### Python 完整示例

```python
"""
完整流水线: Text → Layout → Image → Sketch
"""

import requests
import base64
from PIL import Image
import io


class ArtistPipeline:
    """Artist-in-the-Loop 完整流水线"""
    
    def __init__(
        self,
        layoutgpt_url="http://localhost:8000",
        gligen_url="http://localhost:8001",
        i2s_url="http://localhost:8002"
    ):
        self.layoutgpt_url = layoutgpt_url
        self.gligen_url = gligen_url
        self.i2s_url = i2s_url
    
    def check_services(self):
        """检查所有服务状态"""
        services = {
            "LayoutGPT": f"{self.layoutgpt_url}/health",
            "GLIGEN": f"{self.gligen_url}/health",
            "I2S": f"{self.i2s_url}/health"
        }
        
        status = {}
        for name, url in services.items():
            try:
                resp = requests.get(url, timeout=5)
                status[name] = resp.json().get("status", "unknown")
            except:
                status[name] = "offline"
        
        return status
    
    def generate_layout(self, prompt, canvas_size=256):
        """Step 1: 文本 → 布局"""
        response = requests.post(
            f"{self.layoutgpt_url}/api/v1/generate",
            json={
                "prompt": prompt,
                "canvas_size": canvas_size,
                "setting": "counting",
                "num_examples": 8
            }
        )
        return response.json()
    
    def generate_image(self, prompt, objects, guidance_scale=7.5, steps=50):
        """Step 2: 布局 → 真实图像"""
        # 转换 LayoutGPT 格式到 GLIGEN 格式
        gligen_objects = []
        for obj in objects:
            bbox = obj["bbox"]
            gligen_objects.append({
                "phrase": obj["category"],
                "bbox": {
                    "x1": bbox["left"],
                    "y1": bbox["top"],
                    "x2": bbox["right"],
                    "y2": bbox["bottom"]
                }
            })
        
        response = requests.post(
            f"{self.gligen_url}/api/v1/generate",
            json={
                "prompt": prompt,
                "objects": gligen_objects,
                "guidance_scale": guidance_scale,
                "steps": steps
            }
        )
        return response.json()
    
    def convert_to_sketch(self, image_base64, style="contour_style", output_size=256):
        """Step 3: 真实图像 → Sketch"""
        response = requests.post(
            f"{self.i2s_url}/api/v1/convert",
            json={
                "image_base64": image_base64,
                "style": style,
                "output_size": output_size
            }
        )
        return response.json()
    
    def run_pipeline(
        self,
        prompt,
        sketch_style="contour_style",
        output_size=256,
        save_intermediate=False,
        output_dir="."
    ):
        """运行完整流水线"""
        print(f"🚀 开始处理: '{prompt}'")
        
        # Step 1: 生成布局
        print("  [1/3] 生成布局...")
        layout = self.generate_layout(prompt)
        if not layout.get("success"):
            return {"success": False, "error": f"Layout generation failed: {layout.get('error')}"}
        
        print(f"       生成了 {len(layout['objects'])} 个物体")
        
        # Step 2: 生成图像
        print("  [2/3] 生成图像...")
        image = self.generate_image(prompt, layout["objects"])
        if not image.get("success"):
            return {"success": False, "error": f"Image generation failed: {image.get('error')}"}
        
        print(f"       生成了 {image['num_images']} 张图像")
        
        # 保存中间图像
        if save_intermediate:
            img_data = base64.b64decode(image["images_base64"][0])
            img = Image.open(io.BytesIO(img_data))
            img.save(f"{output_dir}/intermediate_image.png")
            print(f"       保存中间图像: {output_dir}/intermediate_image.png")
        
        # Step 3: 转换为 Sketch
        print(f"  [3/3] 转换为 Sketch (风格: {sketch_style})...")
        sketch = self.convert_to_sketch(
            image["images_base64"][0],
            style=sketch_style,
            output_size=output_size
        )
        if not sketch.get("success"):
            return {"success": False, "error": f"Sketch conversion failed: {sketch.get('error')}"}
        
        print("✅ 流水线完成!")
        
        return {
            "success": True,
            "prompt": prompt,
            "layout": layout["objects"],
            "image_base64": image["images_base64"][0],
            "sketch_base64": sketch["image_base64"],
            "sketch_style": sketch_style
        }
    
    def save_result(self, result, output_path):
        """保存最终结果"""
        if not result.get("success"):
            print(f"❌ 错误: {result.get('error')}")
            return False
        
        sketch_data = base64.b64decode(result["sketch_base64"])
        sketch = Image.open(io.BytesIO(sketch_data))
        sketch.save(output_path)
        print(f"💾 保存到: {output_path}")
        return True


# 使用示例
if __name__ == "__main__":
    pipeline = ArtistPipeline()
    
    # 检查服务状态
    print("检查服务状态...")
    status = pipeline.check_services()
    for name, state in status.items():
        icon = "✅" if state == "healthy" else "❌"
        print(f"  {icon} {name}: {state}")
    
    # 运行流水线
    result = pipeline.run_pipeline(
        prompt="a cat sitting on a wooden table with a flower vase",
        sketch_style="contour_style",
        output_size=512,
        save_intermediate=True,
        output_dir="."
    )
    
    # 保存结果
    if result["success"]:
        pipeline.save_result(result, "final_sketch.png")
```

### cURL 示例

```bash
# Step 1: 生成布局
curl -X POST http://localhost:8000/api/v1/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "a cat on a table"}' \
  -o layout.json

# Step 2: 生成图像 (需要手动构造 objects)
curl -X POST http://localhost:8001/api/v1/generate \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "a cat on a table",
    "objects": [
      {"phrase": "cat", "bbox": {"x1": 0.3, "y1": 0.3, "x2": 0.6, "y2": 0.7}},
      {"phrase": "table", "bbox": {"x1": 0.1, "y1": 0.5, "x2": 0.9, "y2": 0.9}}
    ]
  }' \
  -o image.json

# Step 3: 转换为 Sketch
# 从 image.json 提取 images_base64[0]，然后：
curl -X POST http://localhost:8002/api/v1/convert \
  -H "Content-Type: application/json" \
  -d '{"image_base64": "...", "style": "contour_style"}' \
  -o sketch.json
```

---

## 注意事项

### 1. 资源要求

| 服务 | GPU 显存 | CPU 内存 | 磁盘空间 |
|------|----------|----------|----------|
| LayoutGPT | 4GB+ | 8GB+ | 1GB |
| GLIGEN | 8GB+ | 16GB+ | 7GB |
| I2S | 2GB+ | 4GB+ | 100MB |

### 2. 模型加载

- **GLIGEN**: 首次请求会加载约 6.7GB 的模型，需要 1-3 分钟
- **I2S**: 默认预加载所有风格模型，启动时需要约 30 秒
- **LayoutGPT**: 需要加载 CLIP 模型，首次启动约 1 分钟

### 3. API 限制

| 服务 | 参数限制 |
|------|----------|
| LayoutGPT | canvas_size: 64-1024, num_examples: 1-20 |
| GLIGEN | batch_size: 1-4, steps: 20-100, guidance_scale: 1-20 |
| I2S | output_size: 64-1024 |

### 4. 边界框格式

**LayoutGPT 输出格式**:
```json
{
  "left": 0.1,    // 左边界 (归一化 0-1)
  "top": 0.2,     // 上边界
  "right": 0.5,   // 右边界
  "bottom": 0.8   // 下边界
}
```

**GLIGEN 输入格式**:
```json
{
  "x1": 0.1,   // 左上角 x
  "y1": 0.2,   // 左上角 y
  "x2": 0.5,   // 右下角 x
  "y2": 0.8    // 右下角 y
}
```

### 5. 错误处理

所有服务返回统一的错误格式：

```json
{
  "success": false,
  "error": "错误描述",
  "detail": "详细信息"
}
```

HTTP 状态码：
- `200`: 成功
- `400`: 请求参数错误
- `500`: 服务器内部错误
- `503`: 服务未初始化

---

## 常见问题

### Q1: GLIGEN 首次请求为什么很慢？

A: GLIGEN 模型较大（6.7GB），默认采用懒加载策略。可以启动时使用 `--preload` 预加载：
```bash
bash run_gligen_api.sh --preload
```

### Q2: 如何切换 I2S 的默认风格？

A: 通过环境变量或命令行参数：
```bash
bash run_i2s_api.sh --style anime_style
# 或
I2S_DEFAULT_STYLE=anime_style python i2s_api.py
```

### Q3: LayoutGPT 生成的物体数量不对？

A: 尝试调整以下参数：
- 增加 `num_examples` (更多 ICL 示例)
- 切换 `setting` 为 "spatial"
- 调整 `temperature` (降低使结果更确定)

### Q4: 如何提高 GLIGEN 生成质量？

A: 调整以下参数：
- 增加 `steps` (更多推理步数，如 75-100)
- 调整 `guidance_scale` (7-10 通常效果好)
- 使用更详细的 `prompt` 和 `phrase`

### Q5: 服务如何在生产环境部署？

A: 使用生产模式启动，并配置多 worker：
```bash
# 生产模式
LAYOUTGPT_WORKERS=4 bash run_layout_api.sh --port 8000
GLIGEN_PRELOAD=true bash run_gligen_api.sh --port 8001
bash run_i2s_api.sh --port 8002
```

建议配合 Nginx 做反向代理和负载均衡。

---

## 文件结构

```
Artist-in-the-Loop Generator/
├── layoutGPT（T2L)/
│   ├── layout_api.py          # FastAPI 应用
│   ├── layout_service.py      # 核心服务
│   ├── api_models.py          # Pydantic 模型
│   ├── run_layout_api.sh      # 启动脚本
│   └── LAYOUT_API_README.md   # 服务文档
│
├── informative-drawings(I2S)/
│   ├── i2s_api.py             # FastAPI 应用
│   ├── i2s_service.py         # 核心服务
│   ├── run_i2s_api.sh         # 启动脚本
│   ├── I2S_API_README.md      # 服务文档
│   └── checkpoints/           # 模型权重
│       ├── contour_style/
│       ├── anime_style/
│       └── opensketch_style/
│
└── GLIGEN/
    ├── gligen_api.py          # FastAPI 应用
    ├── gligen_service.py      # 核心服务
    ├── run_gligen_api.sh      # 启动脚本
    ├── GLIGEN_API_README.md   # 服务文档
    └── gligen_checkpoints/    # 模型权重
        └── checkpoint_generation_text.pth
```

---

## 联系方式

如有问题，请查看各服务的 Swagger 文档：
- LayoutGPT: http://localhost:8000/docs
- GLIGEN: http://localhost:8001/docs
- I2S: http://localhost:8002/docs
