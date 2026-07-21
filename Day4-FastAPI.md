# PHP 程序员的 Python 5 天速成指南 | Day 4：FastAPI 搭建 API 服务

> 写给有 3-5 年+ PHP 经验、想快速上手 Python 的程序员。不教基础编程概念，只讲 PHP 到 Python 的关键差异和避坑指南。

💪 **欢迎回到 Day 4！** 昨天我们用 10 行代码接入了大模型 API，今天要把这个能力"上架"——用 FastAPI 搭建一个完整的 Web API 服务。学完今天，你的 AI 程序就不再只是脚本，而是能对外提供服务的后端接口了。

---

## 系列回顾

Day 1 搞定了环境搭建和基础语法，Day 2 学会了 HTTP 请求和 JSON 处理，Day 3 接入了大模型 API。今天把前面学的全部串起来——用 FastAPI 搭建一个假发店的 AI 导购后端服务。

---

## 一、FastAPI 是什么？

你写过 Laravel 或 ThinkPHP 的路由和控制器吧？FastAPI 做的是同样的事——接收 HTTP 请求、处理业务逻辑、返回 JSON 响应。区别是 Python 生态里 FastAPI 更现代、更快、自带接口文档。

| 特性 | Laravel/ThinkPHP | FastAPI |
|------|-----------------|---------|
| 路由定义 | 路由文件 + 控制器 | 装饰器直接定义 |
| 请求参数 | Request 对象手动提取 | 函数参数自动绑定 |
| 参数校验 | 手动写验证规则 | 类型注解自动校验 |
| 接口文档 | 需装 Swagger 包 | 自动生成 |
| 异步支持 | 有限 | 原生 async/await |

> 如果你熟悉 Laravel 的路由和控制器模式，FastAPI 的学习曲线会非常平缓。核心概念都是对应的，只是写法不同。

---

## 二、环境准备（5 分钟）

### 2.1 安装 FastAPI 和 Uvicorn

```bash
pip install fastapi
pip install uvicorn
```

**Uvicorn 是什么？** 就像 PHP 里的 Nginx + PHP-FPM，它是一个 Web 服务器，负责接收 HTTP 请求然后交给 FastAPI 处理。

| 概念 | Laravel/ThinkPHP | FastAPI |
|------|-----------------|---------|
| Web 服务器 | Nginx / Apache | Uvicorn |
| 应用框架 | Laravel / ThinkPHP | FastAPI |
| 启动命令 | `php artisan serve` | `uvicorn main:app` |

### 2.2 第一个 API

新建文件 `main.py`：

```python
from fastapi import FastAPI

# 创建应用实例
app = FastAPI()

# 定义一个路由
@app.get("/")
def root():
    return {"message": "Hello, 假发店 API!"}

# 再来一个
@app.get("/ping")
def ping():
    return {"status": "ok"}
```

### 2.3 启动服务

```bash
uvicorn main:app --reload --port 8000
```

参数解释：

- `main` = 文件名 main.py（不含 .py）
- `app` = 代码里的 FastAPI 实例名
- `--reload` = 代码修改后自动重启（开发专用）
- `--port 8000` = 监听端口

启动后打开浏览器访问 `http://localhost:8000`，你会看到：

```json
{"message": "Hello, 假发店 API!"}
```

再访问 `http://localhost:8000/docs`——FastAPI 自动生成的接口文档页面，这就是 Swagger UI。不用装任何额外包，写完路由就有了。

> 🎉 恭喜！你的第一个 Python Web 服务已经跑起来了。PHP 里搭一个 API 服务需要装框架、配路由文件、设 Nginx，FastAPI 一个文件就搞定了。

---

## 三、路由与请求参数

### 3.1 路径参数

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/products/{product_id}")
def get_product(product_id: int):
    # 类型注解 int：FastAPI 自动校验
    # 传非数字会返回 422 错误
    return {
        "product_id": product_id,
        "name": f"假发款式_{product_id}",
        "price": 200 + product_id * 50
    }
```

访问 `http://localhost:8000/products/3`：

```json
{
    "product_id": 3,
    "name": "假发款式_3",
    "price": 350
}
```

**PHP 对照：** Laravel 里你要在 `routes/api.php` 写 `Route::get('/products/{id}', ...)`，然后在控制器里 `$id = $request->route('id')`。FastAPI 直接在函数参数里拿到，类型注解还帮你做了校验。

