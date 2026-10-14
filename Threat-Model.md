# Threat model — full dossier

Every claim below follows the dossier pattern: **Threat → Mechanism → Record → Not-claimed.**

## T1 — Missed pursuits
**Threat:** notices publish daily; nobody watches systematically. The contract goes to whoever happened to look.
**Mechanism:** weekly `porcupine.cli run` against the official CanadaBuys open-tender CSV (878-row verified capture) plus configured public HTML sources; polite timeouts, delays, local cache.
**Record:** 878 raw/valid/unique rows on the verified capture; 76 lens matches; feed artifacts retained per run.
**Not claimed:** full IDEaS/DRDC coverage. Federal CSV primary; IDEaS listing parsing repaired on a real capture 2026-10-13; canada.ca program pages remain fetch-blocked from the build network (browser-verified structure, zero bytes via script fetch).

## T2 — Phantom coverage
**Threat:** the radar reports "no matches" while its parser failed weeks ago. A broken feed looks exactly like an empty market.
**Mechanism:** five distinct feed states — fetch failure, schema drift, truncation, stale cache, healthy-empty. A failed feed is recorded and skipped, never displayed as healthy zero. `feeds.json` carries reason, fetched time, counts, scope.
**Record:** `test_trustworthy_radar.py` — empty_valid vs unsupported vs partial are observably distinct.
**Not claimed:** independent source authenticity.

## T3 — Overconfident rankings
**Threat:** a heuristic score read as a win probability; real pursuit effort bet on noise wearing a number.
**Mechanism:** every score labeled `heuristic_priority_uncalibrated`. Funding counts only when parsed from notice text; absent amounts contribute zero. Win-probability lower bound is zero until outcomes recorded. Thresholds never tuned on scored samples.
**Record:** DESIGN-v2 §2 — the wins-only oracle (`record-win`) was found and killed before v2 code was written.
**Not claimed:** calibrated probabilities. Ever, until the outcome ledger says so.

## T4 — Contradiction blindness
**Threat:** "Open" status with a past deadline; umbrella dates mistaken for child deadlines.
**Mechanism:** publisher status cross-checked against parsed deadline; contradictions surface as contradictions. Bare-"by" prose never mints a deadline (regression: "issued by 22 October 2027" parses to nothing).
**Record:** `test_issued_by_does_not_set_deadline`, `test_closed_status_future_deadline_not_actionable`.
**Not claimed:** the gate is complete. Transport residual: DNS TOCTOU between guard resolution and connect (named in the Honesty Ledger).

## T5 — Auto-submit disaster
**Threat:** a tool that drafts and submits with no human gate between "interesting" and "legally committed."
**Mechanism:** `_draft_open` requires `disposition=matched` AND confirmed-open. PORCUPINE drafts and records; it does not submit, apply, or click. Journal `verdict=pursue` is a human decision, recorded with rationale and evidence refs.
**Record:** auto-draft tests assert valid rows and both construction + assurance ids before disposition checks.
**Not claimed:** drafts are vetted. Every draft needs human verification.