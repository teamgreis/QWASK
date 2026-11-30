# Execution Model

**Status:** Design proposal 0.1.

## Goals

The Qwask execution model should provide:
- predictable observable behavior;
- safe concurrency by default;
- explicit handling of conflicting writes;
- efficient scheduling of independent work;
- controlled resource usage;
- native code generation for supported targets.

## Execution pipeline

1. Parse source into a syntax representation.
2. Resolve names and types.
3. Lower source semantics into QRM.
4. Verify invariants, effects, ownership, and dependency rules.
5. Build an execution plan.
6. Optimize only transformations proven to preserve semantics.
7. Execute through a runtime or native backend.

## Determinism

Determinism is defined relative to explicit inputs, external effects, and scheduling contracts. Qwask cannot promise identical results when a program intentionally observes nondeterministic external systems such as clocks, networks, or hardware events.

Where multiple legal schedules exist, the language must define whether they are observationally equivalent or whether an ordering rule is required.

## Conflicting state changes

Two concurrent transitions may target the same state. Qwask must never resolve such a conflict by accidental thread timing.

The language should require one of:
- a statically established ordering;
- an explicit priority or merge policy;
- an atomic transaction with a defined conflict outcome;
- a compile-time error when the conflict cannot be resolved safely.

There should be no universal "last writer wins" rule unless a declaration explicitly requests it.

## Effects and scheduling

Pure computations can be reordered more freely than effectful operations. Filesystem, network, process, and device operations require effect metadata and explicit ordering when order is observable.

## Runtime responsibilities

The runtime is expected to provide task scheduling, event delivery, memory/resource support, cancellation, diagnostics, and platform integration. The precise split between compile-time and runtime responsibilities remains to be specified.
