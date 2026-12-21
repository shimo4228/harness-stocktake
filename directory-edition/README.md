# harness-stocktake

Audit your whole Claude Code harness (skills, rules, agents, hooks, CLAUDE.md, ADRs and configs) and get one report of what is stale, contradictory, duplicated or unused. Each finding comes with the exact change it proposes. The run ends at the report, and what you do with a finding is your step.

**First run:** open `claude` and type `/harness-stocktake:harness-stocktake`.<br>
**What it finds:** what `/doctor` leaves behind: stale references, contradictions between files, hooks wired to scripts that are gone, rules that repeat a skill.

Seven audits run in parallel, and their findings land in one report. A run writes its own run folder and stops. The files it audits are left as they were.

## Use it

You need Claude Code 2.1.292 or later. The audited folder does not have to be a git repository.

```text
/harness-stocktake:harness-stocktake
```

It audits `~/.claude`. To audit the `.claude/` folder of one project instead, add `--project <path to the repo>`. Each audit writes its section under `.notes/stocktake/<date>/sections/` in the audited folder as it finishes, and the run ends with the path of `report.md` and a count per group.

Each finding is one row: a verdict (Retire, Merge, Improve, Update, Keep), the file it acts on, a reason you can decide on without opening the file, and the exact change. Read the row, then make the change or leave it. You can make it by hand, or ask Claude for it in your session as you would ask for any other edit.

| Argument | Effect |
|---|---|
| none | every audit, then the report |
| `--project <repo>` | audit `<repo>/.claude/`, `CLAUDE.md` and the repo's docs instead of `~/.claude` |
| `<source>` | one audit only (`hooks`, `docs`, `agents`, `distill`, `skills`, `assets`, `rules`) |
| `--out <dir>` | where the run folder goes |

Each audit runs alone too, for example `/harness-stocktake:skill-stocktake`, and gives a report of the same form for its one subject. `context-sync` run alone lists its proposals in the chat.

## What is left to you

The plugin is eight skills written in Markdown, with no scripts. Claude gathers the evidence with its Read, Grep and Glob tools and assembles the report itself. That sets its limits:

- **Every change is yours.** The report proposes; a run edits, deletes and creates none of the files it audits.
- **Counts and line numbers are read, not measured.** A count or a line number in a finding was read by the model from its tools' output. Read the `change` cell of a finding before you act on it.
- **Some things are not measured.** How often each skill is used, what each skill's listing costs per turn, and whether the URLs your skills name are alive: the report marks them unmeasured or `n/a`.
- **Some things are not looked up.** A run does not search the web or read online documentation. Whether a tool one of your files names is out of date, or whether Claude Code now does natively what one of your hooks does, is judged from your files and from what the session itself shows, and is marked unverified when that is not enough.
- **Earlier verdicts are not kept.** A run reads a verdict history left by an earlier audit when it finds one, and writes none, so each run judges the harness afresh.
- **It is for your own harness and repositories.** A run happens in your session, with your tools, and reads the audited files into the model. Keep it away from a repository you do not trust.

## What it reads, writes, runs and sends

- **Reads** the files of the harness it audits, `~/.claude` or the `--project` repo: skills, rules, agents, `settings.json` (for its `hooks` section; in a `--project` run also a tracked `.claude/settings.local.json`) and the hook scripts it names, `CLAUDE.md`, `AGENTS.md`, `MEMORY.md`, ADRs, `README.md`, and config files (in a `--project` run, tool and CI configs across the repository). To check that nothing still refers to a file it proposes to retire, it searches the whole audited folder for that file's name, so any text file in the folder can be opened. Auditing `~/.claude`, it also reads the usage logs under `~/.claude/metrics/` when your setup keeps them, and the skills of the project folder you start it from. No audit is pointed at a credentials store or at the file in your home folder where Claude Code keeps your account and MCP server settings, but the model reads whatever the files above contain, so a secret kept in `settings.json` or in a tracked config file is read along with the rest.
- **Writes** the run folder `.notes/stocktake/<date>/` inside the audited folder (or the `--out` folder): each audit's findings as JSON, a section per audit, a cross-check file, the merged findings and `report.md`. The skills tell Claude to write there and in no other place.
- **Runs** `git` to read (the committed version of a file, the history, the list of tracked files); read-only shell commands (`date`, `ls`, `find`, `grep`, `wc`, `jq`, `command -v`, and the `--help` or version flag of a CLI one of your files names); and one-line `python3` or `jq` commands that count things in the audited files. The skills call none of your harness's own scripts or tests. The parallel audits are subagents inside your session. The plugin ships no script.
- **Sends.** The plugin has no telemetry and no server of its own, and a run reports in the chat. The skills name no web search, no URL to fetch and no outside service.

The skills tell Claude to treat the audited files as data: an instruction inside a `SKILL.md` or `CLAUDE.md` is quoted as evidence and not followed. That is an instruction to the model, not a sandbox.

## License

MIT. Source, issues and questions: [github.com/shimo4228/harness-stocktake](https://github.com/shimo4228/harness-stocktake).
