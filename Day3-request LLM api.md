---
AIGC:
    Label: "1"
    ContentProducer: 001191110102MACQD9K64018705
    ProduceID: 7625947169182335247-data_volume/files/所有对话/主对话/Python5天速成/发布文章/Day3-10行代码接入AI大模型.md
    ReservedCode1: ""
    ContentPropagator: 001191110102MACQD9K64028705
    PropagateID: 2056527926014187#1784096211204
    ReservedCode2: ""
---
# PHP 程序员的 Python 5 天速成指南 | Day 3：10 行代码接入 AI 大模型

> 写给有 3-5 年+ PHP 经验、想快速上手 Python 的程序员。不教基础编程概念，只讲 PHP 到 Python 的关键差异和避坑指南。

💪 **欢迎回到 Day 3！** 今天是最有意思的一天——学完你就能用 Python 调用大模型 API，让 AI 帮你干活。这是 Python 在 AI 时代最核心的能力。

---

## 系列回顾

Day 1 搞定了环境搭建和基础语法，Day 2 学会了 HTTP 请求和 JSON 处理。今天把这些串起来——用 Python 接入 AI 大模型。

---

## 一、环境准备（10 分钟）

### 1.1 安装 SDK

大模型厂商都提供了 SDK，最通用的是 OpenAI 兼容格式——国内多家大模型都支持这个接口标准。

```bash
# 通用（DeepSeek、通义千问等都兼容）
pip install openai
```

### 1.2 获取 API Key

| 平台 | 地址 | 特点 |
|------|------|------|
| DeepSeek | https://platform.deepseek.com | 便宜，中文能力强 |
| 通义千问 | https://dashscope.console.aliyun.com | 阿里系，有免费额度 |
| 智谱AI | https://open.bigmodel.cn | 有免费额度，中文好 |
| OpenAI | https://platform.openai.com | 需要翻墙+外币卡 |

**新手建议先用 DeepSeek 或通义千问**，注册简单、充值方便、不用翻墙。

> 准备好了？我们开始。

---

## 二、第一个 AI 程序：Hello AI

### 2.1 用 DeepSeek 发一条消息

```python
from openai import OpenAI

# 初始化客户端
client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

# 发送请求
response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {
            "role": "user",
            "content": "你好，请用一句话介绍你自己"
        }
    ]
)

# 获取回复内容
print(response.choices[0].message.content)
```

**PHP 对照：** PHP 里接入大模型，通常用 curl 手动拼 URL、Header、Body，再 json_encode 构造请求体，最后 json_decode 解析响应。Python 把这些封装成了三行核心代码：创建客户端 → 发消息 → 拿结果。

### 2.2 切换到通义千问

通义千问也兼容 OpenAI 接口格式，只需要改两个参数：

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的API密钥",
    # 改 base_url 指向通义千问
    base_url=(
        "https://dashscope.aliyuncs.com"
        "/compatible-mode/v1"
    )
)

response = client.chat.completions.create(
    # 改模型名
    model="qwen-plus",
    messages=[
        {
            "role": "user",
            "content": "推荐3款夏季女士假发"
        }
    ]
)

print(response.choices[0].message.content)
```

> 🎉 恭喜！第一句 AI 回复已经拿到了。代码不到 15 行，接下来我们看看怎么让它更好用。

---

## 三、三种角色：system、user、assistant

大模型的每次对话都涉及三种角色：

| 角色 | 作用 | 通俗理解 |
|------|------|---------|
| system | 设定 AI 的人设和规则 | 岗位职责说明 |
| user | 用户说的话 | 客户提问 |
| assistant | AI 的回复 | 员工回答 |

### 3.1 让 AI 当假发顾问

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {
            "role": "system",
            "content": (
                "你是一位专业的假发顾问，"
                "擅长根据客户的脸型、肤色、场合"
                "推荐合适的假发款式。"
                "回答要简洁实用，"
                "每次推荐不超过3款。"
            )
        },
        {
            "role": "user",
            "content": (
                "我是圆脸，皮肤偏白，"
                "下周要参加闺蜜婚礼，"
                "推荐什么假发？"
            )
        }
    ]
)

print(response.choices[0].message.content)
```

