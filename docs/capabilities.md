# BiSheng 项目能力清单

> 面向研发/评审的技术视角索引：每个能力域一行——**做什么 × 代码入口 × 架构文档**。
> 业务口径的能力介绍见根目录 [`../README.md`](../README.md) 的「特点」；子系统深度正文在 [`architecture/`](architecture/)。

BiSheng（毕昇）是面向企业的开源 LLM 应用 DevOps 平台：FastAPI（`/api/v1` 面向前端、`/api/v2` 开放 RPC）+ 双 React 前端 + Celery/Linsight Worker，后端按 DDD（`api/ → domain/`）组织 15+ 领域模块。

## 能力总览

| 能力域 | 做什么 | 代码入口 | 架构文档 |
|--------|--------|----------|----------|
| **应用编排（工作流）** | LangGraph DAG 编排，节点覆盖 LLM / 检索 / 工具 / 条件分支 / 循环（成环）/ 并行 / 批量；支持 Human-in-the-loop、多轮对话与自动化混编 | `src/backend/bisheng/workflow/` | [03-workflow-engine](architecture/03-workflow-engine.md) |
| **知识库与 RAG** | 文档解析 → 切分 → 向量化 → 双写 Milvus（稠密）+ ES（稀疏）；知识空间多级文件夹 / 标签 / 三级权限；问答带引用溯源 | `src/backend/bisheng/knowledge/` | [04-knowledge-rag](architecture/04-knowledge-rag.md) · [知识库接口](api/知识库接口文档.md) |
| **灵思智能体（任务模式）** | 独立 Worker 承载的自主 Agent：任务拆解、子 Agent 并行、HITL、技能包即插即用、代码执行沙箱 | `src/backend/bisheng/linsight/` | [05-linsight-agent](architecture/05-linsight-agent.md) |
| **模型管理** | 模型供应商 / 模型 CRUD、系统模型设置、模型评测、微调（可选 FT 服务）、价格目录、OpenAI 兼容调用面 | `src/backend/bisheng/llm/` · `finetune/` · `evaluation/` | [api/model-gateway](api/model-gateway.md) |
| **托管应用（应用工场）** | 本地 CLI/SDK 开发 → 提交 → 预检 / 密钥扫描 / 构建 → 审批上线 → 运行时代入访问者身份、复用平台模型与知识库 | `src/backend/bisheng/app_publish/` · `app_runtime/` · `app_governance/` · `dev_toolkit/` | [14-app-factory-deployment](architecture/14-app-factory-deployment.md) |
| **频道订阅 / 情报中心** | 公众号与网站聚合成主题频道，规则过滤标题/正文，定时同步，有价值内容一键存入知识空间 | `src/backend/bisheng/channel/` | [PRD/](PRD/) |
| **企业管控** | 多租户隔离、RBAC + ReBAC 权限、部门 / 用户组、审批中心、审计、配额与积分、SSO/LDAP、品牌定制 | `src/backend/bisheng/tenant/` · `permission/` · `approval/` · `department/` | [10-permission-rbac](architecture/10-permission-rbac.md) · [12-multi-tenant](architecture/12-multi-tenant.md) |
| **开放与集成** | 开放 API v2（RPC 风格）、MCP 服务面（10 个知识/知识文件工具 + 9 个应用工场工具）、OAuth2 Provider、公开分享链接 | `src/backend/bisheng/open_endpoints/` · `mcp_manage/` | [api/](api/) · [mcp-server](api/mcp-server.md) |
| **对话与会话** | WebSocket 流式对话、会话与消息管理、引用标注、AI 助手（assistant） | `src/backend/bisheng/chat_session/` · `message/` · `api/v1/assistant.py` | [01-architecture-overview](architecture/01-architecture-overview.md) |
| **长期记忆（F132）** | 跨会话的长期记忆：门控 / 检索 / 编撰 / 合并 / 脱敏，接入对话、工作台、工作流、灵思等场景 | `src/backend/bisheng/memory/` | [132-long-term-memory 设计](../features/v3.0.0/132-long-term-memory/design.md) |
| **信创与部署** | MySQL / 达梦 DM8 双库、Docker Compose / K8s 部署、商业版网关（SSO / 内容安全 / 流控）、凭据加密治理、i18n（中/英/日） | `src/backend/bisheng/core/` · `docker/` · `gateway/` | [08-deployment](architecture/08-deployment.md) · [11-gateway](architecture/11-gateway.md) |

## 横切能力（架构铁律）

| 能力 | 说明 | 文档 |
|------|------|------|
| **多租户隔离** | 租户上下文经 ContextVar 自动注入，SELECT 自动过滤、INSERT 自动补 `tenant_id` | [architecture/12](architecture/12-multi-tenant.md) · [constitution C3](constitution.md) |
| **权限（ReBAC）** | 所有权限校验走 PermissionService → OpenFGA；功能菜单用 RBAC，资源访问用 ReBAC（个人 / 部门含下级 / 用户组） | [architecture/10](architecture/10-permission-rbac.md) · [constitution C4](constitution.md) |
| **异步任务** | Celery 三队列（knowledge / workflow / default）+ Beat；Linsight 独立 Worker 由 Redis 队列驱动 | [architecture/01](architecture/01-architecture-overview.md) |
| **双数据库** | 同一套代码同时支持 MySQL 与达梦 DM8 | [constitution C2](constitution.md) |
| **游标翻页** | 列表接口统一 cursor envelope + keyset 分页（DM8 兼容） | [architecture/13](architecture/13-cursor-pagination.md) |

## 运行时组件与存储

- **进程组**：Nginx（入口）· Platform 前端 `:3001` · Client 前端 `:4001`（base `/workspace`）· FastAPI `:7860` · Celery Worker ×3 + Beat · Linsight Worker。
- **存储 ×6**：MySQL|DM8、Redis、Milvus（向量）、Elasticsearch（全文 / 遥测）、MinIO（对象）、OpenFGA（授权）。
- **技术栈**：后端 Python 3.11+ / FastAPI / SQLModel / Celery / LangGraph / LangChain；前端 React 18 + TypeScript + Vite（Platform 用 Zustand、Client 用 Recoil）。

## 相关文档

- 文档导航总入口 → [`README.md`](README.md)
- 架构铁律（C1–C7，不可违反）→ [`constitution.md`](constitution.md)
- 开发流程总纲（SDD）→ [`SDD-Guide.md`](SDD-Guide.md)
- 功能规格（SDD 产出）→ [`../features/`](../features/)
