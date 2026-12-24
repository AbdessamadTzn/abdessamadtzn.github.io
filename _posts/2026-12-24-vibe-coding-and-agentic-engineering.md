---
layout: post
title: "Vibe Coding vs. Agentic Engineering"
date: 2026-12-24
category: Engineering
description: "When an AI agent writes code, the engineer's most important work moves toward architecture, constraints, review, and independent verification."
tags: [AI coding, agents, software engineering]
---

AI coding tools have changed the mechanics of software development. A developer can describe a feature, receive generated code, run it, and iterate through natural language. This can be remarkably effective for prototypes and low-risk experiments.

But generating code is not the same as engineering a system. The distinction becomes important when generated changes enter a codebase that must remain understandable, secure, and maintainable.

## Two different loops

A lightweight prompting workflow often looks like this:

1. Describe the desired behaviour.
2. Generate code.
3. Run the application.
4. Ask for changes until the result looks right.

This is useful when speed matters more than long-term structure. The risk is that the developer may validate only the visible outcome while overlooking hidden complexity, duplicated logic, weak error handling, or regressions.

An agentic engineering workflow is more deliberate:

1. Inspect the existing repository and understand its conventions.
2. Define requirements, constraints, and acceptance criteria.
3. Produce a plan and identify the files and interfaces affected.
4. Implement the change.
5. Run relevant tests and inspect the resulting diff.
6. Review the behaviour and decide whether the change is acceptable.

The agent may perform much of the implementation, but the engineer remains accountable for the system's design and correctness.

## What should remain human-owned?

Delegating implementation does not mean delegating every decision. Several responsibilities deserve explicit ownership.

**Architecture.** The engineer decides where a capability belongs, which boundaries should remain stable, and how the change fits the system.

**Requirements.** The expected behaviour, edge cases, non-functional constraints, and definition of done need to be precise before implementation.

**Risk.** Security, privacy, data integrity, reliability, and operational impact require deliberate review. A passing test suite does not prove that these concerns have been handled.

**Acceptance.** Someone must inspect the diff, challenge assumptions, and verify that the implementation actually satisfies the requirement.

## The test-independence problem

There is a subtle failure mode when the same agent writes both implementation and tests. The agent may encode the same mistaken assumption in both places. The tests pass, but they confirm the implementation's interpretation rather than the intended behaviour.

This is not a reason to avoid AI-generated tests. It is a reason to introduce independent evidence:

- Derive acceptance criteria from the requirement, not from the generated code.
- Review test cases before treating them as proof.
- Include edge cases and failure paths.
- Use integration tests where interactions between components matter.
- Run static analysis, type checks, security checks, and regression tests where appropriate.
- Manually inspect high-risk changes.

A test suite is evidence, not an oracle.

## Architecture is context

An agent works better when the repository communicates its design. Clear module boundaries, descriptive names, focused functions, documented invariants, and reproducible commands reduce ambiguity.

A concise task specification should explain the goal, constraints, relevant files, expected behaviour, tests to run, and what must not change. This gives the agent a bounded problem rather than an open-ended instruction to “make it work”.

## Choosing the right level of delegation

The cost of an incorrect change should determine how much autonomy is appropriate.

For a disposable prototype, rapid generation and visual inspection may be enough. For a production data pipeline, payment workflow, or authentication boundary, the process should include explicit planning, narrow permissions, automated checks, careful review, and rollback options.

The objective is not to maximize the amount of code written by an agent. It is to use the agent to reduce implementation effort while preserving engineering control.

## The engineer's role is changing, not disappearing

AI agents can take over repetitive implementation work, explore unfamiliar code, and accelerate test generation. That makes architectural reasoning, precise specification, critical review, and system-level understanding more valuable—not less.

The strongest workflow is not “the model writes everything”. It is a collaboration in which the engineer defines the problem, the agent helps execute the plan, and independent verification determines whether the result deserves to ship.
