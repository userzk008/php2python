# PHP 程序员的 Python 5 天速成指南 | Day 5：综合实战——AI 电商素材批量生成系统

> 写给有 3-5 年+ PHP 经验、想快速上手 Python 的程序员。不教基础编程概念，只讲 PHP 到 Python 的关键差异和避坑指南。

💪 **欢迎来到 Day 5，也是这个系列的最后一天。** 前 4 天我们分别学了 Python 语法、HTTP 请求、大模型 API 和 FastAPI 服务。今天不教新语法，而是把所有东西串起来，做一个能跑的真实项目——读取假发产品数据，AI 自动生成文案，ComfyUI 批量生成产品图，最后用 FastAPI 封装成服务。

学完今天，你就有了一个可以直接用在电商业务里的 AI 工具，也是你转型 Python/AI 方向的第一个作品集项目。

---

## 系列回顾

| 天 | 学了什么 | 获得的能力 |
|----|---------|-----------|
| Day 1 | Python 语法 + 数据结构 + OOP | 能写 Python 脚本 |
| Day 2 | HTTP 请求 + JSON 处理 | 能调任何第三方 API |
| Day 3 | 大模型 API 调用 | 能接入 AI 能力 |
| Day 4 | FastAPI Web 服务 | 能搭建后端 API |
| Day 5 | 综合实战（本文） | 能做完整的 AI 应用 |

---

## 一、我们要做什么

做假发电商的同学都知道，上新一个产品最耗时的是什么？**拍图 + 写文案**。

- 一款假发要拍正面、侧面、背面，换不同背景
- 每款产品要写标题、卖点、详情描述
- 10 款产品就是几十张图 + 几千字文案

用 AI 来做这件事：

```
products.json（产品数据）
       │
       ▼
  ┌──────────┐
  │  主控引擎  │  ← Python 脚本 / FastAPI
  └────┬─────┘
       │
       ├──→ LLM API（文案）
       │     ├── 生成英文标题
       │     ├── 生成 5 条卖点
       │     └── 生成详细描述 + 图片提示词
       │
       └──→ ComfyUI API（生图）
             ├── 提交文生图工作流
             ├── 轮询等待完成
             └── 下载图片到本地
       │
       ▼
  output/（成品素材）
```

### 技术栈

| 组件 | 用途 | PHP 对照 |
|------|------|---------|
| Python 3.10+ | 运行环境 | PHP 8.x |
| requests | HTTP 请求 | Guzzle |
| openai SDK | 大模型 API 调用 | 自己用 Guzzle 封装 |
| FastAPI | Web 框架 | Laravel/ThinkPHP |
| uvicorn | ASGI 服务器 | Nginx + PHP-FPM |
| pydantic | 数据校验 | FormRequest |
| python-dotenv | .env 加载 | Laravel 自动加载 |
| ComfyUI | AI 生图引擎 | 无（Stable Diffusion WebUI） |

### 项目目录结构

```
wig_ai_studio/
├── main.py                  # FastAPI 入口
├── run.py                   # 命令行入口
├── config.py                # 配置文件
├── requirements.txt         # 依赖清单
├── .env                     # 环境变量（不提交 Git）
├── .gitignore
├── data/
│   └── products.json        # 产品数据
├── core/
│   ├── __init__.py
│   ├── comfyui_client.py    # ComfyUI API 客户端
│   ├── llm_client.py        # 大模型客户端
│   └── pipeline.py          # 主流程编排
├── workflows/
│   └── txt2img.json         # ComfyUI 工作流模板
└── output/
    ├── images/              # 生成的图片
    └── results.json         # 输出结果
```

> 这个分层你应该很熟悉——跟 Laravel 的 `app/Services`、`config/`、`storage/` 思路一样，只是 Python 用包（package）代替命名空间。

---

## 二、环境准备

### 2.1 创建项目

```bash
mkdir wig_ai_studio && cd wig_ai_studio
python -m venv .venv

# Windows CMD 激活：
.venv\Scripts\activate
# Windows PowerShell：
.venv\Scripts\Activate.ps1

# 建目录
mkdir core data workflows output\images
```

### 2.2 requirements.txt

```txt
fastapi>=0.104.0
uvicorn>=0.24.0
openai>=1.0.0
requests>=2.31.0
pydantic>=2.0.0
python-multipart>=0.0.6
python-dotenv>=1.0.0
```

```bash
pip install -r requirements.txt
```

### 2.3 前置条件

- ComfyUI 已安装并运行在 `http://127.0.0.1:8188`
- 一个大模型 API Key（DeepSeek 或通义千问）
- 在 ComfyUI 界面搭好文生图工作流，并**点 "Save (API Format)" 导出**为 `workflows/txt2img.json`

> ⚠️ 一定要点 **Save (API Format)**，不是普通的 Save。普通保存的 JSON 包含节点坐标等界面布局信息，API 不能直接用。

---

## 三、配置文件

### config.py

