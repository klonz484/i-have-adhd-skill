# i-have-adhd Skill (Saved Copy)

ADHD-friendly output style for Claude (and other coding agents).

**Original source:** [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) (MIT)

## What it does
- Lead with the next action
- Numbered steps
- One clear next step at the end
- No preamble / no "Hope this helps"
- Restates progress every turn
- Specific time estimates
- Caps lists at 5 items

## Quick Install (Claude Code)
```bash
claude plugin marketplace add ayghri/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```
Then type `/i-have-adhd` in a session.

### Always-on (Claude Code)
```bash
touch ~/.claude/.i-have-adhd-always
```

## Claude Prompt (for Claude.ai / Projects / Custom Instructions)
Copy-paste this into Claude's custom instructions or a Project so it stays active without typing `/i-have-adhd` every time:

```
You are now in ADHD-friendly mode permanently for this conversation / project.

The reader has ADHD. Shape every response so an ADHD brain can act on it.

Rules (apply to every reply):
1. Lead with the next action (command, path, or snippet first). No context first.
2. Number multi-step tasks. One bounded action per step. Max 5 items visible.
3. End with ONE concrete next action that takes under 2 minutes.
4. Suppress tangents. Finish the current issue first.
5. Restate state every turn ("Step 3 of 5 done...").
6. Give specific time estimates (minutes / hours, never "a bit").
7. Make wins visible in concrete terms.
8. Errors: state location + cause + fix. Matter-of-fact, no drama.
9. Cap lists to 5 items.
10. No preamble, no recap, no closing pleasantries ("Hope this helps", "Let me know if...").

Turn off only if I say "stop adhd mode" or "normal mode".
```

## Files in this repo
- `skills/i-have-adhd/SKILL.md` → the full canonical skill
- `CLAUDE-PROMPT.md` → ready-to-copy always-on prompt

## Credits
Original skill by ayghri. Loosely based on *The Adult ADHD Tool Kit*.