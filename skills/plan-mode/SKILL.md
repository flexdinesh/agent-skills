---
name: plan-mode
description: "Plan without making changes, then ask before executing unless the user explicitly requested execution up front. Use only when the user explicitly invokes `plan-mode` or `$plan-mode`. Do not auto-invoke from context."
---

# Plan Mode

Manual invocation only: use this skill only when the user explicitly invokes `plan-mode` or `$plan-mode`; do not auto-invoke from task context.

If the user explicitly asks to execute an existing finalized plan, go directly to Execute. Otherwise, start with Plan.

## Plan

Read `references/planning.md` and follow it exactly. Treat the accompanying task as the scope of the plan. For example, `$plan-mode Fix the login bug` does not authorize implementation.

Stay read-only while planning, even when execution is already authorized. Resolve open questions with the user, then present the decision-complete plan.

Never offer or prompt to save the plan to a file. Save one only if the user explicitly asks, per the reference's Plan File rules.

## Confirm Execution

**By default, ask “Should I execute this plan now?” after presenting the plan and wait.** Proceed to Execute only when the user confirms execution (“Yes, go ahead”) or explicitly requests it later. Answers to planning questions and general feedback (“looks good”) do not authorize execution. If intent is unclear, stay read-only.

- If the user explicitly requested execution in advance (“Plan the fix, then implement it”), proceed to Execute immediately after presenting the plan in the same turn. Do not ask again.
- If the user explicitly requested planning only, stop after presenting the plan without asking to execute.

## Execute

Use the finalized plan from the conversation or the plan file or prompt the user identifies. If the intended plan is unclear, ask the user to identify it before changing anything.

Read `references/execution.md` and follow it exactly through implementation, validation, and the final summary.
