# README 板块细则

README 控制在 3～5 个一级板块（`##`），头尾固定，中间按项目形态选取，不生搬硬套，也不堆砌 Features、Contributing、Acknowledgements、Roadmap 等板块。

## 板块组合

必选头尾：

- `Overview` / `项目简介`
- `License` / `开源许可证`

中间板块按项目形态选：

| 项目形态 | 推荐中间板块 | 说明 |
|---|---|---|
| 应用 / 服务（Web、API、可部署服务） | `Development` + `Build and Deploy`（`开发环境配置` + `构建与部署`） | 需要本地开发与部署说明 |
| 库 / SDK / CLI 工具 | `Installation and Usage`（`安装与使用`），有贡献或本地构建流程时补 `Development`（`开发环境配置`） | 不需要写 Docker 部署 |
| 纯配置 / Skill / 文档类仓库 | `Usage`（`使用方式`）或 `Installation and Usage`（`安装与使用`） | 省略无意义的构建与部署板块 |

可选精简板块（不默认加）：

- `Documentation` / `文档`：仅当 `docs/` 下有 2 篇以上专题文档时，用简短列表给出相对路径链接；只有 1 篇时直接在对应板块内加链接即可。

## 各板块写法

### Overview / 项目简介

一句话说明项目解决的问题或提供的能力。写「做什么」，不写「有多好」。可在第二句补充主要运行形态（如 Web 服务、命令行工具、Skill 集合），不超过两句。

### Installation and Usage / 安装与使用

适用于库、CLI、工具或配置类仓库，按顺序写：

1. 安装命令（如包管理器安装、下载二进制、或目录放置路径），只写仓库真实支持的方式。
2. 最小可用示例（一条命令或几行代码），让读者能立刻跑通。
3. 选项、子命令或 API 较多时，拆到 `docs/usage.md` 或 `docs/api.md`，这里只放一行链接。

### Development / 开发环境配置

按顺序写：

1. 依赖与版本要求，只列必须项，版本取自配置文件。
2. 环境变量：`cp .env.example .env`，并说明按文件内注释填写；配置项多且已有 `docs/configuration.md` 时补链接，不在 README 里复制变量表。
3. 启动本地调试的最小命令集。

按技术栈取命令（以项目实际配置为准）：

- 前端 / Node：`pnpm install`、`pnpm dev`
- Python：`uv sync`、`uv run ...`
- Go：`go run ./cmd/...`，注明 `go.mod` 里的 Go 版本
- 前后端分离：分别列出，各一小段

没有环境变量就不写第 2 点。本地开发步骤复杂（多服务联调、种子数据、迁移）时，正文保留最小启动命令，其余下沉到 `docs/development.md`。

### Build and Deploy / 构建与部署

1. 生产构建命令（若有源码构建流程）。
2. Docker 或 Docker Compose 启动示例（若仓库提供镜像/容器部署）：
   - compose 使用预编译镜像的 `image` 字段，不用 `build`。
   - 镜像名遵循 `github_user/repo_name`，tag 与 workflow 发布规则一致。
   - 不写 Nginx 等反向代理配置，一句话说明由运行环境自行反代即可。
   - 持久化数据用 bind mount，路径写清楚。
3. 有单二进制发布时，补一句下载与运行方式。
4. 存在多环境部署、升级迁移或排障说明时，链接到 `docs/deployment.md`。

Compose 示例：

```yaml
services:
  app:
    image: github_user/repo_name:latest
    ports:
      - "8080:8080"
    env_file:
      - .env
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

端口、挂载路径、环境变量必须与 Dockerfile 和代码一致。

### License / 开源许可证

一行：`This project is licensed under [AGPL-3.0](LICENSE).`（中文：`本项目采用 [AGPL-3.0](LICENSE) 许可证。`）。许可证取值规则见 `SKILL.md`。

## 通用写法

- 命令放代码块，一个代码块一个目的。
- 不用表格列功能点，不写「特性」清单。
- 句子短，主动语态；能用命令说明的不用文字描述。
- 中文版保留技术名词原文（Docker、compose、pnpm），不硬译。
