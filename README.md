# AI 私人厨师(Personal Chief)

拍一张食材照片,或输入手头食材清单,AI 自动识别食材、联网检索菜谱、按「营养 + 难度」打分排序,输出一份结构化的食谱推荐报告。

## 一句话架构

一个**前后端一体**的 Web 应用:后端 Python(FastAPI + LangChain/LangGraph)负责编排 AI 流程,前端是**预先构建好的 Next.js 页面**,由后端直接托管 —— 只需启动一个进程即可访问。

---

## 技术栈

| 层 | 技术 |
|---|---|
| Web 框架 | FastAPI + Uvicorn |
| AI 编排 | LangChain / LangGraph(Agent + 工具调用) |
| 大模型 | 通义千问 `qwen3-omni-flash`(多模态,支持图片理解) |
| 联网搜索 | Tavily(`langchain-tavily`) |
| 多轮记忆 | LangGraph Checkpointer(SQLite 持久化) |
| 对象存储 | 阿里云 OSS(预签名 URL 直传) |
| 前端 | Next.js(构建产物托管在 `static/`) |

---

## 端到端流程

```
浏览器(Next.js 页面, 8001 端口)
   │  ① 用户上传图片 / 输入文字
   ▼
FastAPI 托管页面 ── 前端自行调用后端 API
   │  ② GET /api/v1/oss/presign?filename=xx.jpg  → 拿到「预签名上传 URL」
   │  ③ 前端把图片直接传到阿里云 OSS(密钥不经过前端) → 得到可访问的图片 URL
   │  ④ POST /api/v1/chat/stream {message, image_url, thread_id}
   ▼
api/v1/chat.py  →  转发到 search_recipes()
   ▼
agents/personal_chief.py
   │  把文字 + 图片 URL 封装成 HumanMessage → agent.stream()
   ▼
LangGraph Agent 循环(qwen3-omni-flash + TavilySearch)
   │  模型读图识别食材 → 决定查菜谱 → 调用 web 搜索工具
   │  → 拿到结果 → 营养/难度打分排序 → 组织成报告文字
   ▼
以 SSE 流式(逐 token)返回 → 前端打字机效果
   │  同时每轮消息由 SqliteSaver 按 thread_id 写入 SQLite
   ▼
下次同 thread_id 再来消息 → 模型「记住」上下文(多轮对话)
```

---

## 目录结构

```
.
├── app/
│   ├── main.py                      # 入口：组装 FastAPI、注册路由、托管前端
│   ├── agents/
│   │   └── personal_chief.py        # 核心：初始化模型/工具/记忆，Agent 流式调用
│   ├── api/
│   │   └── v1/
│   │       ├── chat.py              # 对话路由（流式对话 / 查历史 / 清空会话）
│   │       └── oss.py               # OSS 预签名上传 URL
│   ├── models/
│   │   └── schemas.py               # Pydantic 请求体模型
│   ├── common/
│   │   └── logger.py                # 统一日志配置
│   └── static/                      # 前端构建产物(Next.js)，由后端托管
├── pyproject.toml                   # 依赖清单
├── uv.lock                          # 锁定的依赖版本
├── .env.example                     # 环境变量模板(复制为 .env 填入密钥)
├── .gitignore
└── README.md
```

---

## 快速开始

### 1. 安装依赖

项目使用 `uv` 管理依赖:

```bash
uv sync
```

### 2. 配置环境变量

```bash
cp .env.example .env   # Windows: copy .env.example .env
```

然后编辑 `.env`,填入真实密钥。**`.env` 已被 `.gitignore` 排除,不会提交。**

### 3. 启动(必须在项目根目录下)

```bash
# 方式一:直接用虚拟环境 Python
.venv\Scripts\python.exe -m app.main

# 方式二:先激活环境
.venv\Scripts\activate
python -m app.main
```

> ⚠️ 不要直接 `python app/main.py` 运行,会报 `ModuleNotFoundError: No module named 'app'`。必须用 `-m app.main` 以模块方式启动。

### 4. 访问

浏览器打开 <http://127.0.0.1:8001>

---

## API 说明

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/v1/chat/stream` | 流式对话(SSE),请求体 `{message, image_url?, thread_id}` |
| `GET` | `/api/v1/chat/messages?thread_id=` | 查询某会话历史消息 |
| `DELETE` | `/api/v1/chat/messages?thread_id=` | 清空某会话 |
| `GET` | `/api/v1/oss/presign?filename=xx.jpg` | 返回 OSS 预签名上传 URL + 可访问地址 |

---

## 核心设计点(面试可展开)

1. **为什么图片要先传 OSS 再给 AI?** 图片体积大,直接塞进请求会拖慢响应。用**预签名 URL**:后端签一个限时 1 小时、只允许上传该文件的 URL 给前端,前端直传阿里云,后端密钥全程不暴露。
2. **为什么用流式(SSE)?** AI 生成菜谱可能要数秒到数十秒。`agent.stream(stream_mode="messages")` 逐 token 产出,后端经 `StreamingResponse` 转发,用户立刻看到文字逐字出现。
3. **多轮记忆怎么实现?** 用 LangGraph 的 `SqliteSaver` 把每轮状态作为 checkpoint 落库,`thread_id` 即会话 ID。换 ID = 新对话,删 ID = 清空。
4. **如何约束大模型不胡编?** 在 `system_prompt` 里写死流程:「优先调用 web_search 检索,搜不到才允许自己发挥」,属于工程上对大模型输出的可控性手段。
