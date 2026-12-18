# Implementation Plan: [STEP NAME]

**Branch**: `[###-step-name]` | **Date**: [DATE] | **Spec**: [spec.md](./spec.md)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

<!-- Keep this to half a page. The deliverable is new cells in main.ipynb. -->

## Summary

[One sentence: what is added to the notebook and how it is visualised.]

## Technical Context

**Language/Version**: Python 3 (Jupyter notebook)

**Libraries**: numpy, matplotlib, ipywidgets (add others only if truly needed, and update `requirements.txt`)

**Target**: CPU only, no downloads, fixed random seed, runs in seconds

**Visual type**: [static plot / animation via `show_video` / interactive sliders]

## Constitution Check

*Answer each briefly; if any is "no", simplify the plan.*

- Visual first: [yes/no]
- One new idea only: [yes/no]
- Simplest possible code: [yes/no]
- Runs top to bottom: [yes/no]

## Notebook Layout

```text
main.ipynb
├── markdown: intro (question + idea)
├── code:     data / model setup (few lines)
├── code:     visual (plot, animation or widget)
└── markdown: "what to look at" note
```

[Adjust to the actual cells of this step, in order, and say where they are inserted in `main.ipynb`.]

## Helpers Reused / Added

- [Existing helpers reused, e.g., `sigmoid`, `softmax`, `show_video`]
- [New helper, only if used more than once]
