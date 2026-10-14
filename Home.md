# PORCUPINE

**Defence contracts go to whoever was watching. Most teams aren't — and the ones running a radar can't tell when it goes blind.**

PORCUPINE is a read-only radar for Canada's defence and dual-use tender market. It watches the open feeds, preserves acquisition provenance, ranks what it finds against your portfolio — and refuses to pretend it saw what it didn't.

## The threat model

Five failures, each observed in the wild, each with a dedicated countermeasure:

1. **Missed pursuits** → weekly radar runs against the official CanadaBuys open-tender CSV
2. **Phantom coverage** → feed-health accounting: five distinct states, never a healthy zero over a dead feed
3. **Overconfident rankings** → every score labeled `heuristic_priority_uncalibrated`; win-probability lower bound is zero until outcomes are recorded
4. **Contradiction blindness** → publisher status cross-checked against parsed deadlines; contradictions surface, never confirmed-open
5. **Auto-submit disaster** → drafts require matched + confirmed-open; PORCUPINE never submits, applies, or clicks

See [[Threat Model]] for the full dossier.

## The record

170 hermetic tests (stdlib only) · independent verification 62/62 · ~8× performance gain proved by golden-output equivalence · adversarial red-team survived (3 of 6 objections verified true, fixed pre-code) · fleet-hardened 2026-10-13 (transport verified end-to-end, ledger load-tested to 128 writers, IDEaS parser repaired on a real capture).

## Not claimed

Heuristic scores, not win probabilities. Federal CSV coverage, not the whole market. Classifier precision unmeasured until the staged eval set is human-labeled. Drafts need a human.

Operated under a standing protocol — see [[Keeper Protocol]].