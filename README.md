# Self-Evolving Agent

[English](README.md) · [中文](README.zh-CN.md)

[![CI](https://github.com/3loveljw2/self-evolving-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/3loveljw2/self-evolving-agent/actions/workflows/ci.yml)

A file-based memory system for AI agents: layered memory, experience distillation, skill evolution, boundary guard.

## Problem

- Every new session starts from zero: no user profile, no earlier decisions, the same questions asked again.
- What a session learned is lost when the session ends; a larger context window only postpones it.
- A platform-side memory feature is not readable in full, not portable, and has no export.

This repository keeps the state in plain Markdown files the user owns: the agent reads an entry file at the start of every conversation, writes a task record at the end, and periodically distills records into rules.

## Principle

```
use → task record → accumulate → distill at N records → update skill (version +1) → next task
```

1. Every finished task writes one record: the problem, the correct path, the wrong path.
2. When unfiled records reach N, distillation runs: cluster the records, extract the common rule, route it to an SOP, a review criterion, or an environment note.
3. The rule is merged into the relevant skill and the skill version increments.

Records are append-only, so every rule can be traced back to the task it came from.

## Five-layer architecture

| Layer | Content | Property |
|---|---|---|
| ① System | rules / profile / long-term memory | injected at every conversation start |
| ② Knowledge base | anchor, constitution, methodology, skills | versioned, searchable, authoritative |
| ③ Notes | todos, logs, daily records | append-only, lightweight |
| ④ Skill | skill definitions, experience records, distillation | version increments |
| ⑤ Boundary | privacy tiers, permission levels, rollback | guard rails |

## Quick start

```bash
# CLI (PyPI)
pip install sea-memory

# or start from the templates
git clone https://github.com/3loveljw2/self-evolving-agent.git
cd self-evolving-agent
cp templates/*.md my-agent/
```

| Template | Function |
|---|---|
| `anchor.md` | entry point — the agent reads it first at every conversation start |
| `constitution.md` | rules and hard lines |
| `profile.md` | who the user is: role, habits, preferences, constraints |
| `memory.md` | long-term memory: projects, decisions, pending items |
| `task-log.md` | task traces — the raw material of distillation |

Then tell the agent: "read anchor.md first at the start of every conversation."

### CLI

```bash
sea init                    # create the memory structure
sea add "finished P0" --show
sea status                  # counts per layer
sea read 2026-08-15         # read by date
sea distill                 # cluster and distill logs into the knowledge base
sea guard                   # boundary check against forbidden words
```

Local-first, memory-as-files, dependencies `typer` + `rich`. Tests: 10.

`sea distill` and `sea guard` are core modules retained in the private tree for now; `src/sea` in this repo covers `init / add / status / read`.

## Repository layout

```
self-evolving-agent/
├── src/sea/                # sea CLI (init / add / status / read)
├── tests/                  # 10 tests (layering / boundary / error paths)
├── docs/                   # spec-001-cli, memory-layout
├── architecture/           # five layers, data flow
├── distillation/           # distillation module (retained locally)
├── boundary/               # boundary guard (retained locally)
├── memory-system/          # memory layering design
├── skill-evolution/        # skill evolution mechanism
├── templates/              # anchor / constitution / profile / memory / task-log
├── .github/workflows/      # CI (Python 3.11 / 3.12)
├── CHANGELOG.md
├── CONTRIBUTING.md
├── llms.txt
└── pyproject.toml
```

## License

License: [MITNC-1.0](LICENSE) — MIT-style terms for everyone except Anthropic, PBC (code and documentation alike).

**License note (changed 2026-12-22):** MITNC-1.0 is a source-available MIT-style license that excludes Anthropic, PBC and its affiliates; it is **not** OSI-approved open source (GitHub lists it as "Other"). Commits, tags and releases published before 2026-12-22 remain under their original license.
