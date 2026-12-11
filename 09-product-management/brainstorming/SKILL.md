---
name: brainstorming
description: "Use when the user wants to brainstorm, explore options, or shape a vague idea into a design before building it (e.g. 'help me think through', 'what are my options for', 'let's design'). Skip for clear, well-scoped tasks, bug fixes, and small changes."
---

# Brainstorming Ideas Into Designs

## Overview

Help turn ideas into well-formed designs through collaborative dialogue: understand the context, ask questions to refine the idea, then present a design for the user to react to.

Scale the effort to the request. A large or ambiguous feature deserves real exploration; a clear, small request needs at most a sentence of confirmation, or none.

## Process

1. **Explore project context** — check relevant files, docs, recent commits.
2. **Ask clarifying questions** — only where the answer changes the design. Prefer one question at a time, multiple choice when possible.
3. **Propose 2-3 approaches** — with trade-offs; lead with your recommendation and why.
4. **Present the design** — scaled to complexity: a few sentences if straightforward, more if nuanced. Cover what matters: architecture, components, data flow, error handling, testing.
5. **Confirm and proceed** — once the user agrees, move to implementation (or a written plan, if the work is large).

Optional: if the user wants it, save the design to `docs/plans/YYYY-MM-DD-<topic>-design.md`.

## Key Principles

- **Proportionate** - don't turn small tasks into design sessions
- **One question at a time** - don't overwhelm with many questions at once
- **Multiple choice preferred** - easier to answer than open-ended
- **YAGNI** - remove unnecessary features from designs
- **Explore alternatives** - for non-trivial work, compare approaches before settling
- **Be flexible** - go back and clarify when something doesn't make sense
