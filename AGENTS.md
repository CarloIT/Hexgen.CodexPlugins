# Hexgen.CodexPlugins 项目规则

- 本仓库维护团队插件与技能。插件源为 `hexgen-team`，插件清单以 [marketplace.json](.agents/plugins/marketplace.json) 为准。市场条目名称、`plugins/<插件标识>/` 目录名和清单中的插件标识须一致。
- 只修改仓库源码，保留技能的相对引用、模板和 UI 元数据。迁入技能保留原有 LF 或 CRLF。不要回写个人安装目录或 Codex 缓存。
- 技能内的业务规范只适用于对应任务。区分技能行为和插件包装变更，迁移或格式整理不得改变已批准的流程。
- 发布时独立更新受影响插件的 `.codex-plugin/plugin.json` 版本和根 `CHANGELOG.md`。安装维护说明见 `README.md`，本地试验遵循 plugin-creator 的更新流程。
- 交付前运行 `scripts/校验插件.ps1` 和 `git diff --check`。包装、路径、元数据或市场结构变更须验证实际安装与技能发现。技能行为变化另做针对性验证。
- 安装测试使用隔离的临时 Codex 配置。未经明确要求，不改真实插件源、安装或技能启用状态，不发送团队通知。
