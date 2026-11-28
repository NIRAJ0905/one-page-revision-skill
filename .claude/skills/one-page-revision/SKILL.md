---
name: one-page-revision
description: Turn a chapter, lecture notes, PDF, or study material into a structured, single-page revision sheet with key definitions, formulas or rules, core mechanisms, common exam traps, and self-check questions. Use whenever the user invokes /one-page-revision or asks for a one-page revision sheet, study cheat sheet, chapter summary, or exam revision notes.
---

# One-Page Revision Sheet Generator

Transform dense study material (chapters, lecture notes, PDFs, or pasted text) into a crisp, high-yield **single-page revision sheet** optimized for rapid exam recall.

## Core Rules
1. **Strict Single-Page Density:** Keep the entire output tight enough to fit on **one printed A4 page** (~450–650 words max). Never pad with filler prose, introductions, or conclusions.
2. **Scannable Hierarchy:** Use bold keywords, compact bullet points, and Markdown tables so a student can scan any concept in under 5 seconds.
3. **Preserve Technical Accuracy:** Format all equations, units, and constants cleanly using LaTeX (`$inline$` and `$$display$$`).
4. **Source-Grounded:** Extract facts strictly from the provided notes/chapter. Flag any missing standard exam formulas briefly if the source notes are incomplete.

## Required Output Structure

Always output the revision sheet using these exact 5 sections:

### 1. Key Definitions & Core Concepts (5–8 bullets)
- **Term:** Crisp 1-line definition focusing on exam-gradable keywords.

### 2. Essential Formulas, Laws & Rules
- Use a compact Markdown table (`Name | Formula / Rule | Variables & Units | When to Use`) or tight bullet list.

### 3. Core Mechanisms & Step-by-Step Processes
- Break down how the system/process works into 3–5 numbered steps or cause-and-effect chains (`Input -> Mechanism -> Output`).

### 4. Common Exam Traps & Misconceptions (3–5 bullets)
- **Trap:** What students commonly get wrong -> **Fix:** The exact condition or exception to remember.

### 5. Rapid Self-Check (4 Questions + Hidden/Bottom Answer Key)
- Include 4 high-yield conceptual or numerical questions testing deep understanding (not just rote recall), followed by a compact 1-line answer key at the very bottom.
