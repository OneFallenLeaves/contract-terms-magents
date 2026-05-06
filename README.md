# 合同 / 招投标「条款博弈」多 Agent

基于 **FastAPI** 的条款评审辅助工程：将合同或招标文件长文，经多 Agent 流水线拆解、对照公司红线与行业惯例、生成替代条款与主审仲裁结论，并支持风险量化、敏感模式扫描、证据链汇总、Markdown 报告与历史会话。

> **声明**：本系统输出仅供协作讨论与流程演示，**不构成法律意见**；正式签约与招投标决策须经执业法务/律师审核。

---

## 运行环境

| 项目 | 说明 |
|------|------|
| **操作系统** | Windows / macOS / Linux 均可 |
| **Python** | **3.10+**（推荐 3.11、3.12） |
| **包管理** | 标准 `venv` + `pip`（见下方安装） |
| **可选** | 接入 **OpenAI 兼容 API**（官方或国内聚合网关）；不配置时可用 **MOCK 模式**离线跑通全链路 |

依赖列表见仓库根目录 [`requirements.txt`](./requirements.txt)，主要包括：`fastapi`、`uvicorn`、`pydantic`、`httpx`、`typer`、`rich`、`pytest` 等。

---

## 快速开始

### 1. 创建虚拟环境并安装依赖

```bash
cd contract-terms-magents
python -m venv .venv
```

**Windows（PowerShell）：**

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux：**

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. 环境变量

复制示例文件并按需修改：

```bash
copy .env.example .env    # Windows
# cp .env.example .env     # macOS / Linux
```

关键变量说明见下表。

### 3. 启动 Web 服务

```bash
python run.py
```

默认监听 **`http://127.0.0.1:8000`**：浏览器打开首页使用控制台；接口文档为 **`http://127.0.0.1:8000/docs`**（Swagger）。

---

## 配置说明（`.env`）

| 变量 | 含义 | 默认建议 |
|------|------|----------|
| `MOCK_LLM` | `1` / `true` 时不请求外部大模型，使用内置演示 JSON | 本地体验：`1` |
| `OPENAI_API_KEY` | OpenAI 兼容接口密钥 | 真实推理时填写 |
| `OPENAI_BASE_URL` | API 根路径，如 `https://api.openai.com/v1` | 按所用网关填写 |
| `LLM_MODEL` | 模型名，如 `gpt-4o-mini` | 与网关一致 |
| `PERSIST_SESSIONS` | 是否将每次分析写入 SQLite | `true`：启用 `/api/history` |
| `HOST` / `PORT` | 服务监听（若需在 `.env` 中覆盖） | 见 `app/config.py` |
| `DATA_DIR` / `SQLITE_PATH` | 数据目录与数据库路径（可选） | 默认 `data/`、`data/sessions.db` |

**说明：**当 `MOCK_LLM=1` 或未配置有效 `OPENAI_API_KEY` 时，逻辑仍走完整流水线，但 LLM 相关步骤为演示数据，便于验证编排与前端。

---

## 功能概览

### 核心流水线（编排器）

按顺序执行（长链多 Agent，真实模型下为多次结构化 JSON 推理）：

1. **预处理**：Unicode 规范化、空白整理、粗估条款/段落规模并提示风险（如文本过长、未识别「第×条」等）。
2. **竞争性 / 敏感扫描（规则）**：排他/独家、审计范围过大、源码托管、自动续约等可配置正则命中（内置 + `data/playbooks/competitive_patterns.json`）。
3. **Parser Agent**：将正文拆为带编号、标题、摘录、风险标签的条款列表。
4. **Redline Agent**：对照 `data/playbooks/company_redlines.json` 等公司政策，输出违规项（条款 ID、政策 ID、严重度、理由）。
5. **Industry Agent**：结合行业/赛道语境给出惯例与修改建议。
6. **Negotiation Agent**：综合红线与行业输出，生成谈判要点与可替换条文草案。
7. **Arbiter Agent**：对同一条款的多源结论做侧重裁决与收口说明（多 Agent 协作中的冲突消解层）。
8. **证据链汇总**：将红线命中与制度条文、条款摘录对齐，便于复核。
9. **风险分值引擎（启发式）**：融合严重度、行业偏离与仲裁信号，输出条款级 0–100 风险分排序。

### Web 控制台

- 输入背景、行业、合同正文，一键运行分析。
- 展示预处理信息、风险表、敏感扫描、条款拆解、红线、行业对标、替代条款、主审仲裁、证据链、Agent 轨迹。
- 开启持久化后可查看**最近会话**，并链接 **Markdown 报告**与 **JSON 详情**。

### HTTP API

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/health` | 健康检查、`mock_llm`、是否持久化 |
| `POST` | `/api/analyze` | 提交合同正文，返回完整分析 JSON |
| `GET` | `/api/history` | 历史列表（需 `PERSIST_SESSIONS`） |
| `GET` | `/api/history/{id}` | 单次会话请求与响应详情 |
| `GET` | `/api/history/{id}/report.md` | 该次分析的 Markdown 报告（纯文本） |

### 命令行（CLI）

从项目根目录（已激活 venv）：

```bash
python -m app analyze 合同.txt -o 报告.md --context "我方乙方" --sector "政企SaaS"
python -m app version
```

### 单元测试

```bash
pytest
```

---

## 目录结构（摘要）

```text
contract-terms-magents/
├── app/                    # 应用代码
│   ├── main.py             # FastAPI 入口、路由、静态页
│   ├── config.py           # 配置
│   ├── constants.py        # 流水线版本号等
│   ├── cli.py              # Typer CLI
│   ├── agents/             # 各 LLM Agent 提示与调用
│   ├── llm/client.py       # OpenAI 兼容请求 / MOCK
│   ├── services/           # 预处理、风险引擎、竞争性扫描、编排器
│   ├── report/             # Markdown 报告生成
│   ├── storage/            # SQLite 会话存储
│   └── models/schemas.py   # 请求/响应模型
├── data/
│   ├── playbooks/          # 公司红线、竞争性模式等 JSON
│   └── sessions.db         # 运行时生成（若开启持久化；建议勿提交）
├── static/                 # 前端静态资源
├── tests/                  # pytest
├── run.py                  # 启动脚本
├── requirements.txt
├── .env.example
└── README.md
```

---

## 常见问题

- **无法启动 / 找不到 Python**：请安装 Python 3.10+，并确认终端中 `python --version` 可用（Windows 可关闭「应用执行别名」中对 Python 的劫持）。
- **分析结果不随合同变化（MOCK）**：当前为演示模式；配置真实 `OPENAI_*` 并将 `MOCK_LLM=0` 后重试。
- **历史记录为空**：检查 `PERSIST_SESSIONS=true` 且 `data/` 目录可写；数据库路径见配置。

---

## 许可证与责任

使用者需自行确保合同文本处理符合内部合规与保密要求。本项目按「原样」提供，作者不对任何基于本工具作出的商业或法律决策承担责任。
