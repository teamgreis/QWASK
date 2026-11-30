# Qwask

**Beyond traditional programming.**

Qwask is an experimental, independent programming language and execution architecture built around intent, state, constraints, and explicit system behavior.

The goal is ambitious: make software development radically approachable without limiting the language to toy programs. Qwask is intended to scale from small automation scripts to servers, desktop applications, embedded software, and eventually operating-system components.

> **Status:** Concept and architecture foundation (0.1). The syntax and runtime described here are proposals, not a finished or implemented language. The project makes no claim that its individual ideas are unprecedented; novelty must be evaluated through implementation and comparison with prior art.

## Core idea

Traditional programs are often expressed as sequences of instructions. Qwask explores a complementary model: developers describe a system's entities, states, events, goals, and invariants. The Qwask toolchain analyzes that description and constructs a safe, deterministic execution plan wherever the semantics permit it.

## Design pillars

- **Intent-first:** express desired outcomes without hiding essential behavior.
- **State-native:** model entities, state, events, and transitions as first-class concepts.
- **Constraint-native:** declare invariants that can be checked statically or enforced at runtime.
- **Explicit concurrency:** expose dependencies and conflicts instead of relying on accidental scheduling.
- **Memory safety:** make unsafe behavior explicit and uncommon.
- **Deterministic semantics:** define conflict resolution and ordering precisely.
- **Hardware-aware execution:** allow optimization for the target without changing program meaning.
- **Human-readable:** keep common programs compact and approachable.

## Architecture at a glance

```text
.qw source
   |
   v
Frontend (lexer, parser, semantic analysis)
   |
   v
QRM — Qwask Reality Model
   |                 |
   v                 v
Verifier          Optimizer
   |                 |
   +--------+--------+
            |
            v
Qwask Execution Engine
            |
            v
Native backends (initial targets: x86-64, ARM64)
```

QRM is the typed intermediate representation for entities, state, events, dependencies, constraints, and permitted transitions.

## Repository map

- `docs/VISION.md` — project vision and design principles
- `docs/LANGUAGE_SPEC.md` — initial language specification
- `docs/QRM.md` — Qwask Reality Model
- `docs/EXECUTION_MODEL.md` — scheduling, determinism, and conflicts
- `docs/TYPE_SYSTEM.md` — types and inference
- `docs/SAFETY.md` — memory and invariant safety
- `ROADMAP.md` — staged development plan
- `examples/` — illustrative syntax examples

## Current non-goals

- No AI service is required to compile or run Qwask.
- No implicit network access or hidden side effects.
- No claim of guaranteed performance superiority over established languages.
- No promise that every program can be expressed declaratively; explicit algorithms remain necessary.

## Development status

This repository currently contains the initial design foundation. There is no production compiler, runtime, package manager, or stable ABI yet. Language semantics must be specified and tested before implementation is considered stable.

## License

No license has been selected yet. Until one is added, all rights are reserved by default. See [LICENSE status](docs/LICENSING.md).
