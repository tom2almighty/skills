# 徽章（可选）

新建 README 默认不加。用户明确要求，或被改写的 README 已有徽章时才处理：已有的保留并校正链接。

## 规则

- 只放仓库里真实存在的东西：没有 CI workflow 就不放 CI，没发过 Release 就不放版本，没有 `LICENSE` 就不放许可证。
- 只放事实型徽章：CI 状态、最新版本、许可证、Docker 镜像版本。不放 stars、forks、downloads。
- 总数不超过 4 个。
- 全部使用 shields.io，保证样式一致；每个徽章包一层 `<a>`，指向对应页面。
- 许可证徽章用 `github/license` 自动读取，不手写静态文字，避免 LICENSE 变更后不同步。
- 放在语言切换的 `<p>` 之后，单独一个 `<p>`，仍在头部 `<div>` 内。
- 两份 README 的徽章保持一致。

## 写法

将 `<user>`、`<repo>`、`ci.yml` 替换为实际值，workflow 文件名取自 `.github/workflows/`，不凭记忆。

```html
<p>
  <a href="https://github.com/<user>/<repo>/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/<user>/<repo>/ci.yml?branch=main&label=CI" alt="CI" />
  </a>
  <a href="https://github.com/<user>/<repo>/releases">
    <img src="https://img.shields.io/github/v/release/<user>/<repo>?label=release" alt="Release" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/<user>/<repo>" alt="License" />
  </a>
</p>
```

有 Docker 镜像发布时可追加：

```html
<a href="https://hub.docker.com/r/<user>/<repo>">
  <img src="https://img.shields.io/docker/v/<user>/<repo>?label=docker" alt="Docker" />
</a>
```
