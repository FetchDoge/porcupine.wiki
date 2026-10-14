# Honesty ledger

**Threat this page exists to stop:** limitations that live only in someone's head. What's unresolved is written down, dated, and checkable — a limitation you can point at is a limitation you can fix.

## Explicitly unresolved

| Item | Status | Since |
|---|---|---|
| IDEaS HTML coverage | Partially repaired 2026-10-13: CanadaBuys IDEaS listing parses (real capture, byte-pinned fixture); canada.ca program pages still fetch-blocked from the capture network (zero bytes at 15s/25s/60s); configured awards URL is a verified 404 and stays visibly skipped | 2026-10-04 |
| Classifier precision | Measured 2026-10-14 against MACHINE labels (blind dual pass, adjudicated by the rubric's conservative rule; not human ground truth): zero confirmed fits in the 720-row sample; the classifier's 14 positive predictions were all judged no-fit, so precision@10 is formally insufficient-labels. Human labels still outstanding; the EP-AEC pattern's certification-language false alarms are recorded for lens redesign | 2026-10-04 |
| Financial EV validation | Scores are heuristic; no outcome ledger behind them | 2026-10-04 |
| DNS TOCTOU (transport residual) | The SSRF guard resolves at validation time and the client resolves again at connect time; a hostile DNS path can rebind between the two. Named, not eliminated | 2026-10-13 |

## Resolved (artifact landed)

| Item | Resolution | Date |
|---|---|---|
| Transport / SSRF hardening | Fetch path verified end-to-end: sole fetch entry routes initial URL + every redirect hop through netguard; env proxies neutralized; HTTPS→HTTP downgrades refused. Artifact: `tests/test_netguard_endtoend.py` (18 tests, blocked hops proven refused before connecting); `TRUSTWORTHY-RADAR-REPORT.md` | 2026-10-13 |
| Concurrent-writer load test | Measured: 128 writers, 120,725 lines verified byte-by-byte — zero torn lines, zero duplicate keys, zero lost appends. Artifact: `RELIABILITY-VERIFICATION.md`; regression tests in `tests/test_ledger_concurrency.py` | 2026-10-13 |

## Never claimed

- Calibrated win probabilities or proof of fit.
- Full Canadian procurement or IDEaS market coverage — federal open-tender CSV primary.
- Submissions, applications, or clicks. The tool drafts and records; a human decides.
- Inferred deadlines, funding, URLs, or timezones. Unknown stays unknown.

## How items leave this ledger

An item leaves when a verification artifact lands: a test, an independent run, or a dated measurement. "We think it's fine now" is not an artifact.