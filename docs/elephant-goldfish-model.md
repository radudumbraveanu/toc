---
type: Technology
title: Elephant-Goldfish Model (EGM)
description: A plugin of skills for AI coding agents (Claude Code, Codex and others) that designs a feature as a written spec first, then has fresh, zero-context reviewer agents attack it.
resource: https://github.com/google/elephant-goldfish-model
tags: [ai-agents, claude-code-plugin, spec-driven-development, design-review, context-engineering, google]
generated: { by: claude/sonnet-5.5, at: 2026-11-04T13:00:00Z }
sources:
  - { resource: https://github.com/google/elephant-goldfish-model, id: repo, title: "EGM README, Apache-2.0" }
---

The "elephant" is your main agent: it knows the whole project and drafts the design. The "goldfish" reviewers see only the document and the code it points to, so they catch what the draft assumes without saying.

Despite the repo name, it is not an ML model. It ships skills, not weights.

# When it is useful

- You are about to let an agent build a medium or large feature and want to agree the design before any code.
- A design looks fine to you and the agent, but you suspect hidden assumptions that someone without the context would question.
- The docs of an existing codebase have drifted from the source and you want them checked or rebuilt.
- You want the human decisions (trade-offs, approval) kept in your hands while the agent does the legwork.

**Where it beats the alternatives**

- Asking the same agent to review its own plan: the reviewers start with a clean context, so they do not share the author's blind spots.
- Jumping straight to code: you review a short document instead of a large diff.
- Not worth it for a small, clear bug fix. The project says to use the normal workflow there.

# Example

Install in Claude Code, start a new session, then run the three steps:[^repo]

```bash
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm

/egm:egm-brainstorm Add webhook delivery to this project.
/egm:egm-draft
/egm:egm-review design_draft.md
```

Review needs an agent session that can start fresh subagents.

[Elephant-Goldfish Model on GitHub](https://github.com/google/elephant-goldfish-model)

[^repo]: Commands from the project README, Apache-2.0.
