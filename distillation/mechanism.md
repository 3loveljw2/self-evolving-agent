# 经验蒸馏机制详解

> 自我进化的引擎：让系统的技能每完成一批任务就"升级"一档。

## 一、为什么需要蒸馏

AI 使用过程中每次任务都会遇到新问题（渲染出错、路径失效、难度偏差、工具坑）。如果经验散落，下次还踩同样的坑；如果全堆在一起，会越来越乱。

**蒸馏 = 把零散经验提炼成可复用方法论，回流到技能本身。**

## 二、闭环流程

```
每次任务完成
    │
    ├─ ① 写任务记录（追加一条）：
    │     【任务】做了什么
    │     【问题】遇到了什么
    │     【正确路径】怎么解决的
    │     【错误路径】踩了什么坑
    │
    ▼
任务档案累积（每任务 1 条）
    │
    ├─ ② 满 N 条触发蒸馏：
    │     读全部档案 → 提炼共性规律 → 分类
    │     （操作类→SOP / 质量类→审查清单 / 工具类→环境文档）
    │
    ▼
蒸馏产物
    │
    ├─ ③ 合并进方法论：技能版本 +1（V1.0 → V1.1）
    │     完整版进技能库 + 版本号，旧版归档（可回滚）
    │
    ▼
技能更新
    │
    └─ ④ 下次任务直接用蒸馏后的版本 → 新经验继续累积
```

## 三、三条原则

1. **只追加不覆盖**：经验档案是流水账，只增不删（历史可回溯）
2. **正确/错误成对记录**：光记"怎么做对"不够，还要记"怎么做错"——错误路径是防再犯的关键
3. **产物分流**：蒸馏出的经验按性质进不同地方（操作→SOP、质量→审查标准、工具→环境文档），不堆一个文件

## 四、效果

- 每蒸馏一轮，技能"变强"一档：审查更严、踩坑更少、交付更快
- 10 轮后积累的是**真实踩坑经验**而非理论——这是系统最大的护城河
- 对个人用户：AI 越来越懂你的习惯、偏好、常见问题

## 五、任务记录模板

```markdown
# 任务记录-YYYYMMDD-第X项-简述.md
## 任务（做了什么）
## 遇到的问题
## 正确路径（怎么解决的）
## 错误路径（踩了什么坑，防再犯）
## 产出（交付了什么）
## 待办（还没做完的）
```

---

# Experience-Distillation Mechanism, in Detail (English Version)

> The engine of self-evolution: every batch of tasks upgrades the system's skills one notch.

## 1. Why distillation

Every task hits new problems (rendering errors, dead paths, difficulty drift, tool traps). Left scattered, the same pits get stepped in again; dumped together, it all gets messier.

**Distillation = refining scattered experience into reusable methodology that flows back into the skills themselves.**

## 2. The closed loop

```
Task completed
    │
    ├─ ① task record appended:
    │     [Task] what was done / [Problem] what was hit
    │     [Correct path] how it was solved / [Wrong path] which pit was stepped in
    ▼
Archive accumulates (1 entry per task)
    │
    ├─ ② at N entries, distillation triggers:
    │     read all → extract common patterns → classify
    │     (operational → SOP / quality → review checklist / tooling → environment docs)
    ▼
Distillation products
    │
    ├─ ③ merged into methodology: skill version +1 (V1.0 → V1.1); old version archived (rollback possible)
    ▼
Skills updated → ④ next task uses the distilled version → new experience keeps accumulating
```

## 3. Three principles

1. **Append-only**: the archive is a running log — add, never delete
2. **Correct/wrong pairs**: recording only the right way isn't enough — the wrong path is the key to prevention
3. **Route by nature**: operational → SOP, quality → review standards, tooling → environment docs — never pile into one file

## 4. Effect

- Each round, skills get "stronger": stricter review, fewer pits, faster delivery
- After 10 rounds, what accumulates is **real pit-stepping experience**, not theory — the deepest moat
- For individual users: the AI understands your habits, preferences, and recurring problems better and better

## 5. Task-record template

```markdown
# Task-YYYYMMDD-#N-brief.md
## Task (what was done)
## Problem encountered
## Correct path (how solved)
## Wrong path (which pit, for prevention)
## Deliverables
## To-do (leftovers for next time)
```
