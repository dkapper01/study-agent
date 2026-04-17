# Claude Certified Architect – Foundations Study System

A multi-agent Claude Code system that prepares you for the exam AND teaches you to apply the knowledge in real client work.

## Quick Start

```bash
cd cert-study-agent
claude
```

First session: `Use the cert-coordinator agent to start my study session`

---

## Agent Overview

| Agent | Purpose | When to use |
|-------|---------|-------------|
| `cert-coordinator` | Hub — routes to right agent, tracks overall progress | Start of every session |
| `quiz-agent` | Scenario-based practice questions, exact exam format | Daily practice |
| `teach-agent` | Deep concept explanations with real-world application | When you get something wrong or want to understand first |
| `exercise-agent` | Hands-on coding exercises from the exam guide | Weekends / deeper learning |
| `exam-sim-agent` | Full timed practice exam, 12 questions, scaled score | Weekly readiness check |
| `progress-agent` | Domain scores, concept gaps, readiness assessment | Anytime |

---

## Exam At A Glance

**Format:** Multiple choice, 4 scenarios from 6, 3 questions each = 12 questions  
**Passing:** 720/1000 scaled  
**No penalty** for guessing

### 5 Domains
| Domain | Weight | Key Concepts |
|--------|--------|-------------|
| 1. Agentic Architecture | **27%** | stop_reason, coordinator patterns, hooks, subagent isolation |
| 2. Tool Design & MCP | 18% | tool descriptions, error responses, tool_choice, MCP scoping |
| 3. Claude Code Config | **20%** | CLAUDE.md hierarchy, .claude/rules/, plan mode, CI -p flag |
| 4. Prompt Engineering | **20%** | few-shot, tool_use + JSON schema, batch API, multi-pass review |
| 5. Context & Reliability | 15% | lost-in-middle, escalation, error propagation, scratchpad files |

---

## Daily Study Commands

### Start your session
```
Use the cert-coordinator agent to start my study session
```

### Quick practice (10 min)
```
Use the quiz-agent to give me 5 questions on domain 1
```

### Learn a concept
```
Use the teach-agent to explain stop_reason control flow
Use the teach-agent to explain programmatic vs prompt enforcement
Use the teach-agent to explain the CLAUDE.md hierarchy
```

### Build something (30–60 min)
```
Use the exercise-agent to scaffold exercise 1
```

### Full practice exam
```
Use the exam-sim-agent to run a full practice exam
```

### Check your progress
```
Use the progress-agent to show my readiness report
```

---

## High-Priority Concepts (memorize these cold)

These patterns appear in every scenario. Know them before anything else:

1. **stop_reason drives the loop** — "tool_use" → continue, "end_turn" → terminate. Never parse text.
2. **Hooks > prompts for critical rules** — if it must NEVER fail, use a hook
3. **Subagents start fresh** — zero context from coordinator unless explicitly passed in the prompt
4. **Tool descriptions = tool selection** — overlapping descriptions = misrouting. Fix descriptions first.
5. **tool_choice "any" = guaranteed tool call** — "auto" might return text instead
6. **CLAUDE.md user-level ≠ shared** — project-level for team standards
7. **.claude/rules/ + glob patterns** — for conventions spanning multiple directories
8. **-p flag for CI** — non-interactive mode. CLAUDE_HEADLESS doesn't exist.
9. **Batch API = async only** — 50% cheaper, 24hr window, no blocking workflows, no multi-turn tools
10. **Few-shot > instructions** — for consistency, format, and ambiguous case handling

---

## Study Schedule (suggested)

**Week 1:** Domain 1 (27%) + Domain 3 (20%) — highest weight  
**Week 2:** Domain 4 (20%) + Domain 2 (18%)  
**Week 3:** Domain 5 (15%) + first full practice exam  
**Week 4:** Weak domains + daily practice exams until 75%+

---

## File Structure

```
cert-study-agent/
├── CLAUDE.md                          ← Auto-loaded context
├── README.md
├── progress/
│   ├── state.json                     ← All scores and flags
│   └── session-logs/                  ← Per-session quiz results
├── exercises/                         ← Exercise scaffolds (generated)
└── .claude/
    └── agents/
        ├── cert-coordinator.md
        ├── quiz-agent.md
        ├── teach-agent.md
        ├── exercise-agent.md
        ├── exam-sim-agent.md
        └── progress-agent.md
```
