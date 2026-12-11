# 编辑日志

## 2026-12-11

* 从上游 freebsd-doc（`documentation/content/en/books/arch-handbook/`，基准 commit `77fe336049ad7d15ba6bc48d1f43533d04da373d`）重新同步 `en/` 英文源，仅保留 `.adoc` 文件，不包含 `.po`。
* 核对英文源与中文目录：17 个子目录（16 章 + 附录）与现有文件名一一对应，无缺章、无多余章节。
* 依据英文原文重译全书：第 1-16 章及附录参考文献。
* 术语约定：`Port`/`Ports` 保持英文并保持首字母大写；`Jail` 保持英文。
* 更新 README 译者说明、SUMMARY.md 目录及 AGENTS.md 中的上游基准 commit。
* 修复 `.github/.markdownlint.json` 中无效的 JSON：补全 `MD004` 条目，并将 `MD024.siblings_only` 改为布尔值。
* 按 `mulu.yml` 工作流的相同方式，由 `SUMMARY.md` 重新生成 `mu-lu.md`。
* 完成三轮校对：
  * 完整性：逐章对照英文源的标题层级、句子数量、文件名、标识符、十六进制值与版本号，未发现漏译。
  * 准确性与一致性：核对 `man:` 引用（修正第 4 章遗漏的 `jail(2)`、`jail_attach(2)` 链接）、术语表与否定表述。
  * 语言质量：检查标点、中英文空格、引号与重复字词，markdownlint 全部通过。
