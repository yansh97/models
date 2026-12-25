# 模型规格与 API 价格目录

[catalog.json](./catalog.json) 按模型 ID 收录语言模型和图像生成模型的规格与官方 API 单价，可用于比较模型和估算请求费用。字段定义见 [catalog.schema.json](./catalog.schema.json)。

在仓库根目录运行以下命令，查看 DeepSeek Flash 的记录。

```sh
jq '.models["deepseek-flash"]' catalog.json
```

## 收录范围与来源

按厂商和模型类别查找候选模型，不设起始版本。即使系列名称或模型 ID 前缀发生变化，同类模型仍在核验范围内。

| 厂商 | 模型类别 | 官方定价页 |
| --- | --- | --- |
| Anthropic | Claude 通用语言模型 | [Claude Pricing](https://platform.claude.com/docs/en/about-claude/pricing) |
| OpenAI | GPT 旗舰语言模型、GPT Image 图像生成模型（含 All models 中的同类模型） | [Flagship models](https://developers.openai.com/api/docs/pricing#text-tokens)、[Image generation models](https://developers.openai.com/api/docs/pricing#image-generation) |
| Google | Gemini 通用语言模型 | [Gemini Pricing](https://aistudio.google.com/docs/pricing) |
| DeepSeek | 通用语言模型 | [DeepSeek 模型与价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) |
| Moonshot | Kimi 通用语言模型 | [Kimi 模型定价](https://platform.kimi.com/docs/pricing/chat#模型定价) |
| 智谱 | GLM 旗舰模型和文本模型 | [智谱开放平台定价](https://docs.bigmodel.cn/cn/guide/start/pricing) |
| MiniMax | 国内站「语言模型」下的官方通用模型，排除 Internal | [MiniMax 定价概览](https://platform.minimax.cn/docs/pricing/overview) |

### 收录原则

- **收录条件。** 模型须有官方定价页或开发文档可供核实。排除面向特定行业或用途的专用模型及其变体，如 Legal、Law 和 Cyber。
- **规格档。** 按模型能力和规格区分档位，每档单独收录。推理强度、图像质量等请求参数不另设条目。
- **服务变体。** 同一模型的不同版本若仅在推理速度、服务优先级或价格上有差异，即使各有独立的 API ID，也只收录基础版。
- **版本替换。** 同一系列的各规格档独立更新，每档只保留最新版。命名方式变化时，依据官方说明判断新旧模型的对应关系。

## 字段说明

`models` 以模型 ID 为键。每条记录包含以下六个必填字段。

| 字段 | 含义 |
| --- | --- |
| `id` | 与键相同的模型 ID，字母一律小写。 |
| `label` | 官方展示名称，保留品牌大小写，将连字符 `-` 换成空格。 |
| `window` | 上下文窗口的近似 Token 数。纯图像生成模型或窗口未知时填 `null`。 |
| `modalities` | 支持的输入模态，如 `text`、`image`、`audio`、`video` 和 `pdf`。 |
| `efforts` | 文本模型的推理强度或图像生成模型的图像质量。用非空数组列出可调档位，排除 `auto` 等自动选项。档位固定或不适用时填 `null`。 |
| `price` | 包含计价币种 `currency`（`USD` 或 `CNY`）、标准档 `standard` 和可选的扩展档 `extended`。 |

上下文窗口和扩展档阈值按 K 或 M 取近似值，再按十进制换算成整数。例如，1,048,576 个 Token 的窗口按 1M 记为 `1000000`。

## 计价规则

### 单价选取

- OpenAI 采用 Standard 档，Google 采用 Paid Tier 的 Standard 档。
- 采用核验时已生效的官方单价，包括活动价和限时免费。排除优惠券、充值返利、特定订阅套餐、批处理（Batch）折扣和预留吞吐量价格。
- 同一档位、模态和计费项存在分时定价时，取最高单价。

### 单价与单位

每个价格档包含普通输入 `input`、输出 `output`、缓存读取 `cache_read` 和缓存写入 `cache_write`。每个 Token 的单价用非负整数表示，单位为计价币种的十亿分之一。官方每百万 Token 的单价乘以 1000 即为目录单价。

| 写法 | 含义 |
| --- | --- |
| `{"_": 2500}` | 统一单价，每百万 Token 2.5 个货币单位。 |
| `{"text": 5000, "image": 8000}` | 按模态定价，不能与 `_` 混用。此例为 `gpt-image-2.6-flare` 的普通输入单价。 |
| `{}` | 该项不适用或不单独计费。 |
| `{"_": 0}` | 官方明确免费。按模态定价时，仅将明确免费的模态记为 `0`。 |

### 缓存计价

只收录 API 自动管理的隐式缓存。显式缓存费用不计入估算。模型仅支持显式缓存时，`cache_read` 和 `cache_write` 均填 `{}`。

`cache_write` 记录写入 Token 的完整单价。按缓存有效期定价时取最低单价。例如，普通输入每百万 Token 4 美元，写入按 1.25 倍计费，则每百万写入 Token 为 5 美元，记为 `{"_": 5000}`。

官方明确写入与普通输入同价时，填普通输入单价。写入费用已包含在普通输入中且不单独计费时，填 `{}`，相关 Token 计入普通输入。

## 费用估算

1. **拆分输入。** 如果 API 返回的输入总量包含缓存用量，扣除已归入缓存读取和写入的 Token，得到普通输入量。每个输入 Token 只计费一次。
2. **选择价格档位。** 默认使用 `price.standard`。若设有扩展档，且输入总量达到或超过 `price.extended.threshold`，则整笔请求（含输出）按 `price.extended.tier` 计费。输入总量包括普通输入、缓存读取和缓存写入。
3. **计算费用。** 按计费项和模态分别计算 Token 数与目录单价的乘积，求和后除以 `10⁹`，币种由 `price.currency` 指定。

**阈值边界。** 若官方规定输入量须超过 272K 才启用扩展档，目录仍按 `272000` 记录阈值。输入量恰好为 272K 时，目录估算与实际账单可能不同。

例如，`gpt-6.3-astra` 读取 270000 个缓存 Token，另有 5000 个普通输入 Token，合计 275000，超过 272K 阈值。生成 1000 个输出 Token 时，按扩展档估算的费用为 `(270000 × 800 + 5000 × 16000 + 1000 × 60000) / 10⁹ = 0.356` 美元。
