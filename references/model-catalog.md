# Monica 模型清单与分档参考

> 判定原则：**以客户端模型右下角的橙色数字角标为准**——有数字 = 扣积分；无数字 = 免积分。下表"推断档位"结合官方套餐与模型定位给出，仅作初步参考；每次选型前点开模型核实一次角标。模型版本会持续更新，旧版本不优先使用。

## 目录
- [Claude 家族](#claude-家族anthropic)
- [GPT 家族](#gpt-家族openai)
- [Gemini 家族](#gemini-家族google)
- [国产 / 其他家族](#国产--其他家族)
- [选型速查](#选型速查)

## Claude 家族（Anthropic）

| 模型 | 推断档位 | 特点与对口场景 |
|---|---|---|
| Claude Haiku 5.5 | 免积分·普通 | 轻量快速，日常推理、提纲、改写、审稿挑错、中文写作的默认主力 |
| Claude Sonnet 5.5 | 扣积分·高级 | 推理与文笔均衡；复杂论证、高质量初稿 |
| Claude Opus 5.5 | 扣积分·旗舰 | Claude 最强推理；高难度论证、开题级思辨 |
| Claude Sonnet 4.6 | 扣积分·上代 | 兼容需要时再用，优先更新版本 |
| Claude Opus 4.6 | 扣积分·上代 | 同上 |
| Claude Sonnet 4.5 | 扣积分·上代 | 同上 |

## GPT 家族（OpenAI）

| 模型 | 推断档位 | 特点与对口场景 |
|---|---|---|
| GPT-6 Luna | 免积分·普通 | GPT 轻量档；结构化清单、表格、规范文案 |
| GPT-6 Sol | 扣积分·高级 | GPT-6 标准档 |
| GPT-6 Astra | 扣积分·高级 | GPT-6 另一版本 |
| GPT-6.1 Terra | 扣积分·高级 | 6.1 系列 |
| GPT-6.1 Sol | 扣积分·高级 | 6.1 标准档 |
| GPT-6.2 Sol | 扣积分·高级 | 6.2 系列；代码、结构化方案 |
| GPT-6.2 Astra | 扣积分·高级 | 6.2 系列 |
| GPT-5.5 | 扣积分·上代 | 兼容需要时再用 |
| GPT-4o | 扣积分·上代 | 同上 |
| GPT-4 | 扣积分·旧版 | 仅兼容场景 |

## Gemini 家族（Google）

| 模型 | 推断档位 | 特点与对口场景 |
|---|---|---|
| Gemini 3.5 Flash-Lite | 免积分·普通 | 轻量长上下文；长文档快速总结、多材料归并 |
| Gemini 3.1 Flash-Lite | 免积分·普通 | 轻量档 |
| Gemini 3 Flash | 普通/轻量 | 中端快速任务 |
| Gemini 3.8 Flash | 扣积分·高级 | 高级轻量 |
| Gemini 3.1 Pro | 扣积分·上代 Pro | 兼容需要时再用 |
| Gemini 4 Neon | 扣积分·旗舰 | 4 代旗舰；超长上下文、多模态材料综合 |
| Gemini 4 Hydrogen | 扣积分·高级 | 4 代系列 |
| Gemini 4 Carbon | 扣积分·高级 | 4 代系列 |
| Gemini 4 Argon | 扣积分·高级 | 4 代系列 |

## 国产 / 其他家族

| 模型 | 推断档位 | 特点与对口场景 |
|---|---|---|
| DeepSeek-V4.1-Flash | 免积分·普通 | 轻量快速；中文长文本、国产语境 |
| GLM 5.3 Flash | 免积分·普通 | 智谱轻量档 |
| GLM-5.3 | 扣积分·高级 | 智谱标准档 |
| Qwen3.8-Max | 扣积分·旗舰 | 通义旗舰；国产中文深度任务 |
| Qwen3.8 Flash | 免积分·普通 | 通义轻量档 |
| Kimi K3.1 Pro | 扣积分·高级 | 大篇幅中文文献、长文档细读 |
| Kimi K3 | 普通/轻量 | 长文本轻量任务 |
| Grok 4.7 | 扣积分·高级 | 马斯克系通用对话 |
| Grok Code Fast 1 | 扣积分·代码向 | 代码生成 |
| Google Nano Banana 2 | 图像专用 | 画图模型，不参与对话选型 |

## 选型速查

| 任务类型 | 免积分首选 | 免积分备选 | 深度不够时升级方向 |
|---|---|---|---|
| 推理判断 / 写作 / 审稿挑错 | Claude Haiku 5.5 | GPT-6 Luna | Claude Sonnet 5.5 → Opus 5.5 |
| 长文档总结 / 多材料归并 | Gemini 3.5 Flash-Lite | Gemini 3.1 Flash-Lite | Gemini 4 Neon |
| 结构化清单 / 表格 / 规范文案 | GPT-6 Luna | Qwen3.8 Flash | GPT-6.2 系列 |
| 中文长文本 / 国产语境 | DeepSeek-V4.1-Flash | GLM 5.3 Flash、Qwen3.8 Flash | Qwen3.8-Max、Kimi K3.1 Pro |
| 代码 / 结构化方案 | — | — | GPT-6.2 系列、Grok Code Fast 1 |
