# Install — Interview Tutor (portable, self-contained)

Self-contained Claude Code skill: tutor (`SKILL.md`) + all content (`content/`) travel together. Works on any Mac.

## Install (30 seconds)
1. Unzip.
2. `mkdir -p ~/.claude/skills && mv interview-tutor ~/.claude/skills/`
   Layout: `~/.claude/skills/interview-tutor/{SKILL.md, INSTALL.md, content/}`
3. Open Claude Code anywhere → say **"Tutor me."**

## Notes
- State (progress-tracker.md, review-queue.md) lives in `content/` and persists there.
- Fresh questions: `cd ~/.claude/skills/interview-tutor/content/company-questions && ./refresh.sh`
- Never-reveal rule: the tutor won't name a problem's pattern. `company-questions/*/by-pattern.md` reveal patterns — tutor-only; don't read them yourself.
- Requires bash + curl (standard on macOS).
- Two-machine sync: put the skill folder in a private git repo / synced folder; the tracker+queue are plain markdown.
