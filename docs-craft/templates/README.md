<div align="center">
  <img src="assets/logo.svg" alt="ProjectName logo" width="84" />
  <h1>ProjectName</h1>
  <p><strong>Short noun phrase describing what the project is</strong></p>

  <p>
    English · <a href="README.zh.md">简体中文</a>
  </p>
</div>

## Overview

One sentence describing the problem this project solves or the capability it provides.

## Development

Requirements:

- Node.js 22+
- pnpm 10+

Prepare environment variables:

```bash
cp .env.example .env
```

Fill in the values following the comments in `.env.example`.

Start the local dev server:

```bash
pnpm install
pnpm dev
```

## Build and Deploy

Build:

```bash
pnpm build
```

Run with Docker Compose:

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

No reverse proxy is bundled. Put your own proxy in front if needed.

## License

This project is licensed under [AGPL-3.0](LICENSE).