```python
"""
项目配置
对应 Laravel 的 .env + config/ 目录
"""
import os
from pathlib import Path
from dotenv import load_dotenv

# 加载 .env 文件
# Laravel 框架启动时自动加载，Python 需要手动调一次
# 这行必须在 os.getenv() 之前执行
load_dotenv()

# ===== 路径配置 =====
BASE_DIR = Path(__file__).parent
DATA_DIR = BASE_DIR / "data"
WORKFLOWS_DIR = BASE_DIR / "workflows"
OUTPUT_DIR = BASE_DIR / "output"
IMAGES_DIR = OUTPUT_DIR / "images"

for d in [DATA_DIR, WORKFLOWS_DIR, OUTPUT_DIR, IMAGES_DIR]:
    d.mkdir(parents=True, exist_ok=True)

# ===== ComfyUI 配置 =====
COMFYUI_URL = os.getenv("COMFYUI_URL", "http://127.0.0.1:8188")
COMFYUI_TIMEOUT = 300

# ===== 大模型配置 =====
LLM_API_KEY = os.getenv("LLM_API_KEY", "")
LLM_BASE_URL = os.getenv("LLM_BASE_URL", "https://api.deepseek.com")
LLM_MODEL = os.getenv("LLM_MODEL", "deepseek-chat")

# ===== 生成配置 =====
IMAGE_WIDTH = 1024
IMAGE_HEIGHT = 1024
```

### .env 文件

```env
COMFYUI_URL=http://127.0.0.1:8188
LLM_API_KEY=sk-你的真实密钥
LLM_BASE_URL=https://api.deepseek.com
LLM_MODEL=deepseek-chat
```

### .gitignore

```gitignore
.env
.venv/
__pycache__/
output/images/
*.pyc
```

> ⚠️ **踩坑提醒：`.env` 不自动生效**
>
> Laravel 框架启动时会自动加载 `.env`，你直接用 `env('KEY')` 就能读到。Python 没有这个机制，`os.getenv()` 只读系统环境变量，不会主动找 `.env` 文件。必须装 `python-dotenv` 包，并在配置开头调一次 `load_dotenv()`，否则你写在 `.env` 里的配置全部读不到，程序一直用默认值。
>
> 这是我实际联调时踩的第一个坑——代码跑起来没报错，但 API Key 一直是空的，排查了半天才发现 `.env` 根本没被加载。

---

## 四、ComfyUI API 客户端

这是今天的核心模块。ComfyUI 提供 HTTP API，流程分三步：

1. **提交工作流**：`POST /prompt`，拿到 `prompt_id`
2. **轮询状态**：`GET /history/{prompt_id}`，等任务完成
3. **下载图片**：`GET /view?filename=xxx`，保存到本地

### 4.1 工作流 JSON 结构

导出的 API 格式 JSON 长这样（以实际工作流为准）：

```json
{
  "3": {
    "class_type": "KSampler",
    "inputs": {
      "seed": 12345, "steps": 20, "cfg": 8,
      "sampler_name": "euler", "scheduler": "normal",
      "denoise": 1,
      "model": ["4", 0], "positive": ["6", 0],
      "negative": ["7", 0], "latent_image": ["5", 0]
    }
  },
  "4": {
    "class_type": "CheckpointLoaderSimple",
    "inputs": { "ckpt_name": "sdXL_v10VAEFix.safetensors" }
  },
  "5": {
    "class_type": "EmptyLatentImage",
    "inputs": { "width": 1024, "height": 1024, "batch_size": 1 }
  },
  "6": {
    "class_type": "CLIPTextEncode",
    "inputs": { "text": "positive prompt", "clip": ["4", 1] }
  },
  "7": {
    "class_type": "CLIPTextEncode",
    "inputs": { "text": "negative prompt", "clip": ["4", 1] }
  },
  "8": {
    "class_type": "VAEDecode",
    "inputs": { "samples": ["3", 0], "vae": ["4", 2] }
  },
  "9": {
    "class_type": "SaveImage",
    "inputs": { "filename_prefix": "wig", "images": ["8", 0] }
  }
}
```

关键点：
- 每个数字（`"3"`、`"4"`...）是节点 ID
- `inputs` 里的值可以动态修改（提示词、种子、尺寸等）
- `["4", 0]` 这种数组表示"连接到节点 4 的第 0 个输出"

### 4.2 comfyui_client.py

