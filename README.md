# 模型规格与 API 价格目录

本仓库按模型 ID 整理语言模型和图像生成模型的公开规格与官方 API 单价，可用于比较上下文窗口、输入模态和可调档位，也可按 Token 用量估算请求费用。数据见 [catalog.json](./catalog.json)，字段定义见 [catalog.schema.json](./catalog.schema.json)。

在仓库根目录运行以下 `jq` 命令即可查看 DeepSeek Flash 的规格和价格。

```sh
jq '.models["deepseek-flash"]' catalog.json
```

## 模型字段

`models` 是以模型 ID 为键的对象。每条记录包含以下六个必填字段。

| 字段 | 含义 |
| --- | --- |
| `id` | 模型 ID 必须与 `models` 中的键相同，字母一律小写。 |
| `label` | 采用官方展示名称，须保留品牌名称的大小写，并将连字符 `-` 换成空格。 |
| `window` | 目录按 K 或 M 记录上下文窗口的近似 Token 数，再按十进制换成正整数。例如，按二进制换算的 1,048,576 约为 1.05M，目录按 1M 记为 `1000000`。纯图像生成模型和上下文窗口未知的模型均填 `null`。 |
| `modalities` | 供应商支持的输入模态，例如 `text`、`image`、`audio`、`video` 和 `pdf`。 |
| `efforts` | 文本模型的推理强度或图像生成模型的图像质量。须用非空数组列出供应商支持的可调档位。使用 `auto` 等自动选项时，服务会自行选档，因此数组不列这些选项。档位固定或不适用时填 `null`。 |
| `price` | 价格包括计价币种 `currency`（`USD` 或 `CNY`）和标准档 `standard`，也可以包括长上下文扩展档 `extended`。省略 `extended` 或填 `null` 时，所有请求都按标准档估算。 |

## 价格与费用估算

### 单价

每个价格档位都包含普通输入 `input`、输出 `output`、缓存读取 `cache_read` 和缓存写入 `cache_write`。每个 Token 的单价用非负整数表示，单位为计价币种的十亿分之一。将官方每百万 Token 的标价乘以 1000，就得到目录单价。例如，每百万 Token 2.5 美元记为 `2500`。

| 计费项写法 | 含义 |
| --- | --- |
| `{"_": 2500}` | 该项按统一单价计费。 |
| `{"text": 5000, "image": 8000}` | 该项按模态定价，估算时须使用对应输入或输出模态的单价。此例为 `gpt-image-2.6-flare` 的普通输入单价。 |
| `{}` | 该计费项不适用。例如，模型仅支持显式缓存写入时，`cache_write` 为 `{}`。 |
| `{"_": 0}` | 供应商明确标为免费。按模态定价时，只将供应商明确标为免费的模态记为 `0`。 |

供应商可能按请求时段为同一档位、模态和计费项报出多个单价。这时目录取各时段中的**最高单价**。隐式缓存由 API 自动管理，目录只收录这种缓存的读写价格。如果供应商按缓存有效期为写入定价，目录就取各有效期中的**最低单价**。

### 单次请求的费用估算

1. **请求默认使用标准档 `price.standard`。** 如果模型设有扩展档，就先把普通输入、缓存读取和缓存写入的 Token 数相加。输入总量达到或超过 `price.extended.threshold` 时，整笔请求（含输出）就按 `price.extended.tier` 估算。目录按 K 或 M 记录近似阈值，再按十进制换成整数。例如，官方规定超过 272K 才使用扩展档时，目录仍将阈值记为 `272000`，因此恰好 272K 的请求也会按扩展档估算。
2. **请求费用按计费项和模态分别计算。** 将各项的 Token 数乘以各自的目录单价，再把乘积相加并除以 `10⁹`。结果以 `price.currency` 指定的币种表示。如果 API 返回的输入总量已经包含缓存用量，就须先从总量中扣除缓存用量再计算普通输入费用，否则缓存用量会被重复计入估算。

例如，一次 `gpt-6.2-astra` 请求读取了 270000 个缓存 Token，另有 5000 个普通输入 Token。两项合计 275000 个输入 Token，超过了 272K 的阈值，所以整笔请求按扩展档估算。如果请求生成 1000 个输出 Token，估算费用就是 `(270000 × 800 + 5000 × 16000 + 1000 × 60000) / 10⁹ = 0.356` 美元。

## 收录范围与来源

目录只收录能从供应商官方定价页或开发文档核实的模型。除非下表另有说明，目录不收录面向特定行业或用途的专用模型及其变体，例如 Legal、Law 和 Cyber。

目录在同一产品线内按供应商命名的规格档各保留一个最新版，即使旧版仍可调用。例如，GPT 按 Astra、Sol、Terra 和 Luna 分档，所以新版 Sol 只替换旧版 Sol。

| 系列 | 起始版本（含） | 收录范围 | 官方定价页 |
| --- | --- | --- | --- |
| Claude（Anthropic） | 5.2 | Fable、Opus、Sonnet、Haiku | [Claude Pricing](https://platform.claude.com/docs/en/about-claude/pricing) |
| GPT（OpenAI） | 6 | Flagship models 的 Standard 档，含 All models 中的型号 | [Flagship models](https://developers.openai.com/api/docs/pricing#text-tokens) |
| GPT Image（OpenAI） | 2.6 | Image generation models 的 Standard 档，含 All models 中的型号 | [Image generation models](https://developers.openai.com/api/docs/pricing#image-generation) |
| Gemini（Google） | 4 | Paid Tier 的 Standard 档 | [Gemini Pricing](https://aistudio.google.com/docs/pricing) |
| DeepSeek | 不限 | 通用型号 | [DeepSeek 模型与价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) |
| Kimi（Moonshot） | K3.1 | 通用型号 | [Kimi 模型定价](https://platform.kimi.com/docs/pricing/chat#模型定价) |
| GLM（智谱） | 5.3 | 旗舰模型和文本模型 | [智谱开放平台定价](https://docs.bigmodel.cn/cn/guide/start/pricing) |

- **加速或优先服务只有在供应商将其命名为独立模型时才会被收录**，例如 `kimi-k3.1-pro-highspeed`。同一型号的服务层级或配置不另设条目。
- **目录采用核验时生效的官方公开单价**，包括活动价和限时免费。优惠券、充值返利、特定订阅套餐、批处理（Batch）折扣和预留吞吐量价格均不计入目录单价。
