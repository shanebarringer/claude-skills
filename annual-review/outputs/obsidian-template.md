# Obsidian Output Template

**Purpose:** Generate a clean, usable Obsidian note from the annual review session.

## When to Offer

At the end of a complete session: "Want me to generate an Obsidian-formatted summary?"

## Dynamic Years

Always calculate years based on current date:
- **[NEXT_YEAR]** = the year being planned for
- **[PREVIOUS_YEAR]** = the year being reflected on

## Template

```markdown
---
type: annual-review
year: [NEXT_YEAR]
word: [word]
created: [date]
---

# [NEXT_YEAR] Annual Plan

> [Commitment statement]

## My Word: [WORD]

[One paragraph on what this word means]

---

## Rearview: [PREVIOUS_YEAR] in Review

### Grateful For
- [items]

### Biggest Wins
1. [Win + why it mattered]

### Hardest Moments  
1. [Moment + what it taught]

### Key Lessons
- [Lesson]

### NOT-TO-DO List
- [ ] Stop: [thing]

---

## Life Pulse

| Domain | Rating | Notes |
|--------|--------|-------|
| 🏃 Health | X | |
| 💕 Relationships | X | |
| 💼 Work | X | |
| 💰 Money | X | |
| 📚 Growth | X | |
| 🎉 Fun | X | |
| 🧠 Mind | X | |
| ⭐ Purpose | X | |

### Priority Domains
1. **[Domain]** - [why]

---

## Goals

### [Priority Domain]

- 🏆 **Outcome:** [result]
- ⚙️ **Process:** [habits]
- 📖 **Learning:** [what to understand]
- 💰 **Cost:** [trade-offs]
- 🚀 **First Action:** [specific action]

---

## Check-In Schedule

- [ ] Q1 Review: April 1
- [ ] Q2 Review: July 1  
- [ ] Q3 Review: October 1
- [ ] Q4/Annual Review: December

---

*Created [date] using Annual Review framework*
```

## Filename Suggestion

`[NEXT_YEAR] Annual Plan.md` or `Journal/[NEXT_YEAR] Annual Plan.md`
