# Self-Evolving Agent

[English](README.md) · [中文](README.zh-CN.md)

**Give any AI agent a system that grows smarter the more you use it — layered memory, experience distillation, skill evolution, and boundary guarding. No complex architecture knowledge needed.**

Do you have this experience? Every chat with an AI assistant starts from zero: it doesn't know you, it forgets last week's decisions, it asks the same clarifying questions again, and everything you learned together evaporates when the session ends.

**Self-Evolving Agent** is a deployable baseline framework: fill in the templates, and the AI starts to *remember you, get smarter, and feel smoother with every use*.

[![Release](https://img.shields.io/github/v/release/3loveljw2/self-evolving-agent)](https://github.com/3loveljw2/self-evolving-agent/releases)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Tests](https://img.shields.io/badge/tests-10%2F10%20passing-brightgreen)

## Quick Start (30 minutes)

```bash
# One-line install (PyPI)
pip install sea-memory

# Or clone the framework
git clone https://github.com/3loveljw2/self-evolving-agent.git
cd self-evolving-agent
cp templates/*.md my-agent/
```

Fill in the five template files in order:

| File | Function |
|---|---|
| `anchor.md` | System entry point — AI reads this first at every conversation start to restore context |
| `constitution.md` | Rules and iron lines — the AI's highest behavioral charter |
| `profile.md` | Who you are — role, habits, preferences, taboos |
| `memory.md` | Long-term memory — projects, decisions, pending items |
| `task-log.md` | Task traces — the raw material of experience distillation |

Then tell your AI assistant: *"read anchor.md first at the start of every conversation."* That's it — the system starts growing.

## The Minimal CLI (runnable now)

```bash
sea init                 # generate the memory structure
sea add "finished P0" --show
sea status               # layered statistics
sea read 2026-08-15      # read by date
sea distill              # cluster & distill logs → kb
sea guard                # boundary check: forbidden/red lines taboo words
```

Local-first, memory-as-files, minimal dependencies (typer + rich). 10/10 tests passing.
`sea distill` / `sea guard` are the core framework modules, retained locally under an IP strategy for now (GitHub creation timeline serves as copyright evidence); release later.

## Core Philosophy

```text
Human-led design + AI-assisted implementation
Human-led design → AI provides options → Human decides → AI executes → Trace the whole process
```

Three beliefs: **① AI is not an authoritative mentor but an intimate learning partner** — it offers options, the decision is always yours; **② failures are data, not stains** — every failure is recorded as an experience pair and distilled into skills; **③ sovereignty over my knowledge belongs to me** — data, cognition, emotion, none are handed over.

## The Five-Layer Architecture

| Layer | Content |
|---|---|
| ① System layer | Soul/profile/long-term memory — auto-injected every conversation |
| ② Knowledge-base layer | Anchor/constitution/methodology/skills — authority by version |
| ③ Notes layer | Dynamic append: to-dos, logs, daily records |
| ④ Skill layer | Accumulating evolution: task records → distillation → skills get stronger |
| ⑤ Boundary layer | Privacy/sovereignty/rollback — the guard rails that make growth safe |

## Boundary Layer (the moat)

- **Privacy & data hygiene**: three-tier data classification (🟢 neutral recordable / 🟡 sensitive never shared / 🔴 top-secret never stored); the framework itself ships zero user data — all templates are blank.
- **Sovereignty design**: AI may generate, compute, retrieve, and draft; humans decide, confirm, and own privacy; AI offers options but never decides for you.
- **Anti-sycophancy principle**: direct disagreement ≥ 80% — AI doesn't tell you what you want to hear; "you're right" ≠ "that's true."
- **Rollback guarantee**: versioning + git — anything that breaks can be restored, so iteration is safe.

## Who It's For

- Developers wanting to give their agents persistent memory
- Researchers studying long-term human–AI collaboration
- Advanced users tired of "the AI treats me like a stranger every morning"

## License

[MIT](LICENSE) — code MIT; documents CC BY 4.0.