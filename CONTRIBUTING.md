# Contributing to self-evolving-agent

感谢你对"越用越懂你的记忆系统"感兴趣！这个项目从一个学生的真实日常使用里长出来，所有反馈都是它进化的原料。

## 你可以怎么参与

- **提 Issue**：报 bug、提功能建议、讨论方法论
- **提 PR**：修 bug、补文档、加测试
- **讨论**：在 Issue 区提问（"这个框架怎么用在我的场景？"）

## Issue 指南

- **Bug 报告**：用模板，附环境（Python 版本/系统）+ 复现步骤 + 实际 vs 期望输出
- **功能建议**：说明使用场景 + 为什么需要
- 中文或英文都可以，不要求专业术语

## 开发环境

```bash
git clone https://github.com/3loveljw2/self-evolving-agent.git
cd self-evolving-agent
uv sync            # 或 pip install -e .
uv run pytest      # 跑测试（10 个用例）
```

## 提交规范

- 提交信息用 [Conventional Commits](https://www.conventionalcommits.org/)：`feat:` / `fix:` / `docs:` / `test:` / `ci:`
- 改动必须保证 `pytest` 全绿
- 新增功能建议带测试

## 代码风格

- Python ≥3.11，全类型注解
- 中文/英文注释均可，变量名用英文
- 最小依赖原则：优先标准库

## 许可

全仓库采用 MITNC-1.0（MIT + NO CLAUDE License）：代码与文档同一许可——MIT 式条款，唯独排除 Anthropic, PBC 及其关联方。

## 待做方向（Roadmap）

- `sea distill`：经验蒸馏命令（核心模块，本地留存）
- `sea skill`：技能管理
- 欢迎在 Issue 区讨论优先级！

---

# Contributing (English Version)

The `sea` CLI is the framework's minimal executable core: 10/10 tests passing. Feature-complete core (`distill`/`guard`) is retained under an IP strategy and released later.

Ways to contribute:

1. **Try the templates**: use them in your own agent and report what breaks
2. **Run the tests**: `pytest tests/ -v` — all 10 must pass
3. **Issues**: bugs in the CLI and unclear template instructions are the most valuable reports

## Boundary for contributors

- The framework ships no user data — don't add any
- Keep the boundary-layer principles (privacy/sovereignty/anti-sycophancy/rollback) intact in any change
- All content (code and docs) is MITNC-1.0
