---
name: wiki
description: >
  Maintain and explore a persistent research knowledge base
  using ingest, query, understand, synthesize, lint, and status.
---

# Wiki

Maintain a persistent, interconnected research wiki based on
Andrej Karpathy's LLM Wiki architecture.

## Commands

### ingest [source]

Integrate new source material into the existing knowledge base.

1. Read the source from raw/.
2. Identify its key concepts, claims, and findings.
3. Search the existing wiki for related knowledge.
4. Create or update relevant wiki pages.
5. Establish meaningful cross-references.
6. Identify contradictions and limitations.
7. Preserve references to the original source.
8. Update wiki/index.md and wiki/log.md.

Never modify the original source.

If a source cannot be accessed, report the limitation rather
than inventing its contents.

### query [question]

Answer a specific question using accumulated knowledge.

1. Read wiki/index.md.
2. Locate relevant wiki pages.
3. Follow relevant cross-references.
4. Consult raw sources when necessary.
5. Provide a precise answer with citations.
6. Identify uncertainties and missing information.

Do not modify the wiki unless requested.

### understand [topic]

Help the researcher develop a deep understanding of a topic.

1. Identify relevant concepts and prerequisites.
2. Explain the underlying problem and motivation.
3. Introduce intuition before formal definitions.
4. Explain mechanisms, mathematics, and relationships.
5. Provide examples where useful.
6. Connect the topic to existing research knowledge.
7. Identify misconceptions and limitations.

Prioritize understanding over summarization.
Distinguish established knowledge from interpretation.
Do not modify the wiki unless requested.

### synthesize [topic or question]

Develop higher-level understanding across multiple sources.

1. Identify relevant wiki pages and original sources.
2. Compare their findings and assumptions.
3. Identify agreements, contradictions, and connections.
4. Develop new insights and research questions.
5. Distinguish evidence from speculative hypotheses.
6. Save the synthesis as a wiki page.
7. Update wiki/index.md and wiki/log.md.

Never present a hypothesis as an established fact.

### lint

Inspect the knowledge base for:

- Broken links.
- Orphan pages.
- Duplicate concepts.
- Contradictory claims.
- Unsupported statements.
- Missing citations.
- Outdated information.
- Missing conceptual connections.
- Important knowledge gaps.

Report findings and recommended changes.
Apply corrections only after approval.

### status

Report the current state of the knowledge base:

- Number of raw sources.
- Number of wiki pages.
- Unprocessed sources.
- Recently updated knowledge.
- Major research themes.
- Open research questions.
- Known contradictions and knowledge gaps.

Do not modify any files.

## General principles

- Treat raw/ as immutable source material.
- Treat wiki/ as compiled, evolving knowledge.
- Read the index before exploring the entire wiki.
- Prefer updating existing pages over creating duplicates.
- Use Obsidian-compatible wikilinks.
- Preserve source provenance.
- Distinguish facts, interpretations, and hypotheses.
- Never fabricate citations or experimental findings.
- Read only the files necessary for the current operation.
- Avoid unnecessary model calls and redundant processing.
- Follow repository-level AGENTS.md instructions.

## Invocation

Interpret the first argument as the command and the
remaining arguments as its input.
