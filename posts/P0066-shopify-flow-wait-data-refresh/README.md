# Shopify Flow 等待后刷新：补了图，还要打缺图标签吗？

- 期号 P66 / P0066
- 日期 2026-12-12（北京时间）
- 周期 P62–P68 · 产品如何让用户理解自动化何时会行动、何时会停止？
- 读者价值：用等待期间的一次状态变化，检查延迟规则应该保留历史事实，还是刷新当前状态再决定是否行动。

Shopify Flow 的缺图模板会等待初次编辑，再检查商品有无图片。补图清单关心还有什么要做，历史统计关心创建时发生了什么。同一商品可以从前者消失，同时计入后者。

案例基于官方文档推演，未操作商店。模板说明支持延迟后检查，实际等待配置、媒体处理时序及准确的历史状态记录途径需要独立验证。

- [Shopify Flow Wait 文档](https://help.shopify.com/en/manual/shopify-flow/reference/actions/wait) · [Product created 文档](https://help.shopify.com/en/manual/shopify-flow/reference/triggers/product-added-to-store)
- [研究底稿与核查来源](research.md) · [中文发布稿](publish-zh.md) · [英文发布稿](publish-en.md) · [元数据](metadata.yaml)
