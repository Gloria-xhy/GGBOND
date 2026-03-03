## T2I-Copilot 精读与代码实现要点

以下为基于代码与论文的精读总结，聚焦三大 agent（工作流节点）的设计原理、实现细节与 LLM 决策链路。

**主要文件位置**
- 代码主流程：[ReferencePaper/T2I-Copilot-master/main.py](ReferencePaper/T2I-Copilot-master/main.py)
- Prompt 模板：[ReferencePaper/T2I-Copilot-master/prompts/system_prompts.py](ReferencePaper/T2I-Copilot-master/prompts/system_prompts.py)
- 辅助函数：[ReferencePaper/T2I-Copilot-master/utils.py](ReferencePaper/T2I-Copilot-master/utils.py)
- 项目说明：[ReferencePaper/T2I-Copilot-master/README.md](ReferencePaper/T2I-Copilot-master/README.md)

---

## 概览
T2I-Copilot 采用 training-free 的多 agent 协作流程（以三个 workflow 节点实现）：
- 意图分析（Intention Agent）
- 模型选择（Model Selection Agent）
- 生成后评估（Evaluation Agent）

这些 agent 通过共享 `config`、结构化 JSON 与 LLM 调用序列协作，工作流由 `StateGraph` 管理（`intention → model_selection → evaluation`）。

---

## 1. Intention Agent（意图分析）
- 设计目的：把自然语言 prompt 转为结构化的意图描述，抽取主对象、模糊项、参考图与可自动填充的细节，从而减少下游误差与歧义。
- 核心实现：类 `IntentionAnalyzer`（位于 `main.py`）负责 `analyze_prompt`、`retrieve_questions`、`refine_prompt_with_analysis`。
- LLM 调用：使用 `llm_json.invoke`（tracked as `intention_analysis`）并以 `make_intention_analysis_prompt()` 作为 system prompt，期望 LLM 返回 JSON（`identified_elements`、`ambiguous_elements`）。
- 交互策略：依据 `creativity_level`（LOW/MEDIUM/HIGH）决定是否在人机环节向用户提问或自动完成（HIGH 返回 AUTOCOMPLETE）。
- 输出：结构化分析 JSON 写入 `config.prompt_understanding.prompt_analysis` 与后续 `refined_prompt`。

实现注意点：需对 LLM 返回做 robust parsing（代码在解析失败时保留原始文本并有 fallback 日志）。

---

## 2. Model Selection Agent（模型选择）
- 设计目的：将解析后的意图映射为具体执行计划：选择工具（`Flux.1-dev` 或 `PowerPaint`）、生成模型专用 prompt、任务类型与 bbox/mask 信息。
- 核心实现：类 `ModelSelector`（位于 `main.py`），通过 `_create_system_prompt` 构造包含“best cases + 多个示例 JSON”的长 system prompt，使用 `llm_json.invoke`（`model_selection`）让 LLM 输出决策 JSON。
- 选型原则（编码于 prompt）：
  - `Flux.1-dev`：适用于全图生成、氛围/光效/纹理增强与重排（non-local 改动）。
  - `PowerPaint`：适用于高质量局部 inpainting（object-removal、text-guided add/replace、复杂纹理替换），需要 mask/bbox。
- 输出字段：`selected_model`, `generating_prompt`, `task_type`, `bbox_coordinates`, `unwanted_object`, `reasoning`, `confidence_score`。
- 回退：若 LLM 返回不可解析 JSON，系统会 fallback 为 `Flux.1-dev`（confidence 0.5）。

实现注意点：模型选择并非硬编码分支，而是 prompt-driven 的 few-shot 决策，依赖 LLM 对示例与规则的遵循性。

---

## 3. Evaluation Agent（评估）
- 设计目的：用 LLM 对生成结果进行美学与文本-图像对齐评估，给出细分评分和改进建议，从而形成闭环再生（regeneration）。
- 核心实现：函数 `evaluation_node`（位于 `main.py`），把生成图像以 base64 附带 `make_gen_image_judge_prompt()` 中的评估指令发送给 `llm_json.invoke`（`evaluation`）。
- 输出：JSON 包含 `aesthetic_score`、`alignment_score`、`missing_elements`、`improvement_suggestions`、`overall_score`。
- 策略：若 `overall_score` < `QUALITY_THRESHOLD`（代码中默认 8.0），触发再生逻辑（最多 `MAX_REGENERATION_ATTEMPTS` 次）或向用户请求反馈（人机模式）。

实现注意点：评价使用 LLM（文本+图像输入），可快速生成可操作的改进建议，但同样受 LLM 输出稳定性影响。

---

## LLM 决策调用链路（简化）
1. 初始化：`initialize_llms(...)` 创建 `llm`（常规）与 `llm_json`（期望 JSON 输出）。
2. 意图分析：`IntentionAnalyzer.analyze_prompt` → `llm_json.invoke`（`intention_analysis`）。
3. Prompt 精化：`refine_prompt_with_analysis` → `llm_json.invoke`（`refine_prompt`）。
4. 模型选择：`ModelSelector.select_model` → `llm_json.invoke`（`model_selection`）。
5. mask/bbox 子流程：可能调用 `referring_expression_segmentation`（SAM），或 `get_bbox_from_gpt`（使用 `llm.invoke`）产生 bbox，然后生成 mask。 
6. 执行模型：调用 `generate_with_flux` 或 `generate_with_powerpaint`（`execute_model` 负责调度與计时）。
7. 评估：`evaluation_node` → `llm_json.invoke`（`evaluation`），据 score 决定是否再生。

所有关键 LLM 调用由 `track_llm_call` 封装（记录延迟与 token 用量）。

---

## 工程与可扩展性注意点
- 系统依赖 prompt engineering：大量规则与示例写在 system prompt 中，易于迭代但依赖 LLM 稳定性。
- Mask 生成有多条备选路径（用户、SAM、bbox→mask），提高鲁棒性；bbox 来自 LLM 时，代码对坐标做边界与顺序校验。
- `llm_json` 强制结构化输出是减少解析错误的关键，但仍需强健的解析与 fallback。

---

## 推荐的后续工作（可选）
- 生成一张流程顺序图（Mermaid）以可视化调用链。
- 用仓库中某个 benchmark prompt 做一次逐步 trace（打印各阶段发送给 LLM 的完整 prompt 与 LLM 返回示例）。

---

（如需英文版或更详细的 trace，请回复）
