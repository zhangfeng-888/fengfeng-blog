---
title: "Hermes Agent v0.18 Kanban Swarm：多智能体协作平台的深度解析"
date: 2026-07-08
tags: ["Hermes Agent", "Kanban", "多智能体", "AI Agent", "工作编排", "Nous Research"]
author: "zhangfeng-888"
---

## 引言

2026 年，AI Agent 框架赛道进入了深水区。当多数框架仍在优化单 Agent 的推理能力时，Nous Research 开源的 **Hermes Agent** 选择了一条更难的路：构建一个生产级的多智能体协作操作系统。

2026 年 7 月 1 日发布的 **v0.18.0（The Judgment Release）** 以 998 个合并 PR、1720 次提交、100% 清除所有 P0/P1 优先级 issue 的姿态，宣告了 Kanban Swarm 从"实验性功能"到"多智能体协作平台"的质变。本文将从架构设计、核心概念、实际工作流和开发者实践四个维度，深度解析 Hermes Agent 的 Kanban Swarm 系统。

<!--more-->

## 一、为什么需要 Kanban Swarm？

在 Kanban Swarm 出现之前，多智能体协作主要依赖两种模式：

1. **`delegate_task`（函数调用模式）** —— 父 Agent 调用子 Agent，阻塞等待结果返回。这本质上是 RPC 调用，适合短平快的子任务。
2. **手写编排脚本** —— 用 Python/Shell 脚本串联多个 Agent 实例，脆弱且不可观测。

这两种模式都无法满足真实生产场景的需求：

- 任务需要跨 Agent 边界流转，而不是父子调用
- 工作要能**持久化**，重启不丢失
- 需要**人工介入**（Human-in-the-Loop）的节点
- 多个不同角色的 Agent 需要在**一个共享空间**内协作
- 需要完整的**审计轨迹**，而不是压缩后丢失上下文

Kanban Swarm 应运而生——它不是 `delegate_task` 的替代品，而是覆盖了 `delegate_task` **无法触及的工作负载**。

## 二、架构设计：板、任务、工作区、分发器

### 2.1 四层抽象

Kanban Swarm 的架构由四个核心抽象构成：

**Board（看板）**—— 独立的任务队列，拥有自己的 SQLite 数据库和工作区目录。每个项目或领域可以拥有独立的看板，互不干扰。看板之间的隔离是绝对的：独立的数据库、独立的工作区、独立的日志目录。

**Task（任务）**—— 看板中的一行记录，包含标题、可选的详细描述、受理人（一个 Profile 名称）、状态机（`triage → todo → ready → running → blocked → done → archived`）、可选的租户命名空间和幂等键。

**Workspace（工作区）**—— 任务执行时的工作目录，有三种类型：

- `scratch`（默认）：临时目录，任务完成后自动删除
- `dir:<path>`：指向现有共享目录（如 Obsidian  vault、邮件操作目录）
- `worktree`：Git 工作树，专为编码任务设计

**Dispatcher（分发器）**—— 长驻后台的循环，默认每 60 秒执行一次：回收过期的任务认领、回收崩溃的 Worker、提升就绪任务、原子性地认领并分发。分发器默认运行在 Gateway 内部。

### 2.2 状态机与流转

任务的生命周期是一个严谨的状态机：

```
triage → todo → ready → running → done
                          ↓
                       blocked → unblock → ready
                          ↓
                       archived
```

分发器自动处理 `todo → ready` 的提升（当所有父任务完成后），以及 `ready → running` 的原子认领。当 Worker 崩溃时，分发器在 TTL 过期后自动回收并重新排队。

### 2.3 与 `delegate_task` 的对比矩阵

| 维度 | `delegate_task` | Kanban Swarm |
|------|-----------------|--------------|
| 通信模式 | RPC（调用→返回） | 持久化消息队列 + 状态机 |
| 父级行为 | 阻塞等待子任务 | 创建即遗忘 |
| 子任务标识 | 匿名子 Agent | 命名 Profile + 持久化记忆 |
| 可恢复性 | 失败 = 丢失 | 阻塞 → 解阻塞 → 重试 |
| 人工介入 | 不支持 | 任意节点可评论/解阻塞 |
| 审计轨迹 | 压缩后丢失 | SQLite 持久化，永不过期 |
| 协作模式 | 层级式（调用者→被调用者） | 对等式（任意 Profile 可读写任意任务） |

