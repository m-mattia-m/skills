# Skills

Agent skills. Each skill is a folder containing a `SKILL.md`.

## Prerequisites

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) installed (`claude --version`)
- `git`

## Install

```bash
git clone --recurse-submodules <REPO_URL> ~/Documents/skills

mkdir -p ~/.claude/skills
for d in ~/Documents/skills/*/; do
  [ -f "$d/SKILL.md" ] || continue
  ln -sfn "${d%/}" ~/.claude/skills/"$(basename "$d")"
done
```

Each skill is linked individually, so the app's own `~/.claude/skills/synced` folder stays out of this repo. Re-run the loop after adding a skill.

The `SKILL.md` guard matters: the glob matches every top-level directory, including scratch folders such as `tmp/`. Shell globs ignore `.gitignore`, so without the guard those get linked too and show up as broken skills.

Verify with `ls -la ~/.claude/skills`, then run `/skills` in a new Claude Code session.

## Update

```bash
cd ~/Documents/skills
git pull
git submodule update --init --remote --recursive
```

## Vendored skills

Third-party skills live as submodules under `.external/`, with a top-level
symlink exposing the single skill folder so the install loop above picks it up:

| Skill | Source |
| --- | --- |
| `grilling` | [mattpocock/skills](https://github.com/mattpocock/skills) → `skills/productivity/grilling` |

Git submodules track a whole repository, never a single file or subdirectory,
which is why the full upstream repo is vendored and only the one skill linked.
The `.external/` prefix keeps the vendored repos out of the `*/` install glob.
