# Changelog

## Unreleased

- `directory-edition/` is a second plugin folder for Anthropic's plugin directory: the same audits as eight Markdown skills with no scripts (`skill-health` and `skill-writer` are left out). The directory takes scripts, package files and frontmatter keys outside its list only from a Verified publisher, and refused the repository root for that reason. Without the scripts, usage counts and URL checks are marked unmeasured or `n/a`, the report is Markdown only, and there is no isolated run.
- `scripts/build-directory-edition.py` builds that folder from `skills/` and stops when a passage it rewrites has changed; `scripts/sync-from-local.sh` runs it after a sync. The repository root, the full edition, is unchanged.
- The READMEs and the listing description say what the skills do instead of promising more: in the full edition the branch is merged (fast-forward only) on your go-ahead, not left for you to merge, and a dry run writes its run folder, not one file.
- The directory edition does less than the full edition, because the directory refuses, until a reviewer approves it, a plugin that sends data elsewhere, has you install another plugin or makes a lasting change to your machine. A run ends at the report: it writes its run folder, proposes each change with its diff and makes none of them, so there is no approval step, no `stocktake/<date>` branch, no verdict-history write, no `apply` and no `--dry-run` (every run stops where a dry run did). It calls none of the audited harness's own scripts or tests and looks nothing up on the web; what that leaves open is marked unverified. `context-sync` run alone lists its proposals and edits no file. There is no `--unattended` mode, no notifier and no second Claude session, and `skill-writer` is not part of this edition. Its README describes this edition only.

## 0.2.0 — 2026-11-02

- `--project <repo>` publishes the same report form as a run on `~/.claude`: an Artifact page when the session has the Artifact tool, Markdown otherwise. It no longer always writes Markdown.
- A Japanese Markdown report gives its override instructions in Japanese.
- The Artifact report page shows its text in English or Japanese, following the run's report language. It is no longer Japanese-only, so an English session gets the page too.
- The decision menu no longer lists `Keep` (or the recommended verdict) twice.
- `examples/` has a sample report in English and Japanese from fresh runs on the sample harness, and a picture of the report page in each language; the README shows them.
- `bench/time-to-first-item.sh --lang ja` runs the bench with a Japanese request.

## 0.1.0 — 2026-11-02

- First release: harness-stocktake and its seven source audits (skill-stocktake, rules-stocktake,
  agent-stocktake, hook-stocktake, rules-distill, context-sync, repo-asset-stocktake) as one plugin.
- `--dry-run` writes a Markdown report and changes nothing; `--project <repo>` audits a repository's `.claude/`.
- `examples/sample-harness/` and `bench/time-to-first-item.sh` reproduce the install-to-report path.
- Each audit's verdict history lives in the audited harness (`stocktake/<audit>.json`) and is committed on the `stocktake/<date>` branch with the changes.
- `skill-health` ships with the plugin, so skill-stocktake checks the paths and URLs your skills name instead of marking them `n/a`.
- `skill-writer` ships with the plugin: applying an approved finding that rewrites a skill runs its draft gate.
