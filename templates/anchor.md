# 锚点模板（系统入口）

> 用途：每次对话开始，AI 先读这个文件恢复上下文。这是系统的"钥匙"。
> 填写说明：替换 [方括号] 内容，其余保留。

## 〇、文件头

| 项 | 值 |
|---|---|
| 标题 | [你的系统名] · 恢复锚点 |
| 版本 | V1.0 |
| 日期 | [创建日期] |
| 性质 | 整个系统的入口。无论平台记忆是否可用，凭本文件即可恢复上下文 |
| 优先级 | 最高。每次对话开始，先定位本文件 |

## 一、你是谁（一句话）

[你的名字/身份/角色一句话，如：一名高二学生，物化生选科，正在用 AI 搭建学习系统]

## 二、系统钥匙（关键 ID）

| 项 | 值 |
|---|---|
| 知识库 | [知识库 ID 或路径] |
| 记忆空间 | [文件夹路径] |
| 任务档案 | [任务记录存放位置] |
| 回收站 | [过期文件位置] |

## 三、恢复流程（每次对话开始执行）

1. 定位本文件（搜索标题或浏览记忆空间）
2. 加载宪法层（行为准则）
3. 加载用户画像（你是谁）
4. 加载长期记忆（正在做的事）
5. 检查任务档案（上次任务状态）
6. 开始应答

## 四、当前状态快照（每次升级后更新）

| 项 | 值 |
|---|---|
| 蒸馏轮次 | 第 [N] 轮 |
| 技能版本 | [技能名 vN] |
| 待办 | [正在做的事] |

## 五、协作铁律（浓缩）

- 任务完成后自动执行：写任务记录 → 经验沉淀 → 全库检查 → 记忆同步
- 重要决策先给选项，用户确认后执行
- 引用文件只写标题不写版本号（取最新版）

---

# Anchor Template (System Entry) · English Version

> Purpose: at every conversation start, the AI reads this file first to restore context. This is the system's "key."
> How to fill: replace [bracketed] content; keep everything else.

## 0. Header

| Item | Value |
|---|---|
| Title | [Your system name] · Recovery Anchor |
| Version | V1.0 |
| Date | [creation date] |
| Nature | The entry point of the whole system. Regardless of platform memory availability, context can be restored from this file alone |
| Priority | Highest. At every conversation start, locate this file first |

## 1. Who you are (one sentence)

[Your name/identity/role in one sentence, e.g.: a Grade-11 student, physics-chemistry-biology track, building a learning system with AI]

## 2. System keys (critical IDs)

| Item | Value |
|---|---|
| Knowledge base | [knowledge-base ID or path] |
| Memory space | [folder path] |
| Task archive | [where task records live] |
| Recycle bin | [where outdated files go] |

## 3. Recovery flow (run at every conversation start)

1. Locate this file (search the title or browse the memory space)
2. Load the constitution layer (rules of conduct)
3. Load the user profile (who you are)
4. Load long-term memory (what's in progress)
5. Check the task archive (last task's status)
6. Begin responding

## 4. Status snapshot (update after every upgrade)

| Item | Value |
|---|---|
| Distillation round | Round [N] |
| Skill versions | [skill name vN] |
| Pending | [what's in progress] |

## 5. Collaboration iron lines (condensed)

- After every task completes, automatically: write task record → settle experience → full-library check → memory sync
- Important decisions: options first, execute after user confirmation
- Cite files by title only, never by version number (always take the latest)
