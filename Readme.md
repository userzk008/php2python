---
AIGC:
    Label: "1"
    ContentProducer: 001191110102MACQD9K64018705
    ProduceID: 7625947169182335247-data_volume/files/所有对话/主对话/Python5天速成/README.md
    ReservedCode1: ""
    ContentPropagator: 001191110102MACQD9K64028705
    PropagateID: 2056527926014187#1784166561968
    ReservedCode2: ""
---
# PHP 程序员的 Python 5 天速成指南

> 写给有 3 年+ PHP 经验、想快速上手 Python 的程序员。不教基础编程概念，只讲 PHP 到 Python 的关键差异和避坑指南。

## 📌 这个系列是做什么的

作为一个写了多年 PHP 的开发者，你在转型 Python 的时候不需要重新学"什么是变量""什么是循环"——你需要的是：

- **PHP 和 Python 的对应关系**：同样的事情，Python 里怎么写
- **转型踩坑点**：哪些地方容易犯浑、思维惯性会坑你
- **快速上手的路径**：5 天能跑通什么，先学什么后学什么

这个系列就是按这个思路写的。每天一个主题，每篇独立完整，可以按顺序学，也可以挑感兴趣的先看。

## 🎯 适合谁看

- ✅ 3 年+ PHP 开发经验，想快速上手 Python
- ✅ 正在考虑转型 AI 方向、需要调用大模型 API
- ✅ 想从 Laravel/ThinkPHP 切换到 Python Web 框架
- ❌ 零基础编程新手（建议先学编程基础）
- ❌ 已经熟悉 Python 的老手（没有基础语法教学）

## 📅 系列目录

### [Day 1：语法速通 + 转型避坑](./Day1-PHP程序员的Python转型指南.md)

从 PHP 视角快速过一遍 Python 核心语法，重点讲差异点。

- 变量与类型：动态类型、缩进即作用域
- 字符串、列表、字典：和 PHP 数组的区别
- 控制流：`for`、`while`、三元表达式
- 函数：默认参数、`*args`、`**kwargs`
- 列表推导式：Python 最优雅的特性之一
- 面向对象：class、`__init__`、继承
- 模块与包：`import` 的那些事
- 文件操作与异常处理

### [Day 2：HTTP 请求 + JSON 处理](./Day2-HTTP请求与JSON处理.md)

让 Python 联网。学会发 HTTP 请求、处理 JSON、调用第三方 API。

- `requests` 库：GET/POST 请求、带参数、加请求头
- `json=` 和 `data=` 的区别
- JSON 编解码、文件读写
- 错误处理：timeout、异常捕获
- 实战练习：天气查询、价格监控、批量生成产品 JSON

### [Day 3：10 行代码接入 AI 大模型](./Day3-10行代码接入AI大模型.md)

用 Python 调用大模型 API，完成文本对话、产品描述生成、结构化输出等任务。

- OpenAI 兼容接口：一套代码对接 DeepSeek/通义千问/智谱
- 三种角色：system、user、assistant
- 多轮对话：历史记忆管理
- 结构化输出：让 AI 返回 JSON
- 流式输出：打字机效果
- 错误处理与费用控制
- 实战练习：产品描述生成器、批量生成、简易聊天机器人

### [Day 4：FastAPI 搭建 API 服务（待更新）]

把你的 Python 脚本变成 Web 服务，对外提供 API。

- FastAPI 基础：路由、请求参数、响应模型
- 对比 Laravel/ThinkPHP 的路由系统
- 依赖注入与中间件
- Swagger 文档自动生成
- 实战：把 Day 3 的 AI 对话封装成 API 服务

### [Day 5：综合实战（待更新）]

把前 4 天的知识串起来，做一个完整的项目。

- ComfyUI API 自动化调用
- 批量图片生成工作流
- 产品图片自动生成 + 描述文案自动生成
- 完整项目结构搭建

## 🛠️ 环境要求

- **Python 版本**：3.10+（推荐 3.10.11）
- **操作系统**：Windows / macOS / Linux 均可
- **API Key**：至少准备一个大模型平台的 API Key（推荐 DeepSeek 或通义千问）

## 📖 阅读建议

1. **按顺序读**：Day 1 → Day 2 → Day 3 → Day 4 → Day 5，知识点逐步递进
2. **跟着敲代码**：每篇都有实战练习，动手跑一遍比看十遍强
3. **当速查手册用**：每篇末尾都有速查对照表和自检清单，忘了随时翻
4. **PHP 对照表**：每篇都有 PHP ↔ Python 的功能对照，快速建立映射

## 📝 关于作者

10 年+ PHP 开发经验，做过 Laravel、ThinkPHP 全栈开发，也在做假发电商。目前正在转型 Python + AI 方向，这个系列是我个人学习过程中的笔记整理。

如果你也是 PHP 转 Python，欢迎一起交流。有问题可以提 Issue，看到都会回复。

## 📄 License

本系列文章采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 协议发布。

欢迎转载和分享，转载请注明出处。

---

> 本内容由 Coze AI 生成，请遵循相关法律法规及《人工智能生成合成内容标识办法》使用与传播。
