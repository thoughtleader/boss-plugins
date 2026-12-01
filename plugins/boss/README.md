# Boss Protocol

Boss Protocol is a set of Claude tools that help Claude and you work faster, for less money than running agents in bulk, and get most work accepted the first time. First it moves the thinking forward: several models weigh a decision before you commit to it, and a plan is checked before anything is built. Then it builds the approved plan with a self-measuring orchestrator that runs each step at the model and effort that step needs, and records what every step cost. In the author's own runs, the cheaper model did about three quarters of the building at the same first-pass rate as the top tier; the top tier is kept for planning, checks and review. Against running many agents in bulk, a message you send took 80% fewer price-weighted tokens. For a small job, one plain chat is far cheaper.

## The idea

Most work is one of two kinds: making something new, or fixing something that is wrong. Agile taught one habit for both: ship a small piece, look at it, adjust, repeat.

With agents that habit gets expensive in a particular way. Starting a pass costs one prompt. Finishing it costs tokens, a fresh read of the same files, a review and often a redo. Iteration is not the mistake. Spending ten passes to find out what one good question would have shown is.

So Boss Protocol puts the thinking first, and keeps doing it while you iterate.

- **Before the build.** The council (`/boss:council`) sends one question to several models. Each answers on its own, and a chair model writes one synthesis: the recommended answer, where the seats agree and disagree, the strongest minority view, the risks and a next step. For a job with many steps, a planner writes the plan and a plan checker reads it before you approve it.
- **During the build.** The same tools work on small decisions. A quick council settles a choice that would otherwise cost a round of rework. A try-it row builds the smallest working version when too much is unknown to plan. A run that ends gets one independent review against its own goal.
- **The build itself.** The orchestrator runs the approved plan in waves of subagents, so the main chat's context stays smaller than it does when many agents run in bulk (though larger than a plain chat's). Each row runs at the model and effort its role needs, set by a preset you choose. The ledger records every attempt: the model, the effort, the tokens, the time and whether it passed its first review, where Claude Code reports them. That is what self-measuring means here; it measures, and does not retune itself. A row that fails is retried one step up, with the cause written down.

## One job, start to finish

Say you need CSV export on a reports page, and you are unsure whether to build it in the browser or on the server.

```
/boss:council Should the CSV export run in the browser or on the server?
/boss:start Add CSV export to the reports page
/boss:approve
/boss:status
/boss:cost
```

1. `/boss:council` runs a preflight (free checks, then a small paid test prompt per seat unless one passed in the last 10 minutes), then the seats answer and the chair writes the synthesis. The answers stay on disk. Seats are real model calls and are paid.
2. `/boss:start` names the run, writes the brief to a run folder and proposes how much planning the job needs: try first, stage by stage, or a full design. Try first builds the smallest working version; otherwise the planner writes the plan (or says the job is small enough to skip one), the plan checker reads it, and you are asked to approve it.
3. `/boss:approve` sets the launch cap and starts the first wave. Rows in a wave run in parallel as subagents.
4. `/boss:status` shows what is running, what is next and what finished. If you need to stop, `/boss:stop`, then `/clear`, then `/boss:resume <run name>` picks the run up from its files.
5. `/boss:cost` prints, per row, the attempts, tokens, tool uses, time, retries, escalations and whether the row passed its first review. It prints no prices.

## By the numbers

These figures come from one developer's own runs on one machine between October and November 2026 (about 135 orchestrated runs and 1,459 plan rows; the comparison chats from the author's earlier habits go back to September 2026), measured by the plugin's own ledger and the Claude Code transcripts it reads. They are not a benchmark and not a controlled experiment, and your numbers will differ. Terms: a *token* is a word-piece the model reads or writes; the *context window* is how much the model can hold at once; *first-pass* means a piece of work passed review without a redo; *price-weighted tokens* counts every token at its list price relative to one top-tier input token, so cheaper models and cheap cached re-reads count for less.

**It builds on the cheaper model, and the cheaper model keeps up.**
- Three quarters of build work (73% of builder tokens, 73% of build rows) ran on the mid-tier model (Sonnet). First-pass was 90.0% on that model (713 of 792) against 89.6% on the top-tier model (225 of 251).
- For the same kind of job, the top-tier builder used about twice the price-weighted tokens (median 796k against 402k per attempt). It did not read or write more tokens (6.4M against 5.9M processed, no clear difference); each one costs twice as much.
- A trial of the dearer model for creative rows (340 rows, October 2026) ended for that reason: about twice the cost for no better first-pass. The default went back to the cheaper model, with the dearer one kept as the step up after a failure.
- Planning, plan checks and most reviews stay on the top tier on purpose. By price the top tier is still 57% of subagent spend. Planning is about 3% of the tracked work and review about a quarter.