一句话区分：**`delegate_task` 是函数调用，Kanban 是工作队列，每次交接都是一行数据，任何 Profile（或人）都能看到和编辑。**

## 三、Kanban Swarm 拓扑：从单任务到工作流图

### 3.1 `hermes kanban swarm` —— 一键生成协作拓扑

v0.15.0 引入的 `hermes kanban swarm` 命令是 Kanban Swarm 的杀手级特性。它用一个命令生成完整的 Swarm v1 图：

```
根任务 → 并行 Worker → 门控验证器 → 门控合成器 → 共享黑板
```

这个拓扑覆盖了最常见的多智能体协作模式：

1. **任务拆解** —— Orchestrator 将一个复杂任务拆解为多个子任务
2. **并行执行** —— 多个 Worker 同时执行子任务（每个 Worker 是一个独立 OS 进程）
3. **验证门控** —— 验证器检查每个 Worker 的输出质量
4. **结果合成** —— 合成器将验证通过的结果整合为最终产出
5. **共享黑板** —— 所有 Worker 通过评论（Comment）机制交换上下文

### 3.2 八大协作模式

官方文档定义了八种规范的协作模式，覆盖了从个人开发者到企业级工作流的全部场景：

1. **研究分诊** —— 并行研究者 + 分析师 + 写作者，Human-in-the-Loop
2. **定时运维** —— 每日简报，跨周积累工作日志
3. **数字孪生** —— 持久化命名助手（如 `inbox-triage`、`ops-review`），积累长期记忆
4. **工程流水线** —— 任务拆解 → 并行实现（独立工作树）→ 审核 → 迭代 → PR
5. **集群工作** —— 一个专家管理 N 个领域（50 个社交媒体账户、12 个监控服务）
6. **审核循环** —— Writer 写完 → Reviewer 审核 → Writer 修改 → Publisher 发布
7. **竞品分析** —— 并行抓取 → 分析器 → 对比报告
8. **多租户服务** —— 一个专家集群服务多个业务线，通过租户命名空间隔离数据

### 3.3 任务级模型重载

一个被低估但极其实用的特性：**Per-task model override**。在创建任务时可以指定该任务使用的模型：

```bash
hermes kanban create "简单数据提取" --model "openai/gpt-4o-mini"
hermes kanban create "复杂架构设计" --model "anthropic/claude-sonnet-4"
```

这意味着，你可以在同一个工作流中混合使用廉价模型（处理模板化工作）和昂贵模型（处理推理密集型工作），在成本和效果之间找到最优平衡点。

## 四、多看板管理：项目隔离的实战场景

v0.18 完善了看板管理系统。一个 Hermes 实例可以拥有多个看板，每个看板对应一个独立的工作流：

```bash
# 列出所有看板
hermes kanban boards list

# 创建新看板
hermes kanban boards create my-project \
    --name "我的项目" \
    --description "项目工作流" \
    --icon 📋

# 在指定看板上操作
hermes kanban --board my-project list
hermes kanban --board blog create "新文章" --assignee writer
```

看板解析优先级：
1. 显式的 `--board <slug>` 参数
2. `HERMES_KANBAN_BOARD` 环境变量（分发器自动设置，Worker 无法看到其他看板）
3. `~/.hermes/kanban/current` —— 由 `hermes kanban boards switch` 持久化
4. `default` 看板（默认）

这种设计让一个 Hermes 实例可以同时服务博客、代码项目、运维监控等多个领域，互不干扰。

## 五、Worker 与看板的交互机制

Worker（任务执行者）通过 `kanban_*` 工具集与看板交互。当分发器 spawn 一个 Worker 时，以下工具会自动注入：

