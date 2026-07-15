---
AIGC:
    Label: "1"
    ContentProducer: 001191110102MACQD9K64018705
    ProduceID: 7625947169182335247-data_volume/files/所有对话/主对话/Python5天速成/发布文章/Day2-HTTP请求与JSON处理.md
    ReservedCode1: ""
    ContentPropagator: 001191110102MACQD9K64028705
    PropagateID: 2056527926014187#1784093335924
    ReservedCode2: ""
---
# PHP 程序员的 Python 5 天速成指南 | Day 2：HTTP 请求与 JSON 处理

> 写给有 3-5 年+ PHP 经验、想快速上手 Python 的程序员。不教基础编程概念，只讲 PHP 到 Python 的关键差异和避坑指南。

💪 **恭喜回到 Day 2！** 今天的内容非常实用——学完你就能用 Python 调用各种 API 了。网络请求是所有后端开发的基本功，Python 在这方面做得很优雅。

---

## 系列回顾

Day 1 我们搞定了 Python 环境搭建和基础语法。如果你跟着做完了，你现在应该能看懂 Python 代码了。

今天进入 Day 2：**让 Python 联网**。学会发 HTTP 请求、处理 JSON、调用第三方 API。这是后续接入大模型、做数据抓取、搭 FastAPI 服务的基础。

---

## 一、requests 库：Python 的网络请求利器

PHP 里发 HTTP 请求，你可能用过 `file_get_contents`、`curl_init` 这些。Python 的 `requests` 库做的是同样的事，但 API 设计上更贴近直觉。

### 1.1 安装

```bash
pip install requests
```

验证安装：

```python
import requests
print(requests.__version__)
```

> OK，准备环节已完成，接下来让我们撸起袖子开干吧。

---

## 二、GET 请求

### 2.1 最简单的 GET

```python
import requests

# 发一个 GET 请求
response = requests.get("https://httpbin.org/get")

# 查看响应
print(response.status_code)
# 200

print(response.text)
# 原始文本响应

print(response.json())
# 自动解析为 Python dict
```

**PHP 对照：**

```php
// PHP
$json = file_get_contents("https://httpbin.org/get");
$data = json_decode($json, true);
```

```python
# Python
response = requests.get("https://httpbin.org/get")
data = response.json()
```

### 2.2 带查询参数

```python
import requests

# 假发场景：查询某平台的假发产品列表
params = {
    "category": "lace_wig",
    "length": "14inch",
    "page": 1,
    "limit": 10
}

response = requests.get(
    "https://httpbin.org/get",
    params=params
)

# requests 自动拼接 URL
print(response.url)
# https://httpbin.org/get?category=lace_wig&length=14inch&page=1&limit=10
```

**PHP 对照：**

```php
// PHP 需要手动拼接
$params = http_build_query([
    "category" => "lace_wig",
    "length" => "14inch"
]);
$url = "https://httpbin.org/get?" . $params;
```

Python 的 `params` 参数帮你自动拼接，URL 编码也处理好了。

### 2.3 添加请求头

```python
import requests

headers = {
    "User-Agent": "MyWigApp/1.0",
    "Authorization": "Bearer your_token",
    "Accept": "application/json"
}

response = requests.get(
    "https://httpbin.org/headers",
    headers=headers
)

print(response.json())
```

---

## 三、POST 请求

### 3.1 发送 JSON 数据

```python
import requests

# 假发场景：创建新订单
order_data = {
    "product": "真人发 lace wig",
    "length": 14,
    "color": "#1B",
    "quantity": 5,
    "price": 559.00
}

response = requests.post(
    "https://httpbin.org/post",
    json=order_data
    # json= 参数会自动做两件事：
    # 1. 将 dict 序列化为 JSON 字符串
    # 2. 设置 Content-Type: application/json
)

print(response.json()["json"])
# 服务器收到的数据
```

### 3.2 json= 和 data= 的区别

这是 PHP 程序员容易搞混的地方：

```python
# json= → 发送 JSON 格式
# Content-Type: application/json
requests.post(url, json=order_data)

# data= → 发送表单格式
# Content-Type: application/x-www-form-urlencoded
requests.post(url, data=order_data)
```

| 参数 | 格式 | Content-Type | 对应 PHP |
|------|------|-------------|---------|
| `json=` | JSON | application/json | `json_encode` + curl |
| `data=` | 表单 | x-www-form-urlencoded | `curl_postfields` |

> 🎉 **GET 和 POST 都掌握了！** 你现在已经能用 Python 跟任何 API 交互了。接下来我们重点讲 JSON 处理，这是连接各种服务的关键。