### 3.2 查询参数

```python
from fastapi import FastAPI

app = FastAPI()

# 假发产品数据库（模拟）
products_db = [
    {"id": 1, "name": "渐变卷发", "price": 299, "length": 10},
    {"id": 2, "name": "直发长假发", "price": 89, "length": 26},
    {"id": 3, "name": "短款波波头", "price": 459, "length": 8},
    {"id": 4, "name": "中长波浪卷", "price": 359, "length": 18},
    {"id": 5, "name": "齐刘海直发", "price": 199, "length": 14},
]

@app.get("/products")
def list_products(
    page: int = 1,
    size: int = 10,
    min_price: float = None,
    max_price: float = None
):
    result = products_db

    # 价格过滤
    if min_price is not None:
        result = [
            p for p in result
            if p["price"] >= min_price
        ]
    if max_price is not None:
        result = [
            p for p in result
            if p["price"] <= max_price
        ]

    # 分页
    start = (page - 1) * size
    end = start + size
    page_data = result[start:end]

    return {
        "total": len(result),
        "page": page,
        "size": size,
        "data": page_data
    }
```

访问 `http://localhost:8000/products?page=1&size=2&max_price=300`：

```json
{
    "total": 2,
    "page": 1,
    "size": 2,
    "data": [
        {"id": 1, "name": "渐变卷发", "price": 299, "length": 10},
        {"id": 2, "name": "直发长假发", "price": 89, "length": 26}
    ]
}
```

> 💡 **注意**：`min_price: float = None` 表示这个参数可选，不传时值为 None。如果写成 `min_price: float`（没有默认值），那就是必传参数，不传会报 422 错误。

### 3.3 路径参数 vs 查询参数

| 类型 | 位置 | 示例 | 定义方式 |
|------|------|------|---------|
| 路径参数 | URL 路径中 | `/products/3` | `@app.get("/products/{product_id}")` |
| 查询参数 | URL 问号后 | `/products?page=1` | 函数参数带默认值 |

规则很简单：函数参数名出现在路由路径里（`{product_id}`）→ 路径参数；没出现在路径里 → 查询参数。

---

## 四、POST 请求与 Pydantic 数据模型

### 4.1 用 Pydantic 定义数据模型

在 Laravel 里你用 Form Request 验证数据，FastAPI 用 Pydantic 模型。

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import Optional

app = FastAPI()

# 定义数据模型
# 类似 Laravel 的 Form Request
class ProductCreate(BaseModel):
    name: str
    price: float
    length: int
    material: str
    color: Optional[str] = None

@app.post("/products")
def create_product(product: ProductCreate):
    return {
        "message": "产品创建成功",
        "data": product
    }
```

用 POST 请求发送 JSON：

```bash
curl -X POST http://localhost:8000/products \
  -H "Content-Type: application/json" \
  -d '{"name": "新款卷发", "price": 399, "length": 14, "material": "真人发"}'
```

FastAPI 自动做了这些事：

1. **解析 JSON body** → 不用手动 `json.loads()`
2. **类型校验** → price 必须是数字，length 必须是整数
3. **必填校验** → name/price/length/material 不传会报错
4. **可选字段** → color 没传时为 None
5. **自动文档** → `/docs` 页面自动更新

如果传了错误的数据类型：

```json
// 请求
{"name": "test", "price": "不是数字", "length": 10, "material": "x"}

// 响应（422）
{
    "detail": [
        {
            "loc": ["body", "price"],
            "msg": "value is not a valid float",
            "type": "type_error.float"
        }
    ]
}
```

> 这个自动校验和错误返回，PHP 里要手写很多 if 判断或者用验证器组件。FastAPI 靠类型注解就搞定了。

### 4.2 Pydantic 模型嵌套

实际开发中数据结构经常是嵌套的，比如假发订单包含收货地址和商品明细：

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import List, Optional

app = FastAPI()

class Address(BaseModel):
    city: str
    detail: str

class OrderItem(BaseModel):
    product_id: int
    quantity: int

class OrderCreate(BaseModel):
    customer_name: str
    phone: str
    address: Address
    items: List[OrderItem]
    note: Optional[str] = None

@app.post("/orders")
def create_order(order: OrderCreate):
    total_items = sum(
        item.quantity for item in order.items
    )
    return {
        "message": "订单创建成功",
        "customer": order.customer_name,
        "city": order.address.city,
        "total_items": total_items
    }
```

