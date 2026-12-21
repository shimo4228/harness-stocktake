# harness-stocktake

Audit and clean up your whole Claude Code harness (skills, rules, agents, hooks, CLAUDE.md, ADRs and configs) in one report and one approval: a hygiene pass across files whose fixes wait for your approval.

**First run:** open `claude` and type `/harness-stocktake:harness-stocktake --dry-run`. It stops at the report and applies none of its findings.<br>
**What it finds:** what `/doctor` leaves behind: stale references, contradictions between files, hooks wired to scripts that are gone, rules that repeat a skill.

Seven audits run in parallel, and their findings land in one report you can approve in one go. No finding is applied before you approve the report. The approved changes go onto a branch, and the run shows you what it did. The branch is merged, fast-forward only, when you answer that with a go-ahead.

## Use it

You need Claude Code 2.1.292 or later and git.

```text
/harness-stocktake:harness-stocktake --dry-run
```

It audits `~/.claude`. To audit the `.claude/` folder of one project instead, add `--project <path to the repo>`. Each audit writes its section under `.notes/stocktake/<date>/sections/` in the audited folder as it finishes, and the run ends with the path of `report.md` and a count per group.

Each finding is one row: a verdict (Retire, Merge, Improve, Update, Keep), the file it acts on, a reason you can decide on without opening the file, and the exact change. A `--dry-run` report is for reading. To act on the findings, run again without `--dry-run`, edit a finding's `decision` cell if you want to override it (`skip`, `Keep`, another verdict, or a note), and say "approved" in the chat. The changes go onto a branch `stocktake/<date>`, one commit per audit. The run then lists the commits and waits: on your go-ahead it merges the branch into your default branch with `git merge --ff-only`, and without one the branch stays unmerged for you to review or delete.

| Argument | Effect |
|---|---|
| none | every audit, report, then wait for approval |
| `--dry-run` | report only: no branch, worktree or ledger write |
| `--project <repo>` | audit `<repo>/.claude/`, `CLAUDE.md` and the repo's docs instead of `~/.claude` |
| `<source>` | one audit only (`hooks`, `docs`, `agents`, `distill`, `skills`, `assets`, `rules`) |
| `--out <dir>` | where the run folder goes |
| `apply` | resume from an approved report |

Each audit runs alone too, for example `/harness-stocktake:skill-stocktake`, with the same report, approval and branch. `context-sync` is the exception when you run it alone: it shows its proposed edits as one list and applies the ones you approve directly in your working tree, with no branch. The ninth skill, `skill-writer`, is not an audit: it writes or revises one skill when you ask for one, and the stocktake uses it to apply an approved skill fix. Applying changes needs the audited folder to be a git repository.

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

- **Reads** the files of the harness it audits, `~/.claude` or the `--project` repo: skills, rules, agents, `settings.json` (for its `hooks` section; in a `--project` run also a tracked `.claude/settings.local.json`) and the hook scripts it names, `CLAUDE.md`, `AGENTS.md`, ADRs, `README.md`, and config files (in a `--project` run, tool and CI configs across the repository). To check that nothing still refers to a file it wants to retire, it searches the whole audited folder for that file's name, so any text file in the folder can be opened. Auditing `~/.claude`, it also reads the usage logs under `~/.claude/metrics/` when your setup keeps them, and the skills of the project folder you start it from. No audit is pointed at a credentials store or at the file in your home folder where Claude Code keeps your account and MCP server settings, but the model reads whatever the files above contain, so a secret kept in `settings.json` or in a tracked config file is read along with the rest.
- **Writes.** Before you approve, a run writes its own working files and nothing else: the run folder `.notes/stocktake/<date>/` inside the audited folder (or the `--out` folder), which holds each audit's findings as JSON, a section per audit, a cross-check file and `report.md`; and, when the run is not a `--dry-run`, `.notes/stocktake/latest.json`, which points at the report. A `--dry-run` makes no branch, worktree or verdict-history write. After you approve the report, the run makes a git worktree and a branch `stocktake/<date>` with one commit per audit, including each audit's verdict history (`stocktake/<audit>.json` under the audited `.claude/`, and `.repo-asset-stocktake.json` in the audited repo). After your go-ahead on the completion report, it merges that branch into your default branch (fast-forward only), removes the worktree, and applies in place the approved changes to files git does not track (a `settings.json` outside git, for example), keeping a `.before` copy of each in the run folder. Run alone, `context-sync` writes only the edits you approved, in your working tree. `skill-writer` writes the skill file you asked for and then shows it to you for a read-through; publishing that skill anywhere is left to you.
- **Runs** `git` (to read, and after your approval `worktree`, `commit`, `rm`, `rebase` and the fast-forward merge); read-only shell commands (`date`, `ls`, `find`, `grep`, `wc`, `jq`, `command -v`, and the `--help` or version flag of a CLI one of your files names); one-line `python3` or `jq` commands that count things in the audited files; your harness's own lint script, tests and commit checks when it has them (the hooks audit may run a hook's test, and a commit on the branch runs your commit hooks); and, for one check, a child `claude -p "/skill-doctor"` session that measures what each skill's listing costs, started with hooks off, no MCP servers, and the Bash, Write, Edit, WebFetch, WebSearch and Agent tools denied. `skill-writer` runs `claude plugin eval <skill dir>` when the skill it wrote has output that can be checked; that command starts Claude sessions of its own. The plugin ships no script.
- **Sends.** The plugin has no telemetry and no server of its own. What reaches the network goes through Claude Code: an audit may run a web search to check whether a tool or API that one of your files names is out of date, and the search query names that tool; the hooks audit may ask Claude Code's documentation agent whether Claude Code now does natively what a hook does; and the child sessions above are ordinary Claude Code sessions. With `--unattended`, the three closing lines of the run (the report's path, the count per group, what to do next) go to the notifier command you name.

The skills tell Claude to treat the audited files as data: an instruction inside a `SKILL.md` or `CLAUDE.md` is quoted as evidence and not followed. That is an instruction to the model, not a sandbox, and a run does execute things that belong to the audited harness (its lint script, its tests, its commit hooks). For a repository you do not trust, use the full edition's isolated dry run instead.

## License

MIT. Issues and questions: [github.com/shimo4228/harness-stocktake/issues](https://github.com/shimo4228/harness-stocktake/issues).
