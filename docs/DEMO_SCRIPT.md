# Demo script — Superior (≈ 4 minutes)

> **One project. One evolving brain. Any agent.**
> Superior keeps every AI coding agent synchronized with a project's architecture, tasks, decisions, errors and verified fixes using Hindsight.

## 0. Set the stage (before recording)

1. Hindsight API running on `:8888` (bank `superior`, 6 living Pages with content).
2. Superior dashboard on `http://localhost:3000` (Overview open, dark theme).
3. Optional: Hindsight Control Plane on `:9999`.
4. Reset the demo case: `node scripts/demo-handoff.mjs --reset` (reopens **E-104** with its two dead ends).

## 1. The problem (20s) — open on **Overview**

- "Every AI coding agent starts from zero. Context gets trapped in per-tool sessions, stale docs and raw logs — so the same bug is debugged twice and settled decisions get re-litigated."
- Point at the KPIs: 4/9 features shipped, 6/15 tasks done, 3 verified fixes, **9 dead ends remembered**, Hindsight online.
- Show the **Project Brief** — a living page Hindsight wrote from memory. It is not hand-edited.

## 2. The brain is Hindsight (45s) — go to **The Brain**

- **Living Pages**: click through *Project Brief → Architecture → Known Failure Patterns*. Each page answers one question and is rewritten by Hindsight from consolidated observations. Mention `tags_match: any` and the refresh button.
- **Ask the Brain**: ask *"Where does development stand and what should a new agent know before debugging E-104?"* → Hindsight **reflect** answers from memory + pages. (Takes 10–40s on a subscription LLM.)
- **Recall**: search `"verified fix synchronous retain"` → raw memories with types (world / observation), tags and document ids.
- **Memory stream**: every write mirrored into Hindsight, with status.
- "Hindsight is not a side feature — it is the memory engine. One bank per project, typed tags, observations and living pages. SQLite is only the fast system of record for typed workflow state."

## 3. Error intelligence (40s) — go to **Error Intelligence → E-104**

- Open **E-104** ("Hindsight Page 'Known Failure Patterns' rebuilds with empty content after adding a second tag").
- Point out: status *open*, recurred ×2, **2 dead ends already tried** (refresh again; recreate page with same tags), no verified fix.
- "Without memory, the next agent retries those two dead ends. With Superior, they are returned first."

## 4. The cross-agent handoff (90s) — run the live demo

In a terminal: `node scripts/demo-handoff.mjs`

- **Act 1 — Claude Code** (MCP server with agent `Claude Code`):
  - calls `get_project_context` → gets the full briefing;
  - calls `report_error` → Superior fingerprints it, matches **E-104**, returns the two dead ends;
  - records a new dead end (`add_debug_attempt` failed: raising `max_tokens` does not widen the tag scope);
  - records the working approach (`tags_match: 'any'`) and calls **`verify_fix`** with evidence.
  - Superior resolves E-104, **synchronously retains** the case into Hindsight, and schedules a rewrite of *Known Failure Patterns*.
- **Act 2 — Codex** (a different agent, new process, zero shared chat history):
  - `search_errors` → sees the **three dead ends** and the **verified fix** with evidence;
  - `recall_memory` → Hindsight recall returns the verified fix and the tag-scope decision (D-004);
  - `get_project_context` → E-104 no longer open.
- On screen: refresh **Error Intelligence → E-104** → status **resolved**, verified fix card, attempt timeline with 3 dead ends. **Agents & MCP** shows Claude Code and Codex actions in the activity feed.

## 5. Work, decisions, GitHub (30s)

- **Work**: feature cards + task board; move a task → "logged and retained into Hindsight".
- **Decisions**: D-003 "a fix counts as verified only with recorded evidence", D-004 one bank per project. Add a decision via the dialog → synchronously retained so recall sees it immediately (E-101 lesson).
- **GitHub Pulse**: real issues & PRs synced from `VishruthSai123/superior-brain`.

## 6. Close (20s) — **Agents & MCP**

- Show the connection snippets for Claude Code / Codex CLI / OpenCode and the 13 MCP tools.
- "Any agent, one brain: recall before working, record dead ends while working, verify fixes to teach the brain. That is Superior — one project, one evolving brain, any agent."

## Backup / troubleshooting

- If a live LLM call is slow: the dashboard data is already seeded; use `recall` instead of `ask_brain`; the MCP handoff demo uses the same APIs as the UI.
- `node scripts/test-mcp.mjs read` — quick MCP smoke test.
- `node scripts/bootstrap-hindsight.mjs --pages-only` — re-create/refresh Pages without re-retaining memories.
