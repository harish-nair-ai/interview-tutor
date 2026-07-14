# 🎯 Interview Tutor — portable Claude Code skill

A self-contained AI interview coach for cracking **SWE AI/ML** loops (Google, OpenAI, Anthropic, and more) in 4 weeks. Covers **DSA patterns, ML/AI concepts (MLP→transformer→SOTA), and system design** — taught recognition-first for maximum retention (spaced repetition, interleaving, never-reveal-the-pattern coaching, deliberate mocks).

## ⚡ One-command install
```bash
git clone https://github.com/harish-nair-ai/interview-tutor ~/.claude/skills/interview-tutor
```
Then open Claude Code (anywhere) and say **“Tutor me.”** That's it — the tutor reads your progress and drives the day.

## What's inside
- `SKILL.md` — the tutor's operating method (the coach).
- `content/` — curriculum, daily schedule, pattern playbook, NeetCode Core-90, ML concept bank + Karpathy build-track, 3 system-design modules (classic / AI-infra / ML), behavioral bank, mock rubrics, gold-standard answers, and **real company-tagged question sets** (`company-questions/`) with a `refresh.sh` to keep them current.
- Live state (`content/progress-tracker.md`, `content/review-queue.md`) persists here.

## Cross-machine sync
This repo *is* your sync. After a session: `cd ~/.claude/skills/interview-tutor && git add -A && git commit -m "progress" && git push`. On another machine, `git pull`. (Personal identifiers were kept out; personalize `SKILL.md` locally if you like.)

See [INSTALL.md](INSTALL.md) for notes.
