# Architecture and layers

For developers and architects: how the client workspace is layered, which
crate belongs to which layer, and where new code goes. The page explains the
boundaries and points at the rules; it does not restate crate internals.

**Canon:** [rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rules 4–5 — the layer structure and the crate map;
[architect-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/architect-rules.md) — who guards the boundaries and how;
[architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md) — the crate overview and the overall diagram;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.2 — the layer refinements and the boundary locks.

## 1. The three layers

Development follows a strict three-layer structure with dependencies only
downward:

```
UI  →  Application  →  Infrastructure
```

- **UI (presentation):** `max_app` (the loop, UI and orchestration) and
  `max_render` (drawing).
- **Application (logic):** `max_core` — the deterministic simulation, pure
  functions without I/O.
- **Infrastructure (foundation):** `max_net` (network transport and protocol),
  `max_assets` (resource formats).

A dependency that crosses a boundary upward is a bug and is fixed immediately;
the application layer never depends on presentation. The rules and the crate
mapping are fixed in [rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rules 4–5.

## 2. The crate map

The refinements for the newer crates, per
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.2:

| Crate | Layer / role |
|---|---|
| `max_types` | the foundation: base domain types; depends on nothing |
| `max_app`, `max_render` | UI |
| `max_core` | Application |
| `max_net`, `max_assets` | Infrastructure |
| `max_drivers` | the command-injection layer between the match runtime and the order sources; does not depend on `max_app` |
| `max_ai_llm` | an LLM adapter on top of `max_drivers` |

The crate-by-crate overview and the overall diagram live in
[architecture/README.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/architecture/README.md).
A new crate is added only with a layer justification and the Architect's
consent ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §1).

## 3. Boundaries and locks

Three boundaries are enforced mechanically in the local gate:

- `max_net → max_core` is a read-only projection only; the gate
  `check_maxnet_boundary.sh` fails any wider access
  ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.2).
- The render layer is read-only; the gate `check_render_readonly.py`
  enforces it ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.2).
- Presentation vs simulation is the defect-classification criterion:
  animation/frame/color are presentation (frame tests and golden); state/CRC
  are simulation (invariants and vectors)
  ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.5).

The Architect guards layer purity and accepts layer violations under no
circumstances; when a component's membership in a layer or context is unclear,
the Analyst is consulted
([architect-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/architect-rules.md) rule 1).

## 4. Where new code goes

- Classification is done with `enum`, behavior with behavioral traits; "is-a"
  inheritance is not used ([rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 1).
- Code lands in the layer it belongs to; presentation data reaches the UI
  through pure data and events, never through upward calls
  ([rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 4).
- A doubt about a name or the domain goes to the Analyst; a doubt about a
  layer or boundary goes to the Architect
  ([rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rule 8).
- An unsure architectural decision is a question to the owner, not a guess
  ([architect-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/architect-rules.md) rule 2).
- The public API is the only entry point for integration tests; widening
  `pub` "for a test" is a signal to the Architect
  ([test-organization.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/test-organization.md) Ar2).

## FAQ

**Which layer does a new crate belong to?**
The crate-to-layer map in
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.2 decides; a new crate needs a layer justification and the Architect's consent.

**What counts as a layer violation?**
Any dependency crossing a boundary upward, and any application-layer
dependency on presentation — both are fixed immediately per
[rust-programming-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/rust-programming-rules.md) rules 4–5.

**May `max_net` read the simulation state?**
Only through the read-only projection; the boundary is locked by
`check_maxnet_boundary.sh`
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §2.2).

**Who decides when a boundary question is unclear?**
The Architect, consulting the Analyst; if the Architect cannot decide with
confidence, the question goes to the owner
([architect-rules.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/architect-rules.md) rules 1–2).

## See also

- [[Domain model|Dev-Domain-Model]] — the domain language the layers share.
- [[The engine (max_core)|Dev-Engine]] — the Application layer from the inside.
- [[Contributing|Dev-Contributing]] — the rules every code change follows.
- [[Oracles hub|Oracle-Hub]] — the references the code is checked against.
