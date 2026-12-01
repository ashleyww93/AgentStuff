---
name: update-agentstuff
description: >-
  Pull the AgentStuff repo and install or update its skills for Claude Code
  and Codex. Only when the user runs it explicitly.
disable-model-invocation: true
---

# Update AgentStuff

Run the bundled script with its absolute path, from this skill's directory:

```bash
python3 <this skill's directory>/scripts/update-agentstuff
```

It clones the AgentStuff repo into `$AGENTSTUFF_DIR` (default
`~/.agentstuff`) on the first run, and fast-forwards it after that. It then
installs every skill in the repo into each agent's skills folder:
`$CLAUDE_CONFIG_DIR/skills` for Claude Code (default `~/.claude/skills`) and
`$CODEX_HOME/skills` for Codex (default `~/.codex/skills`), for whichever of
those agents is on this machine. It updates skills that
changed and removes skills it installed that have left the repo.

Do not do any of this by hand, and do not edit the installed copies. The repo
is the source of truth.

## When it stops

- **"no agents found":** neither agent's home folder exists. If one lives on
  an external drive, it may not be mounted. Report it.
- **Exit 2, repo not updated:** the clone has local changes, is on another
  branch, or cannot reach GitHub. Report the message. Do not discard changes,
  reset, or force anything.
- **`skip <name>`:** a different skill with that name is already installed and
  did not come from AgentStuff. Ask the user before rerunning with
  `--force <name>`, which replaces it.
- **`failed <name>`:** report the error.

## Report

Pass on the script's summary: the commits pulled, and for each agent the skills
installed, updated, unchanged, adopted, removed, or skipped. Say that new or
changed skills load in new sessions, so the user may need to start one.
