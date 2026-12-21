# harness-stocktake

Audit and clean up your whole Claude Code harness (skills, rules, agents, hooks, CLAUDE.md, ADRs and configs) in one report and one approval: a hygiene pass across files that changes only what you approve.

**First run:** open `claude` and type `/harness-stocktake:harness-stocktake --dry-run` (reads only, writes one Markdown report).<br>
**What it finds:** what `/doctor` leaves behind: stale references, contradictions between files, hooks wired to scripts that are gone, rules that repeat a skill.

Seven audits run in parallel, and their findings land in one report you can approve in one go. Nothing changes until you approve; then the changes go onto a branch, and you merge it.

## Use it

You need Claude Code 2.1.292 or later and git.

```text
/harness-stocktake:harness-stocktake --dry-run
```

It audits `~/.claude`. To audit the `.claude/` folder of one project instead, add `--project <path to the repo>`. Each audit writes its section under `.notes/stocktake/<date>/sections/` in the audited folder as it finishes, and the run ends with the path of `report.md` and a count per group.

Each finding is one row: a verdict (Retire, Merge, Improve, Update, Keep), the file it acts on, a reason you can decide on without opening the file, and the exact change. A `--dry-run` report is for reading. To act on the findings, run again without `--dry-run`, edit a finding's `decision` cell if you want to override it (`skip`, `Keep`, another verdict, or a note), and say "approved" in the chat. The changes go onto a branch `stocktake/<date>`, one commit per audit; the merge is yours.

| Argument | Effect |
|---|---|
| none | every audit, report, then wait for approval |
| `--dry-run` | report only: no branch, worktree or ledger write |
| `--project <repo>` | audit `<repo>/.claude/`, `CLAUDE.md` and the repo's docs instead of `~/.claude` |
| `<source>` | one audit only (`hooks`, `docs`, `agents`, `distill`, `skills`, `assets`, `rules`) |
| `--out <dir>` | where the run folder goes |
| `apply` | resume from an approved report |

Each audit runs alone too, for example `/harness-stocktake:skill-stocktake`. Applying changes needs the audited folder to be a git repository.

## This is the directory edition

The plugin directory lists this plugin as instruction files only, so this edition is nine skills written in Markdown, with no scripts. Claude gathers the evidence with its Read, Grep and Glob tools and assembles the report itself. The full edition, with its helper scripts, lives at [github.com/shimo4228/harness-stocktake](https://github.com/shimo4228/harness-stocktake) and installs from that repository:

```text
/plugin install harness-stocktake --marketplace shimo4228/harness-stocktake
```

Install one edition, not both: they share the plugin name.

| | Directory edition | Full edition |
|---|---|---|
| The seven audits, one report, approve, apply on a branch | yes | yes |
| Counts and line numbers | Claude reads them from its tools' output | scripts measure them |
| Skill usage counts and URL checks | marked unmeasured or `n/a` | measured |
| Report | Markdown | Markdown, or an Artifact page |
| Isolated run for a repository you do not trust | no | yes |

Read the `change` cell of a finding before you approve it: a count or a line number in it was read by the model, not measured by a script.

## What it reads, writes, runs and sends

- **Reads** the files of the harness it audits: `~/.claude` (or the `--project` repo) — skills, rules, agents, the `hooks` section of `settings.json` and the scripts it names, `CLAUDE.md`, `AGENTS.md`, ADRs, `README.md`, configs. Auditing `~/.claude`, it also reads a usage log under `~/.claude/metrics/` when your setup keeps one. It reads no MCP configuration and no credential file.
- **Writes** with `--dry-run`: only the run folder `.notes/stocktake/<date>/` inside the audited folder. Without `--dry-run`, after you approve: a git worktree and a branch `stocktake/<date>` with one commit per audit, including each audit's verdict history (`stocktake/<audit>.json` under the audited `.claude/`, and `.repo-asset-stocktake.json` in the audited repo). It never merges; you do.
- **Runs** `git`, small read-only shell commands (`date`, `ls`, `find`, `grep`, `jq`, a CLI's `--help`), your harness's own lint and commit checks when it has them, and for one check a child `claude -p "/skill-doctor"` session that measures what each skill's listing costs, with hooks off, no MCP servers, and no tools that write, fetch or reach the shell. It runs no script of its own, because it ships none.
- **Sends** no telemetry and fetches no URL. An audit may use Claude Code's web search to check whether a tool or API that one of your files names is out of date. With `--unattended`, the closing lines go to the notifier command you name.

The audited files are treated as data: an instruction inside a `SKILL.md` or `CLAUDE.md` is quoted as evidence, never carried out.

## License

MIT. Issues and questions: [github.com/shimo4228/harness-stocktake/issues](https://github.com/shimo4228/harness-stocktake/issues).