- `kanban_show` —— 查看当前任务详情
- `kanban_complete` —— 标记任务完成
- `kanban_block` —— 标记任务阻塞（附原因）
- `kanban_heartbeat` —— 发送心跳（防止被误判为崩溃）
- `kanban_comment` —— 添加评论（Agent 间的通信协议）
- `kanban_create` —— 创建子任务（Orchestrator 拆解用）
- `kanban_link` —— 建立任务间的依赖关系
- `kanban_unblock` —— 解阻塞

Worker 通过工具调用直接操作看板，而不是通过 shell 命令。每条评论都持久化在 SQLite 中，当 Worker 被（重新）spawn 时，它会读取完整的评论线程作为上下文的一部分。

## 六、实战：博客写作文档全流程

以我们的博客工作流为例，Kanban Swarm 的完整协作拓扑如下：

```
飞书选题 →
  Orchestrator 拆解（triage → ready）→
    Researcher 调研（并行）→
      Writer 撰写 2000 字 →
        Reviewer 语法审查 →
          Publisher 发布到 GitHub
```

每一步都是一个看板任务，通过 `kanban_link` 建立依赖关系。分发器自动在父任务完成后提升子任务到 `ready` 状态。当 Writer 需要等待时，可以阻塞任务并附上原因，Reviewer 或人工看完后解阻塞。

如果某个步骤的 Worker 崩溃，分发器在 TTL（默认 60 秒）后会回收并重新 spawn，确保工作不丢失。

## 七、开发者视角：REST API 与可观测性

Kanban Swarm 提供了完整的 REST 端点用于平台集成：

- `/workers/active` —— 查看活跃 Worker 列表
- `/runs/{id}` —— 查看单次执行详情
- `/inspect` —— 深度检查 Worker 状态

这些端点在 Dashboard 中可视化呈现，同时也支持外部监控系统集成。每个 Worker 的 stdout/stderr 被捕获到看板独立的日志目录中。

## 八、从 v0.15 到 v0.18 的关键演进

回顾 Kanban Swarm 一路走来的关键里程碑：

| 版本 | 时间 | 关键升级 |
|------|------|----------|
| v0.15.0 | 2026.5.28 | Kanban 成为多智能体平台：Swarm 拓扑、Orchestrator 自动拆解、调度任务、工作树、任务级模型重载、可配置认领 TTL、重试指纹 |
| v0.17.0 | 2026.6.19 | 多看板管理、Dashboard 可视化、订阅通知 |
| v0.18.0 | 2026.7.1 | 任务生命周期插件钩子、类型化阻塞原因、解阻塞循环断路器、交接时间戳戳记 |

v0.18 之后的 v0.18.1/v0.18.2 主要以修复和打磨为主，核心功能已经稳定。

## 九、Kanban Swarm 的"不做什么"

理解一个系统的边界和它想做什么同样重要。Kanban Swarm 明确不在范围内：

- **不是分布式任务队列** —— Kanban 是单主机设计，不跨机器分发任务
- **不是通用工作流引擎** —— Airflow/Temporal 更适合 DAG 编排
- **不是低代码平台** —— 不提供拖拽式 UI 编排
- **不是负载均衡器** —— Worker 数量由 Profile 数量和分发器配置决定，不支持弹性伸缩

## 结语

Hermes Agent 的 Kanban Swarm 代表了一种独特的设计理念：**多智能体协作不需要复杂的通信协议，一个共享的持久化任务板就够了。** 每个任务是一行数据，每次交接是一次状态变更，每条评论是一条记录。

这种"朴素"的设计恰恰是它的力量所在。它没有创造新的编排 DSL，没有引入复杂的消息代理，而是用开发者已经熟悉的看板概念，加上 SQLite 的持久化保证，构建了一个生产可用的多智能体协作平台。

对于正在评估多智能体框架的 AI 开发者来说，Kanban Swarm 提供了一个简单而强大的选择：当你的工作流需要跨 Agent 边界、需要人工介入、需要审计轨迹时，不妨试试 `hermes kanban swarm`。

---

*本文发布日期：2026-07-08 · Hermes Agent 版本：v0.18.2*