```python
"""
ComfyUI API 客户端
负责提交生图任务、等待完成、下载图片
"""
import json
import time
import uuid
import requests
from pathlib import Path
from typing import Optional

import sys
sys.path.insert(0, str(Path(__file__).parent.parent))
import config


# 默认反向提示词（放在这里，因为它是图片生成相关配置）
DEFAULT_NEGATIVE_PROMPT = (
    "low quality, blurry, distorted, deformed, "
    "ugly, bad anatomy, extra limbs, watermark, "
    "text, signature, jpeg artifacts"
)


class ComfyUIClient:
    """ComfyUI API 客户端"""

    def __init__(self, base_url: str = None):
        self.base_url = (base_url or config.COMFYUI_URL).rstrip("/")
        self.client_id = str(uuid.uuid4())
        self.session = requests.Session()

    def _get(self, path: str, **kwargs):
        """GET 请求封装"""
        url = f"{self.base_url}{path}"
        resp = self.session.get(
            url, timeout=config.COMFYUI_TIMEOUT, **kwargs
        )
        resp.raise_for_status()
        return resp

    def _post(self, path: str, payload: dict):
        """
        POST 请求封装
        显式序列化 + 设置 Content-Type，避免 ComfyUI 解析失败
        """
        url = f"{self.base_url}{path}"
        data = json.dumps(payload).encode("utf-8")
        headers = {"Content-Type": "application/json"}
        resp = self.session.post(
            url, data=data, headers=headers,
            timeout=config.COMFYUI_TIMEOUT
        )
        if resp.status_code >= 400:
            print(f"[ComfyUI 错误] {resp.status_code}")
            print(f"[响应内容] {resp.text[:2000]}")
            resp.raise_for_status()
        return resp

    def load_workflow(self, workflow_name: str) -> dict:
        """加载工作流模板 JSON"""
        path = config.WORKFLOWS_DIR / workflow_name
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)

    def queue_prompt(self, workflow: dict) -> str:
        """
        提交生图任务到 ComfyUI
        返回 prompt_id
        """
        payload = {
            "prompt": workflow,       # ← 注意：key 必须是 "prompt"
            "client_id": self.client_id
        }
        resp = self._post("/prompt", payload)
        data = resp.json()
        prompt_id = data.get("prompt_id")
        if not prompt_id:
            raise RuntimeError(f"提交任务失败: {data}")
        return prompt_id

    def wait_for_completion(
        self,
        prompt_id: str,
        poll_interval: float = 2.0,
        timeout: float = None
    ) -> dict:
        """轮询等待任务完成，返回输出信息"""
        timeout = timeout or config.COMFYUI_TIMEOUT
        start_time = time.time()

        while True:
            elapsed = time.time() - start_time
            if elapsed > timeout:
                raise TimeoutError(
                    f"生图超时（{timeout}秒），prompt_id: {prompt_id}"
                )

            try:
                resp = self._get(f"/history/{prompt_id}")
                history = resp.json()

                if prompt_id in history:
                    outputs = history[prompt_id].get("outputs", {})
                    status = history[prompt_id].get(
                        "status", {}
                    ).get("status_str", "")

                    if status == "error":
                        raise RuntimeError(
                            f"ComfyUI 执行出错: {history[prompt_id]}"
                        )
                    if outputs:
                        return outputs
            except requests.exceptions.ConnectionError:
                pass  # ComfyUI 可能正在处理，等一下重试

            time.sleep(poll_interval)

    def download_image(
        self, filename: str, subfolder: str,
        image_type: str, save_path: Path
    ) -> Path:
        """下载生成的图片"""
        params = {
            "filename": filename,
            "subfolder": subfolder,
            "type": image_type
        }
        resp = self._get("/view", params=params, stream=True)

        save_path.parent.mkdir(parents=True, exist_ok=True)
        with open(save_path, "wb") as f:
            for chunk in resp.iter_content(chunk_size=8192):
                f.write(chunk)
        return save_path

    def extract_images(self, outputs: dict) -> list:
        """从 ComfyUI 输出中提取图片信息"""
        images = []
        for node_id, node_output in outputs.items():
            if "images" in node_output:
                for img in node_output["images"]:
                    images.append({
                        "filename": img["filename"],
                        "subfolder": img.get("subfolder", ""),
                        "type": img.get("type", "output")
                    })
        return images

    def generate(
        self, workflow: dict, save_dir: Path,
        filename_prefix: str = "wig"
    ) -> list:
        """完整生图流程：提交 → 等待 → 下载"""
        prompt_id = self.queue_prompt(workflow)
        print(f"  已提交任务: {prompt_id}")

        outputs = self.wait_for_completion(prompt_id)
        print(f"  任务完成，正在下载图片...")

        images_info = self.extract_images(outputs)

        saved_paths = []
        for i, img_info in enumerate(images_info):
            save_name = f"{filename_prefix}_{i+1}.png"
            save_path = save_dir / save_name
            self.download_image(
                img_info["filename"],
                img_info["subfolder"],
                img_info["type"],
                save_path
            )
            saved_paths.append(save_path)
            print(f"  已保存: {save_path.name}")

        return saved_paths
```

> 💡 **设计思路**：这个类把 ComfyUI API 的底层细节全封装了。调用方只需 `load_workflow()` → 改提示词 → `generate()`，不用关心 HTTP、轮询、下载。跟你在 Laravel 里封装第三方 API Service 是一个套路。

### 4.3 工作流参数修改工具

不同产品有不同的提示词，需要动态修改工作流 JSON。把这段放到 `comfyui_client.py` 末尾：

```python
"""工作流参数修改工具"""
import copy
import random


def update_workflow_params(
    workflow: dict,
    positive_prompt: str = None,
    negative_prompt: str = None,
    width: int = None,
    height: int = None,
    seed: int = None,
    positive_node_id: str = "6",
    negative_node_id: str = "7",
    latent_node_id: str = "5",
    sampler_node_id: str = "3",
) -> dict:
    """
    一次性更新工作流的常用参数
    节点 ID 对应你导出的 API JSON 里的编号
    """
    wf = copy.deepcopy(workflow)  # 深拷贝，不污染原始模板

    if positive_prompt is not None:
        wf[positive_node_id]["inputs"]["text"] = positive_prompt
    if negative_prompt is not None:
        wf[negative_node_id]["inputs"]["text"] = negative_prompt
    if width is not None:
        wf[latent_node_id]["inputs"]["width"] = width
    if height is not None:
        wf[latent_node_id]["inputs"]["height"] = height
    if seed is not None:
        wf[sampler_node_id]["inputs"]["seed"] = seed

    return wf


def random_seed() -> int:
    """生成随机种子"""
    return random.randint(1, 2**32 - 1)
```

> ⚠️ **节点 ID 要对上**：上面的 `"6"`、`"7"` 等是默认工作流的节点 ID。你自己导出的 JSON 可能不同，打开文件找到对应的 CLIPTextEncode、EmptyLatentImage、KSampler 节点编号，改成实际值。

---

### 🔴 实战踩坑：ComfyUI 返回 "No prompt provided"

这是我联调时花了最长时间排查的坑，必须单独讲一下。

