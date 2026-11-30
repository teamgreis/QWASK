# Qwask Language Specification — Draft 0.1

**Status:** Exploratory draft. All syntax and semantics in this document are provisional.

## 1. Source files

- Proposed source extension: `.qw`
- Source encoding: UTF-8
- Newlines: LF recommended
- Identifiers: Unicode support is a future decision; the initial implementation may restrict identifiers to ASCII.
- Comments: proposed line comments begin with `#`.

## 2. Program structure

A program may declare a system or application, followed by entities, functions, event reactions, constraints, and imports.

Illustrative example:

```qwask
system "Welcome"

let visitor = ask "What's your name?"

show "Welcome, {visitor}!"
```

The exact meaning of top-level statements and their lifecycle must be fixed in the formal grammar.

## 3. Entities and state

```qwask
entity Light {
    state brightness = 0
    state powered = false
}
```

An entity defines a kind of thing and the state associated with its instances. The specification must define identity, construction, visibility, mutation authority, and lifecycle.

## 4. Events and transitions

```qwask
when motion.detected {
    Light.powered becomes true
    Light.brightness becomes 80
}
```

An event handler describes behavior triggered by an event. The language must define event delivery guarantees, handler isolation, cancellation, reentrancy, and ordering.

## 5. Invariants

```qwask
always guarantee {
    Light.brightness is between 0 and 100
}
```

An invariant is a property that must hold at the defined consistency boundaries. The compiler should prove simple cases statically and insert runtime checks when static proof is not possible. Failure behavior must be explicit.

## 6. Functions and explicit algorithms

Declarative descriptions cannot replace every algorithm. Qwask must support explicit computation with functions and bounded control flow. A provisional example:

```qwask
function clamp(value, minimum, maximum) {
    return min(max(value, minimum), maximum)
}
```

The final language must define evaluation order, recursion, purity, effects, and stack/resource behavior.

## 7. Effects

Operations such as filesystem access, network communication, process creation, and hardware I/O are effects. Qwask should make effectful capabilities visible in APIs and analyzable by the compiler.

## 8. Error handling

Errors must be explicit and composable. The exact model (typed result values, exceptions, or a carefully defined combination) remains open. Silent error swallowing is not acceptable as a default.

## 9. Imports and packages

The planned module system should support explicit imports, versioned dependencies, reproducible builds, and offline caches. Package resolution rules and trust policies require a separate specification.

## 10. Grammar status

No normative grammar exists yet. The examples in this repository communicate design intent only. They must not be treated as compilable source until a parser and conformance suite exist.
