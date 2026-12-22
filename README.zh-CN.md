# Self-Evolving Agent

[English](README.md) · [中文](README.zh-CN.md)

[![CI](https://github.com/3loveljw2/self-evolving-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/3loveljw2/self-evolving-agent/actions/workflows/ci.yml)

面向 AI Agent 的文件式记忆系统：记忆分层、经验蒸馏、技能进化、边界守护。

## 解决什么问题

- 每次新会话都从零开始：不认识用户、忘了之前的决定、重复问同样的问题。
- 会话里学到的东西在会话结束时丢失；更大的上下文窗口只是把这件事推迟。
- 平台自带的记忆功能：读不全、不可迁移、没有导出接口。

本仓库把状态保存在用户自己的纯文本 Markdown 文件里：Agent 每次对话开始读入口文件，任务结束写一条任务记录，记录积到阈值后蒸馏成规则。

## 原理

```
使用 → 写任务记录 → 累积 → 满 N 条触发蒸馏 → 更新技能（版本 +1）→ 下一次直接用
```

1. 每次任务结束写一条记录：问题、正确路径、错误路径。
2. 未归档记录满 N 条时执行蒸馏：聚类 → 提炼共性规则 → 分流为 SOP、审查标准或环境说明。
3. 规则合并进对应技能，技能版本号 +1。

记录只追加不覆盖，每条规则都能回溯到产生它的那次任务。

## 五层架构

| 层 | 内容 | 属性 |
|---|---|---|
| ① 系统层 | 规则 / 画像 / 长期记忆 | 每次对话自动注入 |
| ② 知识库层 | 锚点、宪法、方法论、技能 | 按版本权威，可检索 |
| ③ 笔记层 | 待办、日志、每日记录 | 只追加，轻量 |
| ④ 技能层 | 技能定义、经验档案、蒸馏机制 | 版本递增 |
| ⑤ 边界层 | 隐私分级、权限分级、回滚机制 | 守护 |

## 快速上手

```bash
# CLI（PyPI）
pip install sea-memory

# 或从模板开始
git clone https://github.com/3loveljw2/self-evolving-agent.git
cd self-evolving-agent
cp templates/*.md my-agent/
```

| 模板 | 作用 |
|---|---|
| `anchor.md` | 入口——每次对话开始先读它恢复上下文 |
| `constitution.md` | 行为准则与硬边界 |
| `profile.md` | 用户画像：角色、习惯、偏好、禁忌 |
| `memory.md` | 长期记忆：项目、决策、待办 |
| `task-log.md` | 任务记录——蒸馏的原料 |

然后告诉 Agent：「每次对话先读 anchor.md」。

### CLI

```bash
sea init                    # 生成记忆目录结构
sea add "finish P0" --show
sea status                  # 各层条目计数
sea read 2026-08-15         # 按日期读取
sea distill                 # 聚类并蒸馏日志到知识库
sea guard                   # 边界检查：违禁词 / 红线词
```

本地优先、记忆即文件，依赖 `typer` + `rich`，测试 10 项。

`sea distill` 与 `sea guard` 为核心模块，目前保留在私有目录；本仓库 `src/sea` 包含 `init / add / status / read`。

## 目录

```
self-evolving-agent/
├── src/sea/                # sea CLI（init / add / status / read）
├── tests/                  # 10 个测试（分层 / 边界 / 异常）
├── docs/                   # spec-001-cli、memory-layout
├── architecture/           # 五层架构与数据流
├── distillation/           # 蒸馏模块（本地保留）
├── boundary/               # 边界守护（本地保留）
├── memory-system/          # 记忆分层设计
├── skill-evolution/        # 技能进化机制
├── templates/              # anchor / constitution / profile / memory / task-log
├── .github/workflows/      # CI（Python 3.11 / 3.12）
├── CHANGELOG.md
├── CONTRIBUTING.md
├── llms.txt
└── pyproject.toml
```

## License

许可：[MITNC-1.0](LICENSE) —— MIT 式条款，唯独排除 Anthropic, PBC 及其关联方（代码与文档同一许可）。

**许可说明（2026-12-22 更改）**：MITNC-1.0 是 source-available 许可——条款沿用 MIT，但排除 Anthropic, PBC 及其关联方；它不是 OSI 认可的开源许可（GitHub 显示为 Other）。2026-12-22 之前发布的 commit/tag/Release 仍按原许可生效。