**It keeps the main conversation smaller than running agents in bulk.**
- In orchestrated chats, subagents processed 84% of all tokens, each in its own fresh context, and the main chat 16% (by price, 77% against 23%).
- The main chat's largest context was a median 205k tokens, against 878k in the author's earlier habit of running many agents in bulk and 130k in chats with no subagents. Orchestrated chats were compacted more often than the earlier bulk chats: 34 of 110 (31%, 142 compactions) against 17 of 82 (21%). The run's state lives in files, and after a compaction the next fifteen calls needed a median of zero recovery steps (32 cases, an earlier small sample).
- Compared with that earlier bulk style, a message you send took 80% fewer price-weighted tokens (1.26M against 6.28M) and a code commit 39% fewer. At list prices that is roughly $5 against $25 per message. That is an estimate at list prices, not a bill. Not like for like: different jobs and an earlier period, and the per-commit figure is soft.

**It mostly gets it right the first time.**
- 92% of first attempts (1,238 of 1,347) were accepted first time. 8% of attempts needed a redo, and a row that needed one cost about 2.3 times a clean row. A step up to a dearer model was needed on under 1% of attempts.
- Review is the safety net: of 153 gated reviews, 108 found something and 92 (60%) were followed by fix or further build work (an upper bound on real fixes). It is not a guarantee: fixes still turned up after runs closed.

**When it does not pay.** Orchestration adds overhead. For a small job, one plain chat with no subagents used far fewer tokens: a median 82k price-weighted tokens per message you send against 1.26M for an orchestrated chat, and even the main chat alone used about three times as much (251k against 82k). That is not like for like, because orchestrated chats take bigger jobs, but per code commit it was still about 2.3 times as much (a small sample: 12 plain chats). Rows over about 80 tool calls or 20 minutes lose first-pass, so keep rows small. Use it for work you would otherwise spread across many files, steps or review rounds, not for a one-file edit.

How these were measured: `/boss:cost` reads the run ledger and writes nothing. The `ledger.js report` commands build a local metrics database from your own Claude Code transcripts when you run them. The measuring sends nothing anywhere. Most figures above come from a separate analytics add-on that is not part of this plugin; `ledger.js report first-pass` and `ledger.js report retries` reproduce the first-pass and redo figures.

## What you get

| Part | The problem it addresses |
|---|---|
| Council | One model's answer to a hard question is one opinion. Several models, a chair, and the minority view kept give you the disagreement before you build on it. |
| Orchestrator | A long job in one chat fills its context and loses the thread. Subagents work in their own contexts, and plan, rows, results and ledger live in files, so a compaction or a new chat loses nothing. |
| Usage policy | Every subagent on the strongest model is the expensive default. Presets (`economy`, `balanced`, `quality`, `max`) set a model and effort per role, and launch caps stop a loop. |
| Meter | Progress inside a long run is hard to see. The chat meter shows bars, elapsed time and token totals in the messages, and `/boss-meter` opens a live pane. |
| Hooks | Rules that live only in a prompt get forgotten. Hooks record each launch and completion, flag overlong worker replies, keep read-only roles out of the repo and remind the main chat to delegate. |

The ledger records every attempt, so you can tune the presets from data: `ledger.js report first-pass` shows how often each model and effort passed its first review. The plugin does not retune itself; you change a preset in your own `wfp.json`.

## Requirements

- Claude Code 2.1.321 or newer.
- Node 22.13 or newer.
- `git`, for runs that commit, and `jq`.
- Python 3.11 or newer, and the `claude` CLI, for the council only. Other council seats need the `codex`, `agy` or `qwen` CLI, or an `OPENROUTER_API_KEY`. Without them the rest of the plugin works.
- Developed and used on Linux and WSL2. The engine and hooks are plain Node and should run on macOS. The council needs a POSIX system. Native Windows is untested.

## Install

```bash
claude plugin marketplace add thoughtleader/boss-plugins
claude plugin install boss@boss-plugins
```

Or inside Claude Code:

```
/plugin marketplace add thoughtleader/boss-plugins
/plugin install boss@boss-plugins
```

Run `/boss:doctor` once after installing. It checks the data folder, the hook registration and the Node version.

## Commands and agents

Commands: `/boss:start`, `/boss:approve`, `/boss:status`, `/boss:cost`, `/boss:stop`, `/boss:resume`, `/boss:runs`, `/boss:away`, `/boss:doctor`, `/boss:memclean`, `/boss:council` and `/boss-meter`.

Agents, used by the orchestrator and not meant to be called by hand: `boss:orch-scout` (read-only discovery), `boss:orch-builder` (edits files and makes one commit per row), `boss:orch-planner`, `boss:orch-plan-checker` and `boss:orch-reviewer`.

The council ships with a one-seat roster that works with the `claude` CLI alone, and it runs one round by default. For a real council, copy `council/config.default.toml` to your Claude config folder as `council/config.toml` and add seats; `--depth standard` adds a round in which each seat critiques the others. The full guide is in `council/README.md`, and the meter is described in `meter/README.md`.

## What it runs, reads and sends

