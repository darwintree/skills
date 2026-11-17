# 来源

此 skill 引入自 [OpenClaw](https://github.com/openclaw/openclaw)，并调整了文档引用路径。

- 上游入口：https://github.com/openclaw/openclaw/blob/main/.agents/skills/test-audit/SKILL.md
- 固定版本：`8565bb0b733928cf65c048fa66c999948a3294b6`
- 版本目录：https://github.com/openclaw/openclaw/tree/8565bb0b733928cf65c048fa66c999948a3294b6/.agents/skills/test-audit
- 引入日期：2026-11-17
- 许可证：MIT；[LICENSE](LICENSE) 原样复制自该版本的上游仓库根目录。

## 文件来源和本地调整

- `SKILL.md`、`CAMPAIGN.md`、`references/audit.md` 来自上游 `.agents/skills/test-audit/`。其中 `SKILL.md` 和 `references/audit.md` 的外部文档引用改为本地 `references/` 路径，`CAMPAIGN.md` 保持原样。
- [references/writing-tests.md](references/writing-tests.md) 来自上游 [docs/help/testing/writing-tests.md](https://github.com/openclaw/openclaw/blob/8565bb0b733928cf65c048fa66c999948a3294b6/docs/help/testing/writing-tests.md)。
- [references/openclaw-testing.md](references/openclaw-testing.md) 来自上游 [.agents/skills/openclaw-testing/SKILL.md](https://github.com/openclaw/openclaw/blob/8565bb0b733928cf65c048fa66c999948a3294b6/.agents/skills/openclaw-testing/SKILL.md)，作为参考文档收录。
- 两份新增参考文档中，已收录文件之间的链接改为本地相对路径；其他 OpenClaw 文档链接改为上述固定版本的上游链接。正文和元数据保留上游内容，包含 OpenClaw 专属命令、路径和策略，使用时需结合目标仓库环境。
- `SOURCE.md` 为本仓库编写的来源说明。