**现象**：文案生成正常，但图片生成报 400 错误：

```json
{"error": {"type": "no_prompt", "message": "No prompt provided"}, "node_errors": {}}
```

`node_errors` 为空，说明工作流内容本身没问题。但 ComfyUI 说"No prompt provided"——它根本没收到工作流数据。

**排查过程**：我先把请求体完整打印出来，确认 JSON 数据是对的。又用 curl 手动发同样的请求，居然成功了。那问题一定出在 Python 的 requests 库上。

最终发现两个问题叠加：

**坑 1：payload 的 key 写错了**

```python
# ❌ 错误写法
payload = {
    "workflow": workflow,   # ComfyUI 不认 "workflow" 这个 key
    "client_id": self.client_id,
}

# ✅ 正确写法
payload = {
    "prompt": workflow,     # 必须是 "prompt"
    "client_id": self.client_id,
}
```

ComfyUI 的 `/prompt` 接口要求请求体里的字段名就叫 `"prompt"`，不是 `"workflow"`。这个在官方文档里没写清楚，不看源码根本不知道。

**坑 2：requests.post() 的位置参数顺序**

```python
# ❌ 错误写法（header 被当成了 json 参数）
resp = self.session.post(url, data, header, timeout=300)
```

`requests.Session.post()` 的函数签名是：

```python
post(url, data=None, json=None, **kwargs)
```

第三个位置参数是 `json`，不是 `headers`！所以 `header` 字典被传给了 `json` 参数。当 `json` 参数不为 None 时，requests 会忽略 `data`，转而序列化 `json` 参数（也就是你的 header 字典）当请求体发出去。结果 ComfyUI 收到的是 `{"Content-Type": "application/json"}`，当然说"No prompt provided"。

```python
# ✅ 正确写法：用关键字参数
resp = self.session.post(
    url,
    data=data,           # 显式序列化的 JSON bytes
    headers=headers,     # 关键字参数传 headers
    timeout=300
)
```

**经验总结**：
1. 用 requests 时，`headers` 永远用关键字参数传，不要用位置参数
2. 调第三方 API 遇到 400，先把请求体和响应体都打印出来
3. `node_errors: {}` + `"No prompt provided"` 的组合，99% 是请求体没正确到达，不是工作流内容问题

> 💡 **PHP 对照**：PHP 里用 Guzzle 的话 `$client->post($url, ['json' => $data, 'headers' => [...]])`，headers 和 body 都在 options 数组里显式写，不会因为参数位置搞混。Python requests 的位置参数顺序坑就坑在 `data` 和 `json` 挨着，很容易误传。

---

## 五、大模型文案客户端

Day 3 学过调用大模型 API，这里封装成可复用的客户端。创建 `core/llm_client.py`：

```python
"""
大模型 API 客户端
负责生成产品文案：标题、卖点、描述、图片提示词
"""
import json
from openai import OpenAI
from pathlib import Path

import sys
sys.path.insert(0, str(Path(__file__).parent.parent))
import config


class LLMClient:
    """大模型 API 客户端"""

    def __init__(self):
        self.client = OpenAI(
            api_key=config.LLM_API_KEY,
            base_url=config.LLM_BASE_URL
        )
        self.model = config.LLM_MODEL

    def _chat(self, system_prompt: str, user_prompt: str) -> str:
        """基础对话方法"""
        response = self.client.chat.completions.create(
            model=self.model,
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_prompt}
            ],
            temperature=0.7,
            timeout=60
        )
        return response.choices[0].message.content.strip()

    def generate_title(self, product: dict) -> str:
        """生成英文产品标题"""
        system = (
            "你是跨境电商假发类目的资深运营专家。"
            "根据产品信息生成一个吸引人的英文产品标题，"
            "长度50-80个字符，包含核心关键词。"
            "只返回标题文本，不要加引号或其他内容。"
        )
        user = (
            f"产品名称：{product.get('name', '')}\n"
            f"长度：{product.get('length', '')}英寸\n"
            f"材质：{product.get('material', '')}\n"
            f"颜色：{product.get('color', '')}\n"
            f"款式：{product.get('style', '')}\n"
            "请生成产品标题。"
        )
        return self._chat(system, user)

    def generate_selling_points(self, product: dict) -> list:
        """生成 5 条核心卖点，返回列表"""
        system = (
            "你是跨境电商假发类目的资深运营专家。"
            "根据产品信息生成5条核心卖点，每条15-25个词。"
            "以JSON数组格式返回，不要包含其他内容。"
            '格式示例：["卖点1", "卖点2", "卖点3"]'
        )
        user = (
            f"产品名称：{product.get('name', '')}\n"
            f"长度：{product.get('length', '')}英寸\n"
            f"材质：{product.get('material', '')}\n"
            f"价格定位：{product.get('price_range', '中端')}\n"
            "请生成5条卖点。"
        )
        text = self._chat(system, user)

        # 解析 JSON（处理大模型可能返回 ```json ... ``` 的情况）
        text = text.strip()
        if text.startswith("```"):
            lines = text.split("\n")
            text = "\n".join(lines[1:-1])
        return json.loads(text)

    def generate_description(self, product: dict) -> str:
        """生成产品详细描述"""
        system = (
            "你是跨境电商假发类目的资深文案专家。"
            "根据产品信息写一段200-300词的英文产品描述，"
            "风格：专业但不生硬，突出材质和佩戴体验，"
            "包含适用场景和搭配建议。"
        )
        user = (
            f"产品名称：{product.get('name', '')}\n"
            f"长度：{product.get('length', '')}英寸\n"
            f"材质：{product.get('material', '')}\n"
            f"颜色：{product.get('color', '')}\n"
            f"款式特点：{product.get('features', '')}\n"
            "请写一段详细的产品描述。"
        )
        return self._chat(system, user)

    def generate_image_prompt(self, product: dict) -> str:
        """根据产品信息生成 ComfyUI 文生图提示词"""
        system = (
            "你是AI绘画提示词专家。"
            "根据假发产品信息生成英文文生图提示词。\n"
            "要求：\n"
            "1. 描述模特佩戴这款假发的效果\n"
            "2. 包含发型、颜色、长度、质感\n"
            "3. 包含拍摄场景和光线\n"
            "4. 用逗号分隔的关键词短语\n"
            "5. 核心特征放最前面\n"
            "6. 只返回提示词，不要其他内容"
        )
        user = (
            f"产品：{product.get('name', '')}\n"
            f"长度：{product.get('length', '')}英寸\n"
            f"材质：{product.get('material', '')}\n"
            f"颜色：{product.get('color', '')}\n"
            f"款式：{product.get('style', '')}\n"
            "请生成文生图提示词。"
        )
        return self._chat(system, user)

    def generate_full_content(self, product: dict) -> dict:
        """一次性生成全部文案"""
        print(f"  正在生成标题...")
        title = self.generate_title(product)

        print(f"  正在生成卖点...")
        selling_points = self.generate_selling_points(product)

        print(f"  正在生成描述...")
        description = self.generate_description(product)

        print(f"  正在生成图片提示词...")
        image_prompt = self.generate_image_prompt(product)

        return {
            "title": title,
            "selling_points": selling_points,
            "description": description,
            "image_prompt": image_prompt
        }
