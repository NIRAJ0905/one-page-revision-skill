# Prompts Log — Project 16: Your Own Skill (`/one-page-revision`)

## Prompt 1 — Baseline Task Without Skill
> "Summarize these Thermodynamics notes into a revision sheet for my exam."

*(Observation: Without the skill, the output was a generic multi-paragraph summary—too long for one page, missing formulas in a quick-reference table, and lacking exam traps or self-check questions.)*

---

## Prompt 2 — Refining the Output Format in Chat
> "Make this fit on a single A4 page. Structure it into 5 exact sections: (1) Key Definitions with bold keywords, (2) a table of Essential Formulas with variables and when to use them, (3) Core Mechanisms as numbered cause-and-effect steps, (4) Common Exam Traps vs Fixes, and (5) 4 Self-Check questions with a compact answer key at the bottom. Remove all intro and outro fluff."

---

## Prompt 3 — Turning the Workflow into a Reusable Skill
> "Turn this exact revision-sheet workflow into a reusable Agent Skill called `one-page-revision` with a `SKILL.md` file. Write a clear YAML frontmatter description so it triggers automatically when I type `/one-page-revision` or ask for a one-page cheat sheet in a brand-new session."

---

## Prompt 4 — Testing Across 3 Different Subjects (Verification)
> 1. `/one-page-revision` + Thermodynamics (Carnot Cycle & Laws of Thermodynamics)
> 2. `/one-page-revision` + Piezoelectric Energy Harvesting (d33/d31 modes, resonant frequency, rectification)
> 3. `/one-page-revision` + Data Structures & Algorithms (Binary Search Trees & Time Complexities)
