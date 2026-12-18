# GitHub 代码搜索到第 100 条后，迁移清单还差什么？

- 期号 P72 / P0072
- 日期 2026-12-18（北京时间）
- 研究主题 P69–P75 · 产品如何让用户判断搜索结果覆盖了什么、遗漏了什么？
- 读者价值：判断什么时候用网页搜索找示例，什么时候需要固定版本并扫描文件，才能交付可复查的清单。

GitHub 网页代码搜索有每次查询 100 条的上限，也有独立的索引限制。对指定提交的文件做字面扫描，可以得到该范围内可复查的匹配清单。验收迁移仍要考虑运行时调用等文字扫描无法确认的情况。本期核对了官方文档，并在本地用合成文件验证 Git 扫描的边界。

- [GitHub Docs · About GitHub Code Search](https://docs.github.com/en/search-github/github-code-search/about-github-code-search) · [Git · git-grep](https://git-scm.com/docs/git-grep)
- [研究底稿](research.md) · [中文发布稿](publish-zh.md) · [英文发布稿](publish-en.md) · [元数据](metadata.yaml)
