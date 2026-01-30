# Persistent Memory System for Development Projects

This repository implements a source-controlled "memory" system that enables teams (and AI tools like GitHub Copilot) to capture, persist, and share durable project knowledge, conventions, and decisions across sessions and contributors.

## What is this?

Traditional code repositories often lose valuable conventions, decisions, and insights as teams change or as projects evolve. This system provides a structured, versioned, and auditable way to persist key project "memory"—beyond just code—making it accessible to both humans and AI assistants.

## How does it work?

- **Machine-readable memory:**  
  Important learnings, architectural decisions, recurring patterns, and persistent project facts are recorded in [`docs/copilot-memory.json`](docs/copilot-memory.json).
  
- **Human-readable notes:**  
  The JSON memory is automatically mirrored to [`docs/copilot-working-notes.md`](docs/copilot-working-notes.md) for easy review by developers and new contributors.

- **Governance & Policy:**  
  The repository includes guidance and optional git hooks to help ensure persistent memory is updated regularly and appropriately. All changes are tracked and auditable via git history.

- **AI Collaboration:**  
  Tools like GitHub Copilot can reference the memory files (when attached as context) to provide more consistent and project-aware suggestions across sessions.

## Key Features

- **Durable & Auditable:** All memory is stored in version control and is reviewable.
- **Dual format:** Both human-friendly and machine-readable formats, always in sync.
- **Policy-driven:** Includes rules for what should be remembered, when confirmations are needed, and how updates are managed.
- **Collaborative:** Any contributor can review, propose, or confirm persistent memory changes.

## Usage

1. **Add learnings/conventions:**  
   When you discover a reusable fact, make a key decision, or resolve an important problem, add it to `copilot-memory.json`.

2. **Mirror & review:**  
   Regenerate `copilot-working-notes.md` (or allow automation/scripts to do so) after changes to keep documentation up to date.

3. **Follow governance:**  
   Confirm destructive/irreversible memory changes, use tags/partitions as appropriate, and commit with clear messages (e.g., `copilot-memory: add [fact/decision]`).

4. **Consult memory:**  
   Developers and AI tools can consult or attach the memory files for context, especially when onboarding, reviewing, or automating.

## Example Memory Entry

```json
{
  "ts": "2026-01-24T18:00:00Z",
  "key": "logging_policy",
  "value": "Use vector_inspector.core.logging module (log_info, log_error, log_debug) instead of print() statements; logging imports must be at top of files unless lazy loading is justified."
}
```

## Why use this system?

- Consistent practices across time and teams
- Faster onboarding of new contributors and AI agents
- Reduced risk of losing knowledge to turnover or forgotten conventions
- Transparent and safe memory management, with all changes reviewable in source control

## Learn More

- [docs/copilot-memory.json](docs/copilot-memory.json) - Machine-readable persistent memory
- [docs/copilot-working-notes.md](docs/copilot-working-notes.md) - Human-readable memory, automatically mirrored
- [copilot-instructions.md](copilot-instructions.md) - How to use and maintain persistent project memory

---
