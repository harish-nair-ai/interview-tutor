# Install — Interview Tutor (portable, self-contained)

Self-contained Claude Code skill: tutor (`SKILL.md`) + all content (`content/`) travel together. Works on any Mac.

## Install (one command)
```bash
git clone https://github.com/harish-nair-ai/interview-tutor ~/.claude/skills/interview-tutor
```
Then open Claude Code anywhere → say **"Tutor me."**

## Notes
- State (progress-tracker.md, review-queue.md) lives in `content/` and persists there.
- Fresh questions: `cd ~/.claude/skills/interview-tutor/content/company-questions && ./refresh.sh`
- Never-reveal rule: the tutor won't name a problem's pattern. `company-questions/*/by-pattern.md` reveal patterns — tutor-only; don't read them yourself.
- Requires bash + curl (standard on macOS).
- Two-machine sync: put the skill folder in a private git repo / synced folder; the tracker+queue are plain markdown.
