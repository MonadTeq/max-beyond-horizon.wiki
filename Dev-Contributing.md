# Contributing

For every contributor — human or agent: the rules, the workflow, the commit
discipline and the pre-commit checklist. The page routes to the binding
documents; the norms themselves are owned by the owner and `AGENTS.md`.

**Canon:** [AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) — the roles and the general rules;
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) — the non-negotiable requirements HR-1.1–HR-7.x;
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5 — the process norms;
[agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) — the programmer's working order;
[style-guide.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/style-guide.md) — the documentation style.

## 1. Start here

The reading order for a new contributor:

1. [[Quick start|Start-Quick-Start]] — the build and the first run.
2. [[Repository map|Start-Repo-Map]] — the tree and the oracles.
3. [AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md) — the roles and the general rules.
4. [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) — the compendium of the project norms.
5. [hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) — what is non-negotiable.

## 2. The hard requirements

The hard requirements bind humans and agents alike, and on conflict they win
over other norms: language and encoding (EN, UTF-8 without BOM, no mojibake,
typographic `—`/`→`/`×`/`§`), file structure (one responsibility, the
800-line limit, tests in the right place), simulation invariants (the oracles
read-only, re-pins only against the oracle, Fair Play, no `thread_rng`,
`unsafe` with justification), quality gates (fmt, clippy, no dead links,
Conventional Commits) and the agent rules. A violation blocks the change
until fixed; the blocker table is §7 of
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md).

## 3. The workflow

- One commit — one logical task; code, tests and documentation of one task go
  together (HR-5.4 in
  [hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md)).
- Commit messages — English, imperative, Conventional Commits (`feat:`/
  `fix:`/`docs:`/…), the subject at most ~72 characters
  ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3).
- The oracles are never touched; test side files are restored before
  committing ([agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) §5).
- A goal is closed only after the owner's explicit confirmation; automatic
  runs are a necessary but not sufficient condition
  ([agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) §6).
- When unsure — stop and ask; the escalation order is agent → Coordinator →
  owner ([AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md)).

## 4. The pre-commit checklist

HR-6.1 is mandatory before every commit; any failed item means the change is
not ready ([hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) §6):

<!-- mirror: docs/development/hard-requirements.md §6 -->

1. Language and encoding — everything added is EN, UTF-8 without BOM, no
   mojibake, typographic `—`/`→`/`×`/`§` (HR-1.1–HR-1.4).
2. Structure — the file keeps one responsibility and is at most 800
   non-test lines; tests are in the right place by type (HR-2.1–HR-2.4).
3. Invariants — the oracles untouched; CRC/golden changed only deliberately
   and against the oracle; no `thread_rng` in the simulation; `unsafe`
   justified (HR-3.1–HR-3.5).
4. Quality — `cargo fmt --check` and `cargo clippy --workspace --all-targets
   -- -D warnings -A <allowlist>` green; no dead links introduced
   (HR-4.1–HR-4.3).
5. Commit — one task, Conventional Commits, EN imperative (HR-4.4, HR-5.4).
6. Agent — the canon re-checked before approval; no memos left in code
   (HR-5.5, HR-5.6).

Mirrored checklist:
[hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) §6 (HR-6.1); the canon wins.

## FAQ

**What blocks a commit?**
Any blocker of §7 — non-EN content, BOM/mojibake, a new file over the limit,
a new integration test in `src/`, a modified oracle, an unverified re-pin,
`thread_rng` in the simulation, an unjustified `unsafe`, a fmt/clippy
failure, a dead link, a mixed-topic commit, a performance change without a
measurement, a memo, or approval without the canon check
([hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md) §7).

**What is the commit format?**
Conventional Commits, English imperative, one task per commit
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.3).

**May I close a goal after a green run?**
No — the owner's explicit confirmation is required
([agent-programmer.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/agent-programmer.md) §6).

**Where do I ask a question?**
The Coordinator routes it by competence; if no role can resolve it, the
question goes to the owner ([AGENTS.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/AGENTS.md)).

## See also

- [[Architecture and layers|Dev-Architecture]] — where code belongs.
- [[The documentation system|Dev-Documentation]] — how the docs are written and gated.
- [[QA and CI|Dev-QA-and-CI]] — how a change is validated.
- [[Quick start|Start-Quick-Start]] — the first build and run.
