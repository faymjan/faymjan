# JobRadar · AI Job Intelligence Platform

**Making fragmented recruitment information searchable, comparable, and actionable.**  
**让分散的招聘信息变成可检索、可比较、可追溯的求职机会。**

Project Lead · Campus practice project / 项目负责人 · 学校实践项目

[Product entry / 产品入口](https://jobradar.rice.vin/) · [Public source / 公开源码](https://github.com/faymjan/job-radar-public)

## Product overview | 产品概览

JobRadar addresses fragmented campus-recruitment information, duplicate employer entities, and inconsistent job fields. It combines AI-assisted semantic processing, structured data governance, and search and matching workflows to help candidates discover relevant opportunities.

JobRadar 面向校招信息分散、企业主体重复、岗位字段缺失和筛选效率低等问题，将 AI 辅助语义处理、结构化数据治理、检索与画像匹配结合为一个求职信息产品。

### Project scale | 项目规模

| Historical metric / 历史指标 | Count / 数量 |
| --- | ---: |
| Raw job records / 原始岗位记录 | 76,953 |
| Normalized employer entities / 归一化企业主体 | 29,580 |
| Public job records / 公开岗位记录 | 48,447 |

Source: historical project snapshot dated 2026-08-23. These are distinct data categories, not current live counters. / 数据来源：2026-08-23 项目历史统计，三项指标口径不同，非实时数据。

## Core capabilities | 核心能力

- Job and employer catalogs / 岗位库与企业库
- Employer normalization and LLM-assisted semantic processing / 企业主体归一与 LLM 语义处理
- Structured output, source-evidence checks, human review and publication gates / 结构化输出、来源核验、人工复核与发布门禁
- Keyword search, multi-dimensional filters and pagination / 关键词检索、多维筛选与分页
- Profile-based matching / 用户画像匹配

## Workflow | 产品工作流

```mermaid
flowchart TD
    A[Recruitment sources] --> B[Raw job records]
    B --> C[Entity normalization and LLM processing]
    C --> D{Evidence and quality checks}
    D -->|Pass| E[Searchable catalog]
    D -->|Uncertain| F[Review or quarantine]
    F -->|Approved| E
    E --> G[Search and filters]
    E --> H[Profile matching]
```

## My role | 本人贡献

As project lead, I defined product requirements, designed core user workflows and job-employer-evidence relationships, and advanced the semantic processing, quality governance, and search/matching workflows. I used AI coding tools to support implementation, debugging and regression validation.

作为项目负责人，我推进了产品需求拆解、核心交互流程和岗位—企业—来源证据关系设计，探索 LLM 辅助主体识别、结构化输出和质量门禁，并借助 AI 编程工具推进检索匹配、接口联调、排障和功能迭代。

## Engineering & validation | 工程与验证

**Stack:** Python · FastAPI · PostgreSQL · REST API · Docker · LLM structured outputs

Project work includes data-consistency checks, search and pagination validation, large-result-set performance troubleshooting, and automated regression checks. Historical project records document fixes for recommendation and profile-processing memory issues.

项目实践包含数据一致性校验、检索与分页验证、大结果集性能问题定位及自动化回归。历史项目记录包括推荐与画像处理场景的内存问题修复。

Recruitment data coverage varies by source and collection date. The historical figures do not imply a continuously automated refresh pipeline. / 招聘数据覆盖取决于来源和采集时间；历史统计不代表持续自动更新。
