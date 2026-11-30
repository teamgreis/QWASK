# Type System

**Status:** Proposal 0.1.

## Goals

Qwask should be approachable through type inference while retaining static guarantees and precise diagnostics.

## Initial type families

Potential foundational types:

- Boolean
- Integer families with explicit widths where needed
- Floating-point families
- String
- Byte
- Unit / no meaningful value
- Optional values
- Result values for recoverable errors
- Arrays, lists, maps, and sets
- Tuples and records
- Entity and event types
- Function types

The final primitive set and numeric conversion rules are open.

## Inference

A declaration such as `let count = 3` should infer an integer type from its literal and context. Inference must not silently introduce lossy conversions.

## Mutability

The language should distinguish immutable bindings from mutable state. A proposed default is immutable local bindings, with explicit syntax for mutation. Entity state has separate transition and ownership rules.

## Nullability

Untracked null values should be avoided. Optional values should be represented explicitly and handled through pattern matching or safe operations.

## Effects

Function types may eventually carry effect information so the compiler can distinguish pure computation from filesystem, network, process, or device access.

## Soundness requirement

Type checking must be sound with respect to the defined runtime semantics. Unsafe escape hatches, if provided, must be explicit and narrowly scoped.
