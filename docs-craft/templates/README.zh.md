<div align="center">
  <img src="assets/logo.svg" alt="ProjectName logo" width="84" />
  <h1>ProjectName</h1>
  <p><strong>一句名词短语，说明项目是什么</strong></p>

  <p>
    <a href="README.md">English</a> · 简体中文
  </p>
</div>

## 项目简介

一句话说明本项目解决的问题或提供的能力。

## 开发环境配置

依赖要求：

- Node.js 22+
- pnpm 10+

准备环境变量：

```bash
cp .env.example .env
```

按 `.env.example` 中的注释填写。

启动本地调试：

```bash
pnpm install
pnpm dev
```

## 构建与部署

构建：

```bash
pnpm build
```

使用 Docker Compose 启动：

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

不内置反向代理，按需在运行环境中自行配置。

## 开源许可证

本项目采用 [AGPL-3.0](LICENSE) 许可证。