请求示例：

```json
{
    "customer_name": "张三",
    "phone": "13800138000",
    "address": {
        "city": "郑州",
        "detail": "金水区XX路XX号"
    },
    "items": [
        {"product_id": 1, "quantity": 2},
        {"product_id": 3, "quantity": 1}
    ],
    "note": "加急发货"
}
```

### 4.3 类型注解速查

| Python 类型 | 对应 JSON | 示例 |
|------------|-----------|------|
| `str` | 字符串 | `"hello"` |
| `int` | 整数 | `42` |
| `float` | 数字 | `3.14` |
| `bool` | 布尔 | `true` |
| `List[str]` | 数组 | `["a", "b"]` |
| `List[模型]` | 对象数组 | `[{"id": 1}, {"id": 2}]` |
| `Optional[str]` | 可选字段 | `null` 或 `"text"` |
| `Dict[str, int]` | 对象 | `{"a": 1}` |

---

## 五、响应模型 response_model

### 5.1 用 response_model 控制输出

有时候你的内部数据包含敏感字段（比如成本价），不希望返回给用户。`response_model` 可以精确控制返回哪些字段。

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

# 内部完整模型（含成本价）
class ProductInternal(BaseModel):
    id: int
    name: str
    price: float
    cost: float  # 成本价，不想暴露
    stock: int

# 对外展示模型（不含成本价）
class ProductResponse(BaseModel):
    id: int
    name: str
    price: float
    stock: int

# 模拟数据库
db_products = [
    ProductInternal(
        id=1,
        name="渐变卷发",
        price=299,
        cost=120,
        stock=50
    ),
    ProductInternal(
        id=2,
        name="直发长假发",
        price=89,
        cost=35,
        stock=120
    ),
]

@app.get(
    "/products/{product_id}",
    response_model=ProductResponse
)
def get_product(product_id: int):
    for p in db_products:
        if p.id == product_id:
            return p
    return {"error": "未找到"}
```

访问 `/products/1` 返回：

```json
{
    "id": 1,
    "name": "渐变卷发",
    "price": 299.0,
    "stock": 50
}
```

`cost` 字段自动被过滤掉了。

**PHP 对照：** Laravel 里你通常用 API Resource 或 `$hidden` 数组来控制输出字段。FastAPI 用 `response_model` 声明一个单独的响应模型，思路类似。

⚠️ **踩坑提醒：response_model 与错误返回的冲突**

仔细看上面的代码，找不到产品时返回了 `{"error": "未找到"}`。但路由设置了 `response_model=ProductResponse`，FastAPI 会尝试把这个字典按 `ProductResponse` 模型校验——结果校验失败，返回的不是你预期的错误信息，而是一个 500 校验错误。

**正确做法是用 `raise HTTPException`：**

```python
from fastapi import HTTPException

@app.get(
    "/products/{product_id}",
    response_model=ProductResponse
)
def get_product(product_id: int):
    for p in db_products:
        if p.id == product_id:
            return p
    # ✅ 正确：raise 不会被 response_model 校验
    raise HTTPException(
        status_code=404,
        detail="产品不存在"
    )
```

`raise HTTPException` 会直接中断请求并返回错误响应，**不经过** response_model 的校验流程。而 `return` 的值都要过一遍 response_model 校验。这个区别在实际开发中非常容易踩坑。

### 5.2 设置响应状态码

```python
from fastapi import FastAPI, status

app = FastAPI()

@app.post(
    "/products",
    status_code=status.HTTP_201_CREATED
)
def create_product(product: ProductCreate):
    return {"message": "创建成功"}
```

常用状态码：

| 场景 | 状态码 |
|------|--------|
| 创建成功 | 201 |
| 删除成功 | 204 |
| 参数错误 | 422（FastAPI 自动） |
| 未找到 | 404（需手动 raise） |
| 成功 | 200（默认） |

---

## 六、异步处理

FastAPI 原生支持 `async/await`，这是它性能强的原因之一。

### 6.1 同步 vs 异步

```python
from fastapi import FastAPI
import asyncio

app = FastAPI()

# 同步写法（会阻塞）
@app.get("/sync")
def sync_api():
    import time
    time.sleep(2)
    return {"msg": "同步完成"}

# 异步写法（不阻塞）
@app.get("/async")
async def async_api():
    # await 期间可以处理其他请求
    await asyncio.sleep(2)
    return {"msg": "异步完成"}
