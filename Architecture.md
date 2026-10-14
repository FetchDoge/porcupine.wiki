# Architecture

**Threat this layout exists to stop:** a monolith where one bug corrupts everything downstream. Each module owns one failure domain; each can be tested, reasoned about, and replaced alone.

## The pipeline

```
sources → radar → scoring → cli → outputs
              ↓        ↓
           ledger   journal
```

## Modules

| Module | Owns | Failure it prevents |
|---|---|---|
| `radar.py` | Fetch + parse feeds into normalized opportunities. Every feed error is logged and skipped — a dead source does not fail the run. | Phantom coverage: a broken parser masquerading as an empty market |
| `scoring.py` | EV = funding × portfolio_fit × reachability − effort. Fit and reachability built only from named inputs: assurance keywords, moat hits, source kind, deadline, parsed TRL. | Overconfident rankings: scores labeled `heuristic_priority_uncalibrated`, always |
| `ledger.py` | Append-only JSONL, idempotent on (source, id). A second write of the same pair adds no line. Batched locked writes. | Duplicate records; history rewritten by re-runs |
| `journal.py` | Append-only, hash-chained decision/action/outcome journal. Tamper-evident by construction. | Decisions rewritten by memory; lessons lost |
| `netguard.py` | Validates the initial URL and every redirect hop: scheme, userinfo, private/loopback/link-local ranges. | SSRF: the fetcher steered into private network space |
| `draft.py` | Heilmeier-catechism program concepts, pre-filled from opportunity text and moat paragraph. Anything unstated is marked [TO VERIFY]. Nothing here submits, applies, or clicks. | Auto-submit disaster; drafts that invent facts |
| `scope.py` | Competitor scope: assurance white space vs capability-saturated work. The blind-spot map as data. | Chasing saturated work; missing the white space |
| `moat.py` | Maps opportunity language onto the assurance portfolio. Fit is the count of primary signals in the text: 1→0.70, 2→0.85, 3+→1.00, 0→0.00. Those steps are the whole scale. | Fit inflation: a number with nowhere to hide |
| `config.py` | Tunables: sources, keyword lens, EV weights, paths. Program dollar ceilings recorded as reference only — scoring never copies them onto an opportunity. | Reference data leaking into per-opportunity claims |
| `cli.py` | `run`, `top`, `draft`, `record-win`, `report`, `journal`, `replay-csv`. Auto-drafts only a matched portfolio row that is confirmed-open. Zero high-fit open matches is a finished run. | Drafts for the wrong rows; runs that can't be replayed |

## Design constraints

- **Stdlib only.** No third-party runtime dependencies. The supply chain is the language itself.
- **Python 3.9+.** Runs anywhere the language runs.
- **Fail-soft.** Every module degrades; none poisons. A dead source degrades the run, never the record.