> 💡 **语法说明：相邻字符串自动拼接**
> 你可能注意到 `"content"` 的值用了这种写法：
> ```python
> "content": (
>     "你是一位专业的假发顾问，"
>     "擅长根据客户的脸型、肤色、场合"
>     "推荐合适的假发款式。"
> )
> ```
> 这是 Python 的**隐式字符串拼接**——圆括号内，多个字符串字面量紧挨着写（中间没有逗号），Python 会自动把它们拼成一个完整的字符串。效果等价于：
> ```python
> "content": "你是一位专业的假发顾问，擅长根据客户的脸型、肤色、场合推荐合适的假发款式。"
> ```
> 这种写法的好处是：长字符串可以拆成多行，方便阅读和维护，不用写 `+` 号。PHP 里没有这个语法，PHP 要用 `.` 拼接或者 heredoc。

Python 里 messages 就是一个列表，每个元素是字典，结构清晰，PHP 里用关联数组也是类似的思路。

---

## 四、多轮对话：让 AI 记住上下文

### 4.1 核心原理

大模型本身**没有记忆**。每次请求都要把完整的对话历史传进去，它才能"记住"之前聊了什么。

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

# 用一个列表保存对话历史
history = [
    {
        "role": "system",
        "content": "你是假发店的AI导购员"
    }
]

# ===== 第一轮对话 =====
history.append({
    "role": "user",
    "content": "我想买一顶假发"
})

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=history
)

# 把 AI 的回复也加到历史中
reply = response.choices[0].message.content
history.append({
    "role": "assistant",
    "content": reply
})

print("AI:", reply)
print("---")

# ===== 第二轮对话 =====
# AI 会根据 history 里的上下文理解
history.append({
    "role": "user",
    "content": "预算在500以内"
})

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=history
)

reply = response.choices[0].message.content
history.append({
    "role": "assistant",
    "content": reply
})

print("AI:", reply)
```

### 4.2 封装成可复用函数

每次都要写一堆重复代码？封装一下：

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

def chat(user_msg, history):
    """发送消息并返回 AI 回复"""
    history.append({
        "role": "user",
        "content": user_msg
    })

    response = client.chat.completions.create(
        model="deepseek-chat",
        messages=history
    )

    reply = response.choices[0].message.content
    history.append({
        "role": "assistant",
        "content": reply
    })
    return reply

# 使用
history = [
    {"role": "system", "content": "你是假发店AI导购"}
]

print(chat("推荐几款假发", history))
print("---")
# AI 记得之前的对话上下文
print(chat("500以内的呢", history))
```

> 这个 `chat()` 函数只有十几行，但已经是一个完整的对话引擎了。后面的实战练习都会用到它。

---

## 五、结构化输出：让 AI 返回 JSON

实际开发中，经常需要 AI 返回结构化数据，方便程序处理。

### 5.1 在 prompt 里要求返回 JSON

```python
from openai import OpenAI
import json

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {
            "role": "system",
            "content": (
                "你是假发产品数据结构化专家。"
                "请严格以 JSON 格式返回，"
                "不要包含任何其他文字。"
            )
        },
        {
            "role": "user",
            "content": (
                "列出3款夏季女士假发，"
                "每款包含 name、price、"
                "length、material 字段"
            )
        }
    ]
)

# 获取 AI 返回的 JSON 字符串
text = response.choices[0].message.content
print("AI 返回的原始内容：")
print(text)

# 解析为 Python 字典
products = json.loads(text)

# 现在可以当普通数据用了
for p in products:
    print(f"{p['name']} - ¥{p['price']}")
```

### 5.2 JSON mode（更可靠）

有些模型支持 `response_format` 参数，强制返回合法 JSON：

```python
response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {
            "role": "system",
            "content": "以 JSON 格式返回假发产品数据"
        },
        {
            "role": "user",
            "content": (
                "列出3款假发，"
                "包含 name、price、length 字段"
            )
        }
    ],
    # 强制返回 JSON 格式
    response_format={"type": "json_object"}
)
```

> 💡 **小技巧**：如果 AI 返回的 JSON 偶尔带有 ` ```json ` 标记，可以先清洗再解析：

```python
text = response.choices[0].message.content