---

## 四、JSON 处理

### 4.1 dict 与 JSON 字符串互转

```python
import json

# ===== dict → JSON 字符串 =====
product = {
    "name": "渐变卷假发",
    "price": 459,
    "in_stock": True,
    "colors": ["#1B", "#2#", "#4"]
}

json_str = json.dumps(
    product,
    ensure_ascii=False,
    indent=2
)
print(json_str)

# ===== JSON 字符串 → dict =====
parsed = json.loads(json_str)
print(parsed["name"])
# 渐变卷假发
```

**PHP 对照：**

| 操作 | PHP | Python |
|------|-----|--------|
| 编码为 JSON | `json_encode($arr)` | `json.dumps(obj)` |
| 解码 JSON | `json_decode($str, true)` | `json.loads(s)` |
| 中文不转义 | `JSON_UNESCAPED_UNICODE` | `ensure_ascii=False` |

> 💡 **注意 `ensure_ascii=False`**：默认值是 True，会把中文转成 `\u6e10...` 这样的 Unicode 转义。处理中文数据时记得设为 False。

### 4.2 读写 JSON 文件

```python
import json

# ===== 写入 JSON 文件 =====
products = [
    {"name": "直发 bob", "price": 299},
    {"name": "卷发 10寸", "price": 459},
]

with open("products.json", "w", encoding="utf-8") as f:
    json.dump(products, f,
              ensure_ascii=False, indent=2)

# ===== 读取 JSON 文件 =====
with open("products.json", "r", encoding="utf-8") as f:
    data = json.load(f)
    print(data[0]["name"])
    # 直发 bob
```

**PHP 对照：**

| 操作 | PHP | Python |
|------|-----|--------|
| 写入文件 | `file_put_contents` + `json_encode` | `json.dump` + `with open` |
| 读取文件 | `json_decode(file_get_contents(...))` | `json.load` + `with open` |

`with` 语句是 Python 的文件操作标配，离开代码块时自动关闭文件，不用手动 `f.close()`。

---

## 五、错误处理

网络请求不可能每次都成功。PHP 里你用 `try-catch`，Python 里对应的是 `try-except`：

```python
import requests

try:
    response = requests.get(
        "https://httpbin.org/get",
        timeout=5
    )
    # 状态码不是 200 时抛出异常
    response.raise_for_status()
    
    data = response.json()
    print(data)

except requests.exceptions.Timeout:
    print("请求超时")

except requests.exceptions.ConnectionError:
    print("连接失败，检查网络")

except requests.exceptions.HTTPError as e:
    print(f"HTTP 错误：{e}")

except requests.exceptions.RequestException as e:
    # 所有 requests 异常的基类
    print(f"请求异常：{e}")

except json.JSONDecodeError:
    print("JSON 解析失败")
```

**最佳实践：永远加 timeout**

```python
# 不加 timeout 的风险：
# 如果服务器不响应，程序会一直卡住

# 正确做法：
response = requests.get(url, timeout=10)
# 10 秒超时
```

> 🌟 **读到这里，你已经掌握了 Python 网络请求的核心知识。** 接下来进入实战环节——用代码解决假发业务中的真实问题。

---

## 六、实战练习

### 练习 1：天气查询工具

```python
import requests

def get_weather(city):
    """查询城市天气"""
    url = f"https://wttr.in/{city}?format=j1"
    
    try:
        response = requests.get(url, timeout=5)
        data = response.json()
        
        current = data["current_condition"][0]
        temp = current["temp_C"]
        desc = current["weatherDesc"][0]["value"]
        
        print(f"{city} 当前：{desc}，{temp}°C")
        return data
    except Exception as e:
        print(f"查询失败：{e}")
        return None

# 测试
get_weather("Xuchang")
get_weather("Zhengzhou")
```

### 练习 2：产品价格监控

```python
import requests
import json
from datetime import datetime

def check_wig_prices(product_urls):
    """监控多个假发产品的价格"""
    results = []
    
    for url in product_urls:
        try:
            response = requests.get(url, timeout=5)
            print(f"✓ 成功：{url}")
            results.append({
                "url": url,
                "status": "ok"
            })
        except Exception as e:
            print(f"✗ 失败：{url}")
            results.append({
                "url": url,
                "status": "error",
                "error": str(e)
            })
    
    # 保存结果
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    filename = f"price_check_{timestamp}.json"
    
    with open(filename, "w", encoding="utf-8") as f:
        json.dump(results, f,
                  ensure_ascii=False, indent=2)
    
    print(f"\n结果已保存到 {filename}")
    return results

# 测试
urls = [
    "https://httpbin.org/get",
    "https://httpbin.org/delay/2",
    "https://httpbin.org/status/404"
]
check_wig_prices(urls)
```