**What runs.**
- Hooks are Node scripts, started through `bin/boss-node`, a short shell script that finds a Node of version 22.13 or newer. They run while the plugin is enabled, on session start, subagent start and stop, each prompt, some tool calls, and stop. They read the event Claude Code gives them and write to the plugin's data folder.
- The other scripts in `bin/` are shell scripts you run yourself through a command: `boss-memclean` and `boss-wsl-reclaim`.
- The council runner is Python, in `council/`. It runs only when you call `/boss:council`.
- The meter is `hooks/meter-register.js`. It is a generated file, built from `meter/mod/src` and `meter/*.mjs` by `meter/mod/build.mjs`. It is bundled with esbuild but not minified, and its sources are in the same folder tree.

**What it reads.**
- Claude Code transcripts under `projects/` in your Claude config folder, to count tokens and tool use. It writes derived counts and metadata (subagent descriptions, paths of edited files, commit SHAs and subjects, working directories) to a local `metrics.db`. A background sync starts at session start when the last sync is more than 2 days old.
- Session files and report files under your Claude config folder and the plugin's data folder, for the meter and status views.
- Git logs of the repos you list in `metrics.commitRepos`, if you set it. The default is none.
- `settings.json` in your Claude config folder: the metrics read `cleanupPeriodDays`, and `/boss:doctor` looks for old duplicate hook registrations.
- For the council: `~/.codex/config.toml`, if you use a codex seat; `~/.qwen/settings.json` and the API key it names (from that file or the environment), if you use a qwen seat; and a hash of each council CLI binary, for a drift report. The report stores a hash of URLs and MCP settings and not their values.

**What it writes.** Only to the plugin's data folder (`boss-data` in your Claude config folder by default), the progress folder the meter reads (`boss` in the same place) and the council's state folder (`~/.claude-council`). Run files (briefs, plans, decisions, worker results, the ledger) are plain files there and may quote your code, paths and task text. They stay on your machine until you copy them somewhere.

**What it sends.** The plugin's own scripts, other than the council, make no network calls. Your prompts and your code go where Claude Code already sends them, including to the subagents the orchestrator launches. The agents also run `git fetch` against your own remote before a release review. The scout agent has Claude Code's `WebFetch` and `WebSearch` tools and may use them when a scouting row needs the web. The planner and scout agents also list the `claude-mem` plugin's search tools; those do nothing unless you have that plugin.

A council run is the only part of the plugin that talks to model providers:
- Each seat sends the question, and the contents of any file you pass with `--context-file` or `--rulings-file`, to its provider. A seat that runs a CLI (`claude`, `codex`, `agy`, `qwen`) uses that CLI's own connection. An OpenRouter seat sends HTTPS requests to the OpenRouter API with the key from `OPENROUTER_API_KEY`, read in the Python process.
- With `--grounded`, a seat's file tools can read the repo folder you name, and `--attach` lets it open an image file you name.
- The preflight sends a small paid test prompt to each provider. `council.py preflight --free-only` sends no prompt, but with an OpenRouter seat it still asks OpenRouter for the key status and the model list.
- During a codex seat's call the runner opens a receiver on `127.0.0.1` with a random port, to collect that seat's telemetry. It does not accept outside connections.
- The council's questions, answers and syntheses are stored under `~/.claude-council` until you delete them.

**Opt-in edits to the plugin's own files.** The session-start hook `hooks/agent-tools-patch.js` does nothing unless you set `patchPluginAgents` in your `config.json`. If you do, it edits the `tools:` line of the installed orch agent files to add the tools you list, and in a git checkout marks those files skip-worktree. `agent-tools-patch.js --lift` undoes it. Nothing else in the plugin edits its own files.

**Commands that act on your machine, only when you call them.** `/boss:memclean` lists orphaned helper processes whose Claude session is gone and, only with `--apply`, ends them; `--kill-dev` also ends idle dev servers. It prints, and does not run, the `sudo` command that drops the page cache. `/boss:doctor --fix` can release this session's leases, prune git worktrees and move old backup copies (`*.bak-*`) into a trash folder. `ledger.js dashboard` and `ledger.js cron` load a separate analytics add-on from a path you set (`analytics.lib`). The add-on is not part of this plugin, and without it those two commands exit with an error.

**Privacy.** Nothing is sent to the plugin's author. There is no telemetry. Retention: run files, `metrics.db` and council state stay until you delete them. The exceptions are `wfp/denials.jsonl`, which is capped at 256 KB with the oldest half dropped, and `sweep-state/` files, which are removed after 14 days idle. To remove everything the plugin stored, delete the data folder and `~/.claude-council`.

## Uninstall

```bash
claude plugin uninstall boss@boss-plugins
claude plugin marketplace remove boss-plugins
```

Claude Code leaves a cached copy under `plugins/cache/boss-plugins/` in your Claude config folder. Your runs and ledger stay in the data folder until you delete it.

## License

MIT. Source: https://github.com/thoughtleader/boss-plugins
