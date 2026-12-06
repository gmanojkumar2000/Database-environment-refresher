# Repository Agent Instructions

## Cost-Aware Subagent Delegation

Whenever the user asks to "use subagents" or when a task can be broken into subagents:

1. **Use Cheaper Models for Well-Defined / Easier Tasks:**
   - **In Antigravity:** Invoke subagents (`invoke_subagent`) with `Model: "flash"` or `Model: "flash_lite"` for narrow, well-defined, repeatable, or easier independent tasks (such as bulk file updates, simple code generation, targeted audits, documentation, or formatting).
   - **In Codex:** Use cheaper models such as `gpt-5.6-luna` (with low reasoning) for narrow, repeatable, read-only or simple tasks, and `gpt-5.6-terra` (with low/medium reasoning) for bounded scans and reviews.
2. **Keep High-Stakes Work on the Primary Agent:**
   - Keep architecture, security decisions, complex debugging, cross-module integration, destructive actions, and final verification with the primary agent.
3. **Avoid Unnecessary Coordination Overhead:**
   - Only delegate independent work where the cost/speed benefit outweighs coordination overhead.
   - Always verify and cross-check subagent outputs before finalizing.

See [`.agents/rules/subagent-delegation.md`](.agents/rules/subagent-delegation.md) for the full rule.