### 练习 3：批量生成产品 JSON

```python
import json

def generate_catalog():
    """生成假发产品目录 JSON"""
    products = [
        {
            "id": i,
            "name": f"假发款式_{i:03d}",
            "price": round(200 + i * 50, 2),
            "length": [10, 12, 14, 16, 18][i % 5],
            "material": ["synthetic", "human", "mixed"][i % 3],
            "in_stock": i % 4 != 0
        }
        for i in range(1, 21)
    ]
    
    # 用列表推导式筛选
    expensive = [
        p for p in products if p["price"] > 500
    ]
    in_stock = [
        p for p in products if p["in_stock"]
    ]
    
    catalog = {
        "total": len(products),
        "expensive_count": len(expensive),
        "in_stock_count": len(in_stock),
        "products": products
    }
    
    with open("wig_catalog.json", "w",
              encoding="utf-8") as f:
        json.dump(catalog, f,
                  ensure_ascii=False, indent=2)
    
    print(f"共 {len(products)} 款产品")
    print(f"高价（>500）：{len(expensive)} 款")
    print(f"有库存：{len(in_stock)} 款")
    
    return catalog

generate_catalog()
```

> 🏆 **三个实战练习做完，你的 Python 网络编程能力已经成型了。** 从天气查询到价格监控再到数据生成，这些都能直接用到实际业务中。

---

## 七、速查对照表

| 功能 | PHP | Python |
|------|-----|--------|
| GET 请求 | `file_get_contents($url)` | `requests.get(url)` |
| 带参数 GET | `http_build_query` + 拼接 | `requests.get(url, params={})` |
| POST JSON | `curl_setopt` + `json_encode` | `requests.post(url, json={})` |
| POST 表单 | `curl_setopt` + `CURLOPT_POSTFIELDS` | `requests.post(url, data={})` |
| 解析 JSON 响应 | `json_decode($str, true)` | `response.json()` |
| 设置超时 | `curl_setopt(CURLOPT_TIMEOUT, 10)` | `timeout=10` |
| 编码为 JSON | `json_encode($arr)` | `json.dumps(obj)` |
| 解码 JSON | `json_decode($str, true)` | `json.loads(s)` |
| 写入 JSON 文件 | `file_put_contents` | `json.dump(obj, f)` |
| 读取 JSON 文件 | `json_decode(file_get_contents(...))` | `json.load(f)` |

---

## 八、Day 2 自检清单

完成以下项目，说明 Day 2 过关了：

- [ ] 能用 `requests.get()` 发带参数的请求
- [ ] 能用 `requests.post()` 发送 JSON 数据
- [ ] 能正确解析 JSON 响应（`response.json()`）
- [ ] 能处理常见异常（timeout、connection error）
- [ ] 能用 `json` 模块读写文件
- [ ] 完成了至少 2 个实战练习
- [ ] 理解了 `json=` 和 `data=` 的区别

**如果都打勾了 → 明天 Day 3：10 行代码接入 AI 大模型**

---

## 🎊 Day 2 完成！

恭喜你完成了 Day 2 的学习！回顾一下今天的收获：
- ✅ HTTP 请求（GET / POST）
- ✅ JSON 处理（编码 / 解码 / 文件读写）
- ✅ 错误处理（timeout / 异常捕获）
- ✅ 三个实战练习（天气查询 / 价格监控 / 产品目录生成）

**这些都是你做 API 对接、数据抓取、接入大模型的基础。** 明天我们学调用 AI 大模型 API，你会发现 Python 接入大模型有多优雅——OpenAI 兼容接口 + 流式输出，10 行代码搞定。

---

## 明天见

Day 2 就到这里。如果你也是 PHP 转 Python，欢迎在评论区聊聊你的转型经历。有问题也可以留言，我看到都会回复。

**系列文章：**
- Day 1：语法速通 + 转型避坑
- Day 2：HTTP 请求 + JSON 处理（本文）
- Day 3：大模型 API 接入（OpenAI/文心一言/通义千问）
- Day 4：FastAPI 搭建 API 服务
- Day 5：综合实战——ComfyUI 自动化工具集

---

*作者是 10 年 PHP 开发者，正在转型 Python + AI 方向。本系列是个人学习笔记，如有错误欢迎指正。*

---

> 本内容由 Coze AI 生成，请遵循相关法律法规及《人工智能生成合成内容标识办法》使用与传播。
