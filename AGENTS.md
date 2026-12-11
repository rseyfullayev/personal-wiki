# Research Repository

This repository implements Andrej Karpathy's LLM Wiki
architecture for project-specific research.

## Architecture

- `raw/`: Immutable original source material.
- `wiki/`: Persistent, agent-maintained knowledge.
- `wiki/index.md`: Catalogue of available knowledge.
- `wiki/log.md`: Chronological research activity.
- `.agents/skills/wiki/`: Wiki operations and workflows.

## Principles

- Compile knowledge incrementally rather than rediscovering
  it on every query.
- Never modify or delete original source material.
- Prefer updating existing wiki pages over creating duplicates.
- Maintain meaningful relationships between concepts.
- Use Obsidian-compatible wikilinks.
- Preserve citations and source provenance.
- Distinguish established facts, interpretations, and hypotheses.
- Identify contradictions rather than silently resolving them.
- Never fabricate information or citations.
- Keep the wiki consistent and navigable.

## Context Management

- Consult wiki/index.md before exploring the knowledge base.
- Read only relevant pages and source materials.
- Avoid redundant processing and unnecessary file creation.
- Consult recent log entries when recovering project context.

## Operations

Follow the wiki skill defined in:

`.agents/skills/wiki/SKILL.md`

Supported operations:

- ingest
- query
- understand
- synthesize
- lint
- status

## Maintenance

Whenever the wiki changes:

- Update the index.
- Append an appropriate log entry.
- Verify affected cross-references.

The human directs the research.
The agent maintains and organizes the accumulated knowledge.
