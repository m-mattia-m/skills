---
name: moodle
description: Read the user's ZHAW Moodle (moodle.zhaw.ch) via the KoukeNeko `moodle` CLI — courses, weekly plans/section contents, deadlines, assignments, quizzes, grades, forums, notifications, messages, and course file downloads. Use whenever the user asks about their Moodle, a ZHAW module/course (PM1, PROG1, INCO, Analysis, DM, WING…), "what do we do this week", upcoming deadlines/Abgaben, grades, or wants course PDFs fetched and summarised.
---

# Moodle (ZHAW) via KoukeNeko `moodle` CLI

Binary: `~/.local/bin/moodle` (KoukeNeko/Moodle-CLI, Go; repo github.com/KoukeNeko/Moodle-CLI). Always use the newest release (see ground rules).
Site `zhaw` (https://moodle.zhaw.ch) is the default; account `<your-email>`, userid `<your-userid>`.
Credential: long-lived web-service token in the OS keyring, obtained via **QR login**.

## Ground rules
- Before the first `moodle` command in a session, run `~/.claude/skills/moodle/scripts/moodle-update`. It compares the installed binary with the newest GitHub release. If the release is newer, the script downloads it, verifies the checksum and installs it. If the script fails (for example, no network), continue with the installed binary and tell the user.
- Always `export MOODLE_NO_UPDATE_CHECK=1` and pass `--read-only` unless the user explicitly asks to change something (submit, post, mark complete). Commands marked `!` in `moodle commands` write to the site; never run those without the user's explicit request, and use `--dry-run` first.
- Output is a human table by default; add `--json` for the versioned envelope (`.data…`). Many workflow commands (course contents/show, ws call) print raw Moodle JSON even without `--json` — pipe to `jq`.
- Save downloads under `~/Work/working-files/moodle/` (not a new dir in `~`). Read PDFs with `pdftotext -layout file.pdf -`.

## Courses (HS 2026)
| id | shortname | full name | weekly sections named |
|---|---|---|---|
| 29615 | IT.PM1 – HS 2026 | Software-Projekt 1 (group "Teilzeit a – Winterthur") | `N. Semesterwoche: …` |
| 29614 | IT.PROG1 – HS 2026 | Programmieren 1 | `N. Semesterwoche: Thema …` |
| 31530 | INCO_HS26 | Information und Codierung | date ranges `28. September - 4. Oktober` |
| 31640 | Analysis 1 HS26 geba | Analysis 1 (Gebauer) | topical (no weeks) |
| 31771 | DM26 | Diskrete Mathematik | single section |
| 31471 | WING HS26 | Wirtschaft für Ingenieure | topics (one per week, unnumbered) |
| 19042 | PROG.SOE | Modulübergreifende Grundlagen Programmieren (Clean Code Handbuch) | — |

Semester started Mon 2026-09-14 → SW = weeks since then + 1. Re-check with `moodle --read-only course list` each new semester and update this table.

## Fastest recipes

**"What do we do this week in <course>?"** — 1–2 calls:
```bash
S=~/.claude/skills/moodle/scripts/moodle-section
$S 29615 week        # current semester week section, rendered as text (labels, files+URLs, dates)
$S 29615             # section index with "=>" marking the detected week (use when 'week' finds nothing)
$S 29615 6           # one section by number (also preview next week: deadlines are often announced there)
$S 31471 /marketing/ # sections by name regex;  $S <id> all  = whole course
moodle --read-only calendar upcoming --days 14   # deadlines across all courses
```
Then download the week's key PDFs (`file:` lines carry the URL) and read them. Look at the *next* section too — "before the SW4 lesson" deliverables live there. `DATE=2026-10-08 $S … week` simulates another date.

**Deadlines / assignments / quizzes**
```bash
moodle --read-only calendar upcoming --days 30          # alias: todo; --days 0 = everything
moodle --read-only assignment overview --current [--course 29615]  # all assignments + own submission state in one call
moodle --read-only assignment list --current [--course 29615]
moodle --read-only assignment show <assign-id|url>      # description, dates, own submission state
moodle --read-only assignment status <assign-id>
moodle --read-only quiz list --current [--course 29614]
moodle --read-only quiz show <quiz-id>
```
"HAND-IN: not needed" means saving the upload *is* the submission (no separate submit step) — not that nothing is due. "site withheld N activities" = other groups' items; ignore.

**Grades:** `moodle --read-only grade overview` · `moodle --read-only grade list --course 29615`

**Forums:** `forum list [--course ID]` → `forum discussions <forum-id>` → `forum read <discussion-id>`. PM1 has no visible forums.

**Files:** `moodle --read-only file download "<fileurl>" --dir ~/Work/working-files/moodle/<course> [--as name] [--force]` (quote the URL; accepts `webservice/pluginfile.php` URLs from contents).

**A pasted Moodle link:** `moodle resolve <url>` says what it points at (cmid, course, module type).

## Raw web services (anything not covered above)
- `moodle --read-only ws call <function> --param k=v | --params-json '{…}'` — works under `--read-only` for any function the typed registry classifies as read. Prefer this over `api call`, which treats unregistered functions as writes and refuses them under `--read-only`.
- Discover: `moodle ws list | grep -i <topic>`, `moodle ws describe <function>`.
- Proven useful:
  - `message_popup_get_popup_notifications --param useridto=<your-userid> --param limit=20` (notifications)
  - `core_message_get_conversations --param userid=<your-userid> --param limitnum=20` (messages)
  - `mod_page_get_pages_by_courses --params-json '{"courseids":[29615]}'` → `.pages[].content` HTML of "Page" activities (not included in course contents)
  - `core_course_get_contents` options: `excludemodules`, `excludecontents`, `sectionnumber`, `sectionid`, `cmid`, `modname` (e.g. `{"courseid":29615,"options":[{"name":"modname","value":"assign"}]}`)
- Gotcha: `moodle course contents 29615` fails — it takes no positional arg; use `--param courseid=29615` or `--params-json`.

## MCP alternative
`moodle mcp serve` (stdio, read-only unless `--allow-write`) exposes 14 tools: course_list, calendar_upcoming, assignment_list/show/status, forum_list/discussions/read, grade_list/overview, resolve_url, ws_list/ws_describe/ws_read. It has **no file download** and no rendered section view, so in Claude Code prefer the CLI + `moodle-section` script. Register only if the user wants it in another client: `claude mcp add moodle -- moodle mcp serve`.

## Auth troubleshooting
- Check: `moodle auth status` (should say "credential valid").
- If expired/revoked: ZHAW uses SWITCH AAI SSO and a branded app (`mmzhaw://` scheme, androidappid `com.moodle.zhaw`), so **`mobilelaunch` does not work** (browser offers to install the ZHAW app) and **password login does not exist**. Use QR:
  1. User opens https://moodle.zhaw.ch/user/profile.php → "Moodle app" QR code → screenshot (Omarchy saves to `~/Pictures/screenshot-*.png`).
  2. `zbarimg -q --raw <png> | moodle auth login --site zhaw --method qr --qr-stdin` — within ~10 min, same network. Delete any file holding the QR text afterwards.
- Never read browser cookie stores yourself. Users cannot create personal tokens at ZHAW (managetoken.php has no create option).
- Config: `~/.config/moodle-cli/config.yaml`.

## Known limitations (checked with v0.4.0)
No week filter or text rendering built in (hence the script); label HTML holds most weekly plans; no messaging commands outside `ws call`; quizzes can only be listed/inspected, not attempted.
