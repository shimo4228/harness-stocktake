[English](README.md) | [日本語](README.ja.md)

# harness-stocktake

Audit and clean up your whole Claude Code harness (skills, rules, agents, hooks, CLAUDE.md, ADRs and configs) in one report and one approval: a hygiene pass across files whose fixes wait for your approval.

**Install:** `claude plugin install harness-stocktake --marketplace shimo4228/harness-stocktake`<br>
**First run:** open `claude` and type `/harness-stocktake:harness-stocktake --dry-run`. It stops at the report and applies none of its findings.<br>
**What it finds:** what `/doctor` leaves behind: stale references, contradictions between files, hooks wired to scripts that are gone, rules that repeat a skill.

Seven audits run in parallel, and their findings land in one report you can approve in one go. No finding is applied before you approve the report. The approved changes go onto a branch, and the run shows you what it did. The branch is merged, fast-forward only, when you answer that with a go-ahead.

## The first three minutes

You need Claude Code 2.1.292 or later, git, Python 3.11 or later, and [uv](https://docs.astral.sh/uv/) (two audits run their standard-library scripts through `uv run`).

1. Install. This adds this repository as a plugin marketplace and installs the plugin:

   ```bash
   claude plugin install harness-stocktake --marketplace shimo4228/harness-stocktake
   ```

2. Start Claude Code anywhere and type:

   ```text
   /harness-stocktake:harness-stocktake --dry-run
   ```

   It audits `~/.claude`. To audit the `.claude/` folder of one project instead, add `--project <path to the repo>`.
3. The first findings appear about two minutes in, as each audit writes its section under `.notes/stocktake/<date>/sections/` in the audited folder; open that folder to watch them arrive. The run ends with the path of `report.md` and a count per group.

Claude Code asks before each command the run wants to use (`git`, `python3`, `uv`, `date`, and `claude` for two child checks). Answer "allow for this session" to let it finish without more prompts. From a script or another `claude -p`, where nobody can answer prompts, allow them up front:

```bash
claude -p "/harness-stocktake:harness-stocktake --dry-run" \
  --allowedTools "Read,Grep,Glob,Write,Edit,Agent,Bash(git:*),Bash(python3:*),Bash(uv:*),Bash(date:*),Bash(claude:*)"
```

In the measured runs, the first finding appeared at a median of 138 seconds (14 public harnesses). A small to medium harness has its whole report within 10 minutes; the largest ones measured took 11 to 15 minutes.

## What the report looks like

Each finding is one row: a verdict (Retire, Merge, Improve, Update, Keep), the file it acts on, a reason you can decide on without opening the file, and the exact change. Rows are grouped from the most consequential (retirements) to the least, and the Keep rows fold away at the end.

[`examples/sample-report.md`](examples/sample-report.md) is a real report from the sample harness in [`examples/sample-harness/`](examples/sample-harness/), a small project with ordinary drift: a hook wired to a missing script, two skills that do the same review, an agent pinned to a retired model, `CLAUDE.md` naming a `make` target that does not exist.
[`examples/sample-report.ja.md`](examples/sample-report.ja.md) is a Japanese run on the same harness.

When Claude Code can publish Artifacts (in the Claude desktop app, for example), the report also opens as a private page in the language of your session. You pick a decision per finding there and press **Approve as shown**:

![The report page for the sample harness: counts per group, the approve button, and the first Retire finding with its evidence, change and decision menu](examples/sample-report-page.en.png)

A `--dry-run` report is for reading. To act on the findings, run again without `--dry-run`: the report is the same, and this time you can override a finding and approve. On the Artifact page, change its menu (`Keep`, skip, another verdict) or add a note, then press **Approve as shown**. With the Markdown report, edit its `decision` cell (`skip`, `Keep`, another verdict, or a note) and then say "approved" in the chat.

Checks that need usage history (which skills you never use) read a usage log only when auditing `~/.claude` and your setup keeps one under `~/.claude/metrics/`. Without it, and always in `--project` runs, they are marked `n/a`; `/doctor` covers unused skills.

## What it reads, writes and sends

- **Reads** the files of the harness it audits: `~/.claude` (or the `--project` repo) — skills, rules, agents, `settings.json` hooks and the scripts they call, `CLAUDE.md`, `AGENTS.md`, ADRs, `README.md`, configs. Auditing `~/.claude`, it also reads usage logs under `~/.claude/metrics/` if present, and the MCP server names in `~/.claude.json` and `~/.claude/.mcp.json`.
- **Writes** with `--dry-run`: only the run folder `.notes/stocktake/<date>/` inside the audited folder. Without `--dry-run`, after you approve: a git worktree and a branch `stocktake/<date>` with one commit per audit. The skill, rules, agent, hook and rules-distill audits keep their verdict history in the audited harness, `stocktake/<audit>.json` under `~/.claude` (or the repo's `.claude/`), committed on that branch; context-sync keeps none. repo-asset-stocktake writes `.repo-asset-stocktake.json` into the audited repo on the `stocktake/<date>` branch, in `--project` runs too. After your go-ahead on the completion report, it merges that branch into your default branch (fast-forward only) and applies in place the approved changes to files git does not track, keeping a `.before` copy of each in the run folder.
- **Runs** `git`, `python3` (standard library only), `uv run` for two audits' scripts and, for two checks, a child `claude -p` session: `/skill-doctor` for what each skill's listing costs, and a probe that checks in fresh sessions whether the model already does what a rule asks without the rule. Both children run with hooks off, no MCP servers, and no tools that write, fetch or reach the shell.
- **Sends** no telemetry. Two things reach the network: skill-stocktake checks that the public http(s) URLs your skills name still resolve, with one GET per URL (10-second timeout, the body is not read, private and local addresses are skipped); and the first `uv run` of an audit's scripts downloads packages from PyPI (the dev tools pinned in each `uv.lock`, plus the `hatchling` build backend, which is not pinned). Two more you opt into: with `--unattended`, the closing lines go to the notifier command you name; in the Claude desktop app, the report is also published as a private Artifact page.

The audited files are treated as data: an instruction inside a `SKILL.md` or `CLAUDE.md` is quoted as evidence, never carried out. For a repository you do not trust, clone this repo and use `skills/harness-stocktake/scripts/isolated-dry-run.sh <repo> <out-dir>`, which runs the audit from an empty folder with no shell, no MCP servers and no settings files, so the repo's hooks cannot run.

## How it relates to /doctor

Claude Code's own checks (as of Claude Code 2.1.316) cover usage and writing style: `/doctor` lists unused plugins, MCP servers and skills and slow hooks, and `/doctor prompt-audit` flags writing aimed at older models. harness-stocktake judges content across files: a rule that contradicts a skill, a hook whose script is gone, an ADR that no longer matches the code, two agents doing one job. The two find different things, so run both.

## How accurate it is

On 60 findings sampled from 24 runs (public harnesses and the author's own), a separate model checked each finding's central claim against the repository: 57 of 60 (95%) held. The details (exact counts, line numbers) were fully right in 40 of 60, so read the `change` cell before you approve.

## Time and usage

The first finding appears in about 2 minutes, and the full report is ready in 5 to 10 minutes for a typical harness (11 to 15 minutes for the largest measured, 135 or more items). Seven audits run in parallel as Opus subagents, one per source (skills, rules, agents, hooks, docs and more); a large skill library is split into batches of 12. On a Pro or Max plan this counts toward your usage limits (or your API credits, if you use an API key).

<details>
<summary>The seven audits, project mode, scheduling, measurement conditions</summary>

harness-stocktake is a Claude Code plugin of ten skills: `skills/harness-stocktake/SKILL.md` runs seven of the others as sources and owns the report and apply steps; each source's `SKILL.md` owns its own verdict rules. `skill-health` is the scanner skill-stocktake uses to check that the paths and URLs your skills name still resolve. `skill-writer` is the draft gate the apply step runs when an approved finding rewrites a skill; it is not a replacement for Anthropic's `skill-creator`. Requirements: Claude Code 2.1.292+, git, Python 3.11+, uv. License: MIT.

### The seven audits

| Source | Skill | What it looks at |
|---|---|---|
| `hooks` | hook-stocktake | hook scripts and their `settings.json` wiring |
| `docs` | context-sync | `CLAUDE.md`, ADRs, README against the code |
| `agents` | agent-stocktake | agent definitions |
| `distill` | rules-distill | principles repeated across skills that belong in a rule |
| `skills` | skill-stocktake | skills: overlap, staleness, listing cost |
| `assets` | repo-asset-stocktake | configs, scripts and docs whose consumer is gone |
| `rules` | rules-stocktake | rules: what each costs by being loaded every session, staleness, redundancy |

Each runs alone too, for example `/harness-stocktake:skill-stocktake`, with the same report, approval and branch. `context-sync` is the exception when you run it alone: it edits existing documents without asking, with `git diff` as the record, and asks once before it creates a file.

### Arguments

| Argument | Effect |
|---|---|
| none | every audit, report, then wait for approval |
| `--dry-run` | report only: no branch, worktree or ledger write |
| `--project <repo>` | audit `<repo>/.claude/`, `CLAUDE.md` and the repo's docs instead of `~/.claude` |
| `<source>` | one audit only (`hooks`, `docs`, `agents`, `distill`, `skills`, `assets`, `rules`) |
| `--out <dir>` | where the run folder goes |
| `apply` | resume from an approved report |
| `--unattended` | publish the report and stop (for a scheduled monthly run) |

Applying changes needs the audited folder to be a git repository. If `~/.claude` is not one, use `--dry-run`, or run `git init` there first.

### Scheduling

A monthly run is a scheduled `claude -p "/harness-stocktake:harness-stocktake --unattended"` from cron, a scheduled task or CI, with the commands allowed up front as in the `claude -p` example above. Name the command that should receive the closing lines (a notifier) in the prompt.

On GitHub, [harness-stocktake-action](https://github.com/shimo4228/harness-stocktake-action) runs it for you: once a month and on pull requests that change `.claude/`, with the findings in one issue and the approved changes in one pull request.

### Measurement conditions

Measured 2026-11-01 on Claude Code 2.1.316 with Opus, on public harnesses cloned locally and audited read-only with `isolated-dry-run.sh` (no one was contacted; repository names are not published). Time to the first finding: median 138 seconds over 14 runs. Report within 10 minutes: 11 of 14; the three over it (11 to 15 minutes) were the largest harnesses, 135 to 156 items each, where the audits themselves ran longest. Accuracy: 60 findings drawn by stratified sampling across the seven audits and checked by a different model with read-only access to each repository.

`bench/time-to-first-item.sh` reproduces the install-to-report path on the sample harness and records seconds and cost.

### Two editions

This repository is the full edition: the install line at the top gives you the skills with their helper scripts. [`directory-edition/`](directory-edition/) is the edition listed in Anthropic's plugin directory, which lists this plugin as instruction files only: the same audits as eight Markdown skills, with no scripts, no usage counts or URL checks, and a Markdown report only. A run of that edition ends at the report: it proposes each change and makes none, so applying a finding is your step there (`skill-writer` is not part of it). `scripts/build-directory-edition.py` builds it from `skills/`, and `scripts/sync-from-local.sh` runs that build, so the folder is never edited by hand (its `README.md` is the exception).

</details>

## License

MIT. Issues and questions: [github.com/shimo4228/harness-stocktake/issues](https://github.com/shimo4228/harness-stocktake/issues).

harness-stocktake implements the Curate phase of the Agent Knowledge Cycle (AKC) — DOI [10.5281/zenodo.19200726](https://doi.org/10.5281/zenodo.19200726).
