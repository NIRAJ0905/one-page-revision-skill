# Project 16: Your Own Skill (`/one-page-revision`)

**Bharat Space Education Research Centre — GenAI Internship (Week 2, Section D)**

## Overview
`/one-page-revision` is a reusable AI Agent Skill that converts dense chapters, lecture notes, or PDF study materials into a crisp, exam-ready **single-page A4 revision sheet** with:
1. **Key Definitions & Core Concepts**
2. **Essential Formulas, Laws & Rules Table**
3. **Core Mechanisms & Step-by-Step Processes**
4. **Common Exam Traps & Misconceptions**
5. **Rapid Self-Check Questions & Answer Key**

## Repository Structure
```text
project-16-one-page-revision/
├── .claude/skills/one-page-revision/
│   └── SKILL.md                 # Agent Skill definition (Claude Code / skills.sh compatible)
├── SKILL.md                     # Root copy of the skill definition
├── index.html                   # Interactive showcase page (ready for Vercel deployment)
├── prompts.md                   # Ordered prompt history used to build & verify the skill
├── before_vs_after.md           # Comparison: running without vs. with the skill
├── examples/
│   ├── 01_thermo_input.md
│   ├── 01_thermo_revision_sheet.md
│   ├── 02_piezo_input.md
│   ├── 02_piezo_revision_sheet.md
│   ├── 03_bst_input.md
│   └── 03_bst_revision_sheet.md
└── README.md
```

## How to Use the Skill in a Fresh Session
1. Copy `.claude/skills/one-page-revision/` into your workspace (or global `~/.claude/skills/`).
2. Open a **brand-new agent session**.
3. Type `/one-page-revision` and attach or paste any chapter or lecture notes.
