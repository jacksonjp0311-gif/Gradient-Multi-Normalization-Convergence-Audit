# Gradient-Multi-Normalization-Convergence-Audit

**Version:** 1.0.0  
**Author:** James Paul Jackson  
**Date:** 7 December 2026  

Independent audit of the main convergence theorem (Theorem 3.6) in Microsoft Research’s *Gradient Multi-Normalization for Efficient LLM Training* (NeurIPS 2025).

## Separate Verdicts

- **Mathematical correctness:** Theorem 3.6 is false as stated for the row- and column-normalization maps. A period-2 orbit exists with \(\delta>0\). A valid weaker theorem holds for any norms satisfying Assumption 3.3: the alternating projections converge to the common fixed-point set if and only if the limiting successive distance \(\delta=0\). Support feasibility is a sufficient condition that forces \(\delta=0\) for these particular maps, not necessarily for an arbitrary pair of norms.
- **Downstream implications:** No experimental impact established. Dense gradients are a plausible sufficient condition, not a verified description of every training step.
- **Novelty:** The support obstruction is classical Sinkhorn theory. The application-specific observation (omitted feasibility hypothesis plus explicit orbit) appears new. No prior errata located.
- **Publication readiness:** Ready for human review after the tightened distinctions.

## Contents

- `paper/whitepaper.md`
- `code/verify_audit.py` — exact numeric verification of the counterexample and block family
- `results/audit_results.json`
- `bibliography/sources.md`
- `MANIFEST.sha256`

## Reproduction

```bash
python3 code/verify_audit.py
```

## Limitations

See white paper Section 8. Do not infer that published training runs are invalid.