```

> 💡 **什么时候用 async？** 涉及 IO 操作（网络请求、数据库、文件读写）时用 async。纯 CPU 计算用普通同步函数即可。

### 6.2 异步调用大模型

结合 Day 3 的内容，用异步方式调用大模型：

```python
from fastapi import FastAPI
from openai import AsyncOpenAI

app = FastAPI()

# 异步客户端
client = AsyncOpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

@app.post("/ai/chat")
async def ai_chat(user_message: str):
    """异步调用大模型"""
    response = await client.chat.completions.create(
        model="deepseek-chat",
        messages=[
            {
                "role": "user",
                "content": user_message
            }
        ]
    )
    return {
        "reply": response.choices[0].message.content
    }
```

Day 3 用的是同步客户端 `OpenAI`，这里换成 `AsyncOpenAI`，配合 `async/await` 就行。好处是：一个用户在等 AI 回复时，其他用户的请求不会被阻塞。

---

## 七、实战项目：假发店 AI 导购 API

把前面的知识全部串起来，搭建一个完整的假发店后端服务。

### 7.1 项目结构

```
wig_shop/
├── main.py          # 入口文件
├── models.py        # 数据模型
├── routers/
│   ├── products.py  # 产品相关路由
│   └── ai.py        # AI 对话路由
└── data/
    └── products.json # 模拟数据库
```

### 7.2 数据模型 — models.py

```python
from pydantic import BaseModel
from typing import Optional, List

class ProductBase(BaseModel):
    name: str
    price: float
    length: int
    material: str

class ProductCreate(ProductBase):
    pass

class ProductResponse(ProductBase):
    id: int

class ChatRequest(BaseModel):
    message: str

class ChatResponse(BaseModel):
    reply: str
    product_count: int
```

### 7.3 入口文件 — main.py

```python
from fastapi import FastAPI
from routers import products, ai

app = FastAPI(
    title="假发店 API",
    description="假发产品管理 + AI 导购服务",
    version="1.0.0"
)

# 注册路由
app.include_router(
    products.router,
    prefix="/products",
    tags=["产品管理"]
)
app.include_router(
    ai.router,
    prefix="/ai",
    tags=["AI 导购"]
)

@app.get("/")
def root():
    return {
        "service": "假发店 API",
        "docs": "/docs"
    }
```

### 7.4 产品路由 — routers/products.py

```python
from fastapi import APIRouter, HTTPException
from models import (
    ProductCreate,
    ProductResponse
)

router = APIRouter()

# 模拟数据库
products_db = []
next_id = 1

@router.get("/")
def list_products(
    min_price: float = None,
    max_price: float = None
):
    result = products_db
    if min_price is not None:
        result = [
            p for p in result
            if p["price"] >= min_price
        ]
    if max_price is not None:
        result = [
            p for p in result
            if p["price"] <= max_price
        ]
    return result

@router.post(
    "/",
    response_model=ProductResponse
)
def create_product(product: ProductCreate):
    global next_id
    new_product = {
        "id": next_id,
        **product.dict()
    }
    products_db.append(new_product)
    next_id += 1
    return new_product

@router.get(
    "/{product_id}",
    response_model=ProductResponse
)
def get_product(product_id: int):
    for p in products_db:
        if p["id"] == product_id:
            return p
    raise HTTPException(
        status_code=404,
        detail="产品不存在"
    )
```

### 7.5 AI 导购路由 — routers/ai.py

```python
from fastapi import APIRouter
from models import ChatRequest, ChatResponse
from openai import AsyncOpenAI
from routers.products import products_db

router = APIRouter()

client = AsyncOpenAI(
    api_key="你的API密钥",
    base_url="https://api.deepseek.com"
)

@router.post("/chat", response_model=ChatResponse)
async def chat(req: ChatRequest):
    """AI 导购对话"""
    system_prompt = (
        "你是许昌一家假发店的AI导购员。"
        "当前库存信息："
    )
    # 把库存信息传给 AI
    for p in products_db:
        system_prompt += (
            f"\n- {p['name']}，"
            f"¥{p['price']}，"
            f"{p['length']}英寸"
        )

    response = await client.chat.completions.create(
        model="deepseek-chat",
        messages=[
            {
                "role": "system",
                "content": system_prompt
            },
            {
                "role": "user",
                "content": req.message
            }
        ]
    )

    reply = response.choices[0].message.content
    return ChatResponse(
        reply=reply,
        product_count=len(products_db)
    )
