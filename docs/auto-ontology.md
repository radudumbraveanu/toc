---
type: Technology
title: Auto-Ontology
description: Open-source service from NVIDIA that builds a human-reviewed "meaning layer" (business terms, joins, SQL measures) over your SQL databases, so AI agents answer data questions with fewer wrong answers.
resource: https://github.com/NVIDIA/auto-ontology
tags: [text-to-sql, ai-agents, semantic-layer, mcp, wrong-answers, nvidia, python]
generated: { by: claude/sonnet-5.5, at: 2026-11-04T09:00:00Z }
sources:
  - { resource: https://github.com/NVIDIA/auto-ontology, id: repo, title: "Auto-Ontology README, Apache-2.0" }
---

Agents that read a raw schema guess what columns mean and invent joins. They answer even when the data cannot answer.

Auto-Ontology generates the meaning from your schema and query history, lets a person certify it, and the agent queries through it.

# When it is useful

- Your text-to-SQL agent gets joins or metrics wrong, or computes "revenue" differently on each question.
- The schema has too many tables to paste into the prompt, and cost and mistakes grow with every table.
- You need the agent to say "I can't answer that" or ask a clarifying question instead of bluffing.
- A business owner must approve once what "active customer" means, and every agent should reuse that definition.
- You want Cursor or Claude Desktop to query a database through MCP tools.

**Where it beats the alternatives**

- Schema pasted in the prompt: meaning is resolved and reviewed once, not guessed per question, and context does not grow with table count.
- Hand-written semantic layer: it is drafted automatically (terms, relationships, SQL attributes from query history); people only review. Heavier to run, though: Postgres with pgvector, several services, Docker, and an LLM endpoint (NVIDIA-hosted by default).

# Examples

Expose a running deployment to an MCP client:[^repo]

```bash
AUTO_ONTOLOGY_API_URL=http://localhost:3000 \
  uvx --from "git+https://github.com/NVIDIA/auto-ontology.git#subdirectory=mcp" auto-ontology-mcp
```

Ask a question over REST (the answer arrives as an event stream with the SQL and steps):[^repo]

```bash
curl -N http://localhost:3000/api/chat/completions \
  -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question": "How many orders shipped last week?"}'
```

[Auto-Ontology on GitHub](https://github.com/NVIDIA/auto-ontology)

[^repo]: Commands from the project README, Apache-2.0.
