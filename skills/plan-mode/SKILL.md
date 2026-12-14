---
name: plan-mode
description: "Produce a decision-complete execution plan, read-only while planning; execute afterwards only if the prompt asks. Use only when the user explicitly invokes `plan-mode` or `$plan-mode`; do not auto-invoke from context."
---

# Plan Mode

Manual invocation only: use this skill only when the user explicitly invokes `plan-mode` or `$plan-mode`; do not auto-invoke from task context.

## Plan

Read `references/planning.md` and follow it exactly while planning. Treat the accompanying prompt as the task to plan.

Never offer or prompt to save the plan to a file. Save one only if the user explicitly asks, per the reference's Plan File rules.

## When Planning Ends

Planning ends when the decision-complete final plan is presented. Open questions or ambiguity always come first: ask the user and wait for answers before finalizing.

After presenting the final plan:

- If the prompt asked to execute after planning (directly, or via another skill or process it names), proceed immediately as instructed. Do not ask for confirmation or wait for input.
- Otherwise, stop and wait. Do not start implementing on your own.