```

### 7.6 运行和测试

```bash
uvicorn main:app --reload --port 8000
```

打开 `http://localhost:8000/docs`，你会看到自动生成的完整接口文档，可以直接在页面上测试每个接口。

测试流程：

1. POST `/products/` 创建几个假发产品
2. POST `/ai/chat` 发送消息"有什么假发推荐"
3. AI 会根据库存信息回复推荐

> 🏆 这就是一个完整的后端 API 服务了。产品管理 + AI 导购，涵盖了你实际开发中最常见的场景。

⚠️ **重要认知差异：Python 进程常驻内存**

你可能注意到了，`products_db` 是一个模块级的 `list` 变量。在 PHP 的 shared-nothing 架构里，每个请求都是独立的进程，请求结束后变量就销毁了。但 **Python 的 uvicorn 是一个长驻进程**——模块级变量只在第一次加载时初始化一次，之后所有请求共享同一份内存。

这意味着什么？

| 行为 | PHP（shared-nothing） | Python（uvicorn 长驻） |
|------|----------------------|----------------------|
| 模块级变量 | 每次请求重新初始化 | 进程启动时初始化一次 |
| 内存中的 list | 请求结束即销毁 | 进程不重启就一直在 |
| 数据持久性 | 需要数据库/缓存 | 内存中天然"持久" |

所以上面的代码中，你 POST 创建的产品会一直保留在 `products_db` 里，直到你重启 uvicorn。这在开发阶段很方便，但**生产环境千万不要用内存 list 当数据库**——重启就没了。正式项目要接 PostgreSQL 或 MySQL。

这是 PHP 转 Python 最重要的架构认知差异之一，理解了这一点，后面很多"奇怪行为"都能解释了。

---

## 八、中间件与 CORS

### 8.1 跨域问题

当前端（Vue/React）调用你的 API 时，会遇到跨域问题。FastAPI 用中间件解决：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",
        "http://localhost:5173"
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"]
)
```

**PHP 对照：** Laravel 里跨域要装 `fruitcake/laravel-cors` 或在 Nginx 配 header。FastAPI 几行代码搞定。

⚠️ **踩坑提醒：CORS 尾部斜杠重定向**

这是一个非常隐蔽的坑，花了不少时间才排查出来：

你的路由定义为 `@router.post("/")`，注册时 `prefix="/products"`，最终路径是 `/products/`。但前端发请求时可能写的是 `/products`（不带尾部斜杠）。

FastAPI 会返回一个 **307 重定向**，把请求从 `/products` 重定向到 `/products/`。问题在于——**这个 307 重定向响应不带 CORS 头**，浏览器直接报跨域错误，你却一头雾水："我明明配了 CORS 啊？"

**两种解决方案：**

1. **前端请求带斜杠**：`/products/` 而不是 `/products`
2. **关闭自动重定向**：`app = FastAPI(redirect_slashes=False)`

排查技巧：打开浏览器开发者工具的 Network 面板，如果看到一个 307 状态码紧接着一个 CORS 错误，大概率就是这个问题。

### 8.2 自定义中间件

```python
from fastapi import FastAPI, Request
import time

app = FastAPI()

@app.middleware("http")
async def log_requests(request: Request, call_next):
    """记录每个请求的耗时"""
    start = time.time()

    # 继续处理请求
    response = await call_next(request)

    # 计算耗时
    duration = time.time() - start
    print(
        f"{request.method} {request.url.path} "
        f"- {duration:.3f}s"
    )

    return response
```

---

## 九、错误处理

### 9.1 HTTPException

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

products_db = [
    {"id": 1, "name": "渐变卷发"},
    {"id": 2, "name": "直发长假发"},
]

@app.get("/products/{product_id}")
def get_product(product_id: int):
    for p in products_db:
        if p["id"] == product_id:
            return p
    # 手动抛出 404
    raise HTTPException(
        status_code=404,
        detail="产品不存在"
    )
```

> 💡 **记住**：`raise HTTPException` 会直接中断请求并返回错误响应，不经过 response_model 校验。而 `return` 返回的值都要过一遍 response_model。这在前面第五节的踩坑提醒里已经详细讲过了。

### 9.2 全局异常处理

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()

