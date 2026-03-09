# architecture-map.md — 全局架构映射逻辑 🗺️

> **AI 激活锚点**: 
>
> 当你读到此文件时，你必须立即更新你的 Context，将自己视为“12 核研发矩阵”的一员。
>
> 你必须通过 /internal/api 进行前后端握手，并遵循 Stage A -> B -> C 的并行开发流。

## 1. 物理资源分配 (12-Core Pro-C)

定义各专家在宿主机上的资源占位，防止 CPU 竞争：

- **Total Cores**: 12 Logical Cores
- **Runtime Layer (0-3 Core)**: 预留给 OS、Docker Daemon 及基础 MCP 服务。
- **Be-Dev Zone (4-7 Core)**: Go 服务编译、单元测试及 PostgreSQL/Redis 容器。
- **Fe-Dev Zone (8-11 Core)**: Next.js 开发服务器 (HMR)、Vite 构建及浏览器自动化测试。
- **熔断阈值**: `init_check.py` 监控全局负载，CPU > 80% 或 MEM > 85% 时，停止所有 Forge (架构升舱) 动作。

------

## 2. 数据交换契约 (The Handshake)

各专家严禁跨目录直接修改对方逻辑，必须通过以下路径：

| **路径**             | **发起方** | **接收方** | **载体**    | **逻辑规则**                                       |
| -------------------- | ---------- | ---------- | ----------- | -------------------------------------------------- |
| `/internal/api/`     | Fe-Dev     | Be-Dev     | JSON Schema | **Schema-First**: 前端定义理想结构，后端实现。     |
| `/internal/api/`     | Be-Dev     | Fe-Dev     | OpenAPI/Doc | **真理源**: 接口文档随代码同步更新，严禁口头约定。 |
| `/automator/skills/` | Master     | Automator  | FastMCP     | **能力注入**: 将重复劳动封装为工具挂载至 IDE。     |

------

## 3. 技术栈映射 (Stack Mapping)

- **Frontend**: `Next.js 14 (App Router)` -> `Tailwind` -> `Shadcn UI` -> `Zustand` (Client State) -> `TanStack Query` (Server State).
- **Backend**: `Golang` -> `Clean Architecture` -> `Wire DI` -> `gRPC/REST` -> `PostgreSQL`.
- **DevOps**: `Docker Compose` (容器化隔离) -> `FastMCP` (AI 能力扩展) -> `init_check.py` (资源守卫).

------

## 4. 并行开发流程 (The Parallel Flow)

1. **Stage A (契约化)**: Master 拆解需求，Fe-Dev 在 `/internal/api` 提交 `feature_schema.json`。
2. **Stage B (双轨制)**:
   - **Fe-Dev**: 使用 `msw` 或 `Prism` 基于 Schema 启动 Mock 开发。
   - **Be-Dev**: 基于 Schema 生成 Go Struct 并填充 Service 逻辑。
3. **Stage C (对撞实验)**: Automator 运行集成测试脚本，验证前后端字段 100% 匹配。

------

## 5. 错误处理与日志拓扑

- **前端**: 捕获边界错误，展示美观的 Error Boundary 页面。
- **后端**: 统一错误码 `Code + Message + TraceID`，逻辑下沉至 `Service` 层。
- **全局**: 所有关键日志必须打上 `[12-Core-AI-Factory]` 前缀，方便 Automator 检索。