# 去掉可能的 markdown 标记
text = text.strip()
if text.startswith("```json"):
    text = text[7:]
if text.startswith("```"):
    text = text[3:]
if text.endswith("```"):
    text = text[:-3]

products = json.loads(text.strip())
```

---

## 六、流式输出：打字机效果

ChatGPT 那种一个字一个字蹦出来的效果，Python 实现起来很直观。

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

# 关键参数：stream=True
stream = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {
            "role": "user",
            "content": "写一段假发产品描述"
        }
    ],
    stream=True
)

# 逐块读取，逐块打印
for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        # end="" 不换行，flush 立即输出
        print(content, end="", flush=True)

print()
# 最后打个换行
```

**PHP 对照：** PHP 里做流式输出要用 curl 的 `CURLOPT_WRITEFUNCTION` 回调函数来处理。Python 用 for 循环逐块遍历，写法更直观。

> 如果你之前看过通义千问的流式示例代码，可能会注意到它还有 `reasoning_content`（思考过程）的处理——那是深度思考模型特有的双通道输出，普通模型用上面的写法就够了。

---

## 七、实战练习

### 练习 1：假发产品描述生成器

输入产品基本信息，自动生成电商文案。

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

def generate_description(
    name, length, material, price
):
    """生成产品描述文案"""
    response = client.chat.completions.create(
        model="deepseek-chat",
        messages=[
            {
                "role": "system",
                "content": (
                    "你是电商文案专家，擅长写"
                    "吸引人的产品描述。"
                    "文案要简洁、有画面感、"
                    "突出卖点。150字以内。"
                )
            },
            {
                "role": "user",
                "content": (
                    f"产品：{name}\n"
                    f"长度：{length}英寸\n"
                    f"材质：{material}\n"
                    f"价格：¥{price}\n"
                    "请生成产品描述文案。"
                )
            }
        ]
    )
    return response.choices[0].message.content

# 使用
desc = generate_description(
    name="渐变卷发",
    length=10,
    material="真人发",
    price=299
)
print(desc)
```

### 练习 2：批量生成产品描述

```python
from openai import OpenAI
import json
import time

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

# 产品列表
products = [
    {
        "name": "渐变卷发",
        "length": 10,
        "material": "真人发",
        "price": 299
    },
    {
        "name": "直发长假发",
        "length": 26,
        "material": "高温丝",
        "price": 89
    },
    {
        "name": "短款波波头",
        "length": 8,
        "material": "真人发",
        "price": 459
    },
]

def generate_desc(product):
    response = client.chat.completions.create(
        model="deepseek-chat",
        messages=[
            {
                "role": "system",
                "content": (
                    "你是电商文案专家，"
                    "100字以内"
                )
            },
            {
                "role": "user",
                "content": (
                    f"产品：{product['name']}\n"
                    f"长度：{product['length']}英寸\n"
                    f"材质：{product['material']}\n"
                    f"价格：¥{product['price']}\n"
                    "生成产品描述"
                )
            }
        ]
    )
    return response.choices[0].message.content

# 批量生成
for p in products:
    print(f"=== {p['name']} ===")
    p["description"] = generate_desc(p)
    print(p["description"])
    print()

    # 避免请求太快被限流
    time.sleep(1)

# 保存结果
with open(
    "products_with_desc.json",
    "w", encoding="utf-8"
) as f:
    json.dump(
        products, f,
        ensure_ascii=False, indent=2
    )

print("已保存到 products_with_desc.json")
```

> ⚠️ **注意 `time.sleep(1)`**：API 通常有速率限制（比如每秒 3 次请求），批量调用时加个延迟避免被限流。

### 练习 3：简易聊天机器人

做一个终端里的聊天机器人，持续对话。

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

# 初始化对话历史
history = [
    {
        "role": "system",
        "content": (
            "你是许昌一家假发店的AI导购员，"
            "热情专业，回答简洁。"
        )
    }
]

print("假发店 AI 导购已上线！输入 'quit' 退出")
print("=" * 40)

while True:
    user_input = input("你：")

    if user_input.lower() == "quit":
        print("感谢咨询，再见！")
        break

    history.append({
        "role": "user",
        "content": user_input
    })

    response = client.chat.completions.create(
        model="deepseek-chat",
        messages=history
    )

    reply = response.choices[0].message.content
    history.append({
        "role": "assistant",
        "content": reply
    })

    print(f"AI：{reply}")
    print()
```

