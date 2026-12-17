# AGENTS.md

本仓库维护个人使用的 Agent Skills 与全局提示词配置。修改本仓库内容时遵守以下约束。

## 目录结构

- `<skill-name>/`：每个独立 Skill 占一个顶层目录，命名使用全小写 kebab-case（如 `frontend-craft/`、`docs-craft/`）。
- `config/global-agents.md`：全局提示词源文件，定义跨项目通用规则和各 Skill 的启用入口。

## Skill 编写规范

1. **必备结构**：每个 Skill 根目录必须包含 `SKILL.md`。YAML frontmatter 必须有 `name`（与目录名一致）和 `description`（写清触发条件、覆盖范围与排除场景，便于自动启用）。
2. **按需拆分**：`SKILL.md` 保持精炼，只放优先级、核心底线、主流程、「按需读取」索引表和自检清单；长细则与专项规范拆到 `references/`，可直接复用的文件骨架放 `templates/`。
3. **优先级与克制**：明确说明与仓库现有约定及其他 Skill 的优先级关系（默认 `仓库现有约定 > 本规范`）。不写空泛套话，不为小规则建多余目录或空占位文件。
4. **语言与文风**：规范正文默认使用中文，技术名词、标识与英文模板保留原文；全文严禁 Emoji；使用中性、直接的工程表述。

## 全局提示词与 Skill 的联动

1. **单一事实来源**：`config/global-agents.md` 只保留跨项目全局底线和对各 Skill 的简要入口说明，不把单个 Skill 内的细则重复抄写到全局提示词中，避免两处飘移或冲突。
2. **同步更新**：新增、重命名、删除 Skill，或调整 Skill 职责边界时，必须同步检查并更新 `config/global-agents.md` 中的对应章节与 `### Skills` 列表。
3. **引用一致**：重命名或移动 `references/`、`templates/` 下的文件时，同步修正 `SKILL.md` 及其他参考文档中的所有相对路径引用，确保无断链和旧名称残留。

## 改动自检

本仓库为纯文档与提示词仓库，无构建脚本。完成改动后检查：

- [ ] `SKILL.md` 的 `name` 与所在目录名完全一致
- [ ] `SKILL.md` 与 `references/` 中提及的所有相对路径文件均存在
- [ ] `config/global-agents.md` 与各 Skill 的名称、职责、约束无冲突、无残留旧名
- [ ] 全文无 Emoji
