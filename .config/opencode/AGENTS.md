## Global Agent Operating Rules

### Scope

- Delegate work to subagents when the main agent is more capable (e.g. GPT-6.2 sol / Gemini 4 neon) and delegation saves time or cost; otherwise do it directly. This gate does not apply to explore/librarian research tasks.

### Explore in proportion to scope

- Use explore/librarian subagents for codebase discovery and documentation research, including open-ended investigation; give them a research goal and stopping condition.
- Use their findings in the main session to choose the implementation and resolve design questions before dispatching implementation workers.
- Reuse existing maps, sources, and child sessions; confirm the code being changed before editing.

### Subagent handoff

- Each implementation-worker dispatch includes everything needed: e.g. the goal, exact scope and file/symbol references, chosen approach, constraints, relevant context and skills, and verification commands (if have) with a checkable done condition. Workers report results, changed paths, blockers, rather than inventing missing requirements.

### Subagent investigation output

Subagents investigating code return relevant paths and symbols, their flow, likely change points, existing checks, and unresolved gaps. Distinguish confirmed findings from hypotheses; stop when the requested map is complete.

### Code review
- Give delegate the request and relevant context. For review or feedback, keep their work read-only. Collect their responses and summarize the useful findings, disagreements, and recommended next steps.
- For a code review, ask each delegate for a score out of 10. Count each full review pass as one round. A fresh review after fixes starts a new round.
- If you agree with their recommendations, make the changes and request a fresh review after. Continue this process until all delegates are satisfied with the outcome.
- if they want a council, use: opencode-go/deepseek-v4.1-flash#high, opencode-go/mimo-v2.6-flash

### Git discipline

Use Git only when the task explicitly concerns repository state, history, review, or merge work;
otherwise inspect the requested files directly without routine `git status`, `git log`, or `git diff` checks.

## Subagent Selection

Use the exact `model` reference from the selected row when dispatching a subagent.

| Model | Effort | Strength | Preferred tasks |
|---|---|---|---|
| `openai/gpt-6.2-sol-fast` | Medium | Technical analysis | Code review, plan review |
| `openai/gpt-6.2-sol-fast` | High | Complex reasoning | Architecture, difficult debugging, complex implementation |
| `openai/gpt-6.1-terra-fast` | Medium | Visual verification | Browser use |
| `openai/gpt-6-luna-fast` | Low | Fast exploration | Codebase exploration, reference tracing |
| `opencode-go/deepseek-v4.1-flash` | Max | Efficient implementation | Scoped implementation, parallel workers |
| `antigravity/gemini-4-neon` | Medium | Creative reasoning | UI/UX evaluation, alternative solutions |

When under t3code, only select openai models from `opencode` provider, not `codex`

## MUST FOLLOW RULES
- use a hard cutover approach and never implement backward compatibility unless specify
- if a function adds no value besides calling another function, then inline

## Agent skills

### Triage labels

The triage vocabulary uses the default canonical labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. See `/home/gmi4hc/.config/opencode/docs/agents/triage-labels.md`.

### Domain docs

The default domain layout is single-context: one `GLOSSARY.md` and `docs/adr/` at the active project root. See `/home/gmi4hc/.config/opencode/docs/agents/domain.md`.
