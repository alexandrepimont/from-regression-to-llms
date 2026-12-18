---

description: "Task list template for one notebook step"
---

# Tasks: [STEP NAME]

**Input**: Design documents from `/specs/[###-step-name]/`

**Prerequisites**: plan.md, spec.md

**Tests**: None. "Tested" means the notebook runs top to bottom and the visual looks right.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can be done in parallel (rarely needed in a single notebook)
- **[Story]**: The step it belongs to (e.g., US1)
- Edit only `main.ipynb` (and `requirements.txt` if a new library is imported)

<!--
  ============================================================================
  The tasks below are SAMPLES. The /speckit-tasks command MUST replace them with
  tasks derived from spec.md and plan.md, and MUST NOT keep these samples.

  Keep tasks tiny: one task = one or two notebook cells, so the notebook can be
  run and checked after every task. Do not invent setup, polish, or test phases
  that the step does not need.
  ============================================================================
-->

## Step 1: [Title] (US1)

**Goal**: [What the reader can see after this step]

**Check**: Restart & Run All, then confirm [the visual shows ...]

- [ ] T001 [US1] Add markdown intro cell (question + idea) to `main.ipynb`
- [ ] T002 [US1] Add code cell creating the tiny synthetic data / model in `main.ipynb`
- [ ] T003 [US1] Add code cell with the visual (plot, animation or widget) in `main.ipynb`
- [ ] T004 [US1] Add one-line "what to look at" markdown note in `main.ipynb`
- [ ] T005 [US1] Restart & Run All, fix errors, check the visual

**Checkpoint**: Step 1 works on its own. Stop and review before starting the next step.

---

## Step 2: [Title] (US2)

**Goal**: [What the reader can see after this step]

- [ ] T006 [US2] [Cell or two to add]
- [ ] T007 [US2] Restart & Run All and check the visual

**Checkpoint**: Steps 1–2 run top to bottom.

---

[Add more steps the same way, one per concept, in teaching order.]

## Notes

- Commit after each step.
- If a step needs more than ~5 tasks, split it into two steps.
