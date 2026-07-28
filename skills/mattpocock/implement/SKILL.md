---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

# Implement

Implement one spec or agent-ready ticket through the OMO specialist lanes.

## Process

1. Read the full spec or ticket, its acceptance criteria, blockers, domain
   glossary, and relevant ADRs. Stop if a blocker is unresolved.
2. Confirm the behavior and pre-agreed test seams. Use `/tdd` for behavior
   changes; keep each red-green slice bounded.
3. Delegate implementation:
   - `fixer` owns headless logic, tests, wiring, and mechanical changes;
   - `designer` owns visual structure, interaction, responsive behavior, motion,
     and component feel.
   Give each writer a non-overlapping file scope. Preserve Designer intent in
   later Fixer work.
4. Reconcile terminal results and run the narrowest meaningful tests and
   typechecks. Run broader integration or full-suite checks when the change's
   scope and risk justify them.
5. Run `/code-review` against the fixed point from before implementation.
   Batch material findings into one bounded remediation pass, then re-run the
   affected evidence path. Request another Oracle review only when remediation
   changes the reviewed risk or decision.
6. Commit only when the user explicitly requested a commit. Delegate that step
   to `git-commit`; otherwise leave the verified working tree uncommitted and
   report its state.
7. For ticket-backed work, re-read every acceptance criterion after
   implementation. Mark only machine-verifiable criteria supported by current
   test, typecheck, build, or inspection evidence as complete. Leave human-only
   and unverified criteria incomplete. Update only the implemented ticket;
   never modify or close its parent issue.
8. Keep the ticket open and prepare a human-verification handoff containing:
   - the implemented ticket and resulting working-tree or commit state;
   - each acceptance criterion with its verification evidence;
   - exact manual verification steps;
   - remaining risks, limitations, or unverified behavior.
   Move the ticket to the configured equivalent of
   `awaiting-human-verification` only when that state already exists. Do not
   invent a new tracker state or label.
9. Ask the user to perform final verification and explicitly approve or reject
   closing the specific ticket. Stop before closing it. Passing automated
   checks, completing code review, creating a commit, silence, elapsed time, or
   a prior general instruction to finish does not count as approval.
10. Close the ticket or move it to the configured completed state only after
    the user explicitly confirms that final human verification passed. Then
    mark the human-verified criteria complete and report the closure. If the
    user rejects verification, keep the ticket open, record the failed
    criterion, address the feedback, rerun the affected evidence path and code
    review, and request human verification again.
