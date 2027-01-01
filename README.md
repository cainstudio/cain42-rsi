# CAIN-42 — recursive self-improvement evidence, for RSI scientists

<!-- KSR81R-CORRECTION-2026-12-15:BEGIN -->
> **Correction, 15 December 2026: KSR-81R shows no second-order gain at equal compute.** Its compute-matched and larger-budget controls (P7, P8) and its compounding contrast (P13) used arms that reset their library every generation. With the library kept (KSR-143R, 40 fresh seeds, 1.001x compute), the recursive arm led by **+0.0433** (95% interval +0.0208 to +0.0659), below the study's 0.05 bar. The original files and numbers are unchanged. Details
<!-- KSR81R-CORRECTION-2026-12-15:END -->

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

One index of every sealed record, what it actually showed, and how to verify it. Failures are first-class.
Live portal: **https://cainstudio.github.io/cain42-rsi-portal/**

## The current scientific picture (2026-12-06)

| run | question | result | verdict |
|---|---|---|---|
| [KSR-83](https://github.com/cainstudio/cain42-ksr83) | can the system invent outside its frozen vocabulary? | 16/16 seeds, exactly certified; +0.398 over no-inheritance (p=3.2e-08) | invention **PASS**, meta **FAIL** |
| KSR-81R replay | does the prior 14/14 reproduce from source? | 8/40 seeds, 16 arms: **15/16 bit-identical**; 1 hash-seed artifact | **PASS** (subset) |
| KSR-84 | does richer failure observation help? | RICH − COARSE = **−0.007**; hard class 0/116 repaired | observation **NULL** |
| KSR-85 | can a synthesized operator repair the hard class? | **13.3% vs 0.0%** (Holm 7e-04); held-out +0.014 n.s. | mechanism **PASS**, capability **NULL** |
| KSR-86 | does scaling it to ≥50% move capability / beat the human rule? | 17.4%, +0.024 (Holm .059), −0.005 vs human | **all three bars missed** |
| KSR-87 | is the residual class higher-arity? | **0/31** at 2-ary, **31/31** at 3-ary; admission needs ~98% coverage | boundary **found** |
| KSR-88 | can a compact polynomial recover the operator from the same evidence? | **13/13 exact**, 8/8 admitted at 70/30; transfer 0.227 | evidence **PASS**, reuse **FAIL** |
| KSR-89 | is it the same operator across tasks? | argument isolation PASS; identity **0/3** (affine gauge) | identity **FAIL** |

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
git clone (private repository) && cd cain42-ksr87 && python3 -I verify_ksr87_offline.py .
git clone (private repository) && cd cain42-ksr86 && python3 -I verify_ksr86_offline.py .
git clone (private repository) && cd cain42-ksr85 && python3 -I verify_ksr85_offline.py .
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

## CAIN-42 RSI Research Program

CAIN-42 is an AGI research and development platform by FIRME AI Corporation. This experimental RSI program studies governed search improvement, composition, resource allocation, and generalization. These are local, synthetic studies of typed integer and Boolean expression discovery, not demonstrations of AGI or general autonomous improvement.

| Study | Objective and approach | Outcome and disposition |
| --- | --- | --- |
| [D016](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/D016.md) | Typed composition and an adaptive outer loop | Development 0/24 to 3/24; all five separate synthetic audit arms 0/48. Downstream gate failed; locally verified. |
| [D017](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/D017.md) | Bounded typed enumeration vs adaptive and cached search | Fresh synthetic audit breadth-first 11/72, adaptive 4/72, cached depth strata 7/72. Advancement failed; local replay. |
| [D018](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/D018.md) | Protected reservation for depth and work accounting | Reservation reached depth four 96/96 per arm. Primary 27/96 vs 21/96 for D016 and 28/96 for cached enumeration. Advancement failed; local replay. |
| [D019](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/D019.md) | Hybrid frontier policy, aggregate prior, and policy selection | 585 development trials; primary hybrid 2/16 vs both D017 controls at 4/16. Both proposals rejected; clean-clone verification. |
| [D020](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/D020.md) | Factor conditional synthesis into typed partition obligations | 23/64 vs 1/64 and 18.98% fewer scalar operations; adjusted p=.0546875 and an arithmetic regression. Gate failed; indexed follow-up rejected; clean-clone verification. |
| [D021](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/D021.md) | Replicate partition synthesis and diagnose arithmetic composition separately | Original 24/96 vs 0/96; adjusted p=.25. Separate fallback 36/48 vs 24/48, only X2 improved and X4 stayed at zero. Both gates failed; clean-clone verification. |

**Status for this series:** AGI: NOT ESTABLISHED. RSI: EXPERIMENTAL. Second-order RSI, matched-budget superiority, and fresh-family generalization: NOT ESTABLISHED. Independent scientific replication and external certification: NOT PERFORMED for D016–D021. Final independent evaluation: BLOCKED pending independent custody. These statements do not describe separate CAIN-42 audits or KSR engine reproductions.

## Evidence and reproduction

Clone the public archive, pin the release commit listed in the release receipt or GitHub history, then run:

```sh
git clone https://github.com/cainstudio/cain-42-public-evidence.git
cd cain-42-public-evidence/research/d016-d021
sha256sum --strict -c SHA256SUMS
python3 verify_public.py
```

The dependency-free checker reconstructs the two separate D021 results, paired fallback test, family breadth, and work totals from the [public numerical projection](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/outcomes.json). The [provenance register](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/PROVENANCE.json) records the exact original commit, manifest hash, SHA-256 of each sealed artifact and what was or was not exported. The reports are public-safe renderings, not rewritten originals. No runnable private engines, full candidate trees, task examples, diagnostic traces, counterexamples or holdout content are in the release. A digest supports byte identification, not independent attestation. Raw campaign replay still requires access to the frozen source packages; public checksum and numerical validation are narrower.

See the [public RSI index](https://github.com/cainstudio/cain42-rsi), [benchmark specifications](https://github.com/cainstudio/cain42-synth-playground), and [2027 research roadmap](https://github.com/cainstudio/cain-42-public-evidence/blob/main/research/d016-d021/RSI_RESEARCH_ROADMAP_2027.md).
