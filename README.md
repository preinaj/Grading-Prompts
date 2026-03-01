# LLM-Assisted Grading Prompts

This repository contains the prompt versions and supporting templates used in the paper:

**“LLM-Assisted Grading of Fundamental Python Programming Exercises via In-Context Learning”**  
José E. Sánchez-López, Belen Vega-Márquez, Pablo Reina-Jiménez, Manuel Carranza-García (University of Seville)

The prompts implement an **evidence-first, rubric-locked** grading workflow for project-style CS1 Python exams. They are designed to (i) extract observable evidence from student artifacts (code, tests, logs), (ii) map that evidence to a fixed official rubric, and (iii) produce an auditable per-exercise grading report.

---

## Contents
- `v1.txt` – Batch grading of multiple submissions in one run (throughput-oriented).
- `v2.txt` – Single-submission grading with a fixed output schema.
- `v3.txt` – Evidence-collection improvements (attempted test execution recovery) while keeping the rubric test-credit rule unchanged.


---

## Prompt versions (summary)

### v1 — Bulk
- Grades multiple ZIP/submissions in one request.
- Main trade-off: can hit context/output limits and reduce audit detail.

### v2 — Individual
- Grades one submission per run.
- Enforces a fixed structured report and explicit per-rubric scoring.

### v3 — Intent-aware
- Attempts to recover and execute student tests even if partially commented out to gather **execution evidence**.
- **Does not change** the rubric rule for awarding the dedicated test credit: the test component is granted only when the student test exists, runs, and matches expected output.

---

## How to use

### 1) Provide the required inputs
The prompts assume the grader has access to:
- The official exam statement,
- The official rubric,
- Student submission artifacts (typically a ZIP archive containing source code, tests, and dataset)

### 2) Run one submission per evaluation (recommended)
For reproducibility and auditability, use **v2** or **v3** and evaluate **one submission at a time**.

### 3) Preserve “rubric as the only authority”
Do not modify rubric points in the prompt unless you explicitly document the change.  
The prompts are designed so that scoring decisions must be justified by **observable evidence**.

---

## Output format

All versions aim to produce:
- A per-exercise breakdown (E1–E6 in the paper setting),
- Evidence references (code patterns, function signatures, tracebacks, stdout mismatches),
- Explicit rubric mapping (which item is satisfied / missing),
- A final total grade and a structured summary suitable for cohort export.

---