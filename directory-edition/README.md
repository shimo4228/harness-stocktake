# harness-stocktake

Audit and clean up your whole Claude Code harness (skills, rules, agents, hooks, CLAUDE.md, ADRs and configs) in one report and one approval. The fixes you approve go onto a git branch, and you merge it.

**First run:** open `claude` and type `/harness-stocktake:harness-stocktake --dry-run`. It stops at the report and applies none of its findings.<br>
**What it finds:** what `/doctor` leaves behind: stale references, contradictions between files, hooks wired to scripts that are gone, rules that repeat a skill.

Seven audits run in parallel, and their findings land in one report you can approve in one go. No finding is applied before you approve the report. The approved changes are committed on a new branch in a separate git worktree, and the run ends by showing you what it did. Your default branch is as it was before the run: merging the new branch is your step.

## Use it

You need Claude Code 2.1.292 or later and git.

```text
/harness-stocktake:harness-stocktake --dry-run
```

It audits `~/.claude`. To audit the `.claude/` folder of one project instead, add `--project <path to the repo>`. Each audit writes its section under `.notes/stocktake/<date>/sections/` in the audited folder as it finishes, and the run ends with the path of `report.md` and a count per group.

Each finding is one row: a verdict (Retire, Merge, Improve, Update, Keep), the file it acts on, a reason you can decide on without opening the file, and the exact change. A `--dry-run` report is for reading. To act on the findings, run again without `--dry-run`, edit a finding's `decision` cell if you want to override it (`skip`, `Keep`, another verdict, or a note), and say "approved" in the chat. The changes go onto a branch `stocktake/<date>`, one commit per audit. The run then lists the commits and stops. To take the changes, run `git merge --ff-only stocktake/<date>` in the audited folder. To drop them, delete the branch.

| Argument | Effect |
|---|---|
| none | every audit, report, then wait for approval |
| `--dry-run` | report only: no branch, worktree or ledger write |
| `--project <repo>` | audit `<repo>/.claude/`, `CLAUDE.md` and the repo's docs instead of `~/.claude` |
| `<source>` | one audit only (`hooks`, `docs`, `agents`, `distill`, `skills`, `assets`, `rules`) |
| `--out <dir>` | where the run folder goes |
| `apply` | resume from an approved report |

Each audit runs alone too, for example `/harness-stocktake:skill-stocktake`, with the same report, approval and branch. `context-sync` is the exception when you run it alone: it shows its proposed edits as one list and applies the ones you approve directly in your working tree, with no branch. The ninth skill, `skill-writer`, is not an audit: it writes or revises one skill when you ask for one, and the stocktake uses it to apply an approved skill fix. Applying changes needs the audited folder to be a git repository.

## What is left to you

The plugin is nine skills written in Markdown, with no scripts. Claude gathers the evidence with its Read, Grep and Glob tools and assembles the report itself. That sets its limits:

- **Counts and line numbers are read, not measured.** A count or a line number in a finding was read by the model from its tools' output. Read the `change` cell of a finding before you approve it.
- **Three things are not measured.** How often each skill is used, what each skill's listing costs per turn, and whether the URLs your skills name are alive: the report marks them unmeasured or `n/a`.
- **The merge is yours.** The run commits on its branch and stops. It leaves your default branch alone.
- **Files outside git are yours.** For a file git does not track (a `settings.json` outside git, for example), the completion report shows the exact diff and you make the change.
- **It is for your own harness and repositories.** A run happens in your session, with your tools, and a commit on the branch runs the audited repository's commit hooks. Keep it away from a repository you do not trust.

## What it reads, writes, runs and sends

- **Reads** the files of the harness it audits, `~/.claude` or the `--project` repo: skills, rules, agents, `settings.json` (for its `hooks` section; in a `--project` run also a tracked `.claude/settings.local.json`) and the hook scripts it names, `CLAUDE.md`, `AGENTS.md`, `MEMORY.md`, ADRs, `README.md`, and config files (in a `--project` run, tool and CI configs across the repository). To check that nothing still refers to a file it wants to retire, it searches the whole audited folder for that file's name, so any text file in the folder can be opened. Auditing `~/.claude`, it also reads the usage logs under `~/.claude/metrics/` when your setup keeps them, and the skills of the project folder you start it from. No audit is pointed at a credentials store or at the file in your home folder where Claude Code keeps your account and MCP server settings, but the model reads whatever the files above contain, so a secret kept in `settings.json` or in a tracked config file is read along with the rest.
- **Writes.** Before you approve, a run writes its own working files and nothing else: the run folder `.notes/stocktake/<date>/` inside the audited folder (or the `--out` folder), which holds each audit's findings as JSON, a section per audit, a cross-check file and `report.md`; and, when the run is not a `--dry-run`, `.notes/stocktake/latest.json`, which points at the report. A `--dry-run` makes no branch, worktree or verdict-history write. After you approve the report, the run makes a git worktree and a branch `stocktake/<date>` with one commit per audit, including each audit's verdict history (`stocktake/<audit>.json` under the audited `.claude/`, and `.repo-asset-stocktake.json` in the audited repo), then removes the worktree and keeps the branch. Run alone, `context-sync` writes only the edits you approved, in your working tree. `skill-writer` writes the skill file you asked for and then shows it to you for a read-through; publishing that skill anywhere is left to you.
- **Runs** `git` (to read, and after your approval `worktree`, `add`, `rm` and `commit` on the new branch); read-only shell commands (`date`, `ls`, `find`, `grep`, `wc`, `jq`, `command -v`, and the `--help` or version flag of a CLI one of your files names); one-line `python3` or `jq` commands that count things in the audited files; and your harness's own lint script, tests and commit checks when it has them (the hooks audit may run a hook's test, and a commit on the branch runs your commit hooks). The parallel audits are subagents inside your session. When `skill-writer` wants a measured before-and-after for a skill it wrote, it gives you the `claude plugin eval <skill dir>` command to run yourself. The plugin ships no script.
- **Sends.** The plugin has no telemetry and no server of its own, and a run reports in the chat and nowhere else. What reaches the network goes through Claude Code's own tools: an audit may run a web search to check whether a tool or API that one of your files names is out of date, and the search query names that tool; and the hooks audit may ask Claude Code's documentation agent whether Claude Code now does natively what a hook does.

The skills tell Claude to treat the audited files as data: an instruction inside a `SKILL.md` or `CLAUDE.md` is quoted as evidence and not followed. That is an instruction to the model, not a sandbox, and a run does execute things that belong to the audited harness (its lint script, its tests, its commit hooks).

## License

MIT. Source, issues and questions: [github.com/shimo4228/harness-stocktake](https://github.com/shimo4228/harness-stocktake).
