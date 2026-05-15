# 小元 — 制造业智能客服系统

> 基于 **FastAPI + Agno + DeepSeek + Vue3** 的制造业领域智能客服机器人，支持订单查询、多轮对话记忆、流式响应。

---

## 项目简介

**这是一个什么系统？**

制造业企业智能客服聊天机器人，以"小元"的身份为企业提供 7x24 小时专业咨询服务。

**解决什么问题？**

- 制造业企业客服人力成本高、响应慢
- 客户无法实时查询订单状态、交期等信息
- 传统客服无法同时服务大量客户

**用到什么技术？**

| 类别 | 技术 |
|------|------|
| 后端 | Python + FastAPI（分层架构） |
| AI 框架 | Agno（Agent + 历史管理） |
| 大模型 | DeepSeek API（deepseek-chat） |
| 数据库 | SQLite（业务数据 + Agno 会话历史） |
| 前端 | Vue3 + Vite + Axios |

**核心能力：**
- 🔧 **Function Calling** — AI 自动识别意图，查询真实订单数据
- 🧠 **多轮记忆** — 按轮数记住最近 10 轮对话上下文
- ⚡ **流式输出** — SSE 打字机效果，逐字显示回复
- 📋 **会话管理** — 多会话切换、列表查看、一键删除

---

## 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| **后端语言** | Python 3.10+ | 运行环境 |
| **Web 框架** | FastAPI | 高性能异步 API 框架 |
| **AI Agent 框架** | Agno >= 2.0 | Agent 管理 + 对话历史持久化 |
| **大模型** | DeepSeek deepseek-chat | LLM 推理 + Function Calling |
| **ASGI 服务器** | Uvicorn | 异步服务器（支持热重载） |
| **数据库** | SQLite | 内置，零配置，两个库：`conversationsv2.db`（业务）、`agno_db.sqlite`（Agno框架） |
| **前端框架** | Vue 3.x | 渐进式 JS 框架 |
| **构建工具** | Vite 5.x | 快速开发服务器 |
| **HTTP 客户端** | Axios | 前端请求库 |

---

## 环境准备

### 必需软件

| 软件 | 版本要求 | 验证命令 |
|------|----------|----------|
| Python | >= 3.10 | `python --version` |
| Node.js | >= 16 | `node --version` |
| npm | >= 8 | `npm --version` |

### 安装依赖

```bash
# ===== 后端依赖 =====
cd backend

# 创建虚拟环境（推荐）
python -m venv venv

# 激活虚拟环境
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

# 安装 Python 依赖
pip install -r requirements.txt


# ===== 前端依赖 =====
cd ../frontend

npm install
```

### 配置环境变量

```bash
cd ../backend

# 复制环境变量示例文件
copy .env.example .env    # Windows
cp .env.example .env      # macOS / Linux

# 编辑 .env 文件，填入你的 DeepSeek API Key
# DEEPSEEK_API_KEY=sk-xxxxxxxxxxxx
```

> 💡 如果不配置环境变量，代码中内置了一个默认 Key 可用于测试。

### 获取 DeepSeek API Key（如还没有）

