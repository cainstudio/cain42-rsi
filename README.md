# CAIN-42 — recursive self-improvement evidence, for RSI scientists

<!-- KSR81R-CORRECTION-2026-12-15:BEGIN -->
> **Correction, 15 December 2026: KSR-81R shows no second-order gain at equal compute.** Its compute-matched and larger-budget controls (P7, P8) and its compounding contrast (P13) used arms that reset their library every generation. With the library kept (KSR-143R, 40 fresh seeds, 1.001x compute), the recursive arm led by **+0.0433** (95% interval +0.0208 to +0.0659), below the study's 0.05 bar. The original files and numbers are unchanged. [Details](https://github.com/cainstudio/cain42-agi-rsi-superorganism-evidence-2026-12-14/blob/main/corrections-2026-12-15/README.md#3-ksr-81r)
<!-- KSR81R-CORRECTION-2026-12-15:END -->

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

One index of every sealed record, what it actually showed, and how to verify it. Failures are first-class.
Live portal: **https://cainstudio.github.io/cain42-rsi-portal/**

## The current scientific picture (2026-12-06)

| run | question | result | verdict |
|---|---|---|---|
| [KSR-83](https://github.com/cainstudio/cain42-ksr83) | can the system invent outside its frozen vocabulary? | 16/16 seeds, exactly certified; +0.398 over no-inheritance (p=3.2e-08) | invention **PASS**, meta **FAIL** |
| [KSR-81R replay](https://github.com/cainstudio/cain42-ksr81r-engine-replay) | does the prior 14/14 reproduce from source? | 8/40 seeds, 16 arms: **15/16 bit-identical**; 1 hash-seed artifact | **PASS** (subset) |
| [KSR-84](https://github.com/cainstudio/cain42-ksr84) | does richer failure observation help? | RICH − COARSE = **−0.007**; hard class 0/116 repaired | observation **NULL** |
| [KSR-85](https://github.com/cainstudio/cain42-ksr85) | can a synthesized operator repair the hard class? | **13.3% vs 0.0%** (Holm 7e-04); held-out +0.014 n.s. | mechanism **PASS**, capability **NULL** |
| [KSR-86](https://github.com/cainstudio/cain42-ksr86) | does scaling it to ≥50% move capability / beat the human rule? | 17.4%, +0.024 (Holm .059), −0.005 vs human | **all three bars missed** |
| [KSR-87](https://github.com/cainstudio/cain42-ksr87) | is the residual class higher-arity? | **0/31** at 2-ary, **31/31** at 3-ary; admission needs ~98% coverage | boundary **found** |
| [KSR-88](https://github.com/cainstudio/cain42-ksr88) | can a compact polynomial recover the operator from the same evidence? | **13/13 exact**, 8/8 admitted at 70/30; transfer 0.227 | evidence **PASS**, reuse **FAIL** |
| [KSR-89](https://github.com/cainstudio/cain42-ksr89) | is it the same operator across tasks? | argument isolation PASS; identity **0/3** (affine gauge) | identity **FAIL** |

## The bottleneck, stated exactly

- **Not observation** (KSR-84).
- **Not selection policy** (KSR-83 no headroom; KSR-81R's human rule beats the evolving policy at 4.1× lower cost).
- **Not search size** (KSR-86).
- **Not expressibility** (KSR-87: order-3 operators can represent the tasks).
- **It is the evidence-to-hypothesis ratio**: an order-k operator needs ~m^k observations; a task supplies ~m^k/2.
  Passing the admission gate requires ~98–100% table coverage, which is memorisation, not invention.

The only non-memorising route left: **invent the composed argument** (recover the missing binary operator) so the
parameter count falls. That is the open problem.

## Verify anything here

```bash
git clone https://github.com/cainstudio/cain42-ksr87 && cd cain42-ksr87 && python3 -I verify_ksr87_offline.py .
git clone https://github.com/cainstudio/cain42-ksr86 && cd cain42-ksr86 && python3 -I verify_ksr86_offline.py .
git clone https://github.com/cainstudio/cain42-ksr85 && cd cain42-ksr85 && python3 -I verify_ksr85_offline.py .
```

Each verifier is standard-library only, imports no CAIN code, and recomputes the statistics from raw lineages.
Integrity (Merkle, seals, tamper suites) is **not** scientific truth.

## Adjacent records

- [repair ceiling](https://github.com/cainstudio/cain42-rsi-repair-ceiling) — why more search stopped helping
- [datasets](https://github.com/cainstudio/cain42-rsi-datasets) — raw per-seed lineages
- [reproduction kit](https://github.com/cainstudio/cain42-rsi-reproduction) — all offline verifiers
- [claims registry](https://github.com/cainstudio/cain42-rsi-claims) — per-claim verdicts
- [lineage](https://github.com/cainstudio/cain42-rsi-lineage) — KSR-70 → 87
- [toolbox](https://github.com/cainstudio/cain42-rsi-toolbox) — paired t, Holm, power, ratio CI

## Not claimed

No AGI, no Level E, no open-ended invention, no generational compounding, no cross-domain generalisation,
no external novelty validation, no independent reproduction. External gates remain **PENDING**.

CC-BY-4.0 evidence, MIT code.
