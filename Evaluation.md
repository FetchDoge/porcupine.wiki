# Evaluation

**Threat this exists to stop:** precision claims without labeled ground truth. "It works" measured against nothing is a feeling with a test suite.

## The rubric

`eval/RUBRIC.md` (v1.0) — every opportunity × portfolio-component pair labeled `fit` or `no-fit`:

- A `fit` means the text names a problem the component directly addresses. Similar subject matter is not enough.
- Every label needs an exact evidence quote — including `no-fit`.
- Assurance-core terms (trust, verification, provenance) vs context-lens terms (AI, autonomy, C2): context alone is `no-fit` unless the text states a component-relevant need.
- Two labelers work independently. Disagreement → the conservative label wins, and the disagreement is recorded, never erased. Ambiguity resolves to `no-fit`.

## The harness

```bash
python3 eval/sample.py --csv source-evidence/canadabuys-reference.csv --n 120 --seed 7 --out eval/to_label.csv
python3 eval/score.py --labels eval/labels.csv --report eval/report.md
```

Stratified sampling across matched / displayed-not-matched / rejected-valid / all-rows-rejected, seed recorded. Scoring reports precision, recall, precision@10 overall and per component. Zero positive labels → "insufficient labels," never zeros.

## The falsifiers

- **precision@10 < 0.5** on the labeled set falsifies the targeting approach: redesign the keyword lens, don't tune the thresholds.
- **Two consecutive dead weeks** (zero pursued, zero time saved) → park the product bet, keep the personal tool.

**Not claimed:** the harness certifies the radar. It measures it against human labels — garbage labels in, garbage precision out. The rubric is the defense, not a guarantee.