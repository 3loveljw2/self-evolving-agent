# 版本管理与回滚

> 系统可回滚是信任的底线：改坏了能还原，才敢放心迭代。

## 一、版本号规则

- 版本号格式：V大.小（V1.0 → V1.1 修订 → V2.0 大改）
- 版本号出现在：文件自身标题、蒸馏报告、锚点版本历史区
- 引用规则：索引/引用只写「标题+位置」不写版本号（检索取最新版）——避免引用断裂

## 二、归档机制

| 状态 | 位置 | 说明 |
|---|---|---|
| 当前权威版 | 原位 | 系统加载它 |
| 旧版本 | 归档区/回收站 | 不参与索引，可手动找回 |
| 废弃测试 | 回收站 | 用户定期清理 |

## 三、回滚流程

1. 发现系统异常/改错 → 定位问题版本
2. 从归档找回旧版（或 git checkout 历史 commit）
3. 恢复为权威版 → 验证
4. 记录回滚原因（经验档案）

## 四、git 配合（推荐）

如果系统文件用 git 管理：
- 每次修改 = 一个 commit（信息写清楚改了什么）
- 回滚 = `git revert` 或 `git checkout`
- 分支 = 实验新功能不破坏稳定版

## 五、铁律

- **重大变更先备份**（改前先确认旧版可恢复）
- **一次改一处，验证一处**（别一次改一堆然后一起炸）
- **改坏不硬扛**：立即回滚，回滚后总结经验

---

# Version Management & Rollback (English Version)

> Rollback-ability is the bottom line of trust: only when a bad change can be restored do you dare iterate boldly.

## 1. Version-number rules

- Format: Vmajor.minor (V1.0 → V1.1 revision → V2.0 major change)
- Version numbers appear in: file titles, distillation reports, the anchor's version-history area
- Citation rule: indexes/references carry "title + location" only, never version numbers (retrieval takes the latest) — avoids broken references

## 2. Archiving

| State | Location | Notes |
|---|---|---|
| Current authoritative | In place | What the system loads |
| Old versions | Archive/recycle area | Out of the index; manually recoverable |
| Abandoned experiments | Recycle area | Cleaned periodically by the user |

## 3. Rollback flow

1. Spot an anomaly / bad change → identify the problem version
2. Recover the old version from archive (or `git checkout` a historical commit)
3. Restore as authoritative → verify
4. Record the rollback reason (experience archive)

## 4. Git pairing (recommended)

If system files are git-managed: every edit = one commit (clear message); rollback = `git revert` / `git checkout`; branches = experiment without breaking the stable version.

## 5. Iron rules

- **Back up before major changes** (confirm the old version is recoverable before changing)
- **One change at a time, verify one at a time** (don't change a pile and explode together)
- **Don't tough it out when broken**: roll back immediately, then summarize the lesson
