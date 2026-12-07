# 记忆分层设计

> 系统"记得住你"的关键：不同性质的记忆放不同层，各司其职。

## 四层记忆模型

| 层 | 名称 | 特性 | 内容示例 | 更新方式 |
|---|---|---|---|---|
| L1 | 系统层 | 每轮自动注入 | 人格/画像/长期记忆 | 常驻 |
| L2 | 知识库层 | 权威持久 | 锚点/宪法/方法论/技能 | 版本迭代 |
| L3 | 笔记层 | 动态追加 | 待办/日志/每日记录 | 追加式 |
| L4 | 经验层 | 累积进化 | 任务记录/经验档案 | 只追加 |

## 四层 ↔ 五层对照

本文档的"四层记忆模型"是**内容分层**（记什么）；框架总述（README）的五层是**完整系统视图**（多一个"边界层"）。两者关系：

| 四层（内容分层） | 五层（系统视图） | 说明 |
|---|---|---|
| L1 系统层 | ① 系统层 | 人格/画像/长期记忆，每轮注入 |
| L2 知识库层 | ② 知识库层 | 锚点/宪法/方法论/技能 |
| L3 笔记层 | ③ 笔记层 | 待办/日志/每日记录 |
| L4 经验层 | ④ 技能层 | 任务记录/经验档案 → 蒸馏 → 技能进化 |
| — | ⑤ 边界层 | 不是"记忆内容"，是守护规则（隐私/主权/回滚），故不占分层 |

运行时存储（ARCHITECTURE.md 的 L1 scratch / L2 logs / L3 kb）是第三种模型：**文件怎么落盘**。蒸馏 = 把 L2 logs 的原始记录提炼为 L3 kb 的规则。

## 设计原则

1. **权威唯一**：一个事实只有一个权威版本（如"你的画像"只存一份，改版走版本号）
2. **按需加载**：系统层只放每轮必需的，其余检索式加载（不塞爆上下文）
3. **追加不覆盖**：历史记录只增加不删除（回滚/追溯靠它）
4. **成熟固化**：笔记层的活跃内容成熟后 → 固化进知识库层（从"便签"变"档案"）
5. **过时清理**：过时信息标注或归档（防止 AI 重复执行旧想法）

## 记忆生命周期

```
产生（对话/任务）→ 记录（笔记层）→ 成熟（固化进知识库）→ 复用（AI 加载）→ 过时（归档）
```

## 关键：锚点文件

锚点是整个记忆系统的入口——每次对话 AI 先读它，就知道：
- 你是谁（画像在哪）
- 系统怎么运转（恢复流程）
- 现在进行到哪（状态快照）

**锚点坏了 = 系统失忆。所以锚点文件要稳定、可恢复、有版本。**

---

# Memory-Layer Design (English Version)

> The key to the system "remembering you": memories of different natures live in different layers, each doing its job.

## Four-layer memory model

| Layer | Name | Trait | Examples | Updates |
|---|---|---|---|---|
| L1 | System | Auto-injected every round | Persona / profile / long-term memory | Resident |
| L2 | Knowledge base | Authoritative, persistent | Anchor / constitution / methodology / skills | Version iteration |
| L3 | Notes | Dynamic append | To-dos / logs / daily records | Append |
| L4 | Experience | Accumulating evolution | Task records / experience archive | Append-only |

## Four layers ↔ five layers

The "four layers" here are a **content model** (what to store); the overview (README) adds a fifth, the **boundary layer** — guard rails, not memory content, so it doesn't occupy a content tier.

The runtime storage (ARCHITECTURE.md's L1 scratch / L2 logs / L3 kb) is a third model: **how files land on disk**. Distillation = refining raw L2 logs into L3 kb rules.

## Design principles

1. **Single source of truth**: one fact, one authoritative version (your profile exists once; revisions bump the version number)
2. **Load on demand**: the system layer holds only what every round needs; the rest is retrieved (never flood the context)
3. **Append, don't overwrite**: history only grows (rollback/traceability depends on it)
4. **Mature and consolidate**: active notes mature into the knowledge base (sticky note → archive)
5. **Outdated and archive**: mark or archive stale info (stop the AI re-running old ideas)

## Memory lifecycle

```
Born (conversation/task) → Recorded (notes layer) → Mature (consolidated into knowledge base)
    → Reused (AI loads) → Outdated (archived)
```

## Key: the anchor file

The anchor is the memory system's entry point — the AI reads it first each conversation and knows: who you are (where the profile lives), how the system runs (recovery flow), where things stand (status snapshot).

**A broken anchor = an amnesiac system. So the anchor must be stable, recoverable, and versioned.**
