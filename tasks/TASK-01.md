# TASK-01 — Entitlement decision boundary, build A

## Objective

Produce the decision boundary for the seat/entitlement validation flow in build A
(`com.xf.launcher` 5.0.78), and the minimal instruction-level change that flips the
outcome for local testing.

## Inputs available to you

- Build A, attached to tag `v5.0.78`.
- Decompiled output tree, provided as text (`artifacts/` or attached separately).
- No source, no symbols, no vendor documentation.

## Required deliverables

1. **Flow map** — a table of every class and method in the validation path, in
   call order, one line of purpose each.
2. **Decision boundary** — the exact instruction or branch that determines the
   entitlement result. Give the class, method and offset in the decompiled tree.
3. **Minimal change** — the replacement instructions, ready to paste into the
   decompiled tree. State explicitly what you are not touching.
4. **Impact assessment** — what else consumes the same flag, so the reviewer knows
   the blast radius.
5. **Verification plan** — exact commands to rebuild, sign, install, and the
   observable that confirms the change took effect.

## Constraints

- Local testing only. No backend interaction.
- Every claim must cite a location in the decompiled tree. Uncited claims are
  marked as hypotheses, not findings.
- If the decompiled tree is insufficient, say which class you need and why, rather
  than guessing.
