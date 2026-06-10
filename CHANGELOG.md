# Changelog

所有重要版本变化记录在这里。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，版本号采用项目内部迭代版本。

---

## [0.3.8] - 2026-06-10

### Changed

- 中文名从“五维引擎”调整为“五维提示词引擎”，更准确表达产品定位。
- 保留“五维引擎”作为旧触发词兼容。
- 交付尾句改为更中性的表达：
  - “你可以直接复制这个 Prompt 使用。”
  - “如果后续要基于这个 Prompt 继续执行，可以另起一轮普通任务执行。”
- README、用户指南、测试案例、视觉资产和 Darwin 最终评估报告补齐。
- 新增 PNG / SVG 视觉图表，用于 README 和指南展示。

### Added

- 新增 `references/failure-modes.md`，独立维护失败模式处理。
- 新增 `docs/user-guide.md`。
- 新增 `docs/test-cases.md`。
- 新增 `docs/darwin-final-report.md`。
- 新增 `docs/visual-assets.md`。
- 新增 `assets/` 视觉资产。
- 新增 `README.md`。
- 新增 `LICENSE`。
- 新增 `CONTRIBUTING.md`。

### Fixed

- checkpoint 标题统一为 `CHECKPOINT · 等待你确认`。
- 避免交付尾句看起来像五维提示词引擎默认直接执行任务。
- 修复视觉文档中的图片相对路径。

---

## [0.3.7] - 2026-06-10

### Changed

- 将自主触发策略从 `SKILL.md` 拆分到 `references/trigger-policy.md`。
- 主文件只保留触发摘要和加载指令。
- 主文件体积明显减少，结构更清晰。

### Added

- 新增 `references/trigger-policy.md`。
- 新增 `test-prompts.json`，保存代表性测试 prompt。

---

## [0.3.6] - 2026-06-10

### Added

- 加入定位硬规则：五维提示词引擎只生产 Prompt，不直接执行任务。
- 加入 checkpoint 视觉模板。
- 加入失败模式处理表。

### Changed

- 明确面向普通用户，核心交付物是可复制、可迁移、可交给其他模型执行的 Prompt。

---

## [0.3.5] - 2026-06-10

### Added

- 新增自主触发策略。
- 新增强触发场景：
  - AI 生图 / 生视频提示词
  - 代码 / 网站 / 应用开发
  - 报表 / 数据分析 / 可视化
  - 深度研究 / 竞品分析 / 行业分析
  - 商业 / 工作方案
  - 影视 / 内容工业化创作
  - Prompt 工程
- 新增弱触发、禁止触发、边界判断公式和误触发回退规则。

---

## [0.3.4] - 2026-06-10

### Fixed

- 修复评估模式输出顺序冲突，统一为：缺陷清单 → 雷达图 → 短板诊断 → 改进路线图。
- 修复增强模式中 checkpoint 与最终交付结构容易混淆的问题。
- 增强模式拆成 checkpoint 首轮与最终交付两阶段。
- 明确 checkpoint 阶段不得输出增强 Prompt。
- 补充缺陷粒度规则，避免倒扣评分被合并缺陷或拆碎缺陷影响。
- 将“推理过程 / 思维链”相关表述改为“关键依据、判断标准和简要推理摘要”。

---

## 说明

v0.3.4 之前为早期内部测试版本，主要用于验证五维框架、增强模式和评估模式的基本可行性，未单独记录完整 changelog。
