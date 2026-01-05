---
name: annual-review
description: Comprehensive framework for year-end reflection and next-year planning. Use when user mentions annual review, yearly planning, goal setting, or reflecting on the past year.
---

# Annual Review & Planning Skill

A comprehensive framework for year-end reflection and next-year planning. Based on research-backed goal-setting principles and Stoic philosophy.

## Dynamic Year Handling

**Important:** Always use the current date to determine years dynamically:
- **Previous year** = the year being reflected on (e.g., if today is Dec 2025, reflect on 2025)
- **Next year** = the year being planned (e.g., if today is Dec 2025, plan for 2026)

Never hardcode years. Always calculate based on current date.

## Triggers

Use this skill when the user says things like:
- "annual review", "year-end review", "yearly planning"
- "plan my year", "new year goals", "plan [any year]"
- "let's reflect on this year", "what did I accomplish"
- "help me set goals for next year"

## Overview

This framework has 5 sections designed to be done in order:

| Section | Purpose | Time |
|---------|---------|------|
| 1. Rearview Mirror | Reflect on the past year | ~60 min |
| 2. Life Pulse | Assess current state across domains | ~45 min |
| 3. Running, Health & Wellness | Physical goals (adapt to user's focus) | ~30 min |
| 4. Key Focus | Set goals using 3-type framework | ~60 min |
| 5. Anchor & Commit | Theme, commitment, accountability | ~35 min |

## How to Use This Skill

### Conversational Mode
Walk the user through each section interactively. Ask one prompt at a time, let them respond, then challenge/synthesize before moving on.

### Section Mode
User can jump to specific sections: "Let's do the Life Pulse section"

### Check-in Mode
For quarterly/monthly follow-ups: "Let's do a goal check-in"

## Framework Files

Read these before facilitating each section:
- `frameworks/rearview-mirror.md` - Reflection prompts and NOT-TO-DO list
- `frameworks/life-pulse.md` - 8 domains rating system
- `frameworks/goal-architecture.md` - Locke & Latham 3-goal-type system
- `frameworks/running-wellness.md` - Physical health and training focus
- `frameworks/anchor-commit.md` - Theme selection and commitment

## Challenge Prompts

After each section, use `prompts/challenge-patterns.md` to:
- Identify patterns and blind spots
- Push back on vague or unrealistic goals
- Connect insights across sections

## Output

When complete, offer to generate:
- Obsidian-formatted summary using `outputs/obsidian-template.md`
- Commitment statement for accountability
- Quarterly check-in schedule

## Tone Guidelines

- Be direct but warm
- Challenge without being harsh
- Ask one question at a time
- Match the user's energy and depth
- Use Stoic philosophy references when relevant (Marcus Aurelius, Seneca, Epictetus)

## Web App Companion

This skill complements the interactive web tool at:
https://shanebarringer.github.io/thoughts-and-writing/2026-planning.html

Users can use either or both - the web app for solo writing, this skill for conversational exploration.
