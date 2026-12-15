# Decision log

Every material decision made while building this project, in order. One entry per decision (or tightly related set). Prefer the *why* over the *what*.

### 2026-12-15 — Multi-agent coding system (prompts only, first slice)

- **Scope cut:** Build prompts for only two agents first — Backend, and Product Architect + Product Designer — not the full agent runtime, harness, or the other five agents yet.
- **Deliverable shape:** Prompt text only (markdown system prompts), no tooling/invokers/schemas for those agents in this pass.
- **Backend agent:** Owns APIs, services, authz, validation, error contracts; persistence via raw parameterized SQL only — **no ORM**; schema/DDL owned by a separate Data Modeling Agent.
- **Product Architect + Designer agent:** Owns brief, MVP cut, domain objects, flows, UX/a11y criteria, permissions, and API/resource *intent* — not production app code or SQL.
- **Prompt style:** Match the existing vulnerability-agent prompt engineering pattern (role, boundaries, method, hard rules, collaboration table, output contract, self-check).
- **Location:** Store new prompts under `agent_prompts/` (`backend_agent.md`, `product_architect_designer_agent.md`).

### 2026-12-15 — Prompt / decision logging + auto commit-push

- **Prompt log:** Continue using `PROMPTS.md` (existing `log_prompt.py` UserPromptSubmit hook for Claude Code). In Cursor sessions, append each user prompt to `PROMPTS.md` before finishing the turn.
- **Decision log:** Use a separate file `DECISIONS.md` (this file). Record material design/process choices after each prompt; do not dump routine implementation chatter.
- **Commit + push:** After every prompt’s work is done, commit relevant changes and push to `origin` (same intent as existing `autopush.py` Stop hook). Never commit `.env` or secrets.
- **Persistence in Cursor:** Add an always-apply project rule so every turn logs the prompt, logs decisions, then commits and pushes.
