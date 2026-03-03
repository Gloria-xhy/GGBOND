
# 一、系统整体框架概述

本系统是一个：

> **Layout-aware, Agent-routed, Sketch-mediated Iterative T2I Editing Framework**

其目标是：

* 保证结构可控性
* 支持多轮可编辑
* 避免几何编辑中的姿态泄露与结构漂移
* 提供自动质量评估与闭环优化

系统整体分为三个阶段：

1. 初始结构生成阶段
2. 编辑策略路由与多路径编辑阶段
3. 多模态评估闭环阶段

采用LangGraph架构。

---

# 二、阶段一：结构约束的初始生成

## 1. 输入解析（Input Interpreter）

**复用 T2I-Copilot 的Intention Agent**

输入：

* 用户文本 prompt

功能：

* 语义解析
* 对 layout 相关信息进行抽取或补充
* 优化 prompt 以适配后续结构生成模块

输出：

* 标准化 prompt

---

## 2. Layout 生成（LayoutGPT）

**直接调用 LayoutGPT的Fast-API。**
**实 LayoutGPT 调用节点** - 新建 `nodes/layoutgpt.py`
   - 调用 `http://localhost:8000/api/v1/generate` 端点
   - 输入：优化后的 prompt，canvas_size=512
   - 输出：`objects` 列表（包含 category 和 bbox）
   - 参考 [SERVICES_DOCUMENTATION.md](Artist-in-the-Loop%20Generator/SERVICES_DOCUMENTATION.md#layoutgpt-服务) 的请求格式

**扩展前端 Layout Editor** - 修改 [layout_editor.html](Artist-in-the-Loop%20Generator/layout_editor.html)
   - 添加 "确认生成" 按钮，点击后将编辑后的 layout 发送到后端
   - 添加 WebSocket 连接逻辑，实时接收 LayoutGPT 生成的初始 layout
   - 转换 LayoutGPT 输出格式（left/top/right/bottom）到编辑器使用的 x/y/width/height 格式
   - 显示当前 prompt 和生成状态


模块作用：

* 根据文本生成结构化 layout（JSON 格式 bounding boxes）
* 进行 layout prompt 优化

输出：

* layout (bbox, category)

系统允许用户：

* 在前端界面直接修改 layout
* 调整 bbox 位置或尺寸

这一阶段确保：

> 生成前的结构控制显式化

---

## 3. 基于 Layout 的图像生成（GLIGEN）

**直接调用GLIGEN 的 Fast API**

输入：

* prompt（Input Interpreter Agent refined prompt）
* layout

输出：

* 初始 image

该阶段完成：

> 结构条件下的可控 T2I 生成

但仍可能存在：

* 姿态不精确
* 结构细节误差
* 局部几何不一致

---

# 三、阶段二：编辑触发与类型判别

生成初始 image 后，系统询问用户是否需要修改。

若否 → 任务结束
若是 → 进入编辑流程

---

## 4. 编辑 Agent（Model Selector）

使用：

> gpt-4o-mini 作为语义分类器

输入：

* 当前 image
* 用户修改指令
* 原始 layout

输出：

* 编辑类别判断
* 是否需要 sketch
* 修改区域推断

编辑类型分为：

### A. 局部编辑（无需 sketch）

如：

* 颜色变化
* 材质调整
* 局部风格修改

### B. 局部几何编辑（需要 sketch）

如：

* 改变姿态
* 改变物体形状
* 调整结构构型

### C. 全局编辑

如：

* 风格迁移
* 光照变化
* 整体氛围调整

该 routing 机制是系统的核心策略控制模块。

---

# 四、局部编辑路径（无需 sketch）

当判定为局部非几何编辑时：

系统执行以下步骤：

---

## 1. Mask 生成

根据用户修改内容：

* 自动生成 mask（基于 bbox / 坐标 / 模糊区域）
* blur 区域增强局部平滑

流程逻辑包括：

* 通过用户交互生成 mask
* 推断 bbox 坐标
* 生成 mask 区域
* 计算参考图像区域

---

## 2. 局部编辑（PowerPaint）

输入：

* 原始 prompt
* 用户修改 prompt
* 原始 image
* mask

输出：

* 修改后的 image

特点：

* 仅修改目标区域
* 保持未编辑区域稳定

---

# 五、Sketch 介导的几何编辑路径

当判定为几何修改时，系统进入：

> Sketch-mediated Geometry Re-grounding Pipeline

---

## 1. 结构草图生成（Informative Drawings）

输入：

* 当前 image

输出：

* sketch（结构线稿）

目的：

* 提取显式几何结构
* 去除原始 latent 中的姿态残留
* 提供强空间约束信号

理论意义：

Sketch 作为一种“中间几何表示”，能够：

* 强化结构约束
* 降低 cross-attention 歧义
* 避免 Pose Leakage
* 减少 Structural Drift

---

## 2. 双阶段 FLUX-2-dev 编辑

第一阶段：

* 使用 sketch + 原图 + 修改 prompt
* 进行结构重构，生成修改后的sketch

第二阶段：

* 再次 refine 细节
* 保持纹理一致性

    输入包括：

    * 原始 prompt
    * 用户修改 prompt（修改意见）
    * 原始图像
    * 修改后的 sketch

    输出：

    * 修改后的 image

    该双阶段设计增强：

    * 几何一致性
    * 细节恢复能力

---

# 六、全局编辑路径

当修改为全局风格变化时：

* 直接调用 FLUX-2-dev
* 不使用 mask
* 不使用 sketch

特点：

* 保持结构
* 调整整体视觉表现

---

# 七、第三阶段——多模态评估与闭环优化

所有修改结果均进入：

> Multi-modal Evaluator Agent（基于 GPT-4o-mini）

**复用T2I-Copilot的Evaluator Agent**

评估内容包括：

* 修改目标是否满足
* 结构一致性是否保持
* 未编辑区域是否被污染
* 是否达到设定阈值

若不满足：

* 返回编辑阶段
* 根据反馈再次优化

若满足：

* 输出最终图像

这一部分构成：

> 自动质量控制闭环

---