```

> 💡 **PHP 对照**：这个类就像 Laravel 里的一个 Service 类。你可能写过 `AiCopywriterService`，里面封装各种文案生成方法。Python 写法更简洁，但思路完全一样——构造函数初始化客户端，每个方法对应一个业务能力，`generate_full_content` 是编排方法。

---

## 六、主流程编排

把 ComfyUI 客户端和大模型客户端串起来。创建 `core/pipeline.py`：

```python
"""
主流程编排
把产品数据、文案生成、图片生成串起来
"""
import json
import time
from pathlib import Path
from datetime import datetime

import sys
sys.path.insert(0, str(Path(__file__).parent.parent))
import config
from core.comfyui_client import (
    ComfyUIClient,
    update_workflow_params,
    random_seed,
    DEFAULT_NEGATIVE_PROMPT
)
from core.llm_client import LLMClient


class ContentPipeline:
    """内容生成流水线"""

    def __init__(self):
        self.comfyui = ComfyUIClient()
        self.llm = LLMClient()
        self.workflow_template = self.comfyui.load_workflow("txt2img.json")

    def process_product(
        self,
        product: dict,
        generate_image: bool = True,
        generate_copy: bool = True
    ) -> dict:
        """处理单个产品"""
        product_id = product.get("id", 0)
        product_name = product.get("name", f"product_{product_id}")

        print(f"\n{'='*50}")
        print(f"处理产品: {product_name} (ID: {product_id})")
        print(f"{'='*50}")

        result = {
            "id": product_id,
            "name": product_name,
            "original_data": product,
            "processed_at": datetime.now().isoformat(),
            "content": {},
            "images": []
        }

        # 1. 生成文案
        if generate_copy:
            try:
                content = self.llm.generate_full_content(product)
                result["content"] = content
                print(f"  ✅ 文案生成完成")
            except Exception as e:
                print(f"  ❌ 文案生成失败: {e}")
                result["content_error"] = str(e)

        # 2. 生成图片
        if generate_image:
            try:
                prompt = (
                    result["content"].get("image_prompt")
                    or product.get("prompt", "")
                )
                if prompt:
                    image_paths = self._generate_images(
                        prompt=prompt,
                        product_name=product_name,
                        product_id=product_id
                    )
                    result["images"] = [str(p) for p in image_paths]
                    print(f"  ✅ 图片生成完成，共 {len(image_paths)} 张")
                else:
                    print(f"  ⚠️ 没有提示词，跳过生图")
            except Exception as e:
                print(f"  ❌ 图片生成失败: {e}")
                result["image_error"] = str(e)

        return result

    def _generate_images(
        self, prompt: str, product_name: str,
        product_id: int, num_images: int = 1
    ) -> list:
        """为一个产品生成图片"""
        safe_name = "".join(
            c for c in product_name
            if c.isalnum() or c in ("_", "-")
        )
        product_dir = config.IMAGES_DIR / f"{product_id}_{safe_name}"
        product_dir.mkdir(parents=True, exist_ok=True)

        saved_paths = []
        for i in range(num_images):
            workflow = update_workflow_params(
                self.workflow_template,
                positive_prompt=prompt,
                negative_prompt=DEFAULT_NEGATIVE_PROMPT,
                width=config.IMAGE_WIDTH,
                height=config.IMAGE_HEIGHT,
                seed=random_seed()
            )
            prefix = f"wig_{product_id}_{i+1}"
            paths = self.comfyui.generate(
                workflow=workflow,
                save_dir=product_dir,
                filename_prefix=prefix
            )
            saved_paths.extend(paths)
            if i < num_images - 1:
                time.sleep(1)

        return saved_paths

    def process_batch(
        self,
        products: list,
        generate_image: bool = True,
        generate_copy: bool = True,
        delay_between: float = 2.0
    ) -> list:
        """批量处理多个产品"""
        results = []
        total = len(products)

        print(f"\n开始批量处理，共 {total} 个产品")
        print(f"文案生成: {'开启' if generate_copy else '关闭'}")
        print(f"图片生成: {'开启' if generate_image else '关闭'}")

        for i, product in enumerate(products, 1):
            print(f"\n[{i}/{total}]", end="")
            result = self.process_product(
                product,
                generate_image=generate_image,
                generate_copy=generate_copy
            )
            results.append(result)
            if i < total and delay_between > 0:
                time.sleep(delay_between)

        self._save_results(results)
        self._print_summary(results)
        return results

    def _save_results(self, results: list):
        """保存结果到 JSON"""
        output_path = config.OUTPUT_DIR / "results.json"
        with open(output_path, "w", encoding="utf-8") as f:
            json.dump(results, f, ensure_ascii=False, indent=2)
        print(f"\n结果已保存到: {output_path}")

    def _print_summary(self, results: list):
        """打印处理汇总"""
        total = len(results)
        copy_ok = sum(1 for r in results if r.get("content"))
        image_ok = sum(1 for r in results if r.get("images"))

        print(f"\n{'='*50}")
        print(f"批量处理完成")
        print(f"{'='*50}")
        print(f"总产品数: {total}")
        print(f"文案成功: {copy_ok}")
        print(f"图片成功: {image_ok}")
        print(f"输出目录: {config.OUTPUT_DIR}")
