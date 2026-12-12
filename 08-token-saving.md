# Token saving: pick the model and reasoning level per task

Spend expensive reasoning where it changes the outcome (planning, hard debugging), and run everything repetitive on a lower effort or a cheaper model, but only after a test shows quality holds.

## 1. The core rule (vendor guidance)

- [Anthropic: Effort](https://platform.claude.com/docs/en/build-with-claude/effort) · 📄 Living doc
  - Start with `high`; most of the capability gain is already there.
  - Step up to `xhigh` only for the hardest long-running coding and agentic work where you measured a gain.
  - Step down to `medium` or `low` where your evals show quality holds.
  - Effort is a behavioral signal, not a hard token budget, and it also shortens tool calls, not just thinking.
- [OpenAI: Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) · 📄 Living doc
  - `reasoning.effort` values are model-dependent (`none` / `minimal` / `low` / `medium` / `high` / `xhigh` / `max`).
  - Lower effort favors speed and fewer tokens; higher effort thinks more completely.
- [OpenAI: Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) · 📄 Living doc
  - Keep prompts straightforward; "think step by step" can hurt reasoning models.

## 2. Playbook: plan high, execute low, test cheaper

1. **Plan at `xhigh`** (or the top model): requirements, architecture, the step list, acceptance checks.
2. **Write the plan to a file**, then start a fresh session for execution, so the long planning context is not re-sent every turn.
3. **Execute routine steps at `low`** or on a cheaper model (Sonnet or Haiku, a smaller GPT).
4. **A/B before you downgrade for good**
   - Run the same task on the current setting and on one step cheaper (lower effort or smaller model).
   - Judge both against the same acceptance check (tests pass, output matches a reference, reviewer rubric).
   - No difference: keep the cheaper setting. Worse: go back up one step.
5. **Keep a control sample**: periodically re-run a few tasks on the top setting, since cheaper routes drift as models change.
6. **Escalate on failure, not by default**: if the cheap run fails its check, retry once at the next level up.

Caution: lowering effort is not always cheaper end to end.
- [Codex Knowledge Base: 90 agent runs](https://codex.danielvaughan.com/2026/07/06/reasoning-effort-not-tool-access-first-try-reliability-agentic-code-generation-codex-cli-reasoning-configuration/): moving reasoning from High to xHigh raised perfect first-run outcomes from 28% to 89% for 9-29% more cost. · 📅 7/6/26
- For multi-step code, rework from a weak first try can cost more than the higher effort would have.

## 3. Claude Code settings

- [Model configuration docs](https://code.claude.com/docs/en/model-config) · 📄 Living doc
  - `/model opusplan`: Opus in plan mode, switches to Sonnet automatically for execution.
  - `/effort low|medium|high|xhigh|max` in a session, `claude --effort low` for one session, `CLAUDE_CODE_EFFORT_LEVEL` env var overrides everything.
  - Practical: plan with `/effort xhigh`, approve the plan, then `/effort low` for execution.
- [Subagents docs](https://code.claude.com/docs/en/sub-agents) · 📄 Living doc
  - Give each subagent its own `model:` (e.g. `model: haiku` for search and lookups).
  - Built-in subagents inherit the parent model unless you set `CLAUDE_CODE_SUBAGENT_MODEL` to force one model on all of them.
- [Claude Help Center: Models, usage, and limits in Claude Code](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code) · 📄 Living doc
  - Opus pays off most when writing the plan; execution is mostly mechanical and Sonnet handles it at a fraction of the cost.
  - Haiku for quick lookups, simple edits, high-volume scripted runs.
- [Manage costs effectively](https://code.claude.com/docs/en/costs) · 📄 Living doc
  - `/clear` between unrelated tasks; stale context is re-sent on every message.
  - `/compact <what to keep>` to summarize with focus.
  - Keep `CLAUDE.md` under 200 lines; move specialized instructions into skills, which load only when used.
  - Lower extended thinking / effort for simple tasks; thinking tokens bill as output.
  - Subagents keep verbose output out of the main context, but each one sends its own requests.
  - `/usage` shows where tokens went and suggests fixes.

## 4. Codex CLI settings

- [Codex configuration reference](https://developers.openai.com/codex/config-reference) · 📄 Living doc
  - `model_reasoning_effort`: default effort (levels depend on the model: `low` ... `xhigh`, `max`, `ultra`).
  - `plan_mode_reasoning_effort`: separate effort for plan mode.
  - `agents.default_subagent_model` and `agents.default_subagent_reasoning_effort`: cheaper defaults for spawned agents.
  - Profiles: `$CODEX_HOME/<name>.config.toml`, selected with `--profile <name>`.
  - One-off override: `codex -c model_reasoning_effort='"low"'`.

Example `~/.codex/config.toml`:

```toml
model_reasoning_effort = "low"          # routine execution
plan_mode_reasoning_effort = "xhigh"    # planning only

[agents]
default_subagent_reasoning_effort = "low"
```

- [Codex Knowledge Base: Reasoning effort tuning](https://codex.danielvaughan.com/2026/03/27/reasoning-effort-tuning/): worked config examples for plan-high / execute-lower. · 📅 3/27/26

## 5. Practitioner write-ups

- [Jon Hjerpbakk: My 10 ways to save tokens in Claude Code](https://hjerpbakk.com/blog/2026/11/17/top-10-ways-to-save-tokens) · 📅 11/17/26
  - From his own logs: about $1,600 could have been saved just by running subagents on Sonnet.
  - Tips apply to Codex too; `/clear` between tasks costs nothing.
- [Streaver: Reduce Claude Code token usage with subagents](https://streaver.com/insights/blogs/reduce-claude-code-token-usage) · 📅 10/20/26
  - Three tiers: Haiku reads and fetches, Sonnet executes to a precise spec, Opus plans, judges, and orchestrates.
- [wmedia.es: Pick the right Claude Code model (and when to use opusplan)](https://wmedia.es/en/tips/claude-code-choose-right-model) · 📅 3/2/26

## 6. Batch mode: 50% off, use it for every non-urgent job

All three vendors charge **half price** for batch requests. If a result is not needed within the next minutes, batch it. Typical program-management fits: weekly status reports for every program, overnight summaries of yesterday's meetings and tickets, bulk risk tagging, re-scoring a backlog.

- How it works: put many requests in one job, submit, poll until done (usually under an hour, guaranteed within 24 hours), match results by your own ID.
- Stacks with prompt caching: a shared long instruction or template is cached across requests for a further discount.
- Not for interactive agents: Claude Code, Codex, and `agy` sessions run live; batch is an API feature for scripts and scheduled jobs.
- Schedule rule: anything needed at 7 AM can be submitted the evening before.

**Anthropic Claude**
- [Batch processing docs](https://platform.claude.com/docs/en/build-with-claude/batch-processing): 50% lower cost; up to 100,000 requests or 256 MB per batch; most batches finish within 1 hour; results kept 29 days. · 📄 Living doc
  - Batch requests are not eligible for zero data retention; check policy before batching sensitive transcripts.

**OpenAI GPT**
- [Batch API guide](https://developers.openai.com/api/docs/guides/batch): 50% lower cost, separate queued-token limit, 24-hour turnaround; input is a `.jsonl` file, one request per line. · 📄 Living doc

**Google Gemini**
- [Batch API docs](https://ai.google.dev/gemini-api/docs/batch-mode): 50% of standard cost, 24-hour target turnaround (usually much faster); inline requests or a JSONL file. · 📄 Living doc
- [Gemini Cookbook: Batch mode notebook](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Batch_mode.ipynb): end-to-end example, including file inputs for PDFs and media. · 📄 Living doc

**Real-world examples**
- [Jay Banlasan: Optimize batch AI processing for cost](http://jaybanlasan.com/systems/ai-models/optimize-batch-ai-processing-cost/): nightly AI summaries for 2,000 records went from $180 to $90 per month after switching to batch; run time stopped mattering because it runs overnight. · 📅 date not shown
- [toksum.dev: Batch API, the 50% discount you're probably not using](https://toksum.dev/guide/batch-api-explained/): submit yesterday's conversations, tickets, or logs at midnight, collect at 4 AM, load summaries into the dashboard before work starts. · 📅 updated 5/27/26

## 7. Keep working context small and measure cost per result

Use one session per deliverable, such as a risk review or a release brief. When the deliverable changes, save a short handoff and open a fresh session. The next session can read that file and the relevant artifacts directly. [SkrrrrLabs, 4:02](https://www.youtube.com/watch?v=K0RxnE_kC3o&t=242s)

> Write a handoff file with the goal, what changed, links or paths to the relevant files, what you tried that failed, verification results, and the next action. Include any constraint the next session needs to honor.

- **Load procedures on demand.** Keep rules that apply to every task in `CLAUDE.md` or `AGENTS.md`. Put recurring task instructions in a skill and lengthy tool references in separate files. Point the agent to the heading or search term it needs. The creator reports reducing always-loaded instructions from about 30,000 to 15,000 characters. [SkrrrrLabs, 5:42](https://www.youtube.com/watch?v=K0RxnE_kC3o&t=342s)
- **Limit logs, screenshots, and research output.** Pass the relevant error lines, document excerpt, or screenshot crop. For a large investigation, ask a separate session or subagent to return findings and source paths. Compare total usage across sessions when evaluating delegation. [SkrrrrLabs, 6:16](https://www.youtube.com/watch?v=K0RxnE_kC3o&t=376s)
- **Route routine work by what it requires.** The creator began using Sonnet for routine work and reserving Opus for harder analysis and review. Use scripts for deterministic steps and approved dedicated tools for work such as transcription. [SkrrrrLabs, 5:08](https://www.youtube.com/watch?v=K0RxnE_kC3o&t=308s) · [SkrrrrLabs, 6:56](https://www.youtube.com/watch?v=K0RxnE_kC3o&t=416s)
- **Measure comparable work.** Use [ccusage](https://github.com/ryoppippi/ccusage) to inspect local Claude Code usage, including cache reads and writes. Compare estimated cost per accepted deliverable across similar tasks and include retries. Track the provider's weekly allowance separately. In the creator's before-and-after comparison, average replies per session fell from over 160 to about 70, while the reported cache-read share moved from 56% to 52%. The figures came from one practitioner's workload and used API pricing estimates. [SkrrrrLabs, 7:27](https://www.youtube.com/watch?v=K0RxnE_kC3o&t=447s)

Last updated December 12, 2026. [Source video and Korean auto-captions](https://www.youtube.com/watch?v=K0RxnE_kC3o)

[Back to index](README.md)
