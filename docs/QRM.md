# Qwask Reality Model (QRM)

**Status:** Architecture proposal 0.1.

## Purpose

QRM is the typed intermediate representation between Qwask source code and execution. It represents the meaning of a program in a form that analysis, verification, optimization, debugging, and code generation can share.

QRM is not intended to be merely a renamed syntax tree or a flat sequence of instructions.

## Conceptual model

A QRM module may contain:

- **Types:** primitive, composite, entity, and function types.
- **Entities:** declarations of modeled things and their identity rules.
- **State slots:** typed values with explicit ownership and mutation rules.
- **Events:** typed event definitions and delivery semantics.
- **Transitions:** state changes with preconditions and postconditions.
- **Constraints:** invariants and other predicates.
- **Effects:** declared interactions with external systems.
- **Dependencies:** ordering and data dependencies between operations.
- **Execution regions:** units that may be scheduled under defined rules.

## Graph representation

The compiler may represent dependencies as a directed graph. Nodes represent computations, transitions, or effects; edges represent data dependencies, ordering requirements, and resource constraints.

The graph must distinguish:
- data dependency;
- required sequencing;
- mutual exclusion;
- event causality;
- resource ownership;
- optional optimization relationships.

## Verification metadata

QRM should preserve source locations and enough semantic metadata to produce useful diagnostics. Verification results must identify whether a property is proven, checked dynamically, assumed under an explicit contract, or unknown.

## Optimization rules

An optimizer may reorder or parallelize operations only when it can establish that observable behavior is preserved. Operations with unknown effects must be treated conservatively.

## Serialization

A stable on-disk QRM format is not yet designed. It should not be committed until versioning, canonicalization, compatibility, and security requirements are specified.

## Open research questions

- How are entity identities represented?
- Are state transitions transactional by default?
- What is the consistency model for concurrent reads and writes?
- How are external effects represented and ordered?
- Which analyses are mandatory for compilation?
- How is incremental recompilation supported?
