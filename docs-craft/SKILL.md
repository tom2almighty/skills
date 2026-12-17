---
name: docs-craft
description: 创建、改写、拆分、审查项目 README.md / README.zh.md 以及 docs/ 项目文档结构（架构说明、配置手册、部署指南、API/用法文档、ADR）时使用。覆盖文档组织边界、README 头部与弹性板块、中英双语同步、许可证规则与语气底线。只要用户提到 README、项目文档、文档结构、docs 目录、写文档、补文档、文档整理、文档翻译、中英文同步、开源许可证说明，或新仓库初始化需要文档，即使没有明确说"用 skill"，也要启用本 skill。
---

# docs-craft

项目文档写作与组织规范。覆盖根目录 README 与 `docs/` 专题文档的职责边界、结构和同步规则。

## 优先级与适用范围

**仓库现有约定 > 本规范**

- 仓库已有文档站（VitePress、Docusaurus、MkDocs 等）或既有双语约定（如 `README.en.md`）时，沿用现有组织方式，只套用不冲突的底线。
- `AGENTS.md` / `CLAUDE.md` 是给 Agent 看的工程规则，不归入 `docs/`，也不与面向人的项目文档混写。

## 通用底线（所有文档生效）

1. **事实优先**：版本、命令、路径、端口、环境变量、接口必须来自仓库代码与配置，不凭记忆编造。
2. **禁 Emoji**：全文、标题、列表、状态标签均不使用 Emoji。
3. **中性技术陈述**：只写「做什么、怎么用」，禁止营销形容词（极速、颠覆性、优雅、强大等）和主观优势罗列。
4. **单一事实来源（SSOT）**：同一份配置说明、命令或架构约定只在一处维护，其他文档用相对路径链接引用，不复制粘贴。

## README 与 `docs/` 分工

- **README（强双语，保持克制）**：
  - 提供 `README.md`（英文）和 `README.zh.md`（中文），两份结构、命令、版本号完全一致，改动任意一份必须同步另一份。
  - 只覆盖让读者看懂项目并跑起来的最小闭环，控制在 3～5 个板块，不写内部实现细节、完整配置表和 Roadmap。
  - 头部采用居中结构（logo、项目名、标语、语言切换，徽章可选），写法见 `references/readme-header.md`。
  - 超出 README 承载范围的细节下沉到 `docs/`，在对应位置用链接指过去。
- **`docs/`（按需创建，默认单语）**：
  - 小项目不建 `docs/`；只有出现多配置项、复杂部署、多模块架构、较长 API/CLI 参考或架构决策时才按需创建。
  - 默认单语，随仓库主语言（面向开源用英文，中文项目用中文），不强制全量双语同步；用户明确要求多语言文档时再建镜像目录。
  - 允许写目录结构、模块职责、数据流、配置详解、部署拓扑和 ADR。

## 流程

1. 扫描仓库事实，用于填充文档：
   - 版本要求：`package.json`（engines、packageManager）、`.nvmrc`、`pyproject.toml`（requires-python）、`go.mod`、`rust-toolchain`
   - 启动、安装与构建命令：`package.json` scripts、`Makefile`、`pyproject.toml` scripts、`justfile`
   - 环境变量与配置：`.env.example`、配置 schema
   - 部署与发布：`Dockerfile`、`docker-compose.yml`、`.github/workflows/`（镜像名、tag 规则）
   - 许可证与资产：根目录 `LICENSE`、logo（查找顺序见 `references/readme-header.md`）、已有 `docs/`
2. 决定文档范围：小项目只维护双语 README；信息超出 README 边界时按 `references/docs-organization.md` 拆分到 `docs/`。
3. 编写与同步：README 先写 `README.md` 再同步 `README.zh.md`；仓库内互链统一用相对路径。
4. 按下方自检清单逐项检查。

## 许可证

- 用户未指定：使用 AGPL-3.0。
- 用户明确指定：使用指定的许可证。
- 仓库已有 `LICENSE` 文件：以文件为准写入 README；若与 AGPL-3.0 默认值不同，在回复里提一句，不擅自改文件。
- 仓库没有 `LICENSE` 文件：提醒用户补，不自行生成，除非用户要求。

## 按需读取

| 场景 | 读取 |
|---|---|
| 写或改 README 顶部居中头部、logo 查找与深浅色适配 | `references/readme-header.md` |
| 选定 README 板块结构、适配服务类或库/CLI/工具类项目 | `references/readme-structure.md` |
| 用户要求加徽章，或原 README 已有徽章需要维护 | `references/readme-badges.md` |
| 规划/拆分 `docs/` 目录、写架构/配置/部署/ADR 文档、处理互链 | `references/docs-organization.md` |
| 新建应用/服务类 README 套用基础骨架 | `templates/README.md`、`templates/README.zh.md` |

## 自检清单

- [ ] 全文没有 Emoji，没有空洞营销词
- [ ] 命令、版本号、路径、端口均能在仓库源码或配置里对应，不是凭记忆写的
- [ ] 没有把真实密钥贴进文档；环境变量引用 `.env.example` 或 `docs/configuration.md`
- [ ] README 板块控制在 3～5 个，无 Features / Roadmap / Acknowledgements 等凑数板块
- [ ] `README.md` 与 `README.zh.md` 结构、命令、版本号一致，顶部互相有语言切换链接
- [ ] 涉及 Docker Compose 时使用 `image`（不用 `build`），不含 Nginx 等反向代理
- [ ] 存在 `docs/` 时，根目录无散落的专题文档，所有仓库内链接均为有效的相对路径
- [ ] 许可证符合上述规则
