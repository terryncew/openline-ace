# OpenLine ACE

How can a mathematical pattern become a result that another person can
check? The Audited Conjecture Engine (ACE) proposes candidate claims,
tests them against explicit checks, and prepares the surviving
bounded claims for further investigation.

The Ulam Clock Atlas backend has produced a finite proof package for
400,000 terms of U(2,3), with full greedy-prefix verification and zero
count mismatches. This is an executable finite computational certificate,
not a proof of the infinite hidden-clock conjecture.

[Verify the U(2,3) certificate](#verify-the-u23-finite-certificate).

## Current benchmark

`certificates/ulam_23_finite_proof_package/` contains the U(2,3) 400k finite proof package.

Verified status:

- fast metric verification: `finite_certificate_verified`
- full greedy prefix-rule verification: `full_greedy_prefix_verified`
- finite prefix: 400,000 Ulam terms
- last value: 4,449,166
- counts mismatches: 0

## Research approaches

In the Ulam audit, an apparent moving pattern came from a mistuned clock.
Correcting the frame exposed a collision wall and led to the finite
certificate above.

The second backend is experimental: Relational Contract Discovery proposes
bounded rules from execution traces, attacks them with targeted interventions
and matched shams, and lets an independent oracle decide what survives. Its
first calibration is Raft. Its second calibration reuses the frozen Raft-era
engine unchanged in a deterministic planner -> implementer -> tester ->
reviewer repair workflow and adds a bounded recovery claim. Later pressure
tests found learned predictive parity (RCDL-004) and learned causal-utility
parity when historical intervention signatures were action-complete
(RCDL-005). RCDL-006 uses the pinned EnvHarness core to hold out entire
mechanism compositions and distinguishes verifier-relevant failures from rules
manufactured by wrappers; the symbolic and learned policies remain tied.
RCDL-007 removes post-adjudication features and makes both policies choose
causal probes from the same opaque intervention surface under the same budget;
the symbolic and learned policies again tie on both accuracy and query cost.
The synthetic unique-advantage claim is therefore retired. All RCDL experiments
remain ACE Level 1 and cannot authorize live actions.

## Repo layout

```text
ACE_DISCOVERY_LOOP_v0.md
ACE_PROMOTION_CHECKLIST.md
ace_config_v0.json
ace_discovery_loop_v0_receipt.json
benchmarks/
  ulam_23_400k_promotion/
certificates/
  ulam_23_finite_proof_package/
experiments/
  relational-contract-discovery-001/
  relational-contract-discovery-002/
  relational-contract-discovery-003/
  relational-contract-discovery-004/
  relational-contract-discovery-005/
  relational-contract-discovery-006/
  relational-contract-discovery-007/
```

## Verify the U(2,3) finite certificate

Fast verification:

```bash
cd certificates/ulam_23_finite_proof_package
python3 verify_finite_certificate_u23_400k.py --fast
```

Full greedy prefix-rule verification:

```bash
cd certificates/ulam_23_finite_proof_package
gcc -O3 verify_ulam23_prefix_full.c -o verify_ulam23_prefix_full
./verify_ulam23_prefix_full
```

## Run the relational-contract calibration

```bash
cd experiments/relational-contract-discovery-001
python3 -m unittest discover -s tests -v
python3 -m rcdl verify-evidence
python3 -m rcdl calibrate --output calibration-out --trials 8
```

Run the frozen-engine workflow transport:

```bash
cd experiments/relational-contract-discovery-002
export PYTHONPATH="../relational-contract-discovery-001:."
python3 -m unittest discover -s tests -v
python3 -m rcdl002 verify-engine
python3 -m rcdl002 verify-evidence
python3 -m rcdl002 calibrate --output calibration-out --trials 8
```

Run the independent-code-path replication and baseline tournament:

```bash
cd experiments/relational-contract-discovery-003
export PYTHONPATH="../relational-contract-discovery-001:."
python3 -m unittest discover -s tests -v
python3 -m rcdl003 verify-bindings
python3 -m rcdl003 verify-evidence
python3 -m rcdl003 run --output replication-out --trials 8
```

Run the learned predictive pressure test:

```bash
cd experiments/relational-contract-discovery-004
export PYTHONPATH="../relational-contract-discovery-001:."
python3 -m unittest discover -s tests -v
python3 -m rcdl004 verify-evidence
python3 -m rcdl004 run --output pressure-test-out
```

Run the equal-budget causal-utility tournament:

```bash
cd experiments/relational-contract-discovery-005
export PYTHONPATH="."
python3 -m unittest discover -s tests -v
python3 -m rcdl005 verify-evidence
python3 -m rcdl005 run --output causal-utility-out
```

Run the EnvHarness held-out mechanism test:

```bash
git clone https://github.com/google-research/envharness _upstream/envharness
git -C _upstream/envharness checkout fab7d57441f06b75c73a900e04561d4d7600f361
cd experiments/relational-contract-discovery-006
export PYTHONPATH="../../_upstream/envharness:."
python3 -m unittest discover -s tests -v
python3 -m rcdl006 verify-upstream
python3 -m rcdl006 verify-evidence
python3 -m rcdl006 run --output heldout-mechanism-out
```

Run the pre-adjudication causal-search test:

```bash
cd experiments/relational-contract-discovery-007
export PYTHONPATH="."
python3 -m unittest discover -s tests -v
python3 -m rcdl007 verify-evidence
python3 -m rcdl007 run --output pre-adjudication-out
python3 scripts/randomized_probe.py --samples 4096
```

## Core line

ACE does not automate certainty.

It automates the discipline between anomaly and proof.
