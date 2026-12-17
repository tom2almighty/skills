# 项目文档组织规范（`docs/`）

用于规划和编写根目录 README 之外的项目文档，保证文档随项目按需生长、结构清晰、不与 README 重复维护。

## 何时创建 `docs/`

遵循 YAGNI：小项目只维护根目录 `README.md` / `README.zh.md`，不预建空的 `docs/` 目录或占位文件。

出现以下任一情况时，按需创建对应文件：

- 环境变量或配置项超过约 10 项，或分模块配置，`.env.example` 注释不足以讲清
- 部署涉及多环境、多服务拓扑、数据迁移、备份恢复或排障
- 多模块或前后端分离项目，需要说明目录结构、模块职责与数据流
- 有较长的对外 API 或 CLI 子命令参考
- 有需要长期留档的关键技术选型决策

## 目录结构与命名

根目录只放仓库级入口文件（`README.md`、`README.zh.md`、`LICENSE`、`CHANGELOG.md`），不把 `DEPLOY.md`、`API.md`、`ARCHITECTURE.md` 散落在根目录。

`docs/` 下默认扁平按主题分文件，文件名全小写 kebab-case，不加序号前缀（ADR 除外）：

| 文件 | 适用内容 | 写作边界 |
|---|---|---|
| `docs/architecture.md` | 顶层目录映射、模块职责、依赖方向、核心数据流 | 讲边界和约定，不逐文件解释代码，不写死高频变动的行号或内部函数名 |
| `docs/configuration.md` | 环境变量与配置项详解 | 字段名与代码/schema 一致，写明是否必填、默认值与作用；不填真实密钥 |
| `docs/deployment.md` | 生产部署、持久化、升级迁移、常见排障 | 沿用预编译镜像与外部反代约定，给出可复现步骤与验证命令 |
| `docs/development.md` | 复杂本地联调、数据准备、迁移与测试流程 | 简单启动命令留在 README，不重复抄写 |
| `docs/api.md` / `docs/usage.md` | 接口或 CLI 命令详细参考 | 写清楚路径/参数、请求与响应结构、错误码格式 |
| `docs/adr/0001-title.md` | 架构决策记录（仅中大型项目按需建） | 固定四段：Context / Decision / Alternatives / Consequences，每篇控制在一屏内 |

### 索引页规则

- `docs/` 下少于 5 篇文档：不建 `docs/README.md`，直接在根目录 README 对应板块或 `Documentation` 板块里链接。
- 达到 5 篇及以上：建 `docs/README.md` 作为目录索引，列出每篇文档的相对路径和一句话用途。

## 语言策略

- `docs/` 默认单语，随仓库主语言（面向开源外部用户用英文，个人或中文团队项目用中文），不强制中英双语同步。
- 仅当用户明确要求对外双语文档时，再按 `docs/zh/` 镜像目录组织，并与主语言保持文件名一致。

## 互链与同步

- **相对路径互链**：仓库内文档互链一律用相对路径（如 `[Deployment](docs/deployment.md)`、`[Architecture](./architecture.md)`），不用硬编码的 GitHub 绝对 URL，避免分支或 fork 后失效。
- **单一事实来源**：配置项完整说明在 `docs/configuration.md` 时，README 只写 `.env.example` 与指向该文档的链接，不两边各维护一份。
- **随代码更新与清理**：接口、配置、部署、目录结构变更时同步修改对应文档；已删除功能的文档直接删掉，不留过时章节。

## 与 Agent 提示词的边界

- `README.md` / `README.zh.md`：给人看的仓库入口与最小使用闭环。
- `docs/`：给人查阅的专题文档（架构、配置、部署、API、ADR）。
- `AGENTS.md` / `CLAUDE.md`：给 Agent 看的工程纪律、工具链与工作流约束，放在仓库约定位置，不放进 `docs/`，也不把用户文档当 Agent 规则写。
