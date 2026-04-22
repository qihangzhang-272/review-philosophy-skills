# 审查哲学技能集

[English](README.md)

这个仓库包含两个用于长期代码审查任务的 agent 技能：

- `macro-chain-review`：围绕一条关键调用链进行长期状态追踪，维护状态机和任务队列。
- `adversarial-review`：围绕当前调用链提出系统稳定性失败假设，并进行证据驱动的深入调查。

核心想法很简单：宽泛、无目标的 AI 审查很便宜，但经常不够深。对于长期工程任务，真正有价值的审查单位是一条可以被映射、调查、接手和复查的深度调用链。

## 技能

### `macro-chain-review`

当项目需要围绕一条关键调用链保持长期审查连续性时使用。

它会在目标项目中创建 `review-log/` 工作区：

```text
review-log/
├── STATE.md
├── QUEUE.md
├── chains/
├── rounds/
└── evidence/
```

预期行为：

1. 识别候选关键链，但只选择一条当前关键链。
2. 映射这条链的节点、边、契约、异步边界和错误路径。
3. 用 `STATE.md` 作为当前唯一事实源。
4. 用 `QUEUE.md` 作为任务派发队列。
5. 让后续 agent 从状态和队列接手，而不是重新阅读全部历史。

### `adversarial-review`

当已经选定当前调用链，或需要调查某个稳定性风险时使用。

这不是以安全漏洞为主的审计技能。它关注系统稳定性和边界失败：

- 调用契约不一致
- null、空值和缺字段语义
- 非法状态转换
- 异步错误和缺失的 await
- 部分写入和一致性失败
- 幂等性问题
- 错误传播断裂
- 生命周期和配置边界
- schema drift 和兼容性问题

它用明确的结论等级区分假设和证据：

```text
HYPOTHESIS
INVESTIGATING
SUSPICIOUS
CONFIRMED
DISPROVED
BLOCKED
```

只有当存在真实代码路径、触发条件和失败后果时，一个问题才能被标记为 `CONFIRMED`。

## 推荐工作流

1. 使用 `macro-chain-review` 选择并映射一条当前关键链。
2. 让它创建或更新 `review-log/STATE.md` 和 `review-log/QUEUE.md`。
3. 把一个队列任务派发给 `adversarial-review`。
4. 调查一个或少数几个有针对性的稳定性假设。
5. 把证据写回 `review-log/evidence/<task-id>.md`。
6. 更新 `QUEUE.md` 和 `STATE.md`。
7. 下一轮 agent 从状态文件继续，而不是从头开始。

## 示例

可安装技能目录采用渐进披露结构：每个技能有一个简洁的 `SKILL.md`，更详细的材料放在 `references/` 中，只有需要时才读取。

生成的审查日志不是技能本体的一部分；它们是在目标项目中运行时产生的输出。本仓库包含整理过的示例，方便查看预期输出形态：

```text
examples/
├── macro-chain-review/
│   └── review-log/
│       ├── STATE.md
│       ├── QUEUE.md
│       ├── chains/
│       ├── evidence/
│       └── rounds/
└── adversarial-review/
    └── evidence-based-stability-report.md
```

宏观审查示例展示了多轮状态机流转；对抗性审查示例展示了稳定性假设如何在具体代码证据支撑下升级为确认问题。

## 安装

克隆或下载此仓库，然后把技能目录复制到你的 agent skills 目录。

Claude 风格技能目录：

```powershell
Copy-Item -Recurse .\skills\macro-chain-review "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse .\skills\adversarial-review "$env:USERPROFILE\.claude\skills\"
```

Codex 风格技能目录，如果你的环境支持本地技能：

```powershell
Copy-Item -Recurse .\skills\macro-chain-review "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse .\skills\adversarial-review "$env:USERPROFILE\.codex\skills\"
```

## 仓库结构

```text
skills/
├── macro-chain-review/
│   ├── SKILL.md
│   └── references/
│       ├── chain-boundary-examples.md
│       └── state-machine.md
└── adversarial-review/
    ├── SKILL.md
    └── references/
        └── hypothesis-library.md

examples/
├── macro-chain-review/
└── adversarial-review/

docs/
└── en/
    ├── macro-chain-review.md
    ├── adversarial-review.md
    └── references/
```

## 语言版本

- `README.md`：英文概览。
- `README.zh-CN.md`：中文概览。
- `skills/`：可安装的中文版技能本体。
- `docs/en/`：技能说明和参考材料的英文文档翻译。

可安装技能目录保留为单一规范语言，避免复制两套同名技能造成触发歧义。如果需要可安装英文技能变体，可以基于 `docs/en/` 创建独立技能目录，并使用不同名称，例如 `macro-chain-review-en`。

## 设计说明

这些技能用来减少 agentic code review 中的三类常见失败：

1. 重复进行宽泛扫描，但没有积累有效证据。
2. 后续 agent 丢失前几轮调查上下文。
3. 风险报告混淆“合理假设”和“已确认代码缺陷”。

预期审查纪律是：窄范围、可接手、证据明确。

## License

MIT

