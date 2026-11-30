# Qwask Roadmap

This roadmap is directional. Milestones are not complete until their acceptance criteria and tests are met.

## 0.1 — Foundation
- [x] Establish project vision and design pillars
- [x] Draft initial language concepts
- [x] Draft Qwask Reality Model architecture
- [x] Draft execution and conflict model
- [x] Draft initial type and safety goals
- [ ] Review concepts against prior art
- [ ] Resolve open semantic questions
- [ ] Select project license

## 0.2 — Formal language design
- [ ] Define normative grammar
- [ ] Define evaluation order and scoping
- [ ] Define entities, identity, and lifecycle
- [ ] Define events and delivery semantics
- [ ] Define state transitions and atomicity
- [ ] Define effects and error semantics
- [ ] Publish language design decisions (ADRs)
- [ ] Create syntax and semantic conformance tests

## 0.3 — Compiler frontend
- [ ] Lexer and source diagnostics
- [ ] Parser and AST
- [ ] Name resolution and type checking
- [ ] Initial QRM lowering
- [ ] Golden tests for diagnostics and source mapping

## 0.4 — Runtime prototype
- [ ] Event dispatcher
- [ ] State store and transition engine
- [ ] Conflict detection
- [ ] Basic task scheduler
- [ ] Runtime invariant checks

## 0.5 — Native compilation
- [ ] Select backend strategy
- [ ] Implement first native target
- [ ] Define ABI and runtime interface
- [ ] Cross-platform CI

## 0.6 — Developer experience
- [ ] `qw` CLI
- [ ] Formatter and linter
- [ ] Test runner
- [ ] Debugging metadata
- [ ] Language Server Protocol implementation

## 1.0 — Stable language
- [ ] Freeze core syntax and semantics
- [ ] Stable module and package model
- [ ] Memory safety strategy implemented and audited
- [ ] Documented compatibility policy
- [ ] Performance and reliability benchmarks
- [ ] Security review and release process

## Long-term exploration
- Windows, Linux, and macOS support
- x86-64 and ARM64 targets
- Embedded and hardware interfaces
- Systems programming capabilities
- Operating-system development experiments
