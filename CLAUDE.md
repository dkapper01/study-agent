# Claude Certified Architect – Foundations Study System

## Purpose
A multi-agent system to help the user pass the Claude Certified Architect – Foundations exam and apply the knowledge in real-world AI implementation work.

## Exam Overview
- **Format:** Multiple choice, 4 scenarios (picked from 6), one correct answer per question
- **Passing score:** 720 / 1000 (scaled)
- **No penalty** for guessing

## 5 Domains & Weights
| Domain | Weight | Focus |
|--------|--------|-------|
| 1. Agentic Architecture & Orchestration | 27% | Agentic loops, multi-agent systems, hooks, session management |
| 2. Tool Design & MCP Integration | 18% | Tool descriptions, MCP servers, error responses, built-in tools |
| 3. Claude Code Configuration & Workflows | 20% | CLAUDE.md, slash commands, skills, plan mode, CI/CD |
| 4. Prompt Engineering & Structured Output | 20% | Few-shot, JSON schemas, tool_use, batch processing |
| 5. Context Management & Reliability | 15% | Context windows, escalation, error propagation, human review |

## 6 Exam Scenarios
1. Customer Support Resolution Agent (Domains 1, 2, 5)
2. Code Generation with Claude Code (Domains 3, 5)
3. Multi-Agent Research System (Domains 1, 2, 5)
4. Developer Productivity with Claude (Domains 2, 3, 1)
5. Claude Code for Continuous Integration (Domains 3, 4)
6. Structured Data Extraction (Domains 4, 5)

## Agent Architecture
```
cert-coordinator (hub)
├── quiz-agent         — generates scenario-based practice questions per domain
├── teach-agent        — explains concepts with analogies + real examples
├── exercise-agent     — builds hands-on coding exercises from the exam guide
├── progress-agent     — tracks scores per domain, identifies weak areas
└── exam-sim-agent     — simulates a full timed exam (4 random scenarios, 12 questions)
```

## Key Files
- `progress/state.json` — scores, attempts, weak domains, last session
- `progress/session-logs/` — per-session quiz results
- `exercises/` — hands-on exercise files and solutions
- `.claude/agents/` — all sub-agent definitions

## Critical Exam Concepts (high-frequency on exam)
- `stop_reason` control flow: "tool_use" vs "end_turn"
- Programmatic enforcement vs prompt-based guidance (hooks beat prompts for critical rules)
- Subagents do NOT inherit parent context — must be passed explicitly
- Tool descriptions are the PRIMARY mechanism for tool selection
- `tool_choice: "any"` forces a tool call; `"auto"` may return text
- CLAUDE.md hierarchy: user → project → directory
- `.claude/rules/` with YAML glob patterns for path-scoped conventions
- `-p` flag for non-interactive CI mode
- Message Batches API: 50% cost savings, 24hr window, NO multi-turn tool calling
- "Lost in the middle" effect — key facts at start/end of context
- Hooks (PostToolUse) for deterministic data normalization
- Few-shot examples > general instructions for consistency
