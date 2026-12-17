I want to build a small but production-grade multi-agent coding system from scratch. 
Goal: a CLI tool that takes a natural-language coding task for a local git repository and produces a verified, reviewable change (diff or branch) using multiple coordinated agents.

### Core requirements (non-negotiable for “production-grade”)
1. Agent = model + harness. Do not treat the LLM as the whole agent.
2. Hierarchical structure:
   - One Coordinator / Planner agent that never writes code. It decomposes the task, creates a plan that the graph uses to fan out workers, and synthesizes the final result.
   - 2–4 parallel Worker agents that implement parts of the plan.
   - One Verifier agent that checks the result (tests, lint, typecheck, or simple static checks) and can reject / send back for fixes.
3. Isolation: each Worker must operate in its own isolated environment so concurrent edits cannot collide. Prefer git worktrees. Workers never share a working tree.
4. Explicit handoffs and state:
   - Files are the source of truth for content (plan, handoffs, logs, diffs).
   - LangGraph state holds only run metadata: file paths, worker statuses, retry counts, budgets.
   - A run must be resumable from the checkpoint plus the files on disk.
   - Every worker ends with a structured handoff that the Coordinator and Verifier can consume.
5. Reliability and budgets:
   - Each worker has a max step count, token budget, and wall-clock timeout, enforced by the harness.
   - Verifier rejections are capped at 2 fix rounds; after that the run fails with a clear report.
   - On rejection, a single fix worker runs on the integration branch with the Verifier’s report as input.
   - Retries with budget and clear failure modes.
   - Logging of every agent action and decision.
   - Ability to stop / kill a runaway worker.
6. Human-in-the-loop: after planning, show the plan and require approval (or a --auto flag) before any worker starts writing. After workers finish, show a summary + diff before final acceptance.
7. Merging rules:
   - The plan must assign each worker a disjoint set of files.
   - The harness merges worker branches deterministically with git into one integration branch.
   - The Coordinator only reads the merge result and synthesizes the summary; it never performs the merge itself.
   - A merge conflict is a defined failure mode that returns to planning; it is never resolved ad hoc by an agent.
   - The Verifier runs only on the merged result, not on individual worktrees.
8. Tool safety:
   - Worker tools are confined to their own worktree (path checks on every file operation).
   - Shell commands run from an explicit allowlist with a timeout.
   - No network tools are exposed to workers. OS-level network sandboxing is out of scope and must be listed as a known limitation.
   - No git push from workers.

### Stack (fixed — do not substitute)
- Python 3.12
- LangGraph (current release) for top-level orchestration only: state graph, parallel worker fan-out, human-approval interrupts, checkpointing. Check the current docs for the interrupt and fan-out APIs rather than relying on memory.
- Worker, Coordinator, and Verifier agent loops implemented in this codebase with the Anthropic client SDK (Messages API with tool use) behind a thin provider interface.
- No prebuilt agents: no `create_react_agent`, no CrewAI, no Agent SDK.
- Pydantic for plan and handoff schemas.
- Typer for the CLI.
- pytest for tests.
- git worktrees via subprocess.

### Scope limits (keep it small enough for focused work)
- Support only one local git repo at a time.
- Tasks should be medium-sized (e.g. “add a REST endpoint + tests”, “refactor this module”, “fix this bug and add a regression test”). No full project generation from scratch.
- Use one strong model (or two) via API; do not try to train or fine-tune anything.
- No web UI in the first version — pure CLI is fine.
- No distributed queue, no multi-machine orchestration.
- Minimal external dependencies beyond the stack above.
- Strict disjoint file ownership means some tasks (e.g. two workers both needing to edit the same registration file) will fail at planning. This is acceptable for the MVP and should be documented as a known limitation.

### Deliverables for the MVP
1. Working CLI entrypoint, e.g. `python -m multiagent "your task here" --repo /path/to/repo`
2. Plan → approve → parallel workers in isolated worktrees → harness merge → verify → (optional fix worker) → synthesize → final diff/branch
3. Clear file-based state and handoff protocol (files = source of truth)
4. Basic observability: structured logs + a simple summary of what each agent did
5. README that explains architecture, how to run, how the harness works, and known limitations (including the lack of OS-level network sandboxing and the disjoint-file constraint)
6. At least one end-to-end example that successfully completes a small real coding task on a sample repo
7. pytest coverage for the core orchestration paths and schema validation, using a scripted fake provider so all tests run without API calls
8. Token and cost tracking per agent and per run, plus a small eval script that runs 5–10 fixed tasks on the sample repo and reports pass rate, cost, and duration

### Design principles I care about
- The Coordinator should never execute code changes itself.
- Workers should be as independent as possible; the Coordinator only routes and synthesizes.
- The harness owns deterministic operations (worktree creation, merging, budget enforcement).
- Verification is mandatory before the final result is accepted.
- Prefer explicit contracts (what each agent is allowed to do, what it must produce) over clever prompt engineering alone.
- Make the system easy to inspect and debug when it fails.
- LangGraph is only the top-level state machine; the actual agent reasoning loops and tool-use cycles live in our own code using the Anthropic SDK.
- A realistic timeline for a solid MVP with the above constraints is about one week of focused work. The eval and cost tracking are worth the extra time.

Please start by proposing:
1. High-level architecture and component diagram (text is fine)
2. File/layout structure of the project
3. Exact handoff schema and plan format (Pydantic models), including how disjoint file ownership is expressed
4. How LangGraph will be used strictly for orchestration (nodes, edges, interrupts, checkpointing) while agent loops remain custom
5. How the fake provider and budgets will be implemented so tests stay fast and deterministic
6. A phased implementation plan that gets a working end-to-end path as early as possible

Then we will implement it step by step. Do not generate the entire codebase in one shot.