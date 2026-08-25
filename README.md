# Recovery safety: persist inputs, or persist outcomes

**Author:** Vasilis Nasopoulos · **Published:** 2026-08-25 · **Licence:** [CC BY 4.0](LICENSE)

A short, citable statement of a recovery-safety property for distributed runtimes,
together with the executable assertion it maps to. Written while discussing
[langchain-ai/langgraph#8039](https://github.com/langchain-ai/langgraph/issues/8039)
with [@safal207](https://github.com/safal207), who is building a crash/recovery
fixture against the real runtime. Published so the property is citable, dated, and
free to use with attribution.

## The question

> **Does the runtime persist its inputs and re-derive state, or persist derived
> state and risk losing the link between the two?**

Most durable-execution runtimes do the second. They record *what happened* —
a checkpoint, a completed-writes table — as state in its own right. That record is
a second thing that can be lost, be stale, or disagree with the first.

## Why the second shape has a window

Recording an outcome takes two steps that are not one step:

```
1. do the work
   ⚡ crash lands here
2. record that the work was done
```

On recovery the runtime reads step 2, finds nothing, and repeats step 1. The work
happened; the evidence did not survive. Nothing in the system is inconsistent — the
record is simply younger than reality.

Ordering the two writes does not remove this. It makes the *recovery decision*
deterministic, which is worth having, but the window between the effect and its
durable identity is untouched. A barrier tells you reliably what you know; it does
not make you know more.

## The other shape

State is not written at all. It is a function of what the node has durably received:

```tla
EligibleAt(n, s) == { tx \in received[n] : tx.slot = s /\ <local predicates> }
Ledger(n)        == derived from EligibleAt and finalized — never assigned
Crash(n)         == UNCHANGED << received, finalized, ... >>
```

There is no "I did this" flag, because nothing records having acted. Recovery
re-derives from the same inputs and reaches the identical state by construction. A
crash cannot lose a record that was never kept.

This is not a recovery mechanism. It is the absence of the thing that needs one.

The idea is old — event sourcing, log-structured systems, CQRS all rest on it. What
is worth stating precisely is the *recovery* consequence, and that it is testable.

## The property

For a node `n` with durably received inputs `received[n]`, and observable state
`State(n)`:

> **RS1 — Input determinism.** `State(n)` is a total function of `received[n]`.
> Two recoveries from equal `received[n]` yield equal `State(n)`.
>
> **RS2 — Crash independence.** `State(n)` after recovery does not depend on *when*
> the crash occurred, only on *what was durably received* before it.
>
> **RS3 — At-most-once identity.** Each externally visible logical action has a
> stable identity, and no identity is admitted more than once across
> crash → resume.

RS1 and RS2 are properties of the runtime and are decidable by testing. RS3 is the
one that cannot be closed by a runtime alone: an external effect and its durable
record are in two different systems, so the receiver has to recognise a repeated
identity. What a protocol can supply is the hard half — an identity every node
derives identically, without coordinating.

## The executable assertion

The mapping for a crash/recovery fixture:

| In the model | In the runtime |
|---|---|
| `received[n]` | the durably recorded inputs to the node |
| `State(n)` | whatever the runtime believes after recovery |
| RS2 violation | recovery whose result depends on crash timing |

Assert: recovery from identical durable inputs yields identical state, and each
externally visible identity is admitted at most once across crash → resume.

**A counterexample is a recovery whose outcome changes with crash timing while the
durable inputs are unchanged.** That is a property of the runtime under test, not of
any particular model.

## Scope

This document states a property and a way to test it. It does not describe how any
particular engine derives order — the `<local predicates>` above and the choice of
winner among eligible transactions are deliberately left opaque, and are not
required to state or test RS1–RS3.

The related machine-checked work is public:
[TLAPS proofs](https://github.com/vasilisnasopoulos/vortex-dse-cslot-proofs) ·
[executable specification](https://github.com/vasilisnasopoulos/vortex-dse-cslot-spec) ·
[whitepaper](https://github.com/vasilisnasopoulos/vortex-dse-whitepaper)

## Citing

```
Nasopoulos, V. (2026). Recovery safety: persist inputs, or persist outcomes.
https://github.com/vasilisnasopoulos/recovery-safety-property
```

Licensed [CC BY 4.0](LICENSE) — use it, adapt it, build a test harness out of it.
Attribution required.