1. 访问 [DeepSeek 开放平台](https://platform.deepseek.com/) 注册/登录
2. 进入「API Keys」页面创建新 Key
3. 复制 Key 到 `.env` 文件或 `config.py`

---

## 快速启动

### 第一步：克隆代码

```bash
git clone <你的仓库地址>
cd agno2
```

### 第二步：启动后端

```bash
cd backend

# 确保虚拟环境已激活
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux

python main.py
```

✅ 看到 `Uvicorn running on http://0.0.0.0:8000` 表示启动成功。

### 第三步：启动前端

```bash
cd frontend

npm run dev
```

✅ 看到 `Local:   http://localhost:5173/` 表示启动成功。

### 第四步：访问使用

| 服务 | 地址 | 说明 |
|------|------|------|
| **前端界面** | http://localhost:5173 | 聊天页面 |
| **后端 API** | http://localhost:8000 | API 根路径 |
| **接口文档** | http://localhost:8000/docs | Swagger UI（可在线调试） |
| **Redoc 文档** | http://localhost:8000/redoc | 另一种 API 文档风格 |

打开浏览器访问 **http://localhost:5173** 即可开始对话。

---

## 目录结构

```
agno2/
│
├── backend/                        # 后端（Python 分层架构）
│   ├── main.py                     # 入口：创建 FastAPI app、注册路由、启动服务
│   ├── config.py                   # 配置：DB 路径、API Key、日志级别
│   ├── requirements.txt            # Python 依赖清单
│   │
│   ├── api/                        # Controller 层 — 接收请求、返回响应
│   │   ├── health.py               #   → /, /health 健康检查
│   │   ├── chat.py                 #   → /api/chat, /api/chat/stream 对话接口
│   │   └── history.py              #   → /api/history, /api/users 会话管理
│   │
│   ├── services/                   # Service 层 — 业务逻辑
│   │   └── chat_service.py         #   → Agent 创建、对话处理、流式响应
│   │
│   ├── repository/                 # DAO 层 — 数据库 CRUD 操作
│   │   ├── __init__.py             #   → init_db() 自动建表
│   │   ├── user_repo.py            #   → 用户表操作
│   │   ├── conversation_repo.py    #   → 对话记录操作
│   │   ├── session_repo.py         #   → 会话管理（创建/删除/缓存）
│   │   └── order_repo.py           #   → 订单查询 + Markdown 格式化
│   │
│   ├── tools/                      # Agent 工具层 — Function Calling 函数
│   │   └── order_tool.py           #   → get_user_orders() 订单查询工具
│   │
│   ├── models/                     # DTO 数据模型
│   │   └── schemas.py              #   → ChatRequest, ChatResponse 等 Pydantic 模型
│   │
│   └── data/                       # 数据库文件（自动生成）
│       ├── conversationsv2.db      #   业务数据（users/sessions/conversations/orders）
│       └── agno_db.sqlite          #   Agno 框架会话历史（勿手动修改！）
│
├── frontend/                       # 前端（Vue3）
│   ├── src/
│   │   ├── App.vue                 # 聊天界面组件
│   │   └── main.js                 # Vue 应用入口
│   ├── package.json                # Node.js 依赖
│   ├── vite.config.js              # Vite 配置（含代理）
│   └── index.html                  # HTML 模板
│
└── README.md                       # 本文档
```

### 后端分层说明

```
请求进来
    ↓
api/          Controller  ← 接收参数、校验、调用 Service
    ↓
services/     Service     ← 业务逻辑：创建 Agent、编排对话流程
    ↓
repository/   DAO         ← 纯 SQL 操作，读写 SQLite
    ↓
tools/        Tools       ← Agent 工具函数（被 AI 通过 Function Calling 调用）
models/       DTO         ← 请求数据、响应数据的结构定义
config.py     Config      ← 全局常量配置
```

---

## 接口文档

项目使用 FastAPI 自带文档，启动后端后直接访问：

| 地址 | 用途 |
|------|------|
| **http://localhost:8000/docs** | Swagger UI（交互式，可直接发请求测试） |
| **http://localhost:8000/redoc** | Redoc 文档（更美观的只读文档） |
| **http://localhost:8000/openapi.json** | OpenAPI 规范 JSON |

### 主要接口一览

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/` | 服务状态检查 |
| GET | `/health` | 健康检查 |
| POST | `/api/chat` | 非流式对话 |
| POST | `/api/chat/stream` | 流式对话（SSE，打字机效果） |
| GET | `/api/history?user_id=1` | 获取会话列表 |
| GET | `/api/history/{session_id}?user_id=1` | 获取指定会话的对话记录 |
| DELETE | `/api/history/{session_id}` | 删除指定会话 |
| GET | `/api/users` | 获取所有用户 |

---

## 注意事项

### 数据库初始化

数据库**无需手动创建**。首次运行时，`repository/__init__.py` 中的 `init_db()` 会自动建表。

系统会产生 **两个** SQLite 文件：

| 文件 | 位置 | 用途 | 能否删除 |
|------|------|------|----------|
| `conversationsv2.db` | `backend/data/` | 业务数据：用户、会话、对话、订单 | ⚠️ 删除 = 清空所有业务数据 |
| `agno_db.sqlite` | `backend/data/` | Agno 框架的会话历史和 Run 记录 | ⚠️ 删除 = **AI 丢失所有对话记忆** |

### 配置 API Key

优先级从高到低：

1. **环境变量** `DEEPSEEK_API_KEY`（最推荐）
2. `backend/.env` 文件中的配置
3. `backend/config.py` 中的硬编码默认值（仅用于测试）

### 常见问题

**Q：启动报 `ModuleNotFoundError`？**
→ 确认虚拟环境已激活：`venv\Scripts\activate`，然后重新 `pip install -r requirements.txt`

**Q：前端连不上后端（CORS 错误）？**
→ 检查前端 `vite.config.js` 中 proxy 配置是否指向 `http://localhost:8000`

**Q：AI 回复很慢？**
→ DeepSeek API 网络延迟正常在 1~3 秒；首次请求可能因冷启动较慢

**Q：AI 不记得之前说的话？**
→ 确认前端每次请求传递了相同的 `session_id`；确认 `agno_db.sqlite` 未被清空

**Q：如何重置所有对话记忆？**
→ 删除 `backend/data/agno_db.sqlite`，重启服务后会自动重建（所有历史清空）

**Q：如何添加新的工具函数（如查库存）？**
→ 在 `tools/` 下新建文件定义函数 → 在 `services/chat_service.py` 的 `create_agent()` 中 `tools=[]` 添加即可

---

## License

MIT
