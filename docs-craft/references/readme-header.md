# README 头部

整个头部包在一个 `<div align="center">` 里，从上到下：logo、项目名、标语、语言切换、徽章。其中 logo 和徽章可选。

## 标准结构

```html
<div align="center">
  <img src="assets/logo.svg" alt="ProjectName logo" width="84" />
  <h1>ProjectName</h1>
  <p><strong>Short noun phrase describing what the project is</strong></p>

  <p>
    English · <a href="README.zh.md">简体中文</a>
  </p>
</div>
```

中文版只换语言：

```html
<div align="center">
  <img src="assets/logo.svg" alt="ProjectName logo" width="84" />
  <h1>ProjectName</h1>
  <p><strong>一句名词短语，说明项目是什么</strong></p>

  <p>
    <a href="README.md">English</a> · 简体中文
  </p>
</div>
```

## 写法

- 只用一个 `<div align="center">` 包裹，不要拆成多个 `<p align="center">`。
- logo 只写 `width`（80 到 128），不同时写 `height`，非正方形的 svg 会变形。`alt` 写项目名加 logo。
- 标语用 `<strong>`，一句名词短语，说明项目是什么，不带形容词，不用句号。它是标题的补充，「项目简介」里的那句话要展开说明解决什么问题，措辞不重复。
- 语言切换用 ` · ` 分隔，当前语言写纯文本，另一种语言写链接。
- 中英文两份 README 的头部结构、logo 路径、项目名保持一致。
- 空行：HTML 块之间留空行，保证 GitHub 渲染正常。

## 没有 logo

去掉 `<img>` 那一行，其余不变。不要自己生成图片；用户明确要求时，才画一个简单的几何 svg 放到 `assets/logo.svg`。

## 深浅色两版 logo

把 `<img>` 换成：

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" alt="ProjectName logo" width="84" />
</picture>
```

## logo 查找顺序

按顺序找，找到第一个就用，必须是已提交到仓库的文件，路径用相对路径：

1. `assets/logo.svg`、`docs/assets/logo.svg`、`.github/logo.svg`
2. `public/logo.svg`、`static/logo.svg`、`src/assets/logo.svg`
3. `public/favicon.svg`、`public/icon.svg`
4. 同位置的 png

## 徽章

可选，规则和链接格式见 `references/readme-badges.md`。加徽章时放在语言切换的 `<p>` 之后，单独一个 `<p>`，仍在同一个 `<div>` 内。