```

别忘了 `core/__init__.py`（空文件就行），Python 才会把 `core/` 当作包：

```python
# core/__init__.py
```

> 💡 **PHP 对照**：`__init__.py` 类似 PHP 的自动加载标识——有了它 Python 才知道这个目录是可以 import 的包。文件存在就行，不需要写内容。

---

## 七、产品数据

创建 `data/products.json`：

```json
[
  {
    "id": 1,
    "name": "渐变棕色长卷发",
    "length": 22,
    "material": "真人发",
    "color": "Ombre Brown",
    "style": "Body Wave",
    "features": "前蕾丝设计，自然发际线，可烫染",
    "price_range": "中高端"
  },
  {
    "id": 2,
    "name": "黑色短款波波头",
    "length": 10,
    "material": "高温丝",
    "color": "Natural Black",
    "style": "Straight Bob",
    "features": "机织透气网帽，日常通勤款",
    "price_range": "入门"
  },
  {
    "id": 3,
    "name": "金色大波浪",
    "length": 26,
    "material": "真人发",
    "color": "Honey Blonde",
    "style": "Loose Wave",
    "features": "全蕾丝手工编织，可自由分路",
    "price_range": "高端"
  }
]
```

字段可以根据你的实际产品调整，大模型会根据这些字段生成对应文案。

---

## 八、命令行入口

创建 `run.py`：

```python
"""
命令行入口
用法:
  python run.py                # 处理所有产品
  python run.py --copy-only    # 只生成文案
  python run.py --image-only   # 只生成图片
  python run.py --id 2         # 只处理 ID=2 的产品
"""
import argparse
import json
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).parent))

import config
from core.pipeline import ContentPipeline


def load_products() -> list:
    path = config.DATA_DIR / "products.json"
    with open(path, "r", encoding="utf-8") as f:
        return json.load(f)


def main():
    parser = argparse.ArgumentParser(
        description="假发产品 AI 素材批量生成工具"
    )
    parser.add_argument("--copy-only", action="store_true")
    parser.add_argument("--image-only", action="store_true")
    parser.add_argument("--id", type=int)
    args = parser.parse_args()

    products = load_products()

    if args.id:
        products = [p for p in products if p.get("id") == args.id]
        if not products:
            print(f"未找到 ID={args.id} 的产品")
            return

    pipeline = ContentPipeline()
    pipeline.process_batch(
        products,
        generate_image=not args.copy_only,
        generate_copy=not args.image_only
    )
    print("\n🎉 全部完成！")


if __name__ == "__main__":
    main()
```

### 运行测试

```bash
# 先只跑文案，确认大模型 API 正常
python run.py --copy-only

# 文案没问题了，跑一个产品的完整流程
python run.py --id 1

# 全部产品
python run.py
```

成功的输出大致是：

```
开始批量处理，共 1 个产品
文案生成: 开启
图片生成: 开启

[1/1]
==================================================
处理产品: 渐变棕色长卷发 (ID: 1)
==================================================
  正在生成标题...
  正在生成卖点...
  正在生成描述...
  正在生成图片提示词...
  ✅ 文案生成完成
  已提交任务: a1b2c3d4-...
  任务完成，正在下载图片...
  已保存: wig_1_1_1.png
  ✅ 图片生成完成，共 1 张

结果已保存到: output\results.json
🎉 全部完成！
```

去 `output/images/` 看图片，去 `output/results.json` 看文案。

> 🏆 到这里你已经有一个能跑的 AI 批量生成工具了。PHP 时代做同样的事，你得用 curl 拼 ComfyUI 的 WebSocket、用 Guzzle 调大模型、写一堆异步队列。Python 用 requests + openai SDK，几百行搞定。

---

## 九、FastAPI 服务封装

命令行能跑了，用 Day 4 学的 FastAPI 封装成 Web 服务。创建 `main.py`：

```python
"""
FastAPI 服务入口
启动: uvicorn main:app --reload --port 8000
文档: http://localhost:8000/docs
"""
import sys
import uuid
from pathlib import Path
from datetime import datetime
from typing import Optional, List

