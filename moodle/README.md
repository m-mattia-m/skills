# Moodle skill for Claude Code (ZHAW)

This gist contains a Claude Code skill for ZHAW Moodle (moodle.zhaw.ch).
The skill uses the `moodle` CLI by KoukeNeko: https://github.com/KoukeNeko/Moodle-CLI (tested with v0.4.0).
The skill always uses the newest release of the CLI.

## Files

- `SKILL.md`: the skill instructions.
- `moodle-section`: a Bash script that shows course sections as plain text. It needs `jq`.
- `moodle-update`: a Bash script that installs the newest CLI release when the installed binary is older. It verifies the checksum of the download. It needs `curl`, `jq` and `tar`.

## Install

1. Copy the files into your skills folder:

   ```bash
   mkdir -p ~/.claude/skills/moodle/scripts
   cp SKILL.md ~/.claude/skills/moodle/
   cp moodle-section moodle-update ~/.claude/skills/moodle/scripts/
   chmod +x ~/.claude/skills/moodle/scripts/*
   ```

2. Install the CLI with `~/.claude/skills/moodle/scripts/moodle-update`.
   The script puts the binary in `~/.local/bin/moodle`.
   The skill runs the same script at the start of each session to keep the CLI current.
3. Log in with the QR method. The section "Auth troubleshooting" in `SKILL.md` gives the steps.
4. In `SKILL.md`, replace `<your-email>` and `<your-userid>` with your values.
   The course table lists the HS 2026 courses of one student. Update it for your courses.

## Source

- A copy of https://github.zhaw.ch/gist/schicmau/8af1a42e8ebe1931337785c0d13b1ee8
- Credits to [Maurin Schickli](https://github.com/Schickli)
