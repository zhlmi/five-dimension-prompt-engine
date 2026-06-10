
# 五维提示词引擎视觉资产指南

本目录配套 `assets/` 下的 SVG 图，用于 README、指南文档和开源项目介绍。

## 推荐放置顺序

1. `assets/overview.svg` — README 顶部，总览工作流
2. `assets/trigger-decision.svg` — 说明什么时候触发，什么时候不触发
3. `assets/dual-mode.svg` — 解释增强模式与评估模式
4. `assets/five-dimensions.svg` — 解释五维框架
5. `assets/test-coverage.svg` — 展示开源前测试覆盖

## Markdown 引用方式

```md
![五维提示词引擎总览](../assets/overview.svg)
![触发决策图](../assets/trigger-decision.svg)
![双模式工作流](../assets/dual-mode.svg)
![五维框架图](../assets/five-dimensions.svg)
![测试覆盖矩阵](../assets/test-coverage.svg)
```

## Mermaid 版本：总览流程

```mermaid
flowchart TD
    A[用户一句话需求] --> B{是否触发五维提示词引擎?}
    B -->|否| Z[普通回答]
    B -->|是| C[五维扫描]
    C --> D[🔴 CHECKPOINT · 等待你确认]
    D --> E[用户补充 2-3 个选择]
    E --> F[生成增强 Prompt]
    F --> G[增强决策说明]
```

## Mermaid 版本：触发决策

```mermaid
flowchart TD
    A[用户输入] --> B{明确说五维/增强/评估 Prompt?}
    B -->|是| T[触发]
    B -->|否| C{命中强触发场景?}
    C -->|是| T
    C -->|否| D{聊天/陪伴/简单问答?}
    D -->|是| N[不触发]
    D -->|否| E{边界判断 4 问 ≥ 2 个是?}
    E -->|是| T
    E -->|否| N
```

## Mermaid 版本：双模式

```mermaid
flowchart LR
    subgraph Enhance[增强模式]
      A1[任务需求] --> A2[五维扫描]
      A2 --> A3[Checkpoint]
      A3 --> A4[增强 Prompt]
      A4 --> A5[决策说明]
    end
    subgraph Evaluate[评估模式]
      B1[已有 Prompt/输出] --> B2[缺陷清单]
      B2 --> B3[倒扣评分]
      B3 --> B4[雷达图]
      B4 --> B5[改进路线图]
    end
```