from fastapi import FastAPI, BackgroundTasks, HTTPException
from pydantic import BaseModel, Field

sys.path.insert(0, str(Path(__file__).parent))

import config
from core.pipeline import ContentPipeline

app = FastAPI(
    title="假发 AI 素材生成服务",
    description="批量生成假发产品图片和文案的 API 服务",
    version="1.0.0"
)

pipeline = ContentPipeline()
tasks: dict = {}  # 任务状态（生产环境用 Redis）


# ===== 数据模型 =====

class ProductInput(BaseModel):
    id: int = Field(..., description="产品 ID")
    name: str = Field(..., description="产品名称")
    length: Optional[int] = None
    material: Optional[str] = None
    color: Optional[str] = None
    style: Optional[str] = None
    features: Optional[str] = None
    price_range: Optional[str] = "中端"
    prompt: Optional[str] = Field(
        None, description="自定义图片提示词"
    )


class BatchRequest(BaseModel):
    products: List[ProductInput]
    generate_image: bool = True
    generate_copy: bool = True


# ===== 路由 =====

@app.get("/")
def root():
    return {
        "service": "假发 AI 素材生成服务",
        "version": "1.0.0",
        "docs": "/docs",
        "comfyui_online": _check_comfyui()
    }


@app.get("/health")
def health():
    comfyui_ok = _check_comfyui()
    return {
        "status": "ok" if comfyui_ok else "degraded",
        "comfyui_connected": comfyui_ok
    }


@app.post("/api/generate/copy")
def generate_copy(product: ProductInput):
    """只生成文案"""
    try:
        content = pipeline.llm.generate_full_content(
            product.model_dump()
        )
        return content
    except Exception as e:
        raise HTTPException(
            status_code=500, detail=f"文案生成失败: {str(e)}"
        )


@app.post("/api/generate/single")
def generate_single(product: ProductInput):
    """处理单个产品（同步等待，约 10-30 秒）"""
    try:
        return pipeline.process_product(product.model_dump())
    except Exception as e:
        raise HTTPException(
            status_code=500, detail=f"处理失败: {str(e)}"
        )


@app.post("/api/generate/batch")
async def generate_batch(
    req: BatchRequest,
    background_tasks: BackgroundTasks
):
    """批量处理（异步后台执行）"""
    task_id = str(uuid.uuid4())
    tasks[task_id] = {
        "status": "pending",
        "total": len(req.products),
        "completed": 0,
        "results": [],
        "created_at": None
    }
    background_tasks.add_task(
        _run_batch_task,
        task_id,
        [p.model_dump() for p in req.products],
        req.generate_image,
        req.generate_copy
    )
    return {
        "task_id": task_id,
        "status": "pending",
        "total": len(req.products),
        "message": "任务已提交，通过 /api/task/{task_id} 查询进度"
    }


@app.get("/api/task/{task_id}")
def get_task_status(task_id: str):
    """查询批量任务状态"""
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="任务不存在")
    task = tasks[task_id]
    return {
        "task_id": task_id,
        "status": task["status"],
        "total": task["total"],
        "completed": task["completed"],
        "progress": f"{task['completed']}/{task['total']}",
        "results": (
            task["results"] if task["status"] == "completed" else []
        )
    }


# ===== 内部函数 =====

def _check_comfyui() -> bool:
    import requests
    try:
        resp = requests.get(
            f"{config.COMFYUI_URL}/system_stats", timeout=5
        )
        return resp.status_code == 200
    except Exception:
        return False


def _run_batch_task(
    task_id: str, products: list,
    generate_image: bool, generate_copy: bool
):
    tasks[task_id]["status"] = "running"
    tasks[task_id]["created_at"] = datetime.now().isoformat()

    results = []
    for i, product in enumerate(products):
        try:
            result = pipeline.process_product(
                product,
                generate_image=generate_image,
                generate_copy=generate_copy
            )
            results.append(result)
        except Exception as e:
            results.append({
                "id": product.get("id", 0),
                "name": product.get("name", ""),
                "error": str(e)
            })
        tasks[task_id]["completed"] = i + 1

    tasks[task_id]["status"] = "completed"
    tasks[task_id]["results"] = results


if __name__ == "__main__":
    import uvicorn
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

### 启动并测试

```bash
uvicorn main:app --reload --port 8000
```

打开 `http://localhost:8000/docs`，自动生成的接口文档可以直接测试：

1. `GET /` 确认服务和 ComfyUI 在线
2. `POST /api/generate/copy` 只生成文案
3. `POST /api/generate/single` 处理单个产品
4. `POST /api/generate/batch` 批量提交，拿 task_id
5. `GET /api/task/{task_id}` 查进度

> 💡 **PHP 对照**：这就是一个完整的 Python 后端服务。`main.py` 是路由入口（相当于 `routes/api.php` + 控制器），`core/` 是 Services 目录，`config.py` 是配置文件。区别是 FastAPI 自带接口文档、自带参数校验、原生支持异步。

---

## 十、Laravel vs FastAPI 项目结构对照

