# docs/specs — 需求入口（一页纸规格）

人写「意图 + 边界 + 验收」，agent 写「方案 + 实现 + 回归」（spec-kit 式）：
clarify（消灭欠规格）→ plan（L2 人审）→ tasks → implement（代码与用例同一提交）→ 门禁 → 回写沉淀。

- 模板：[TEMPLATE.md](TEMPLATE.md)；命名 `NNN-简短标题.md`，按序号递增。
- **L2 变更必须走本模板**（风险分层见仓库根 AGENTS.md），人批准后才动代码。
- 评测用例就是可执行的需求文档：验收标准必须可判定（命令/期望输出/截图），模糊需求不受理。
- Ask-first 触发项（加依赖/DB schema/CI/评测基线等）见 AGENTS.md，先问人再动手。
