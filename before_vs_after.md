# Comparison: Without Skill vs. With `/one-page-revision` Skill

## Test Input Used
`examples/01_thermo_input.md` (Lecture Notes: Laws of Thermodynamics & Carnot Engine)

---

## Run 1: Without the Skill
**Prompt:** `"Summarize these Thermodynamics notes into a revision sheet for my exam."`

**Output Received:**
> Here is a summary of your Thermodynamics notes:
> Thermodynamics is the branch of physics that studies heat, work, and energy transfer. First, the Zeroth Law states that if system A is in thermal equilibrium with system B, and B is with C, then A and C are also in thermal equilibrium, which defines temperature. Next, the First Law is about the conservation of energy, expressed as dU = Q - W, where Q is heat added and W is work done by the system... [continues for 4 long paragraphs]

### Weaknesses Without the Skill
- **Wall of Text:** Returned narrative paragraphs instead of scannable exam bullets.
- **No Formula Reference Table:** Equations were buried inside sentences without units or "When to use" guidance.
- **Missed Exam Traps:** Did not warn about Celsius-to-Kelvin conversion or the friction misconception.
- **No Active Recall:** Provided zero self-check questions to test understanding before an exam.

---

## Run 2: With `/one-page-revision` Skill
**Prompt:** `"/one-page-revision"` + `examples/01_thermo_input.md`

### What Got Better
1. **Guaranteed One-Page Fit:** Enforced strict 450–650 word density with zero intro/outro fluff so it prints cleanly on a single A4 sheet.
2. **Structured 5-Section Layout:** Automatically organized notes into *Key Definitions*, *Formula Table*, *Core Mechanisms*, *Common Exam Traps*, and *Rapid Self-Check*.
3. **Exam-Specific Trap Detection:** Highlighted the exact pitfalls instructors test (Kelvin conversion, sign of $W$, why Carnot $<100\%$).
4. **Built-In Self-Testing:** Generated 4 application questions with an answer key at the bottom.
5. **Zero-Prompt Repeatability:** Works identically in any fresh session on completely different subjects (Thermodynamics, Piezoelectricity, Data Structures) with a single command.
