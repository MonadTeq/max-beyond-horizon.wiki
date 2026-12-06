# The documentation system

For the Technical Writer and every role that updates documents: how the canon
and the wiki relate, where a fact lives, and how the wiki is checked and
gated. The page explains the system; the rules it points at are binding.

**Canon:** [conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4 — the canon register and the "one fact, one source" rule;
[PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6 — the document map;
[style-guide.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/style-guide.md) — the documentation style;
[wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) — the wiki design;
[wiki-design-migration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) — the migration phases and gates.

## 1. Canon and the wiki

Facts live in `docs/`, `AGENTS.md`, `CHANGELOG.md` and the oracles; the wiki
is the managed entry layer that orients, routes and explains — it states
**where** a fact is, never what it is. On a wiki/canon divergence the canon
wins and the page is fixed
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.2;
[wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) WD-1.1).

The canon register with owners is
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.1; the area map that says which document answers
which question is [PLAN.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/PLAN.md) §6.

## 2. Writing rules

All documentation is English, UTF-8 without BOM, no mojibake, typographic
`—`/`→`/`×`/`§` (HR-1.1–HR-1.4), in the professional style of
[style-guide.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/style-guide.md). Every cross-reference must resolve; a change that
renames a document updates every link to it (HR-4.3)
([hard-requirements.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/hard-requirements.md)).

## 3. The wiki machinery

The wiki is a flat namespace with generated navigation and mechanical gates:

- every live page carries a **Canon block** with absolute `blob/master` links
  into the canon plus the section numbers in text
  ([wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §3.2);
- the `_Sidebar` is **generated** from the page-name prefixes, never edited
  by hand ([wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §5.1);
- versions, dates, counts and status words appear only inside a **Snapshot
  block** on the four whitelisted pages
  ([wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §3.5);
- retired pages leave a one-line **tombstone** with the "(moved)" title and
  no Canon block ([wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) WD-1.11).

The checker `cicd/scripts/check_wiki.py` enforces the canonical links, the
sidebar equality, the encoding, the drift rule, the Snapshot scope and the
structure; the weekly and pre-release gates are specified in
[wiki-design-migration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §7.

## 4. The change flow

A canon change carries a **wiki impact line** (`Wiki impact: <Page>, <Page>`
or `Wiki impact: none` with a reason); CI warns when it is absent. The page
owner updates the pages within five working days, and the Technical Writer
reviews, commits to the wiki repository and bumps the submodule pointer
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.4;
[wiki-design.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design.md) §7.3).

## FAQ

**Where does a new fact live?**
In the canon document that governs the area, per the register of
[conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.1; the wiki links it.

**How is the wiki checked?**
`check_wiki.py` in the wiki directory; the sidebar is regenerated with
`--write-sidebar` ([wiki-design-migration.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/development/wiki-design-migration.md) §7.2.1).

**What is the wiki impact line?**
The line every canon pull request states, naming the pages to update or
"none" with a reason ([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §5.4).

**Who owns a document?**
The role assigned in the canon register
([conventions.md](https://github.com/MonadTeq/max-beyond-horizon/blob/master/docs/conventions.md) §4.1).

## See also

- [[Contributing|Dev-Contributing]] — the language and link rules every commit follows.
- [[Release engineering|Dev-Release]] — the wiki gate in the release checklist.
- [[Glossary|Ref-Glossary]] — the fixed terms.
- [[Home]] — the wiki's entry layer explained.
