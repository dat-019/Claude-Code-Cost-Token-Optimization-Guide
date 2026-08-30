# Claude-Code-Cost-Token-Optimization-Guide
Personal reference guide for minimizing token consumption and maximizing performance in Claude Code workflows.

---

## 1. Model Selection & Routing

Always default to **Sonnet** and escalate deliberately. Leaving heavier models selected is a standing cost multiplier.

| Model | Input / 1M | Output / 1M | Output Cost vs Sonnet | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Haiku 4.5** | $1.00 | $5.00 | 0.3× | Simple delegated tasks, subagents, mechanical edits |
| **Claude Sonnet 5** | $3.00 | $15.00 | Baseline (1.0×) | **Default** for 90%+ of routine coding and refactoring |
| **Claude Opus 5** | $5.00 | $25.00 | 1.7× | Gnarly multi-file architecture, deep debugging |
| **Claude Fable 5** | $10.00 | $50.00 | 3.3× | Extreme edge cases only; enforces extended thinking |

* **Switch mid-session:** Run `/model`
* **Set permanent default:** Configure via `/config`

---

## 2. Extended Thinking & Reasoning Control

Thinking tokens bill as output tokens. On routine tasks, paying for unneeded reasoning inflates spend rapidly.

* **Adjust Effort Levels:** Use `/effort` (`low`, `medium`, `high`, `xhigh`, `max`) to set reasoning depth.
* **Disable Thinking:** Turn off in `/config` for deterministic or mechanical tasks *(Note: Fable 5 cannot disable thinking)*.
* **Cap Budgets:** Set fixed-budget limits via environment variable:
  ```bash
  export MAX_THINKING_TOKENS=8000
  ```

---

## 3. Context & Memory Management

Claude Code sends full conversation history on every turn. Long sessions are a cost driver, not a feature.

* **`/clear` Between Unrelated Tasks:** Stops dead context from being re-processed forever.
  ```bash
  /clear auth-refactor
  ```
* **`/compact` Early:** Summarize context *before* the window balloons, as compacting a massive history is itself a high-token request.
  ```bash
  /compact Focus on test output and code changes
  ```
* **5-Minute Cache Window:** Inactivity longer than 5 minutes invalidates the API prompt cache, forcing a full-price re-read on your next prompt.
* **Audit Memory:** Run `/context` to pinpoint memory bloat and context-heavy tools.

---

## 4. Scoping & Repository Optimization

* **Lean `CLAUDE.md` (< 200 Lines):** Loaded into context at every session start. Keep only core rules/conventions; offload procedures into **Skills** (loaded on demand).
* **Scope Prompts Explicitly:** Name exact files instead of giving broad requests (e.g., *"add validation in auth.ts"* vs *"improve the codebase"*).
* **LSP Plugins Over `grep`:** Use Code Intelligence language servers so "go to definition" replaces speculative text searches.
* **Output Filtering Hooks:** Preprocess command outputs via hooks to return only error lines instead of raw 10,000-line logs.
* **CLI > MCP:** Prefer native CLI tools (`gh`, `aws`, `gcloud`) over MCP servers. Disable idle servers via `/mcp disable <server>`.

---

## 5. Subagents, Agent Teams & Execution Guardrails

* **Subagents (Cost-Savers):** Keep verbose work (running tests, parsing docs) in isolated contexts. Configure subagents to use Haiku:
  ```yaml
  model: haiku
  ```
* **Agent Teams (Cost-Multipliers):** Spawn multiple instances (~7× token consumption). If enabled, enforce Sonnet, keep teams small, and shut down idle teammates immediately.
* **Plan Mode (`Shift+Tab`):** Draft execution plans before letting Claude make changes to avoid costly rework.
* **Fast Recovery:** Press `Escape` immediately if a run strays, or use `/rewind` to return to an earlier checkpoint.

---

## 6. Spend Diagnostics & Benchmark

* **Check Spend:** Run `/usage` (or `/cost`). Press `d` for 24-hour analytics or `w` for 7-day breakdowns.
* **Target Benchmark:** Standard active usage averages **~$13/developer/day** ($150–$250/month).

---

## 7. Reference
* Model Configuration: https://code.claude.com/docs/en/model-config#adjust-effort-level
* Manage costs effectively: https://docs.ai-driven.dev.zoi.tech/guides/claude-code/cost-optimization/