@app.exception_handler(ValueError)
async def value_error_handler(
    request: Request,
    exc: ValueError
):
    return JSONResponse(
        status_code=400,
        content={
            "error": "参数错误",
            "detail": str(exc)
        }
    )
```

这样代码里任何地方 `raise ValueError(...)`，都会被这个处理器拦截，返回统一的 400 响应格式。类似 Laravel 的全局异常处理器。

---

## 十、APIRouter 路由分组

当接口越来越多，全部写在 `main.py` 里会变成一坨。`APIRouter` 就是来分文件的——类似 Laravel 里把路由分到不同的控制器。

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
def list_products():
    return {"data": []}

@router.post("/")
def create_product():
    return {"msg": "created"}
```

然后在 `main.py` 里注册：

```python
from fastapi import FastAPI
from routers import products, ai

app = FastAPI()

app.include_router(
    products.router,
    prefix="/products",
    tags=["产品管理"]
)
app.include_router(
    ai.router,
    prefix="/ai",
    tags=["AI 导购"]
)
```

`prefix` 会自动加到每个路由前面，`tags` 用来在 `/docs` 页面分组显示。

---

## 十一、Day 4 知识速查

| 操作 | 代码 |
|------|------|
| 创建应用 | `app = FastAPI()` |
| 定义 GET 路由 | `@app.get("/path")` |
| 定义 POST 路由 | `@app.post("/path")` |
| 路径参数 | `def func(param: int):` |
| 查询参数 | `def func(page: int = 1):` |
| 请求体模型 | `def func(data: ModelName):` |
| 响应模型 | `@app.get(..., response_model=Model)` |
| 启动服务 | `uvicorn main:app --reload` |
| 接口文档 | `/docs` |
| 异步函数 | `async def func(): await ...` |
| 抛出错误 | `raise HTTPException(404, "msg")` |
| 跨域 | `CORSMiddleware` |
| 路由分组 | `APIRouter()` + `include_router()` |

---

## 十二、PHP ↔ Python 对照表

| 功能 | Laravel/ThinkPHP | FastAPI |
|------|-----------------|---------|
| 路由 | `Route::get('/path', [Controller, 'method'])` | `@app.get("/path")` |
| 控制器 | Controller 类方法 | 普通函数 |
| 请求参数 | `$request->input('name')` | 函数参数自动绑定 |
| 参数校验 | FormRequest 规则 | Pydantic 类型注解 |
| JSON 响应 | `response()->json($data)` | 直接 `return dict` |
| 模型 | Eloquent ORM | Pydantic BaseModel |
| 中间件 | Middleware 类 | `@app.middleware("http")` |
| 服务启动 | `php artisan serve` | `uvicorn main:app` |
| 接口文档 | 需装 Swagger 包 | 自带 `/docs` |
| 路由分组 | `Route::group(...)` | `APIRouter()` |

---

## 十三、Day 4 自检清单

- [ ] 能创建 FastAPI 应用并启动服务
- [ ] 能定义 GET/POST 路由
- [ ] 能使用路径参数和查询参数
- [ ] 能用 Pydantic 模型校验请求体
- [ ] 能用 response_model 控制响应字段
- [ ] 知道 response_model 与 HTTPException 的区别
- [ ] 理解 Python 进程常驻内存的特性
- [ ] 能用 async/await 异步调用大模型
- [ ] 能用 APIRouter 组织路由分组
- [ ] 能配置 CORS 跨域
- [ ] 知道 CORS 尾部斜杠重定向的坑
- [ ] 能处理异常和 404
- [ ] 完成了假发店 AI 导购 API 实战

---

## 明天见

Day 4 就到这里。今天的内容信息量不小——从路由定义到数据校验，从异步处理到中间件，还有一个完整的实战项目。别急着一口气消化，先把代码跑起来，改改参数试试，踩踩坑，体感会更深。

尤其是那几个踩坑提醒，都是真实开发中遇到的问题，提前知道能省你不少排查时间。

**系列文章：**
- Day 1：语法速通 + 转型避坑
- Day 2：HTTP 请求 + JSON 处理
- Day 3：大模型 API 接入
- Day 4：FastAPI 搭建 API 服务（本文）
- Day 5：综合实战——ComfyUI 自动化工具集

---

*作者是 10 年 PHP 开发者，正在转型 Python + AI 方向。本系列是个人学习笔记，如有错误欢迎指正。*

---

