# 结构化合参 v2

需要做八字、紫微、经典规则和现实校准的结构化合参时，可调用：

```bash
node scripts/hecan-summary.mjs \
  --solar "YYYY-MM-DD" --hour <0-23> [--minute <0-59>] \
  --gender <male|female> --birthplace "城市名" \
  --from 2026 --to 2035 --ziwei-years 2026,2027 \
  --focus career,migration,health
```

该脚本输出 `fortune.hecanSummary.v2` 结构化判断卡片。每条 `judgments[]` 保留 `claim`、`evidence.bazi`、`evidence.ziwei`、`evidence.rules`、`conflicts`、`assumptions`、`confidence` 和 `confidenceLabel`，并新增 `timeScope`、`evidenceNodes[]`、`counterEvidence[]`、`coverage`、`riskBoundary`、`confidenceBreakdown`。`evidenceNodes[]` 必须能追溯到 `fieldPath`、来源、系统、层级、权重和极性；`counterEvidence[]` 用于记录反证、时间可靠性、未校准、规则缺失、覆盖不足、反向例和漏触发等约束。`coverage` 用于说明每个领域的最低证据要求、必要来源和正文必须承接的现实边界。`riskBoundary` 在健康和财务投资领域保留必要专业边界；在关系、家庭、迁移等领域只作为现实承接边界，不用于过度削弱命理判断。置信度只表示证据一致性和可判定性，不代表事件必然发生。

需要检查结构化合参 v2 是否健康时，可调用：

```bash
node scripts/hecan-audit.mjs \
  --solar "YYYY-MM-DD" --hour <0-23> [--minute <0-59>] \
  --gender <male|female> --birthplace "城市名" \
  --from 2026 --to 2035 --ziwei-years 2026,2027 \
  --focus career,migration,health
```

`hecan-audit` 会审计 schema、地方视太阳时近似原则、证据节点字段追溯、证据系统/层级分类、反证/约束、领域覆盖策略、健康/财务专业边界、未校准置信度上限、`confidenceBreakdown` 与 `confidence` 是否一致。深度报告在正式写作前建议先跑 `hecan-summary` 或 `hecan-audit`，再把通过审计的 v2 卡片转成正文。若提供 `--calibration-file`，v2 会按领域统计历史事件、反向例和漏触发，并将其写入 `confidenceBreakdown.calibrationSample`。

需要生成报告草稿时，可先调用：

```bash
node scripts/report-draft.mjs --type long_year_month \
  --solar "YYYY-MM-DD" --hour <0-23> [--minute <0-59>] \
  --gender <male|female> --birthplace "城市名" \
  --from 2026 --to 2035 --ziwei-years 2026,2027
```

`--type` 可选：
- `main_summary_report`：Summary（执行摘要），用于商业报告式结论先行摘要。
- `main_life_report`：主命理详细版报告；用户要求“主报告”“命理分析报告”“详细报告”“完整报告”并落盘时，默认和 Summary 成对生成。
- `yearly_outlook_report`：十年流年报告。
- `monthly_outlook_report`：两年逐月报告。
- `long_year_month_report`：长期流年与逐月综合草稿。
- `student_report` / `career_transition_report` / `relationship_family_report`：按用户问题选择。

该草稿会自动包含：
- 输入与时辰校正
- 模板章节与方法论核对
- 经典规则命中
- 年度结构化表和年度写作提示
- 紫微专项评分、四化落宫与四化交互
- LLM 待补充项和免责声明