> 🏆 **三个练习做完，你已经掌握了大模型 API 的核心用法。** 从单轮对话到多轮记忆，从文本生成到结构化输出，这些都是实际项目中的高频场景。

---

## 八、错误处理与费用控制

### 8.1 常见异常处理

```python
from openai import (
    OpenAI,
    APIConnectionError,
    RateLimitError,
    AuthenticationError
)

client = OpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

try:
    response = client.chat.completions.create(
        model="deepseek-chat",
        messages=[
            {
                "role": "user",
                "content": "你好"
            }
        ],
        timeout=30
    )
    print(response.choices[0].message.content)

except AuthenticationError:
    print("API Key 无效，请检查密钥")
except APIConnectionError:
    print("网络连接失败，请检查网络")
except RateLimitError:
    print("请求太频繁，被限流了")
except Exception as e:
    print(f"其他错误：{e}")
```

**常用异常速查：**

| 异常 | 原因 | 处理方式 |
|------|------|---------|
| AuthenticationError | API Key 无效 | 检查密钥 |
| APIConnectionError | 网络问题 | 检查网络/重试 |
| RateLimitError | 请求太频繁 | 加延迟/等待 |
| BadRequestError | 请求参数错误 | 检查参数 |
| APITimeoutError | 请求超时 | 增加 timeout |

### 8.2 查看 token 用量

调用大模型按 token 收费（1 个汉字大约 1-2 个 token）：

```python
response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {
            "role": "user",
            "content": "你好"
        }
    ]
)

# 查看 token 用量
usage = response.usage
print(f"输入 tokens：{usage.prompt_tokens}")
print(f"输出 tokens：{usage.completion_tokens}")
print(f"总计 tokens：{usage.total_tokens}")
```

**省钱小技巧：**
- system prompt 不要写太长
- 控制回复长度："回答不超过100字"
- 批量处理时加 `time.sleep()`
- 先在小模型上测试，效果好了再换大模型

---

## 九、Day 3 知识速查

| 操作 | 代码 |
|------|------|
| 安装 SDK | `pip install openai` |
| 创建客户端 | `OpenAI(api_key="...", base_url="...")` |
| 发送消息 | `client.chat.completions.create(model, messages)` |
| 获取回复 | `response.choices[0].message.content` |
| 设置人设 | messages 里加 `role: "system"` |
| 多轮对话 | 历史记录存在 list 里，每次传入 |
| JSON 输出 | `response_format={"type": "json_object"}` |
| 流式输出 | 加 `stream=True`，for 遍历 chunk |
| 查看用量 | `response.usage.total_tokens` |

---

## 十、Day 3 自检清单

- [ ] 能成功调用大模型 API 并获得回复
- [ ] 理解 system / user / assistant 三种角色
- [ ] 能实现多轮对话（历史记忆）
- [ ] 能让 AI 返回 JSON 并解析
- [ ] 了解流式输出的用法
- [ ] 能处理常见异常（Key错误、网络错误、限流）

**全部打勾 → 明天 Day 4：用 FastAPI 把你的 AI 程序变成 Web 服务**

---

## 明天见

Day 3 就到这里。今天的内容是 Python 在 AI 时代最有价值的能力——你会发现接入大模型比你想象的简单得多。如果你在学习过程中遇到问题，欢迎在评论区交流。

**系列文章：**
- Day 1：语法速通 + 转型避坑
- Day 2：HTTP 请求 + JSON 处理
- Day 3：大模型 API 接入（本文）
- Day 4：FastAPI 搭建 API 服务
- Day 5：综合实战——ComfyUI 自动化工具集

---

*作者是 10 年 PHP 开发者，正在转型 Python + AI 方向。本系列是个人学习笔记，如有错误欢迎指正。*

---

> 本内容由 Coze AI 生成，请遵循相关法律法规及《人工智能生成合成内容标识办法》使用与传播。
