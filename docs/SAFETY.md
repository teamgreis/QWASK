# Safety and Security Model

**Status:** Initial policy proposal 0.1.

## Memory safety

Memory safety is a core design goal. The implementation must choose and formally document its strategy (for example ownership, region-based management, tracing collection, or a combination). No strategy is selected as final yet.

## Invariants

Invariants describe properties that must hold at specified consistency boundaries. The language must distinguish:
- statically proven invariants;
- runtime-checked invariants;
- externally assumed contracts;
- properties that remain unverified.

A runtime check is not a proof that a property can never fail.

## Effects and capabilities

Access to files, network sockets, processes, environment variables, and hardware should be mediated through explicit capabilities or effect declarations. The language should not silently grant broad authority to a program.

## Unsafe operations

Low-level memory access and hardware operations may be necessary for systems programming. They must be clearly marked, auditable, and separated from safe code. The exact syntax and boundary rules are open.

## Supply chain

The future package manager should support dependency pinning, integrity verification, provenance metadata, and clear warnings for untrusted packages.

## Threat model

The project must eventually document protections and limitations for malformed input, untrusted packages, memory corruption, race conditions, privilege misuse, and compromised build tools.

## No false guarantees

Safety claims must be tied to specific language rules and tests. Qwask must not describe a program as safe merely because it compiles.
