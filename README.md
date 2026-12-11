# Research Template

A lightweight, agent-driven research environment inspired by Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## Overview

This template provides a persistent knowledge base for engineering and scientific research projects. Rather than rediscovering knowledge during every interaction, an LLM incrementally compiles, connects, and maintains knowledge across research sessions.

The objective is to separate research from implementation while allowing both to evolve together.

## Structure

```text
research-template/
├── .agents/
│   └── skills/
│       └── wiki/
│           └── SKILL.md
├── raw/
├── wiki/
│   ├── index.md
│   └── log.md
├── AGENTS.md
└── README.md
```

- `raw/` — Original source material, including papers, articles, transcripts, and notes.
- `wiki/` — Persistent, interconnected knowledge maintained by the agent.
- `index.md` — Catalogue of accumulated knowledge.
- `log.md` — Chronological record of research activities.
- `AGENTS.md` — Repository-level instructions and conventions.
- `.agents/skills/` — Reusable agent workflows.

## Operations

| Command            | Description                                  |
| ------------------ | -------------------------------------------- |
| `$wiki ingest`     | Process and integrate new sources.           |
| `$wiki query`      | Investigate a research question.             |
| `$wiki understand` | Develop a deeper understanding of a topic.   |
| `$wiki synthesize` | Connect knowledge across multiple sources.   |
| `$wiki lint`       | Identify inconsistencies and knowledge gaps. |
| `$wiki status`     | Inspect the current state of the wiki.       |

## Usage

Create a repository from this template, clone it locally, and open it with Codex.

Optionally, open the repository as an Obsidian vault to browse the wiki and visualize relationships between concepts.

This repository is intended to serve as a research companion to an engineering project:

```text
project-workspace/
├── project/
└── project-research/
```

Both repositories maintain independent histories, responsibilities, and agent configurations.

## Design Principles

- Incremental knowledge accumulation.
- Separation of raw sources and compiled knowledge.
- Explicit source provenance.
- Persistent and interconnected research memory.
- Local-first, minimal infrastructure.
- Human-directed, agent-assisted research.
- Clear distinction between evidence and hypotheses.

## Dependencies

No mandatory software dependencies or external databases.

- **Codex** — Agent runtime.
- **Obsidian** — Optional knowledge visualization.
- **Git** — Version control.

## Acknowledgements

Inspired by Andrej Karpathy's LLM Wiki architecture.

The human directs the research; the agent maintains the knowledge.