| Laravel | 本项目 | 作用 |
|---------|--------|------|
| `routes/api.php` | `main.py` 路由装饰器 | 路由定义 |
| `app/Http/Controllers/` | `main.py` 路由函数 | 请求处理 |
| `app/Services/` | `core/pipeline.py` | 业务逻辑编排 |
| `app/Services/AiService.php` | `core/llm_client.py` | AI API 调用 |
| `app/Services/ComfyUIService.php` | `core/comfyui_client.py` | 第三方 API |
| `config/services.php` | `config.py` | 配置 |
| `.env` | `.env` + `python-dotenv` | 环境变量 |
| `app/Models/` | Pydantic BaseModel | 数据模型/校验 |
| `database/` | `data/` | 数据存储 |
| `storage/app/` | `output/` | 文件输出 |
| `composer.json` | `requirements.txt` | 依赖管理 |
| `php artisan serve` | `uvicorn main:app` | 启动开发服务器 |

| 方面 | Laravel/ThinkPHP | Python + FastAPI |
|------|-----------------|------------------|
| 路由 | 路由文件集中定义 | 装饰器就近定义 |
| 参数校验 | FormRequest 类 | Pydantic 类型注解 |
| 接口文档 | 需装 swagger 包 | 自动生成 |
| 异步 | 队列 + Worker | 原生 async/await |
| AI SDK | Guzzle 手写 curl | openai 官方 SDK |
| .env 加载 | 框架自动 | 需手动 load_dotenv() |
| 项目初始化 | composer create-project | 手动建目录 |

---

## 十一、进阶方向

项目能跑了，以下是可以继续迭代的方向：

### 11.1 接入 LoRA

你已经训练了自己的假发 LoRA，在工作流 JSON 里加一个 `LoraLoader` 节点：

```json
"10": {
    "class_type": "LoraLoader",
    "inputs": {
        "lora_name": "wig_gradient_curly.safetensors",
        "strength_model": 0.8,
        "strength_clip": 0.8,
        "model": ["4", 0],
        "clip": ["4", 1]
    }
}
```

把 KSampler 的 model 和 CLIPTextEncode 的 clip 改成 `["10", 0]` 和 `["10", 1]`，就能用 LoRA 生成特定款式的假发图了。

### 11.2 图生图换背景

白底产品图换场景背景，工作流里把 `EmptyLatentImage` 换成 `LoadImage` + `VAEEncode`，`denoise` 设在 0.5-0.65 之间。ComfyUI 上传图片用 `POST /upload/image` 接口。

### 11.3 生产化改造

- 任务状态从内存 `dict` 换成 Redis + Celery
- 图片存阿里云 OSS / AWS S3
- 产品数据接 PostgreSQL 或 MySQL
- 加 Vue/React 前端，支持 Excel 批量导入
- 对接 Shopify Admin API 自动上新

---

## 十二、5 天学习回顾

恭喜你走到这里。5 天前你可能还觉得 Python 是个陌生的东西，现在你已经：

| 天 | 学到了什么 | 对应能力 |
|----|-----------|---------|
| Day 1 | Python 语法 + 数据结构 + OOP | 能写 Python 脚本 |
| Day 2 | HTTP 请求 + JSON 处理 | 能调任何第三方 API |
| Day 3 | 大模型 API 调用 | 能接入 AI 能力 |
| Day 4 | FastAPI Web 服务 | 能搭建后端 API |
| Day 5 | 综合实战 | 能做完整的 AI 应用 |

这 5 天的内容，本质上是一套**「AI 时代全栈开发」的最小闭环**：
- **Python 语法**是基础工具
- **HTTP 请求**是连接一切的胶水
- **大模型 API**是智能引擎
- **FastAPI**是对外服务的窗口
- **ComfyUI API**是视觉生成的引擎

你在 PHP 时代积累的工程能力——分层设计、错误处理、API 设计、业务理解——全部可以迁移到 Python。语法换了，思维没变。

### 这 5 天我踩过的坑

作为一个 PHP 老手，我在学习过程中踩了不少坑，列出来帮你避坑：

1. **`.env` 不自动加载**：Python 不像 Laravel 自动加载 `.env`，必须装 `python-dotenv` 并手动调 `load_dotenv()`
2. **requests.post() 的位置参数**：`post(url, data, json, **kwargs)` 的第三个参数是 `json` 不是 `headers`，headers 必须用关键字参数传
3. **ComfyUI API 的 key 是 `"prompt"`**：不是 `"workflow"`，不看源码不知道
4. **`__init__.py` 不能忘**：没有它 Python 不认这个目录是包
5. **Python 进程常驻内存**：模块级变量不像 PHP 每次请求重建，而是进程启动时初始化一次，所有请求共享
6. **类型注解不是强制的**：Python 的 `-> dict` 只是提示，不像 PHP 的返回类型声明会强制校验

### 接下来做什么

1. 把这个项目跑起来，用你自己的产品数据试试
2. 加 LoRA、加图生图、对接电商平台，改成你需要的样子
3. 把代码放到 GitHub，作为你转型 Python/AI 方向的作品集项目
4. 开始投简历——你已经有了一个完整的 AI 应用项目经验

> 🏆 **5 天速成，搞定。** 你已经具备了用 Python + AI 解决实际业务问题的能力。剩下的就是多写多练，把这套能力变成肌肉记忆。PHP 给了你扎实的工程底子，Python + AI 给了你新的武器。两者结合，你比纯 Python 新手更有工程经验，比纯 PHP 开发者多了 AI 能力——这就是你的竞争力。

---

**系列完结。** 感谢阅读，如果对你有帮助，欢迎点赞、收藏、转发。有问题评论区交流。

*作者是 10 年 PHP 开发者，正在转型 Python + AI 方向。本系列是个人学习笔记，如有错误欢迎指正。*

---
