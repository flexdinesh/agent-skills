---
name: coding-standards
description: "Language-agnostic engineering and testing standards: I/O at edges, replaceable dependencies, reuse first, explicit models, deterministic tests, property-based tests, simulation, failure injection, fuzzing, model checking. Use only when explicitly invoked as coding-standards or $coding-standards."
---

# Coding Standards

Manual invocation only: use this skill only when the user explicitly invokes `coding-standards` or `$coding-standards`; do not auto-invoke from task context.

Apply project conventions and established contracts first. Use these standards to guide implementation, review, and test design in any language.

## Engineering

### Keep I/O at the edges

- Keep core logic pure and deterministic; move side effects such as network, disk, clock, randomness, and process state to boundaries.
- Expose only the narrow capability core logic needs; do not read ambient state or reach out to external systems from inner code.
- Keep entry points thin: parse input, wire dependencies, and serialize output at the edge; pass plain values inward.

### Make dependencies replaceable

- Pass dependencies in explicitly at composition roots. Avoid hidden globals, singletons, and service locators in core logic.
- Depend on the smallest interface or capability required, not a concrete implementation.
- Supply deterministic in-memory or fake implementations for tests. Prefer fakes at real boundaries over mocks of internal calls.
- Wire production implementations at entry points and swap fakes in tests without production branches or test-only flags.

### Search before writing

- Search the codebase and dependencies for existing implementations and helpers, even small ones.
- Reuse or extend the existing owner. Do not duplicate, mirror, or stack workarounds around another component.
- If the existing implementation almost fits, fix the root cause or report the gap instead of adding a local copy.

### Model honestly

- Make invalid states unrepresentable. Prefer explicit data and named states over mode flags, sentinels, or loosely related fields.
- Distinguish absence, expected failure, invariant violation, and unexpected failure.
- Put failure and effects in contracts. Name expected failures, avoid catch-all swallowing, and clean up resources on every exit path.
- Keep public surface minimal. No speculative abstractions, compatibility shims, or test-only exports. Delete old paths with their last caller.
- Complexity must pay rent. Measure before optimizing. Prefer one canonical owner per rule, knob, and concept.

## Testing

### Required practice

- Every behavior change has a reaching test that fails without the change and passes with it.
- Write no vacuous tests. Each test asserts one concrete fact and reports useful failure context.
- Test contracts and behavior, not implementation details.
- Prefer real code through seams over mocks of internals or system calls.
- Finish with static checks, lint, build, and relevant test suites. Report what actually ran and any remaining gaps.
- Treat failing tests as signals. Fix the product or correct a wrong expectation; do not weaken assertions to pass.

### Determinism

- Control time, randomness, environment, filesystem, network, and scheduling. Inject them or use deterministic fakes.
- Never mask flakiness with retries or sleeps. Reproduce the failure, find the source of nondeterminism, and fix it.
- Make nondeterministic inputs seeded and reproducible. Turn every failing seed or replay token into a regression test.

### Verification techniques

Choose the lowest-cost technique that gives confidence for the risk. Escalate as risk increases.

- Example-based tests: default for concrete contracts, edge cases, and regressions. Use tables for boundary classes.
- Property-based tests: generate inputs from seeds, check invariants or oracles, shrink failures, and support replay. Keep failing seeds as regression tests. Differential tests compare independent implementations on the same generated inputs.
- Deterministic simulation tests: run the system against a simulated environment with fake clock, network, filesystem, and scheduler. Same seed means same run. Use it to exercise concurrency and failure behavior deterministically.
- Failure injection: force timeouts, errors, partial writes, crashes, partitions, resource exhaustion, and cancellation through injected dependencies or hosts. Assert invariants and recovery, not only the happy path.
- Fuzzing: target parsers, decoders, and protocol boundaries. Use coverage guidance or mutation, run under runtime safety instrumentation where available, minimize crashes, and keep reproducers as regressions. Differential fuzzing compares behavior across implementations or backends.
- Model checking: model states, transitions, invariants, and reachability. Explore exhaustive or bounded and sampled state spaces. Assert required states are actually reachable to avoid vacuous passes. Use mutation checks to confirm checks catch real faults. Treat bounded or sampled results as evidence, never as proof.

### Outside judges

- Validate behavior against real external tools, parsers, protocol peers, and consumers where relevant, not only against your own model.
- Keep docs, examples, and tests in sync with behavior.

## Workflow

1. Clarify the contract, invariants, and failure modes.
2. Search existing implementations and conventions before writing.
3. Sketch seams: pure core, injectable effects, and test doubles.
4. Implement the smallest coherent change.
5. Add reaching tests. Escalate from examples to properties, simulation, failure injection, fuzzing, or model checking as risk requires.
6. Run static checks, lint, build, and relevant tests. Verify against outside judges where relevant.
7. Report coverage, checks run, and material limits.
